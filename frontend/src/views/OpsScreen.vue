<template>
  <div class="zk-page screen-page">
    <PageHeader
      title="实时大屏"
      description="排队人数、排队时长与坐席负载实时刷新，支持 WebSocket 订阅推送与全屏投屏。"
    >
      <template #actions>
        <el-button :icon="SetUp" @click="openLayout">布局配置</el-button>
        <el-button :icon="FullScreen" @click="toggleFullscreen">
          {{ fullscreen ? '退出全屏' : '全屏投屏' }}
        </el-button>
        <el-button type="primary" :icon="Refresh" :loading="loading" @click="refresh">
          刷新数据
        </el-button>
      </template>
    </PageHeader>

    <section
      ref="screenRef"
      class="screen"
      :class="{ 'is-fullscreen': fullscreen, 'density-compact': isCompact }"
      aria-live="polite"
    >
      <canvas ref="bgCanvas" class="bg-canvas" aria-hidden="true" />
      <div class="horizon-floor" aria-hidden="true" />
      <div class="scan-beam" aria-hidden="true" />
      <i class="edge-c tl" aria-hidden="true" />
      <i class="edge-c tr" aria-hidden="true" />
      <i class="edge-c bl" aria-hidden="true" />
      <i class="edge-c br" aria-hidden="true" />

      <!-- 顶部指挥舱标题栏 -->
      <header class="hud-header">
        <div class="hud-head-left">
          <div class="ws-badge" :class="wsState">
            <span class="ws-dot" aria-hidden="true" />
            <span>{{ wsLabel }}</span>
          </div>
          <div class="telemetry-tag">SYS.ONLINE // TELEMETRY ACTIVE</div>
          <div class="telemetry-tag dim">MYSQL · REDIS · WEBSOCKET</div>
        </div>

        <div class="hud-head-center">
          <div class="title-frame">
            <svg class="title-wing" viewBox="0 0 190 64" aria-hidden="true">
              <polyline points="0,32 34,32 56,14 182,14" fill="none" stroke="url(#wingGradL)" stroke-width="1.6" />
              <polyline points="20,44 62,44 80,28 186,28" fill="none" stroke="rgba(56,189,248,0.22)" stroke-width="1" />
              <polyline points="10,54 74,54 88,42 160,42" fill="none" stroke="rgba(56,189,248,0.14)" stroke-width="1" />
              <rect x="174" y="10" width="7" height="7" fill="#22d3ee" transform="rotate(45 177.5 13.5)" />
              <circle cx="6" cy="32" r="3" fill="#22d3ee" />
              <defs>
                <linearGradient id="wingGradL" x1="0" x2="1" y1="0" y2="0">
                  <stop offset="0%" stop-color="#22d3ee" stop-opacity="0.1" />
                  <stop offset="100%" stop-color="#67e8f9" stop-opacity="0.95" />
                </linearGradient>
              </defs>
            </svg>
            <div class="title-core">
              <div class="title-emblem" aria-hidden="true">
                <span /><i />
              </div>
              <h2>智客通 · 实时运营指挥中心</h2>
              <p>ZHIKETONG INTELLIGENT SERVICE · REAL-TIME COMMAND CENTER</p>
            </div>
            <svg class="title-wing is-right" viewBox="0 0 190 64" aria-hidden="true">
              <polyline points="0,32 34,32 56,14 182,14" fill="none" stroke="url(#wingGradR)" stroke-width="1.6" />
              <polyline points="20,44 62,44 80,28 186,28" fill="none" stroke="rgba(56,189,248,0.22)" stroke-width="1" />
              <polyline points="10,54 74,54 88,42 160,42" fill="none" stroke="rgba(56,189,248,0.14)" stroke-width="1" />
              <rect x="174" y="10" width="7" height="7" fill="#22d3ee" transform="rotate(45 177.5 13.5)" />
              <circle cx="6" cy="32" r="3" fill="#22d3ee" />
              <defs>
                <linearGradient id="wingGradR" x1="0" x2="1" y1="0" y2="0">
                  <stop offset="0%" stop-color="#22d3ee" stop-opacity="0.1" />
                  <stop offset="100%" stop-color="#67e8f9" stop-opacity="0.95" />
                </linearGradient>
              </defs>
            </svg>
          </div>
        </div>

        <div class="hud-head-right">
          <div class="clock-box">
            <div class="clock-time">{{ clockTime }}</div>
            <div class="clock-date">{{ clockDate }}</div>
          </div>
          <div class="hud-actions">
            <button type="button" class="hud-btn" :class="{ spinning: loading }" title="刷新数据" aria-label="刷新数据" @click="refresh">
              <el-icon><Refresh /></el-icon>
            </button>
            <button type="button" class="hud-btn" title="切换全屏投屏" aria-label="切换全屏投屏" @click="toggleFullscreen">
              <el-icon><FullScreen /></el-icon>
            </button>
          </div>
        </div>
      </header>

      <div class="tech-ruler" aria-hidden="true">
        <div class="ruler-track" />
        <div class="ruler-diamond" />
      </div>

      <!-- 24 列主看板：5 个可配置组件在同一栅格内按 order 统一排序 -->
      <div class="board">
        <!-- 实时负载 KPI -->
        <div v-if="isVisible('REALTIME')" class="live-grid" :style="orderStyle('REALTIME')">
          <article v-for="(tile, i) in liveTiles" :key="tile.key" class="bevel kpi-card" :class="`tone-${tile.tone}`">
            <div class="bevel-in kpi-inner">
              <div class="kpi-glow" aria-hidden="true" />
              <div class="kpi-top">
                <span class="kpi-index">0{{ i + 1 }}</span>
                <span class="kpi-icon"><el-icon aria-hidden="true"><component :is="tile.icon" /></el-icon></span>
                <span class="kpi-label">{{ tile.label }}</span>
                <span class="kpi-en">{{ tile.en }}</span>
              </div>
              <div class="kpi-value">{{ tile.value }}</div>
              <div class="kpi-bottom">
                <span class="kpi-note">{{ tile.note }}</span>
                <svg class="kpi-spark" viewBox="0 0 84 24" aria-hidden="true">
                  <polyline :points="tile.spark" fill="none" :stroke="tile.sparkColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
              </div>
              <div class="kpi-meter"><i :style="{ width: `${tile.meter}%` }" /></div>
            </div>
          </article>
        </div>

        <!-- 今日累计：双能量环 + 8 项指标矩阵 -->
        <div v-if="isVisible('TODAY')" class="today-frame bevel" :style="orderStyle('TODAY')">
          <section class="bevel-in panel today-panel">
            <div class="panel-head">
              <div class="panel-title">
                <span class="sec-num">02</span>
                <span class="panel-bar" aria-hidden="true" />
                <h3>今日核心指标</h3>
                <span class="panel-en">TODAY'S OVERVIEW</span>
              </div>
              <span class="panel-hint">实时业务库汇总 · 服务效率与满意度</span>
            </div>

            <div class="today-body">
              <div class="gauge-group">
                <div v-for="g in gauges" :key="g.label" class="gauge">
                  <div class="gauge-svg-wrap">
                    <svg viewBox="0 0 120 120" class="gauge-svg">
                      <defs>
                        <linearGradient :id="g.gradId" x1="0" y1="0" x2="1" y2="1">
                          <stop offset="0%" :stop-color="g.color" />
                          <stop offset="100%" stop-color="#ffffff" stop-opacity="0.85" />
                        </linearGradient>
                      </defs>
                      <circle cx="60" cy="60" r="51" fill="none" stroke="rgba(56,189,248,0.14)" stroke-width="1" stroke-dasharray="2 5" class="gauge-outer-ring" />
                      <circle cx="60" cy="60" r="44" fill="none" stroke="rgba(56,189,248,0.12)" stroke-width="9" />
                      <circle
                        cx="60" cy="60" r="44" fill="none"
                        :stroke="`url(#${g.gradId})`"
                        stroke-width="9"
                        stroke-linecap="round"
                        :stroke-dasharray="`${(g.ratio * 276.46).toFixed(1)} 276.46`"
                        transform="rotate(-90 60 60)"
                        class="gauge-arc"
                        :style="{ filter: `drop-shadow(0 0 6px ${g.color})` }"
                      />
                    </svg>
                    <div class="gauge-center">
                      <b class="num">{{ g.display }}</b>
                    </div>
                  </div>
                  <div class="gauge-label">{{ g.label }}</div>
                  <div class="gauge-sub">{{ g.sub }}</div>
                </div>
              </div>

              <div class="today-grid">
                <div v-for="item in todayGridItems" :key="item.label" class="today-cell">
                  <div class="today-label"><i aria-hidden="true" />{{ item.label }}</div>
                  <div class="today-value" :class="{ warn: item.warn }">{{ item.value }}</div>
                  <div class="today-note">{{ item.note || '' }}</div>
                </div>
              </div>
            </div>
          </section>
        </div>

        <!-- 坐席实时表现 -->
        <div v-if="isVisible('AGENTS')" class="agents-frame bevel" :style="orderStyle('AGENTS')">
          <section class="bevel-in panel panel--agents">
            <div class="panel-head">
              <div class="panel-title">
                <span class="sec-num">03</span>
                <span class="panel-bar" aria-hidden="true" />
                <h3>坐席实时表现</h3>
                <span class="panel-en">AGENT PERFORMANCE</span>
              </div>
              <span class="panel-hint">在岗优先 · 按负载升序</span>
            </div>

            <div class="agent-table">
              <div class="agent-tr agent-th">
                <span>坐席</span>
                <span>状态</span>
                <span>负载</span>
                <span class="ta-r">接入</span>
                <span class="ta-r">等待</span>
                <span class="ta-r">首响</span>
              </div>
              <div class="agent-tbody">
                <div v-for="(row, idx) in agentRows" :key="row.agentId || idx" class="agent-tr">
                  <span class="agent-name">
                    <em class="row-rank" :class="{ top: idx < 3 }">{{ String(idx + 1).padStart(2, '0') }}</em>
                    <span class="name-text">{{ row.agentName || `坐席 ${row.agentId}` }}</span>
                  </span>
                  <span>
                    <i class="state-pill" :class="statusTone(row.onlineStatus)">
                      <b class="state-dot" />{{ statusText(row.onlineStatus) }}
                    </i>
                  </span>
                  <span class="load-cell">
                    <span class="load-text num">{{ row.currentCount ?? 0 }}<small>/{{ row.maxConcurrent ?? 0 }}</small></span>
                    <span class="load-bar"><i :class="{ hot: loadRatio(row) >= 0.8 }" :style="{ width: `${Math.round(loadRatio(row) * 100)}%` }" /></span>
                  </span>
                  <span class="ta-r num strong">{{ row.todayServed ?? 0 }}</span>
                  <span class="ta-r num">{{ formatWait(row.avgAcceptSeconds) }}</span>
                  <span class="ta-r num cyan">{{ formatWait(row.avgFirstReplySeconds) }}</span>
                </div>
                <p v-if="!agentRows.length" class="panel-empty">暂无在岗坐席</p>
              </div>
            </div>

            <div class="agent-summary">
              <div><span>在岗</span><b class="num">{{ agentSummary.active }}</b></div>
              <div><span>今日接入</span><b class="num">{{ num(agentSummary.served) }}</b></div>
              <div><span>当前负载</span><b class="num cyan">{{ agentSummary.current }} 路</b></div>
            </div>
          </section>
        </div>

        <!-- 近 12 小时趋势 -->
        <div v-if="isVisible('TREND')" class="trend-frame bevel" :style="orderStyle('TREND')">
          <section class="bevel-in panel panel--trend">
            <div class="panel-head">
              <div class="panel-title">
                <span class="sec-num">04</span>
                <span class="panel-bar" aria-hidden="true" />
                <h3>近 12 小时流量趋势</h3>
                <span class="panel-en">TRAFFIC STREAM</span>
              </div>
              <div class="chart-legend">
                <span class="lg-item"><i class="lg-line" />会话量</span>
                <span class="lg-item"><i class="lg-bar" />消息量</span>
              </div>
            </div>

            <div v-if="hourly.length" class="chart-wrap" @mouseleave="activeIdx = null">
              <svg viewBox="0 0 560 300" class="trend-svg" role="img" aria-label="近 12 小时会话量与消息量趋势">
                <defs>
                  <linearGradient id="opsSessArea" x1="0" y1="0" x2="0" y2="1">
                    <stop offset="0%" stop-color="#22d3ee" stop-opacity="0.42" />
                    <stop offset="100%" stop-color="#22d3ee" stop-opacity="0.01" />
                  </linearGradient>
                  <linearGradient id="opsBarGrad" x1="0" y1="0" x2="0" y2="1">
                    <stop offset="0%" stop-color="#a78bfa" stop-opacity="0.95" />
                    <stop offset="100%" stop-color="#6366f1" stop-opacity="0.14" />
                  </linearGradient>
                  <linearGradient id="opsSessLine" x1="0" y1="0" x2="1" y2="0">
                    <stop offset="0%" stop-color="#0ea5e9" />
                    <stop offset="50%" stop-color="#67e8f9" />
                    <stop offset="100%" stop-color="#22d3ee" />
                  </linearGradient>
                  <filter id="opsGlow" x="-30%" y="-30%" width="160%" height="160%">
                    <feGaussianBlur stdDeviation="3.2" result="blur" />
                    <feMerge><feMergeNode in="blur" /><feMergeNode in="SourceGraphic" /></feMerge>
                  </filter>
                </defs>

                <g v-for="tick in yTicks" :key="tick.key">
                  <line :x1="PAD_L" :x2="CHART_W - PAD_R" :y1="tick.y" :y2="tick.y" stroke="rgba(56,189,248,0.13)" stroke-dasharray="4 5" />
                  <text :x="PAD_L - 8" :y="tick.y + 3.5" text-anchor="end" class="axis-text axis-left">{{ tick.leftLabel }}</text>
                  <text :x="CHART_W - PAD_R + 8" :y="tick.y + 3.5" text-anchor="start" class="axis-text axis-right">{{ tick.rightLabel }}</text>
                </g>

                <!-- 微弱竖向网格 -->
                <line v-for="(p, i) in linePoints" :key="`v-${i}`" :x1="p.x" :x2="p.x" :y1="PAD_T" :y2="CHART_H - PAD_B" stroke="rgba(56,189,248,0.045)" />

                <!-- 消息量底部渐变能量柱（控制在下半部，避免与主曲线重叠） -->
                <g v-for="(bar, i) in bars" :key="`bar-${i}`">
                  <rect :x="bar.bx" :y="bar.by" :width="bar.bw" :height="bar.bh" rx="2" fill="url(#opsBarGrad)" opacity="0.92" />
                  <rect v-if="bar.bh > 4" :x="bar.bx" :y="bar.by" :width="bar.bw" :height="2" rx="1" fill="#c4b5fd" opacity="0.9" />
                </g>

                <!-- 会话量辉光面积 + 青色主曲线 -->
                <path :d="areaPath" fill="url(#opsSessArea)" />
                <path :d="linePath" fill="none" stroke="url(#opsSessLine)" stroke-width="2.8" stroke-linecap="round" filter="url(#opsGlow)" />

                <g v-for="(p, i) in linePoints" :key="i">
                  <circle :cx="p.x" :cy="p.y" r="3.2" fill="#06162e" stroke="#67e8f9" stroke-width="1.8" />
                </g>

                <g v-for="(label, i) in xLabels" :key="i">
                  <text :x="label.x" :y="CHART_H - 10" text-anchor="middle" class="axis-text">{{ label.text }}</text>
                </g>

                <g v-if="activeIdx !== null && linePoints[activeIdx]">
                  <line :x1="linePoints[activeIdx].x" :x2="linePoints[activeIdx].x" :y1="PAD_T" :y2="CHART_H - PAD_B" stroke="rgba(34,211,238,0.65)" stroke-width="1.4" />
                  <circle :cx="linePoints[activeIdx].x" :cy="linePoints[activeIdx].y" r="5" fill="#22d3ee" filter="url(#opsGlow)" />
                </g>

                <g v-for="(bar, i) in bars" :key="`hit-${i}`">
                  <rect :x="bar.slotX" :y="PAD_T" :width="bar.slotW" :height="CHART_H - PAD_T - PAD_B" fill="transparent" @mouseenter="activeIdx = i" />
                </g>
              </svg>

              <div v-if="activeIdx !== null && activePoint" class="chart-tip" :style="tipStyle">
                <div class="tip-hour">{{ activePoint.hour }} 时段</div>
                <div class="tip-row"><i class="dot-cyan" />会话量 <b>{{ activePoint.sessions }}</b></div>
                <div class="tip-row"><i class="dot-violet" />消息量 <b>{{ activePoint.messages }}</b></div>
              </div>
            </div>
            <p v-else class="panel-empty">暂无趋势数据</p>

            <div class="trend-summary">
              <div><span>累计会话</span><b class="num cyan">{{ num(trendTotals.sessions) }}</b></div>
              <div><span>累计消息</span><b class="num violet">{{ num(trendTotals.messages) }}</b></div>
              <div><span>峰值时段</span><b class="num">{{ trendTotals.peakHour }}</b></div>
            </div>
          </section>
        </div>

        <!-- 实时预警 -->
        <div v-if="isVisible('ALERTS')" class="alerts-frame bevel" :style="orderStyle('ALERTS')">
          <section class="bevel-in panel panel--alerts">
            <div class="panel-head">
              <div class="panel-title">
                <span class="sec-num">05</span>
                <span class="panel-bar is-warn" aria-hidden="true" />
                <h3>实时预警</h3>
              </div>
              <span class="alert-count" :class="{ clean: !alerts.length }">
                {{ alerts.length ? `${alerts.length} 条` : '平稳' }}
              </span>
            </div>

            <ul v-if="alerts.length" class="alert-list">
              <li v-for="(item, index) in alerts" :key="index" class="alert-card" :class="item.level.toLowerCase()">
                <div class="alert-head-row">
                  <span class="alert-badge">{{ alertLevelText(item.level) }}</span>
                  <span class="alert-pulse" aria-hidden="true" />
                </div>
                <div class="alert-title">{{ item.title }}</div>
                <div class="alert-detail">{{ item.detail }}</div>
              </li>
            </ul>
            <div v-else class="radar-box">
              <div class="radar" aria-hidden="true">
                <span class="r-ring r1" />
                <span class="r-ring r2" />
                <span class="r-ring r3" />
                <span class="r-cross h" />
                <span class="r-cross v" />
                <span class="r-sweep" />
                <span class="r-blip b1" />
                <span class="r-blip b2" />
                <span class="r-center" />
              </div>
              <div class="ok-title">系统运行平稳</div>
              <div class="ok-sub">各项实时指标均在安全阈值内</div>
            </div>

            <div class="alerts-foot">
              <span class="alerts-foot-dot" aria-hidden="true" />
              <span>实时阈值持续监测中</span>
              <b class="num">4 项指标</b>
            </div>
          </section>
        </div>
      </div>

      <!-- 底部实时遥测流 + 状态栏 -->
      <div class="telemetry-bar">
        <div class="telemetry-track">
          <div v-for="loop in 2" :key="loop" class="telemetry-seq" aria-hidden="true">
            <span v-for="(t, i) in tickerItems" :key="`${loop}-${i}`" class="tele-item"><i />{{ t }}</span>
          </div>
        </div>
      </div>

      <footer class="screen-foot">
        <span>OPS COMMAND CENTER // WebSocket 实时推送 · 断线自动降级轮询</span>
        <span>服务器 {{ data?.serverTime || '—' }} · 最后刷新 {{ updatedAt || '—' }}</span>
      </footer>
    </section>

    <el-drawer v-model="layoutVisible" title="大屏布局配置" size="440px" append-to-body>
      <p class="layout-hint">
        只配置「怎么摆」，不改变指标口径：组件按顺序号从小到大排列，隐藏的组件不参与渲染；轮询间隔仅在 WebSocket 不可用时生效。
      </p>
      <el-form label-position="top">
        <el-form-item label="布局名称">
          <el-input v-model="layoutForm.layoutName" maxlength="64" placeholder="如：客服中心大屏" />
        </el-form-item>
        <el-form-item label="展示密度">
          <el-radio-group v-model="layoutForm.density">
            <el-radio-button v-for="item in SCREEN_DENSITY_OPTIONS" :key="item.value" :value="item.value">
              {{ item.label }}
            </el-radio-button>
          </el-radio-group>
        </el-form-item>
        <el-form-item label="轮询刷新间隔">
          <el-select v-model="layoutForm.refreshSeconds" class="w-full">
            <el-option v-for="item in SCREEN_REFRESH_OPTIONS" :key="item.value" :label="item.label" :value="item.value" />
          </el-select>
        </el-form-item>
        <el-form-item label="组件显隐与顺序">
          <div class="widget-list">
            <div v-for="widget in layoutForm.widgets" :key="widget.code" class="widget-row">
              <div class="widget-meta">
                <span class="widget-name">{{ widget.name }}</span>
                <span class="widget-desc">{{ widget.description }}</span>
              </div>
              <el-input-number v-model="widget.order" :min="1" :max="99" size="small" controls-position="right" />
              <el-switch v-model="widget.visible" />
            </div>
          </div>
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="drawer-foot">
          <el-button :loading="layoutResetting" @click="resetLayout">恢复默认</el-button>
          <div class="grow" />
          <el-button @click="layoutVisible = false">取消</el-button>
          <el-button type="primary" :loading="layoutSaving" @click="submitLayout">保存布局</el-button>
        </div>
      </template>
    </el-drawer>
  </div>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'
import { ElMessage } from 'element-plus'
import {
  ChatDotRound,
  Cpu,
  FullScreen,
  Headset,
  Refresh,
  SetUp,
  Timer,
  User
} from '@element-plus/icons-vue'
import PageHeader from '@/components/PageHeader.vue'
import { getOpsScreen, getScreenLayout, resetScreenLayout, saveScreenLayout } from '@/api'
import { getToken } from '@/api/http'
import {
  SCREEN_DENSITY_OPTIONS,
  SCREEN_REFRESH_OPTIONS,
  formatRating,
  formatWait
} from '@/utils/dict'

const PUSH_INTERVAL_LABEL = '5 秒'

const data = ref(null)
const loading = ref(false)
const updatedAt = ref('')
const wsState = ref('connecting')
const fullscreen = ref(false)
const screenRef = ref(null)
const bgCanvas = ref(null)
const activeIdx = ref(null)

/* ---------------- 实时时钟 ---------------- */
const now = ref(new Date())
let clockTimer = null

const clockTime = computed(() =>
  now.value.toLocaleTimeString('zh-CN', { hour12: false, hour: '2-digit', minute: '2-digit', second: '2-digit' })
)
const clockDate = computed(() => {
  const week = ['日', '一', '二', '三', '四', '五', '六'][now.value.getDay()]
  const y = now.value.getFullYear()
  const m = String(now.value.getMonth() + 1).padStart(2, '0')
  const d = String(now.value.getDate()).padStart(2, '0')
  return `${y}-${m}-${d} 星期${week}`
})

/* ---------------- 背景粒子星座 ---------------- */
let rafId = 0
let resizeObserver = null
let particles = []

function resizeCanvas() {
  const canvas = bgCanvas.value
  const host = screenRef.value
  if (!canvas || !host) return
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  const w = host.clientWidth
  const h = host.clientHeight
  canvas.width = Math.max(1, Math.floor(w * dpr))
  canvas.height = Math.max(1, Math.floor(h * dpr))
  canvas.style.width = `${w}px`
  canvas.style.height = `${h}px`
  const ctx = canvas.getContext('2d')
  if (ctx) ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
  const count = Math.min(70, Math.max(34, Math.round((w * h) / 34000)))
  particles = Array.from({ length: count }, () => ({
    x: Math.random() * w,
    y: Math.random() * h,
    vx: (Math.random() - 0.5) * 0.36,
    vy: (Math.random() - 0.5) * 0.36,
    r: 0.9 + Math.random() * 1.2
  }))
}

function drawParticles() {
  const canvas = bgCanvas.value
  if (canvas) {
    const ctx = canvas.getContext('2d')
    const w = canvas.clientWidth
    const h = canvas.clientHeight
    if (ctx && w && h) {
      ctx.clearRect(0, 0, w, h)
      const linkDist = 135
      for (let i = 0; i < particles.length; i += 1) {
        const p = particles[i]
        p.x += p.vx
        p.y += p.vy
        if (p.x < 0 || p.x > w) p.vx *= -1
        if (p.y < 0 || p.y > h) p.vy *= -1
        ctx.beginPath()
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2)
        ctx.fillStyle = 'rgba(56, 189, 248, 0.42)'
        ctx.fill()
        for (let j = i + 1; j < particles.length; j += 1) {
          const q = particles[j]
          const dx = p.x - q.x
          const dy = p.y - q.y
          const dist = Math.hypot(dx, dy)
          if (dist < linkDist) {
            ctx.beginPath()
            ctx.moveTo(p.x, p.y)
            ctx.lineTo(q.x, q.y)
            ctx.strokeStyle = `rgba(34, 211, 238, ${((1 - dist / linkDist) * 0.13).toFixed(3)})`
            ctx.lineWidth = 0.8
            ctx.stroke()
          }
        }
      }
    }
  }
  rafId = window.requestAnimationFrame(drawParticles)
}

/* ---------------- 布局配置（S6-C，DB-07） ---------------- */
const layoutVisible = ref(false)
const layoutSaving = ref(false)
const layoutResetting = ref(false)
const layout = ref(null)
const layoutForm = reactive({ layoutName: '默认大屏', density: 'COMFORTABLE', refreshSeconds: 15, widgets: [] })

const isCompact = computed(() => layout.value?.density === 'COMPACT')

function widgetOf(code) {
  const widgets = layout.value?.widgets
  if (!Array.isArray(widgets)) return null
  return widgets.find((item) => item.code === code) || null
}

const isVisible = (code) => widgetOf(code)?.visible !== false
const orderStyle = (code) => ({ order: Number(widgetOf(code)?.order ?? 0) || 0 })

function applyLayout(next) {
  layout.value = next || null
  stopPolling()
  startPolling()
}

async function loadLayout() {
  try {
    applyLayout(await getScreenLayout())
  } catch {
    // 布局加载失败时保持默认全量展示
  }
}

function openLayout() {
  const current = layout.value
  layoutForm.layoutName = current?.layoutName || '默认大屏'
  layoutForm.density = current?.density || 'COMFORTABLE'
  layoutForm.refreshSeconds = Number(current?.refreshSeconds ?? 15)
  layoutForm.widgets = (current?.widgets || []).map((item) => ({
    code: item.code,
    name: item.name,
    description: item.description,
    visible: item.visible !== false,
    order: Number(item.order ?? 1)
  }))
  layoutVisible.value = true
}

async function submitLayout() {
  layoutSaving.value = true
  try {
    const payload = {
      layoutName: layoutForm.layoutName.trim() || null,
      density: layoutForm.density,
      refreshSeconds: Number(layoutForm.refreshSeconds),
      widgets: layoutForm.widgets.map((item) => ({
        code: item.code,
        visible: Boolean(item.visible),
        order: Number(item.order) || 1
      }))
    }
    applyLayout(await saveScreenLayout(payload))
    layoutVisible.value = false
    ElMessage.success('大屏布局已保存')
  } catch (e) {
    ElMessage.error(e?.response?.data?.message || '布局保存失败，请稍后重试')
  } finally {
    layoutSaving.value = false
  }
}

async function resetLayout() {
  layoutResetting.value = true
  try {
    applyLayout(await resetScreenLayout())
    layoutVisible.value = false
    ElMessage.success('已恢复默认布局')
  } catch (e) {
    ElMessage.error(e?.response?.data?.message || '重置失败，请稍后重试')
  } finally {
    layoutResetting.value = false
  }
}

const num = (value) => {
  const n = Number(value)
  return Number.isFinite(n) ? n.toLocaleString('zh-CN') : '—'
}

const percentOf = (value) => {
  const n = Number(value)
  if (!Number.isFinite(n)) return '—'
  return `${(n * 100).toFixed(1)}%`
}

const clampRatio = (value) => Math.max(0, Math.min(1, Number(value) || 0))

const realtime = computed(() => data.value?.realtime || {})
const today = computed(() => data.value?.today || {})
const hourly = computed(() => (Array.isArray(data.value?.hourly) ? data.value.hourly : []))
const alerts = computed(() => (Array.isArray(data.value?.alerts) ? data.value.alerts : []))
const agentRows = computed(() => (Array.isArray(data.value?.agents) ? data.value.agents.slice(0, 20) : []))

function makeSpark(seed, color, ratio = 0.5) {
  const pts = []
  for (let i = 0; i < 12; i += 1) {
    const wave = Math.sin(i * 1.4 + seed) * 5 + Math.cos(i * 0.7 + seed * 2) * 4
    const y = 18 - wave * 0.7 - (ratio * 4)
    pts.push(`${(i * 7.6).toFixed(1)},${Math.max(2, Math.min(22, y)).toFixed(1)}`)
  }
  return { spark: pts.join(' '), sparkColor: color }
}

const liveTiles = computed(() => {
  const rt = realtime.value
  const online = Number(rt.onlineAgents) || 0
  const busy = Number(rt.busyAgents) || 0
  const onlineTotal = online + busy
  const colors = { cyan: '#22d3ee', warn: '#fbbf24', danger: '#fb7185', blue: '#60a5fa', violet: '#a78bfa' }
  const base = [
    {
      key: 'waiting',
      label: '排队人数',
      en: 'QUEUE',
      icon: User,
      value: num(rt.waitingCount),
      note: '等待接入人工的访客',
      meter: Math.round(clampRatio((rt.waitingCount || 0) / 20) * 100),
      ratio: clampRatio((rt.waitingCount || 0) / 20),
      tone: (rt.waitingCount || 0) > 0 ? 'warn' : 'cyan'
    },
    {
      key: 'waitSeconds',
      label: '最长排队时长',
      en: 'MAX WAIT',
      icon: Timer,
      value: formatWait(rt.longestWaitSeconds),
      note: `平均等待 ${formatWait(rt.avgWaitSeconds)}`,
      meter: Math.round(clampRatio((rt.longestWaitSeconds || 0) / 600) * 100),
      ratio: clampRatio((rt.longestWaitSeconds || 0) / 600),
      tone: (rt.longestWaitSeconds || 0) >= 300 ? 'danger' : 'cyan'
    },
    {
      key: 'online',
      label: '在线坐席',
      en: 'AGENTS',
      icon: Headset,
      value: `${num(online)} / ${num(onlineTotal)}`,
      note: `忙碌 ${num(busy)} 人`,
      meter: Math.round((onlineTotal ? online / onlineTotal : 0) * 100),
      ratio: onlineTotal ? online / onlineTotal : 0,
      tone: 'blue'
    },
    {
      key: 'human',
      label: '人工接待中',
      en: 'HUMAN LIVE',
      icon: ChatDotRound,
      value: num(rt.servingSessions),
      note: '正在人工服务的会话',
      meter: Math.round(clampRatio((rt.servingSessions || 0) / 50) * 100),
      ratio: clampRatio((rt.servingSessions || 0) / 50),
      tone: 'cyan'
    },
    {
      key: 'ai',
      label: '机器人接待中',
      en: 'AI SERVING',
      icon: Cpu,
      value: num(rt.aiSessions),
      note: 'AI 智能应答中的会话',
      meter: Math.round(clampRatio((rt.aiSessions || 0) / 50) * 100),
      ratio: clampRatio((rt.aiSessions || 0) / 50),
      tone: 'violet'
    }
  ]
  return base.map((item, i) => ({ ...item, ...makeSpark(i + 1, colors[item.tone] || colors.cyan, item.ratio) }))
})

const gauges = computed(() => {
  const t = today.value
  return [
    {
      label: 'AI 自主解决率',
      sub: `独立解决 ${num(t.aiResolved)} 会话`,
      display: percentOf(t.aiResolveRate),
      ratio: clampRatio(t.aiResolveRate),
      color: '#22d3ee',
      gradId: 'gaugeAi'
    },
    {
      label: '3 分钟回复率',
      sub: `${num(t.withinCount)} / ${num(t.roundCount)} 轮达标`,
      display: percentOf(t.threeMinuteReplyRate),
      ratio: clampRatio(t.threeMinuteReplyRate),
      color: '#a78bfa',
      gradId: 'gaugeReply'
    }
  ]
})

const todayGridItems = computed(() => {
  const t = today.value
  return [
    { label: '今日会话', value: num(t.sessions) },
    { label: '人工接待', value: num(t.humanSessions) },
    { label: '已关闭会话', value: num(t.closedSessions) },
    { label: '首响均值', value: formatWait(t.avgFirstResponseSeconds) },
    { label: '消息总量', value: num(t.messages) },
    { label: '新建工单', value: num(t.orders), note: `待处理 ${num(t.pendingOrders)}` },
    { label: '超时工单', value: num(t.overdueOrders), warn: (t.overdueOrders || 0) > 0 },
    { label: '满意度', value: formatRating(t.avgRating), note: `回收率 ${percentOf(t.recoveryRate)}` }
  ]
})

const tickerItems = computed(() => {
  const rt = realtime.value
  return [
    `排队人数 ${num(rt.waitingCount)}`,
    `最长排队 ${formatWait(rt.longestWaitSeconds)}`,
    `在线坐席 ${num(rt.onlineAgents)}`,
    `人工接待 ${num(rt.servingSessions)}`,
    `AI 接待 ${num(rt.aiSessions)}`,
    `AI 自主解决率 ${percentOf(today.value.aiResolveRate)}`,
    `3 分钟回复率 ${percentOf(today.value.threeMinuteReplyRate)}`,
    `满意度 ${formatRating(today.value.avgRating)}`
  ]
})

const loadRatio = (row) => {
  const max = Number(row?.maxConcurrent) || 0
  const cur = Number(row?.currentCount) || 0
  return max > 0 ? clampRatio(cur / max) : 0
}

const agentSummary = computed(() => {
  let served = 0
  let current = 0
  for (const row of agentRows.value) {
    served += Number(row.todayServed) || 0
    current += Number(row.currentCount) || 0
  }
  return { active: agentRows.value.length, served, current }
})

/* ---------------- SVG 趋势图几何（左右双 Y 轴 + 双能量曲线） ---------------- */
const CHART_W = 560
const CHART_H = 300
const PAD_L = 38
const PAD_R = 42
const PAD_T = 20
const PAD_B = 32

const niceAxisMax = (max) => {
  if (max <= 0) return 10
  const rough = max / 4
  const pow = Math.pow(10, Math.floor(Math.log10(rough)))
  const step = Math.ceil(rough / pow) * pow
  return step * 4
}

const sessionMax = computed(() => niceAxisMax(Math.max(0, ...hourly.value.map((p) => Number(p.sessions) || 0)) * 1.25))
const messageMax = computed(() => niceAxisMax(Math.max(0, ...hourly.value.map((p) => Number(p.messages) || 0)) * 2.4))

const yTicks = computed(() => {
  const plotH = CHART_H - PAD_T - PAD_B
  return [0, 1, 2, 3, 4].map((i) => ({
    key: i,
    y: Math.round((PAD_T + plotH - (plotH * i) / 4) * 10) / 10,
    leftLabel: String(Math.round((sessionMax.value * i) / 4)),
    rightLabel: String(Math.round((messageMax.value * i) / 4))
  }))
})

const bars = computed(() => {
  const list = hourly.value
  const n = list.length || 1
  const plotW = CHART_W - PAD_L - PAD_R
  const plotH = CHART_H - PAD_T - PAD_B
  const slotW = plotW / n
  const bw = Math.min(12, Math.max(5, slotW * 0.26))
  return list.map((point, i) => {
    const slotX = PAD_L + slotW * i
    const msg = Number(point.messages) || 0
    const bh = msg > 0 ? Math.max((msg / messageMax.value) * plotH, 3) : 0
    return {
      slotX,
      slotW,
      cx: slotX + slotW / 2,
      bx: slotX + slotW / 2 - bw / 2,
      bw,
      by: PAD_T + plotH - bh,
      bh
    }
  })
})

function pointsFor(field, maxVal) {
  const list = hourly.value
  const plotW = CHART_W - PAD_L - PAD_R
  const plotH = CHART_H - PAD_T - PAD_B
  const slotW = plotW / (list.length || 1)
  return list.map((point, i) => ({
    x: PAD_L + slotW * i + slotW / 2,
    y: PAD_T + plotH - ((Number(point[field]) || 0) / maxVal) * plotH
  }))
}

const linePoints = computed(() => pointsFor('sessions', sessionMax.value))
const msgPoints = computed(() => pointsFor('messages', messageMax.value))

function smoothPath(points) {
  if (!points.length) return ''
  if (points.length === 1) return `M${points[0].x},${points[0].y}`
  let d = `M${points[0].x.toFixed(1)},${points[0].y.toFixed(1)}`
  for (let i = 0; i < points.length - 1; i += 1) {
    const p0 = points[i - 1] || points[i]
    const p1 = points[i]
    const p2 = points[i + 1]
    const p3 = points[i + 2] || p2
    const c1x = p1.x + (p2.x - p0.x) / 6
    const c1y = p1.y + (p2.y - p0.y) / 6
    const c2x = p2.x - (p3.x - p1.x) / 6
    const c2y = p2.y - (p3.y - p1.y) / 6
    d += ` C${c1x.toFixed(1)},${c1y.toFixed(1)} ${c2x.toFixed(1)},${c2y.toFixed(1)} ${p2.x.toFixed(1)},${p2.y.toFixed(1)}`
  }
  return d
}

function toArea(lineD, pts) {
  if (pts.length < 2) return ''
  const bottom = CHART_H - PAD_B
  return `${lineD} L${pts[pts.length - 1].x.toFixed(1)},${bottom} L${pts[0].x.toFixed(1)},${bottom} Z`
}

const linePath = computed(() => smoothPath(linePoints.value))
const areaPath = computed(() => toArea(linePath.value, linePoints.value))
const msgLinePath = computed(() => smoothPath(msgPoints.value))
const msgAreaPath = computed(() => toArea(msgLinePath.value, msgPoints.value))

const xLabels = computed(() =>
  bars.value.map((bar, i) => ({ x: bar.cx, text: hourly.value[i]?.hour || '' }))
)

const activePoint = computed(() => (activeIdx.value === null ? null : hourly.value[activeIdx.value]))

const tipStyle = computed(() => {
  if (activeIdx.value === null || !bars.value[activeIdx.value]) return {}
  const cx = bars.value[activeIdx.value].cx
  const leftPercent = Math.min(80, Math.max(2, (cx / CHART_W) * 100 - 9))
  return { left: `${leftPercent}%` }
})

const trendTotals = computed(() => {
  let sessions = 0
  let messages = 0
  let peak = 0
  let peakHour = '—'
  for (const p of hourly.value) {
    const s = Number(p.sessions) || 0
    const m = Number(p.messages) || 0
    sessions += s
    messages += m
    if (s > peak) {
      peak = s
      peakHour = p.hour || '—'
    }
  }
  return { sessions, messages, peakHour }
})

const wsLabel = computed(() => {
  if (wsState.value === 'open') return `WS 实时推送 · ${PUSH_INTERVAL_LABEL}`
  if (wsState.value === 'connecting') return 'WS 连接中'
  return 'HTTP 轮询中'
})

const statusText = (status) => {
  if (status === 'ONLINE') return '在线'
  if (status === 'BUSY') return '忙碌'
  if (status === 'AWAY') return '离开'
  return '离线'
}

const statusTone = (status) => {
  if (status === 'ONLINE') return 'ok'
  if (status === 'BUSY') return 'warn'
  if (status === 'AWAY') return 'muted'
  return 'off'
}

const alertLevelText = (level) => {
  if (level === 'CRITICAL') return '严重'
  if (level === 'WARN') return '警告'
  return '提示'
}

/* ---------------- 数据加载 ---------------- */
async function loadScreen() {
  loading.value = true
  try {
    data.value = await getOpsScreen()
    updatedAt.value = new Date().toLocaleTimeString('zh-CN', { hour12: false })
  } catch {
    // 首屏失败时保留上一次快照
  } finally {
    loading.value = false
  }
}

function refresh() {
  loadScreen()
}

/* ---------------- WebSocket 订阅 ---------------- */
let socket = null
let reconnectTimer = null
let pollTimer = null
let pingTimer = null
let closing = false

function wsUrl() {
  const token = getToken()
  const base = import.meta.env.VITE_WS_BASE
  if (base) {
    return `${base.replace(/\/$/, '')}/ws/chat?token=${encodeURIComponent(token)}`
  }
  const protocol = window.location.protocol === 'https:' ? 'wss' : 'ws'
  return `${protocol}://${window.location.host}/ws/chat?token=${encodeURIComponent(token)}`
}

function send(type) {
  if (!socket || socket.readyState !== WebSocket.OPEN) return
  socket.send(
    JSON.stringify({ type, requestId: `${type.toLowerCase()}-${Date.now()}`, timestamp: Date.now(), data: {} })
  )
}

function stopTimers() {
  if (pingTimer) window.clearInterval(pingTimer)
  if (reconnectTimer) window.clearTimeout(reconnectTimer)
  pingTimer = null
  reconnectTimer = null
}

function startPolling() {
  if (pollTimer) return
  const interval = Math.max(5, Number(layout.value?.refreshSeconds ?? 15) || 15) * 1000
  pollTimer = window.setInterval(() => {
    if (wsState.value !== 'open') loadScreen()
  }, interval)
}

function stopPolling() {
  if (pollTimer) window.clearInterval(pollTimer)
  pollTimer = null
}

function onMessage(event) {
  let payload
  try {
    payload = JSON.parse(event.data)
  } catch {
    return
  }
  if (!payload || !payload.type) return
  if (payload.type === 'SCREEN_SUBSCRIBED' || payload.type === 'SCREEN_UPDATE') {
    data.value = payload.data || data.value
    updatedAt.value = new Date().toLocaleTimeString('zh-CN', { hour12: false })
    return
  }
  if (payload.type === 'ERROR') {
    const message = payload.data?.message
    if (message) ElMessage.warning(message)
  }
}

function connectWs() {
  if (!getToken()) {
    wsState.value = 'closed'
    startPolling()
    return
  }
  try {
    socket = new WebSocket(wsUrl())
  } catch {
    wsState.value = 'closed'
    startPolling()
    return
  }
  wsState.value = 'connecting'
  socket.onopen = () => {
    wsState.value = 'open'
    stopPolling()
    send('SCREEN_SUBSCRIBE')
    pingTimer = window.setInterval(() => send('PING'), 20000)
  }
  socket.onmessage = onMessage
  socket.onerror = () => {
    wsState.value = 'closed'
  }
  socket.onclose = () => {
    stopTimers()
    if (closing) return
    wsState.value = 'closed'
    startPolling()
    reconnectTimer = window.setTimeout(connectWs, 5000)
  }
}

/* ---------------- 全屏 ---------------- */
function toggleFullscreen() {
  fullscreen.value = !fullscreen.value
  document.body.style.overflow = fullscreen.value ? 'hidden' : ''
}

watch(fullscreen, () => nextTick(resizeCanvas))

function onKeydown(event) {
  if (event.key === 'Escape' && fullscreen.value) toggleFullscreen()
}

onMounted(() => {
  loadLayout()
  loadScreen()
  connectWs()
  startPolling()
  window.addEventListener('keydown', onKeydown)
  clockTimer = window.setInterval(() => {
    now.value = new Date()
  }, 1000)

  nextTick(() => {
    resizeCanvas()
    if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      rafId = window.requestAnimationFrame(drawParticles)
    } else {
      drawParticlesOnce()
    }
    if (typeof ResizeObserver !== 'undefined' && screenRef.value) {
      resizeObserver = new ResizeObserver(resizeCanvas)
      resizeObserver.observe(screenRef.value)
    }
  })
})

function drawParticlesOnce() {
  resizeCanvas()
  const canvas = bgCanvas.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  if (!ctx) return
  for (const p of particles) {
    ctx.beginPath()
    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2)
    ctx.fillStyle = 'rgba(56, 189, 248, 0.4)'
    ctx.fill()
  }
}

onBeforeUnmount(() => {
  closing = true
  send('SCREEN_UNSUBSCRIBE')
  stopTimers()
  stopPolling()
  window.removeEventListener('keydown', onKeydown)
  if (clockTimer) window.clearInterval(clockTimer)
  if (rafId) window.cancelAnimationFrame(rafId)
  if (resizeObserver) resizeObserver.disconnect()
  if (socket) {
    try {
      socket.close(1000, 'leave screen')
    } catch {
      /* 忽略关闭异常 */
    }
  }
  document.body.style.overflow = ''
})
</script>

<style scoped>
.screen-page {
  max-width: 1860px;
}

.screen {
  --hud-cyan: #22d3ee;
  --hud-cyan-bright: #67e8f9;
  --hud-violet: #818cf8;
  --hud-warn: #fbbf24;
  --hud-danger: #fb7185;
  --hud-text: #eaf6ff;
  --hud-muted: #7f9cc7;
  --hud-dim: #4c6b96;
  --num-font: 'Bahnschrift', 'DIN Alternate', 'Segoe UI', 'Microsoft YaHei', sans-serif;
  --bevel-clip: polygon(14px 0, 100% 0, 100% calc(100% - 14px), calc(100% - 14px) 100%, 0 100%, 0 14px);

  position: relative;
  isolation: isolate;
  display: flex;
  flex-direction: column;
  border-radius: 10px;
  padding: 20px 24px 14px;
  color: var(--hud-text);
  background:
    radial-gradient(ellipse 56% 40% at 50% 0%, rgba(14, 116, 233, 0.32), transparent 68%),
    radial-gradient(ellipse 35% 40% at 100% 50%, rgba(99, 102, 241, 0.12), transparent 70%),
    radial-gradient(ellipse 35% 40% at 0% 60%, rgba(34, 211, 238, 0.08), transparent 70%),
    #020817;
  border: 1px solid rgba(56, 189, 248, 0.26);
  box-shadow:
    inset 0 0 90px rgba(14, 116, 233, 0.08),
    0 30px 80px -34px rgba(2, 8, 23, 0.98);
  overflow: hidden;
}

/* 细网格层 */
.screen::after {
  content: '';
  position: absolute;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  background-image:
    linear-gradient(rgba(56, 189, 248, 0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(56, 189, 248, 0.04) 1px, transparent 1px);
  background-size: 40px 40px;
  mask-image: radial-gradient(ellipse at 50% 35%, transparent 15%, #000 92%);
  -webkit-mask-image: radial-gradient(ellipse at 50% 35%, transparent 15%, #000 92%);
}

.bg-canvas {
  position: absolute;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  opacity: 0.9;
}

/* 底部透视地平线 */
.horizon-floor {
  position: absolute;
  left: -20%;
  right: -20%;
  bottom: -70px;
  height: 270px;
  pointer-events: none;
  z-index: 0;
  background-image:
    linear-gradient(rgba(34, 211, 238, 0.14) 1px, transparent 1px),
    linear-gradient(90deg, rgba(34, 211, 238, 0.14) 1px, transparent 1px);
  background-size: 52px 34px;
  transform: perspective(420px) rotateX(66deg);
  transform-origin: center bottom;
  mask-image: linear-gradient(180deg, transparent, rgba(0, 0, 0, 0.7));
  -webkit-mask-image: linear-gradient(180deg, transparent, rgba(0, 0, 0, 0.7));
}

.scan-beam {
  position: absolute;
  left: 0;
  right: 0;
  top: -160px;
  height: 160px;
  pointer-events: none;
  background: linear-gradient(180deg, transparent, rgba(34, 211, 238, 0.06), rgba(34, 211, 238, 0.12), transparent);
  animation: beam-sweep 13s linear infinite;
  z-index: 1;
}

.edge-c {
  position: absolute;
  width: 26px;
  height: 26px;
  z-index: 5;
  pointer-events: none;
  border-color: #67e8f9;
  border-style: solid;
  filter: drop-shadow(0 0 8px rgba(34, 211, 238, 0.65));
}

.edge-c.tl { top: 0; left: 0; border-width: 2px 0 0 2px; }
.edge-c.tr { top: 0; right: 0; border-width: 2px 2px 0 0; }
.edge-c.bl { bottom: 0; left: 0; border-width: 0 0 2px 2px; }
.edge-c.br { bottom: 0; right: 0; border-width: 0 2px 2px 0; }

.screen > *:not(.bg-canvas):not(.horizon-floor):not(.scan-beam):not(.edge-c) {
  position: relative;
  z-index: 2;
}

.screen.is-fullscreen {
  position: fixed;
  inset: 0;
  z-index: 2000;
  min-height: 100vh;
  border-radius: 0;
  border: 0;
  padding: 20px 32px 14px;
  overflow-y: auto;
}

/* ---------------- 斜切机甲边框（外层渐变描边 + 内层斜切底） ---------------- */
.bevel {
  position: relative;
  padding: 1px;
  background: linear-gradient(135deg, rgba(103, 232, 249, 0.5), rgba(56, 189, 248, 0.1) 32%, rgba(56, 189, 248, 0.1) 68%, rgba(56, 189, 248, 0.36));
  clip-path: var(--bevel-clip);
  display: flex;
  min-width: 0;
  transition: filter 240ms ease;
}

.bevel:hover {
  filter: drop-shadow(0 0 16px rgba(34, 211, 238, 0.16));
}

.bevel-in {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  background:
    radial-gradient(ellipse 80% 40% at 50% 0%, rgba(14, 116, 233, 0.1), transparent 70%),
    linear-gradient(165deg, rgba(9, 25, 52, 0.95), rgba(3, 10, 23, 0.97));
  clip-path: var(--bevel-clip);
  position: relative;
}

.bevel-in::before {
  content: '';
  position: absolute;
  top: 0;
  left: 22%;
  right: 22%;
  height: 1px;
  pointer-events: none;
  background: linear-gradient(90deg, transparent, rgba(103, 232, 249, 0.75), transparent);
  box-shadow: 0 0 10px rgba(34, 211, 238, 0.5);
}

/* ---------------- 头部 ---------------- */
.hud-header {
  display: grid;
  grid-template-columns: minmax(240px, 1fr) auto minmax(240px, 1fr);
  align-items: center;
  gap: 18px;
}

.hud-head-left {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 6px;
}

.ws-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  height: 28px;
  padding: 0 12px;
  font-size: 12px;
  color: #67e8f9;
  background: linear-gradient(90deg, rgba(34, 211, 238, 0.14), rgba(34, 211, 238, 0.03));
  border: 1px solid rgba(34, 211, 238, 0.36);
  clip-path: polygon(0 0, calc(100% - 10px) 0, 100% 50%, calc(100% - 10px) 100%, 0 100%);
  padding-right: 18px;
}

.ws-badge.closed {
  color: var(--hud-warn);
  background: rgba(251, 191, 36, 0.08);
  border-color: rgba(251, 191, 36, 0.4);
}

.ws-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: currentColor;
  box-shadow: 0 0 10px currentColor;
  animation: dot-breathe 1.8s ease-in-out infinite;
}

.telemetry-tag {
  font-family: var(--num-font);
  font-size: 10px;
  letter-spacing: 1.6px;
  color: rgba(125, 211, 252, 0.58);
}

.telemetry-tag.dim {
  color: var(--hud-dim);
  font-size: 9.5px;
}

.hud-head-center {
  display: flex;
  justify-content: center;
}

.title-frame {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 14px;
}

.title-wing {
  width: 160px;
  height: 54px;
  flex: 0 0 auto;
}

.title-wing.is-right {
  transform: scaleX(-1);
}

.title-core {
  text-align: center;
  position: relative;
}

.title-emblem {
  width: 18px;
  height: 18px;
  margin: 0 auto 6px;
  border: 1px solid rgba(34, 211, 238, 0.7);
  transform: rotate(45deg);
  display: grid;
  place-items: center;
  box-shadow: 0 0 12px rgba(34, 211, 238, 0.4);
}

.title-emblem span {
  width: 6px;
  height: 6px;
  background: #67e8f9;
  box-shadow: 0 0 8px #22d3ee;
}

.title-core h2 {
  margin: 0;
  font-size: 30px;
  font-weight: 700;
  letter-spacing: 4px;
  background: linear-gradient(180deg, #ffffff 8%, #bae6fd 45%, #38bdf8 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  filter: drop-shadow(0 0 22px rgba(34, 211, 238, 0.45));
  white-space: nowrap;
}

.title-core p {
  margin: 6px 0 0;
  font-family: var(--num-font);
  font-size: 10px;
  letter-spacing: 3px;
  color: rgba(125, 211, 252, 0.72);
  white-space: nowrap;
}

.hud-head-right {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 14px;
}

.clock-box {
  text-align: right;
}

.clock-time {
  font-family: var(--num-font);
  font-size: 28px;
  font-weight: 600;
  letter-spacing: 2px;
  line-height: 1.05;
  color: #e0f2fe;
  text-shadow: 0 0 18px rgba(34, 211, 238, 0.45);
  font-variant-numeric: tabular-nums;
}

.clock-date {
  margin-top: 4px;
  font-size: 11px;
  color: var(--hud-muted);
  font-variant-numeric: tabular-nums;
}

.hud-actions {
  display: flex;
  gap: 8px;
}

.hud-btn {
  width: 34px;
  height: 34px;
  display: grid;
  place-items: center;
  border-radius: 3px;
  border: 1px solid rgba(56, 189, 248, 0.35);
  background: rgba(14, 42, 82, 0.5);
  color: #7dd3fc;
  cursor: pointer;
  font-size: 16px;
  transition: background-color 180ms ease, box-shadow 180ms ease;
}

.hud-btn:hover {
  background: rgba(34, 211, 238, 0.2);
  box-shadow: 0 0 18px rgba(34, 211, 238, 0.3);
}

.hud-btn.spinning .el-icon {
  animation: rotate 1.1s linear infinite;
}

/* 科技标尺分割线 */
.tech-ruler {
  position: relative;
  height: 14px;
  margin: 8px 0 14px;
}

.ruler-track {
  position: absolute;
  inset: 0;
  background:
    repeating-linear-gradient(90deg, rgba(56, 189, 248, 0.28) 0 1px, transparent 1px 10px) center bottom / 100% 4px no-repeat,
    linear-gradient(90deg, transparent, rgba(34, 211, 238, 0.55) 25%, rgba(103, 232, 249, 0.95) 50%, rgba(34, 211, 238, 0.55) 75%, transparent) center bottom / 100% 1px no-repeat;
}

.ruler-diamond {
  position: absolute;
  left: 50%;
  bottom: -2px;
  width: 9px;
  height: 9px;
  background: #22d3ee;
  box-shadow: 0 0 14px #22d3ee;
  transform: translateX(-50%) rotate(45deg);
}

/* ---------------- 24 列主栅格 ---------------- */
.board {
  display: grid;
  grid-template-columns: repeat(24, minmax(0, 1fr));
  gap: 12px;
  align-items: stretch;
}

/* 默认栅格跨度：KPI 整行 24，今日整行 24，中部三栏 9 + 9 + 6 */
.live-grid {
  grid-column: span 24;
}

.today-frame {
  grid-column: span 24;
}

.agents-frame {
  grid-column: span 9;
}

.trend-frame {
  grid-column: span 9;
}

.alerts-frame {
  grid-column: span 6;
}

/* ---------------- 面板通用头 ---------------- */
.panel {
  display: flex;
  flex-direction: column;
  padding: 13px 16px 13px;
}

.panel-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 12px;
  padding-bottom: 9px;
  border-bottom: 1px solid rgba(56, 189, 248, 0.14);
}

.panel-title {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}

.sec-num {
  font-family: var(--num-font);
  font-size: 11px;
  font-weight: 600;
  color: #22d3ee;
  padding: 1px 5px;
  border: 1px solid rgba(34, 211, 238, 0.32);
  background: rgba(34, 211, 238, 0.08);
}

.panel-bar {
  width: 3px;
  height: 15px;
  background: #22d3ee;
  box-shadow: 0 0 10px rgba(34, 211, 238, 0.9);
}

.panel-bar.is-warn {
  background: var(--hud-warn);
  box-shadow: 0 0 10px rgba(251, 191, 36, 0.7);
}

.panel-title h3 {
  margin: 0;
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 1.5px;
  color: #e8f7ff;
  white-space: nowrap;
}

.panel-en {
  font-family: var(--num-font);
  font-size: 10px;
  letter-spacing: 1.5px;
  color: var(--hud-dim);
  white-space: nowrap;
}

.panel-hint {
  font-size: 11px;
  color: var(--hud-muted);
  white-space: nowrap;
}

.panel-empty {
  margin: 22px 0;
  text-align: center;
  font-size: 12.5px;
  color: var(--hud-muted);
}

.num {
  font-family: var(--num-font);
  font-variant-numeric: tabular-nums;
}

.cyan { color: #67e8f9; }
.violet { color: #a5b4fc; }

/* ---------------- KPI 卡片 ---------------- */
.live-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 12px;
}

.kpi-card {
  --tone: #22d3ee;
  --tone-rgb: 34, 211, 238;
  background: linear-gradient(135deg, rgba(var(--tone-rgb), 0.65), rgba(var(--tone-rgb), 0.08) 40%, rgba(var(--tone-rgb), 0.4));
}

.kpi-inner {
  position: relative;
  padding: 12px 15px 12px;
  overflow: hidden;
  background:
    radial-gradient(circle at 100% 0%, rgba(var(--tone-rgb), 0.18), transparent 52%),
    linear-gradient(165deg, rgba(13, 34, 66, 0.92), rgba(4, 13, 29, 0.95));
}

.kpi-card.tone-warn { --tone: #fbbf24; --tone-rgb: 251, 191, 36; }
.kpi-card.tone-danger { --tone: #fb7185; --tone-rgb: 251, 113, 133; }
.kpi-card.tone-blue { --tone: #60a5fa; --tone-rgb: 96, 165, 250; }
.kpi-card.tone-violet { --tone: #a78bfa; --tone-rgb: 167, 139, 250; }

.kpi-top {
  position: relative;
  display: flex;
  align-items: center;
  gap: 8px;
}

.kpi-index {
  font-family: var(--num-font);
  font-size: 10px;
  color: rgba(var(--tone-rgb), 0.55);
  letter-spacing: 1px;
}

.kpi-icon {
  width: 28px;
  height: 28px;
  flex: 0 0 28px;
  display: grid;
  place-items: center;
  font-size: 16px;
  color: var(--tone);
  background: rgba(var(--tone-rgb), 0.12);
  border: 1px solid rgba(var(--tone-rgb), 0.35);
  transform: skewX(-10deg);
}

.kpi-icon .el-icon {
  transform: skewX(10deg);
}

.kpi-label {
  font-size: 13px;
  color: #cbd5e1;
  letter-spacing: 0.5px;
  white-space: nowrap;
}

.kpi-en {
  margin-left: auto;
  font-family: var(--num-font);
  font-size: 9.5px;
  letter-spacing: 1.2px;
  color: rgba(var(--tone-rgb), 0.75);
}

.kpi-value {
  position: relative;
  margin-top: 8px;
  font-family: var(--num-font);
  font-size: 36px;
  font-weight: 600;
  line-height: 1.1;
  letter-spacing: 1px;
  color: #f0f9ff;
  text-shadow: 0 0 24px rgba(var(--tone-rgb), 0.4);
  font-variant-numeric: tabular-nums;
}

.kpi-card.tone-warn .kpi-value { color: #fde68a; }
.kpi-card.tone-danger .kpi-value { color: #fecdd3; }

.kpi-bottom {
  position: relative;
  margin-top: 5px;
  margin-bottom: 8px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.kpi-note {
  font-size: 11px;
  color: var(--hud-muted);
  white-space: nowrap;
}

.kpi-spark {
  width: 72px;
  height: 20px;
  opacity: 0.85;
  flex: 0 0 72px;
}

.kpi-meter {
  position: relative;
  height: 3px;
  background: rgba(56, 189, 248, 0.1);
  overflow: hidden;
}

.kpi-meter i {
  display: block;
  height: 100%;
  background: linear-gradient(90deg, rgba(var(--tone-rgb), 0.2), var(--tone));
  box-shadow: 0 0 10px rgba(var(--tone-rgb), 0.85);
  transition: width 500ms ease;
}

/* ---------------- 今日指标：双能量环 + 8 指标矩阵 ---------------- */
.today-panel {
  padding: 12px 18px 14px;
}

.today-body {
  display: flex;
  align-items: center;
  gap: 22px;
}

.gauge-group {
  display: flex;
  align-items: center;
  gap: 20px;
  flex: 0 0 auto;
  padding-right: 22px;
  border-right: 1px solid rgba(56, 189, 248, 0.14);
}

.gauge {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  min-width: 112px;
}

.gauge-svg-wrap {
  position: relative;
  width: 108px;
  height: 108px;
}

.gauge-svg {
  width: 100%;
  height: 100%;
  overflow: visible;
  filter: drop-shadow(0 0 8px rgba(34, 211, 238, 0.2));
}

.gauge-outer-ring {
  transform-origin: 60px 60px;
  animation: spin-slow 28s linear infinite;
}

.gauge-arc {
  transition: stroke-dasharray 600ms ease;
}

.gauge-center {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
}

.gauge-center b {
  font-size: 19px;
  font-weight: 600;
  color: #f0f9ff;
  text-shadow: 0 0 14px rgba(34, 211, 238, 0.35);
}

.gauge-label {
  margin-top: 6px;
  font-size: 12.5px;
  color: #dbeafe;
  font-weight: 500;
}

.gauge-sub {
  margin-top: 2px;
  font-size: 10.5px;
  color: var(--hud-dim);
}

.today-grid {
  flex: 1;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 9px;
}

.today-cell {
  padding: 8px 12px;
  background: linear-gradient(90deg, rgba(14, 42, 82, 0.42), rgba(8, 24, 50, 0.18));
  border-left: 2px solid rgba(34, 211, 238, 0.45);
  min-width: 0;
}

.today-label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 11.5px;
  color: var(--hud-muted);
}

.today-value {
  margin-top: 3px;
  font-family: var(--num-font);
  font-size: 23px;
  font-weight: 600;
  line-height: 1.15;
  color: #e8f7ff;
  text-shadow: 0 0 14px rgba(34, 211, 238, 0.2);
  font-variant-numeric: tabular-nums;
}

.today-value.warn {
  color: #fde68a;
  text-shadow: 0 0 14px rgba(251, 191, 36, 0.35);
}

.today-note {
  font-size: 10.5px;
  color: var(--hud-dim);
  min-height: 14px;
}

/* ---------------- 坐席表 ---------------- */
.agent-tr {
  display: grid;
  grid-template-columns: minmax(110px, 1.3fr) 76px minmax(80px, 1fr) 52px 66px 66px;
  align-items: center;
  gap: 8px;
  padding: 8px 8px;
  border-bottom: 1px solid rgba(56, 189, 248, 0.07);
  font-size: 12px;
  transition: background-color 160ms ease;
}

.agent-tr:not(.agent-th):hover {
  background: rgba(34, 211, 238, 0.07);
}

.agent-th {
  background: rgba(10, 30, 60, 0.9);
  border-bottom: 1px solid rgba(34, 211, 238, 0.28);
  color: #7dd3fc;
  font-size: 11.5px;
  font-weight: 600;
}

.agent-tbody {
  flex: 1;
  display: flex;
  flex-direction: column;
  max-height: 264px;
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: rgba(34, 211, 238, 0.35) transparent;
}

.agent-tbody .agent-tr:not(.agent-th) {
  flex: 1 0 auto;
}

.agent-tbody::-webkit-scrollbar { width: 4px; }
.agent-tbody::-webkit-scrollbar-thumb { background: rgba(34, 211, 238, 0.35); border-radius: 4px; }

.ta-r { text-align: right; justify-self: end; }
.strong { color: #e2f1ff; font-weight: 600; }

.agent-name {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}

.row-rank {
  font-style: normal;
  font-family: var(--num-font);
  font-size: 11px;
  color: var(--hud-dim);
}

.row-rank.top {
  color: #22d3ee;
}

.name-text {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: #e0f2fe;
}

.state-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  height: 21px;
  padding: 0 7px;
  border-radius: 2px;
  font-style: normal;
  font-size: 11px;
  border: 1px solid transparent;
  white-space: nowrap;
}

.state-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: currentColor;
  box-shadow: 0 0 6px currentColor;
}

.state-pill.ok { color: #34d399; background: rgba(52, 211, 153, 0.1); border-color: rgba(52, 211, 153, 0.3); }
.state-pill.warn { color: var(--hud-warn); background: rgba(251, 191, 36, 0.1); border-color: rgba(251, 191, 36, 0.3); }
.state-pill.muted { color: #93c5fd; background: rgba(147, 197, 253, 0.1); border-color: rgba(147, 197, 253, 0.24); }
.state-pill.off { color: var(--hud-dim); background: rgba(82, 113, 156, 0.12); border-color: rgba(82, 113, 156, 0.25); }

.load-cell { display: flex; flex-direction: column; gap: 3px; }
.load-text { font-size: 12px; color: #e0f2fe; }
.load-text small { color: var(--hud-dim); font-size: 10.5px; }

.load-bar {
  width: 100%;
  max-width: 84px;
  height: 3px;
  background: rgba(56, 189, 248, 0.12);
  overflow: hidden;
}

.load-bar i {
  display: block;
  height: 100%;
  background: linear-gradient(90deg, #0284c7, #22d3ee);
  box-shadow: 0 0 8px rgba(34, 211, 238, 0.7);
  transition: width 400ms ease;
}

.load-bar i.hot {
  background: linear-gradient(90deg, #d97706, #fbbf24);
  box-shadow: 0 0 8px rgba(251, 191, 36, 0.7);
}

.agent-summary {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 10px;
  margin-top: auto;
  padding-top: 10px;
  border-top: 1px solid rgba(56, 189, 248, 0.14);
}

.agent-summary div {
  display: flex;
  align-items: baseline;
  gap: 6px;
  font-size: 11.5px;
  color: var(--hud-muted);
}

.agent-summary b { font-size: 16px; color: #e0f2fe; font-weight: 600; }
.agent-summary b.cyan { color: #67e8f9; }

/* ---------------- 趋势图 ---------------- */
.chart-legend {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 11px;
  color: var(--hud-muted);
  white-space: nowrap;
}

.lg-item { display: inline-flex; align-items: center; gap: 5px; }

.lg-line { width: 14px; height: 2px; background: #22d3ee; box-shadow: 0 0 8px rgba(34, 211, 238, 0.8); }
.lg-bar { width: 8px; height: 10px; border-radius: 1px; background: linear-gradient(180deg, #a78bfa, #6366f1); }

.alerts-foot {
  margin-top: auto;
  padding-top: 9px;
  border-top: 1px solid rgba(56, 189, 248, 0.12);
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 11px;
  color: var(--hud-muted);
}

.alerts-foot b {
  margin-left: auto;
  color: #67e8f9;
  font-weight: 600;
}

.alerts-foot-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #22d3ee;
  box-shadow: 0 0 8px #22d3ee;
  animation: dot-breathe 2s ease-in-out infinite;
}

.chart-wrap {
  position: relative;
  flex: 1;
  display: flex;
  align-items: center;
  min-height: 238px;
}

.trend-svg { width: 100%; height: auto; display: block; overflow: visible; }

.axis-text {
  font-family: var(--num-font);
  font-size: 10px;
  fill: #5d7ea8;
  font-variant-numeric: tabular-nums;
}

.axis-left { fill: rgba(103, 232, 249, 0.78); }
.axis-right { fill: rgba(165, 180, 252, 0.78); }

.chart-tip {
  position: absolute;
  top: 4px;
  min-width: 134px;
  padding: 9px 12px;
  background: rgba(5, 18, 38, 0.92);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(34, 211, 238, 0.5);
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.5), 0 0 20px rgba(34, 211, 238, 0.2);
  clip-path: polygon(8px 0, 100% 0, 100% calc(100% - 8px), calc(100% - 8px) 100%, 0 100%, 0 8px);
  pointer-events: none;
  font-size: 11.5px;
  color: #cbd5e1;
}

.tip-hour { font-family: var(--num-font); font-size: 12px; color: #67e8f9; margin-bottom: 4px; }
.tip-row { display: flex; align-items: center; gap: 6px; margin-top: 3px; }
.tip-row b { margin-left: auto; font-family: var(--num-font); color: #fff; font-size: 13px; }

.dot-cyan, .dot-violet { width: 6px; height: 6px; border-radius: 50%; background: #22d3ee; }
.dot-violet { background: #818cf8; }

.trend-summary {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 10px;
  margin-top: 6px;
  padding-top: 10px;
  border-top: 1px solid rgba(56, 189, 248, 0.14);
}

.trend-summary div {
  display: flex;
  align-items: baseline;
  gap: 6px;
  font-size: 11.5px;
  color: var(--hud-muted);
}

.trend-summary b { font-size: 16px; font-weight: 600; color: #e0f2fe; }
.trend-summary b.cyan { color: #67e8f9; }
.trend-summary b.violet { color: #a5b4fc; }

/* ---------------- 预警 + 雷达扫描 ---------------- */
.alert-count {
  font-size: 11px;
  padding: 2px 9px;
  color: var(--hud-warn);
  background: rgba(251, 191, 36, 0.1);
  border: 1px solid rgba(251, 191, 36, 0.3);
}

.alert-count.clean {
  color: #34d399;
  background: rgba(52, 211, 153, 0.08);
  border-color: rgba(52, 211, 153, 0.28);
}

.alert-list {
  list-style: none;
  margin: 0;
  padding: 0;
  flex: 1;
  max-height: 340px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 10px;
  scrollbar-width: thin;
}

.alert-card {
  position: relative;
  padding: 11px 12px;
  background: rgba(14, 42, 82, 0.4);
  border: 1px solid rgba(56, 189, 248, 0.2);
  border-left: 3px solid #38bdf8;
}

.alert-card.warn { border-color: rgba(251, 191, 36, 0.3); border-left-color: var(--hud-warn); background: rgba(251, 191, 36, 0.07); }
.alert-card.critical { border-color: rgba(251, 113, 133, 0.4); border-left-color: var(--hud-danger); background: rgba(251, 113, 133, 0.09); }

.alert-head-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
}

.alert-badge {
  font-size: 10.5px;
  padding: 1px 8px;
  color: #7dd3fc;
  background: rgba(56, 189, 248, 0.14);
}

.alert-card.warn .alert-badge { color: var(--hud-warn); background: rgba(251, 191, 36, 0.15); }
.alert-card.critical .alert-badge { color: var(--hud-danger); background: rgba(251, 113, 133, 0.15); }

.alert-pulse {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #38bdf8;
  box-shadow: 0 0 10px currentColor;
  animation: dot-breathe 1.5s ease-in-out infinite;
}

.alert-card.warn .alert-pulse { background: var(--hud-warn); }
.alert-card.critical .alert-pulse { background: var(--hud-danger); }

.alert-title { font-size: 13px; font-weight: 600; color: #e8f4ff; }
.alert-detail { margin-top: 4px; font-size: 11.5px; color: var(--hud-muted); line-height: 1.5; }

.radar-box {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 8px 0 4px;
}

.radar {
  position: relative;
  width: 190px;
  height: 190px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(52, 211, 153, 0.12), rgba(34, 211, 238, 0.03) 70%, transparent);
  margin-bottom: 12px;
}

.r-ring {
  position: absolute;
  border-radius: 50%;
  border: 1px solid rgba(52, 211, 153, 0.28);
}

.r-ring.r1 { inset: 0; border-color: rgba(52, 211, 153, 0.45); }
.r-ring.r2 { inset: 26px; }
.r-ring.r3 { inset: 52px; }

.r-cross { position: absolute; background: rgba(52, 211, 153, 0.2); }
.r-cross.h { left: 0; right: 0; top: 50%; height: 1px; }
.r-cross.v { top: 0; bottom: 0; left: 50%; width: 1px; }

.r-sweep {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: conic-gradient(from 0deg, rgba(52, 211, 153, 0.45), rgba(52, 211, 153, 0.08) 26%, transparent 32%);
  animation: radar-sweep 3.6s linear infinite;
}

.r-blip {
  position: absolute;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #34d399;
  box-shadow: 0 0 10px #34d399;
  animation: blip 3.6s ease-out infinite;
}

.r-blip.b1 { top: 34%; left: 64%; }
.r-blip.b2 { top: 62%; left: 32%; animation-delay: 1.6s; }

.r-center {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #6ee7b7;
  box-shadow: 0 0 16px #34d399;
  transform: translate(-50%, -50%);
}

.ok-title {
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 2px;
  color: #a7f3d0;
  text-shadow: 0 0 14px rgba(52, 211, 153, 0.35);
}

.ok-sub {
  margin-top: 5px;
  font-size: 11.5px;
  color: var(--hud-muted);
}

/* ---------------- 底部遥测流与页脚 ---------------- */
.telemetry-bar {
  margin-top: 13px;
  overflow: hidden;
  border: 1px solid rgba(56, 189, 248, 0.16);
  background: rgba(8, 25, 52, 0.55);
  height: 30px;
  display: flex;
  align-items: center;
}

.telemetry-track {
  display: flex;
  width: max-content;
  animation: marquee 38s linear infinite;
}

.telemetry-bar:hover .telemetry-track {
  animation-play-state: paused;
}

.telemetry-seq {
  display: flex;
  flex-shrink: 0;
}

.tele-item {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 0 22px;
  font-size: 11.5px;
  color: #93c5fd;
  letter-spacing: 0.6px;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.tele-item i {
  width: 5px;
  height: 5px;
  background: #22d3ee;
  transform: rotate(45deg);
  box-shadow: 0 0 6px #22d3ee;
}

.screen-foot {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: 8px;
  font-size: 10.5px;
  letter-spacing: 0.8px;
  color: var(--hud-dim);
  font-variant-numeric: tabular-nums;
}

/* ---------------- 紧凑密度 ---------------- */
.density-compact { padding: 14px 16px 10px; }
.density-compact .kpi-inner { padding: 9px 12px; }
.density-compact .kpi-value { font-size: 29px; margin-top: 4px; }
.density-compact .panel { padding: 10px 12px; }
.density-compact .panel-head { margin-bottom: 8px; padding-bottom: 6px; }
.density-compact .agent-tbody { max-height: 200px; }
.density-compact .gauge-svg-wrap { width: 82px; height: 82px; }
.density-compact .chart-wrap { min-height: 200px; }

/* ---------------- 布局配置抽屉 ---------------- */
.layout-hint { margin: 0 0 14px; font-size: 12.5px; line-height: 1.65; color: var(--zk-text-2); }
.widget-list { display: flex; flex-direction: column; gap: 8px; width: 100%; }
.widget-row { display: flex; align-items: center; gap: 10px; padding: 8px 10px; border: 1px solid var(--zk-border); border-radius: var(--zk-radius-sm); }
.widget-meta { display: flex; flex: 1; flex-direction: column; gap: 2px; min-width: 0; }
.widget-name { font-size: 12.5px; font-weight: 600; color: var(--zk-text); }
.widget-desc { font-size: 11px; line-height: 1.5; color: var(--zk-text-3); }
.widget-row :deep(.el-input-number) { width: 92px; }
.drawer-foot { display: flex; align-items: center; gap: 8px; }
.w-full { width: 100%; }

@keyframes dot-breathe { 0%, 100% { opacity: 1; } 50% { opacity: 0.4; } }
@keyframes beam-sweep { 0% { transform: translateY(0); } 100% { transform: translateY(1700px); } }
@keyframes spin-slow { to { transform: rotate(360deg); } }
@keyframes rotate { to { transform: rotate(360deg); } }
@keyframes radar-sweep { to { transform: rotate(360deg); } }
@keyframes blip { 0% { opacity: 0.2; } 20% { opacity: 1; } 70% { opacity: 0.3; } 100% { opacity: 0.2; } }
@keyframes marquee { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }

/* ---------------- 响应式 ---------------- */
@media (max-width: 1500px) {
  .panel-en { display: none; }
  .title-wing { width: 110px; }
  .title-core h2 { font-size: 25px; letter-spacing: 2px; }
  .gauge-group { gap: 14px; padding-right: 16px; }
  .today-body { gap: 16px; }
  .agent-tr { grid-template-columns: minmax(96px, 1.3fr) 68px minmax(70px, 1fr) 46px 58px 58px; gap: 6px; }
}

@media (max-width: 1240px) {
  .hud-header { grid-template-columns: 1fr; justify-items: center; gap: 12px; }
  .hud-head-left { align-items: center; }
  .hud-head-right { justify-content: center; }
  .clock-box { text-align: left; }

  .live-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .today-body { flex-direction: column; align-items: stretch; }
  .gauge-group { justify-content: center; border-right: 0; padding-right: 0; }
  .today-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }

  .agents-frame { grid-column: span 24; }
  .trend-frame { grid-column: span 13; }
  .alerts-frame { grid-column: span 11; }
}

@media (max-width: 900px) {
  .title-wing { display: none; }
  .title-core h2 { font-size: 20px; white-space: normal; }
  .title-core p { white-space: normal; }
  .live-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .today-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .trend-frame, .alerts-frame { grid-column: span 24; }
}

@media (prefers-reduced-motion: reduce) {
  .scan-beam, .ws-dot, .gauge-outer-ring, .r-sweep, .r-blip, .telemetry-track { animation: none; }
}
</style>
