# 智客通 · 前端应用

Vue 3 + Vite + Element Plus 实现的「智客通」管理端 / 坐席端 / 用户端 / 平台运营端前端，对接本地 Spring Boot 后端（`http://localhost:8080`）。

## 技术栈

| 说明 | 依赖 |
| --- | --- |
| 框架 | Vue 3（Composition API + `<script setup>`） |
| 路由 | vue-router 4（history 模式，按角色守卫） |
| 请求 | axios（统一拦截 `{code,message,data}`） |
| UI | Element Plus 2.9 + @element-plus/icons-vue（中文 locale，模板中直接使用 `el-*` / `v-loading`） |
| 构建 | Vite 5（Rollup + @vitejs/plugin-vue） |
| 图表 | 纯 CSS 柱状图（未引入 ECharts） |
| 状态 | `reactive` + `localStorage`（未引入 Pinia） |

## 启动方式

```powershell
cd frontend

# 首次安装（缓存放在工程内，避免写全局 npm 目录）
npm install --cache .npm-cache --no-audit --no-fund

# 开发/演示启动（自动检测源码变更并构建，然后启动 5173 端口静态服务 + /api 代理）
npm run dev
# 打开 http://127.0.0.1:5173

# 生产构建
npm run build
# 产物：frontend/dist

# 只启动构建产物预览（4173 端口）
npm run preview
```

> 前端通过同源代理访问后端：`/api`、`/ws` → `http://localhost:8080`，浏览器侧不产生跨域。
> 也可以给 axios 指定 `VITE_API_BASE`（如 `http://localhost:8080/api`）直连后端。

## 账号与角色

数据库按 `sql/01_schema.sql` → `sql/02_data.sql` → `sql/03`～`sql/20` 顺序初始化后，可登录账号如下（密码均为 `123456`，首次登录后请修改）：

| 账号 | 密码 | 角色编码 | 角色 | 登录落地页 |
| --- | --- | --- | --- | --- |
| `platform01` | `123456` | `PLATFORM_ADMIN` | 平台管理员（`tenant_id = 0`） | `/platform/tenants` |
| `admin` | `123456` | `ADMIN` | 租户管理员 | `/admin/dashboard` |
| `agent01` | `123456` | `AGENT` | 客服坐席 | `/agent/workbench` |
| `user01` | `123456` | `USER` | 普通用户 | `/user/home` |

登录页提供 `admin` / `agent01` / `user01` 三个账号的快捷填充按钮；`platform01` 需手工输入。

> `platform01` 由 `sql/13_s4a_tenant.sql` 写入；若之后导入了 `sql/demo/02_demo_data.sql`（会 `TRUNCATE sys_user`），需重新执行 `sql/13_s4a_tenant.sql` 恢复平台管理员。

## 页面与路由

### 管理端 `/admin`（`ADMIN`）

| 分组 | 路由 | 页面 |
| --- | --- | --- |
| 运营 | `/admin/dashboard` | 数据看板（今日服务概况、指标与最近动态） |
| 运营 | `/admin/screen` | 实时大屏（排队人数、排队时长、坐席负载） |
| 运营 | `/admin/plan` | 套餐与用量（额度水位、近 30 天服务结果） |
| 运营 | `/admin/statistics` | 数据统计（服务量、工单分布、知识命中、坐席效率） |
| 服务 | `/admin/sessions` | 会话管理（AI 接待 / 人工排队 / 已结束） |
| 服务 | `/admin/orders` | 工单中心（状态、优先级、分类、超时筛选） |
| 服务 | `/admin/agents` | 坐席工作台（在线状态、并发负载、等待队列） |
| 服务 | `/admin/monitor` | 会话监听（强插 / 接管 / 改派） |
| 服务 | `/admin/skill-groups` | 技能组 |
| 服务 | `/admin/quick-replies` | 快捷回复话术 |
| 服务 | `/admin/order-forms` | 工单表单（自定义字段与模板） |
| 服务 | `/admin/sla-policies` | SLA 时效策略（三级时限、预警与超时升级） |
| 服务 | `/admin/order-rules` | 工单规则与自动化 |
| 接入 | `/admin/embed` | 接入方式（悬浮球 / 独立链接 / API） |
| 知识 | `/admin/knowledge` | 知识库 |
| 知识 | `/admin/kb-ops` | 知识运营（未命中闭环、健康度、查重、知识包） |
| 知识 | `/admin/voc` | 客户之声（未命中聚类、热点话题、词云） |
| 质量 | `/admin/quality` | 智能质检 |
| 质量 | `/admin/quality-rules` | 质检规则 |
| 质量 | `/admin/alerts` | 告警中心 |
| 质量 | `/admin/alert-rules` | 告警规则 |
| 系统 | `/admin/users` | 用户管理 |
| 系统 | `/admin/roles` | 角色管理 |
| 系统 | `/admin/login-logs` | 登录日志 |
| 系统 | `/admin/audit-logs` | 操作审计 |
| 系统 | `/admin/ai-models` | 大模型配置 |
| 系统 | `/admin/settings` | 系统设置 |

### 坐席端 `/agent`（`AGENT`）

| 路由 | 页面 |
| --- | --- |
| `/agent/workbench` | 坐席工作台（在线状态、并发负载、等待队列） |
| `/agent/sessions` | 我的会话（仅展示分配到本人的会话） |
| `/agent/orders` | 我的工单（本人受理的工单与 SLA 时限） |
| `/agent/alerts` | 我的告警 |
| `/agent/knowledge` | 知识库（条目维护、命中测试与排行） |

### 用户端 `/user`（`USER`）

| 路由 | 页面 |
| --- | --- |
| `/user/home` | 首页（我的会话与工单概览） |
| `/user/chat` | AI 咨询（智能助手在线答疑） |
| `/user/sessions` | 我的会话 |
| `/user/orders` | 我的工单 |
| `/user/knowledge` | 知识库（常见问题自助查询） |
| `/user/profile` | 个人资料（只读） |

### 平台运营端 `/platform`（`PLATFORM_ADMIN`）

| 路由 | 页面 |
| --- | --- |
| `/platform/tenants` | 租户与套餐（开通租户、套餐额度、用量水位） |
| `/platform/audit-logs` | 操作审计（跨租户写操作留痕） |

### 公开页面

| 路由 | 页面 |
| --- | --- |
| `/login` | 登录（品牌左栏 + 登录卡片 + 演示账号快捷填充） |
| `/embed/chat` | 访客端在线客服，需带 `appKey`（独立链接）或 `token` + `widget=1`（悬浮球），`appKey` 由管理端「接入方式」提供 |
| `/embed/demo?appKey=...` | 网页接入演示站点（悬浮球嵌入），缺少 `appKey` 时提示从「接入方式」重新打开 |
| `/403` | 无权访问 |

路由守卫：未登录访问受保护路由跳 `/login?redirect=...`；已登录访问 `/login` 按角色落地；访问非本角色路径跳 `/403`；接口 401 清除 token 并跳登录，403 提示无权限；旧路径（`/dashboard`、`/orders`、`/sessions` 等）按当前角色重定向到新入口。

## 演示场景

### 1. 智能客服接待：客户咨询 → AI 应答 → 转人工

1. `admin` 进入 `/admin/embed` 获取当前租户的 `appKey`，打开演示站点 `/embed/demo?appKey=...`；或直接访问独立链接 `/embed/chat?appKey=...`（访客侧，无需登录）。
2. 在输入框提问，例如「怎么申请退款」「发票怎么开」：
   - 命中知识库标准问 / 相似问法时返回直答；
   - 未命中且已配置大模型时由大模型生成，配置缺失或失败时返回降级回复，消息上带「降级回复」标记。
3. 连续未命中达到阈值或点击「转人工」后，会话进入 `WAITING` 排队，等待队列实时推送到管理端。
4. 用 `agent01` 登录 `/agent/workbench`，等待队列出现该会话后点击接入，再进入 `/agent/sessions` 查看已分配的会话：
   - 右侧会话详情包含历史对话上下文、客户信息、工单信息；
   - 支持发送消息、转接、结束会话、协办、采纳服务小结。
5. 管理员在 `/admin/sessions` 查看会话全量视图与生命周期时间线；在 `/admin/monitor` 对进行中的会话执行强插 / 接管 / 改派。

### 2. 工单流转：AI 建单 → 分配 → 处理 → 解决 → 关闭

1. `user01` 登录 `/user/chat` 与机器人对话，或在 `/user/orders` 提交工单。
2. `admin` 进入 `/admin/orders`：按状态 / 优先级 / 分类 / 关键词筛选，勾选「仅看超时」筛选 SLA 超时工单，点击标题打开工单详情抽屉。
3. 详情抽屉内按状态机执行流转：`待分配 → 已分配 → 处理中 → 等待客户 → 已解决 → 已关闭`（支持重开），每次变更写入工单日志。
4. `agent01` 在 `/agent/orders` 处理本人受理的工单并查看 SLA 时限；`user01` 在 `/user/orders` 查看本人提交工单的处理进度。

### 3. 知识库与质检运营

1. `admin` 进入 `/admin/knowledge` 新增或编辑标准问、相似问法；在 `/admin/kb-ops` 查看未命中问题、健康度、查重冲突，必要时将未命中问法转为新词条。
2. `/admin/quality` 执行 / 查看智能质检结果；`/admin/quality-rules` 维护语义、情感、服务规范、敏感词规则。
3. `/admin/alerts` 查看并确认告警；`/admin/voc` 查看未命中问法聚类与热点话题。
4. `/admin/ai-models` 维护大模型平台与密钥、切换默认模型并测试连通性，保存后即时生效。

### 4. 多租户与平台运营

1. `platform01` 登录 `/platform/tenants` 查看租户列表、套餐与用量水位，可开通新租户。
2. `/platform/audit-logs` 查看跨租户写操作留痕；`admin` 的 `/admin/audit-logs` 只看本租户写操作。

### 关键业务状态直达链接

| 场景 | 直达地址（需对应角色登录） |
| --- | --- |
| 待接入 / 排队中的会话 | `/admin/sessions`（页面内按状态筛选） |
| 等待队列与坐席负载 | `/admin/agents` |
| 待分配 / 超时工单 | `/admin/orders`（页面内选择状态或勾选「仅看超时」） |
| 我的待处理工单（坐席） | `/agent/orders` |
| 我的会话（坐席） | `/agent/sessions` |
| 待复核 / 已质检结果 | `/admin/quality` |
| 告警中心 | `/admin/alerts` |
| 未命中问题与知识健康度 | `/admin/kb-ops` |
| 实时运营大屏 | `/admin/screen` |
| 接入方式（获取 appKey） | `/admin/embed` |
| 访客侧发起咨询 | `/embed/chat?appKey=<appKey>` |
| 租户与套餐 | `/platform/tenants` |

### 演示数据

默认初始化（`sql/01_schema.sql` → `sql/02_data.sql` → `sql/03`～`sql/20`）只有账号、角色、套餐、SLA 等基础数据，业务表为空，页面展示真实空态。

需要带业务场景的演示数据（10 条会话含 `AI` / `WAITING` / `CLOSED`（含坐席接待结束）、44 条消息、14 条工单覆盖 6 种状态与 4 条 SLA 超时、52 条工单流转日志、20 条知识条目、AI 调用与登录日志等）时，按 `sql/demo/README.md` 导入 `sql/demo/02_demo_data.sql`。该脚本会清空并覆盖 11 张核心业务表，禁止在生产库执行；导入后需重跑 `sql/13_s4a_tenant.sql` 恢复平台管理员 `platform01`。

## 目录结构

```
frontend/
├── index.html
├── package.json
├── vite.shared.mjs           # 共享 Vite 配置（别名、代理、构建参数）
├── scripts/
│   ├── bootstrap.mjs         # 沙箱兼容：跳过 Vite 的 net use 探测
│   ├── esbuild-shim.mjs      # 纯 JS 的 esbuild 替身（仅实现 define 替换）
│   ├── esbuild-loader.mjs    # 模块解析钩子：把 esbuild 重定向到替身
│   ├── register-esbuild-shim.mjs
│   ├── build.mjs             # npm run build
│   ├── dev.mjs               # npm run dev
│   └── preview.mjs           # npm run preview
└── src/
    ├── main.js
    ├── App.vue
    ├── api/
    │   ├── http.js           # axios 实例、token 注入、401/403/404 统一处理
    │   └── index.js          # 接口函数
    ├── composables/
    │   ├── motion.js         # 动效偏好判断
    │   └── usePagedList.js   # 列表分页 / 筛选 / 加载状态
    ├── layouts/
    │   ├── AdminLayout.vue   # 管理端与平台端：深色侧栏 + 顶栏 + 用户菜单 + 健康检查
    │   └── PortalLayout.vue  # 坐席端与用户端：顶部导航 + 健康检查 + 用户菜单
    ├── router/index.js       # 四端路由与登录 / 角色守卫
    ├── components/
    │   ├── common/TableWrapper.vue  # 通用表格：加载骨架、空态、横向滚动、分页
    │   ├── AgentAssistPanel.vue     # 坐席辅助面板
    │   ├── OrderCreateDialog.vue    # 新建工单弹窗
    │   ├── OrderDrawer.vue          # 工单详情与流转抽屉
    │   ├── OrderRuleDialog.vue      # 工单规则编辑弹窗
    │   ├── SessionDrawer.vue        # 会话详情抽屉
    │   ├── PageHeader.vue
    │   ├── StatusPill.vue
    │   ├── ZkEmpty.vue
    │   └── ZkSkeleton.vue
    ├── views/                # 页面组件（与路由一一对应）
    ├── styles/
    │   ├── index.css         # 设计变量 + Element Plus 主题覆盖
    │   └── list.css          # 列表页共享样式
    └── utils/dict.js         # 枚举字典、时间/评分/等待时长格式化
```

## 视觉规范

- 深色侧栏（`#0b1220 → #101a2e` 渐变）+ 浅灰内容区（`#f4f6fb`）；坐席端 / 用户端为顶部导航布局
- 主色：青绿 `#14b8a6` + 靛蓝 `#4f46e5`（覆盖 Element Plus 默认蓝，见 `styles/index.css` 的 `--el-color-*`）
- 1440 宽优先，内容区最大 1440；窄屏（<1360 / <1100）自动降级排列
- 数字统一 `tabular-nums`，状态用自定义 `StatusPill` 彩色标签，空态用 `ZkEmpty`，首屏加载用 `ZkSkeleton`
- 列表页统一使用 `components/common/TableWrapper.vue`：内置骨架屏、空态插槽、横向滚动、`el-pagination` 分页（`page-change` / `size-change` 事件）

## 关于构建环境（重要）

当前开发沙箱（Windows）**禁止 Node 以管道 stdio 创建子进程**，而 esbuild 的官方 JS API 必须启动常驻子进程，因此直接运行 `vite` CLI 会报：

```
Error: spawn EPERM
```

为绕开该限制，项目通过 `scripts/` 提供可复现的构建/启动脚本（不改 `node_modules`，不影响浏览器端代码）：

1. `scripts/bootstrap.mjs`：让 Vite 跳过 Windows 下 `exec('net use')` 的网络盘探测，走安全回退分支。
2. `scripts/esbuild-shim.mjs` + `esbuild-loader.mjs`：通过 Node `module.register()` 把 `esbuild` 模块重定向为纯 JS 替身，只实现 Vite `vite:define` 所需的 `transform`（`process.env.NODE_ENV`、`__VUE_*`、`import.meta.env.*` 替换）。
3. `configFile: false` + 内联配置：避免 Vite 用 esbuild 打包配置文件。
4. `esbuild: false` + `minify: false` + `cssMinify: false`：构建完全由 `@vue/compiler-sfc` 与 Rollup 完成，仅体积偏大，功能不受影响。

在**没有该限制的普通机器**上，也可以直接使用标准方式（本仓库同样支持）：

```powershell
npx vite build          # 需要能启动 esbuild 的环境
npx vite --port 5173    # 需要 vite.config.js（见下）
```

为保持单一配置来源，标准 `vite.config.js` 未保留；如需要请从 `vite.shared.mjs` 导出项自行生成。

## 已知问题

- 当前构建关闭了压缩（原因见上）；如需更小体积，可在允许 esbuild 的环境里把 `vite.shared.mjs` 的 `minify` 改回 `'esbuild'`。
- 聊天页 WebSocket 依赖后端 `/ws/chat`；后端未启用 WS 时显示「WS 未连接」，不影响 HTTP 接口下的会话读取。
- 若后端未配置可用的 AI 模型，AI 应答统一走降级回复并带「降级回复」标记。
