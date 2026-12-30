<template>
  <div class="table-wrapper">
    <div
      class="table-scroll"
      :class="scrollClass"
      role="region"
      :aria-label="ariaLabel"
      tabindex="0"
      :aria-busy="loading ? 'true' : 'false'"
      :style="{ '--table-min-width': `${minWidth}px` }"
    >
      <ZkSkeleton
        v-if="!loaded"
        variant="table"
        :rows="skeletonRows || pageSize || 10"
        :cols="skeletonCols"
        class="table-skeleton"
      />
      <el-table
        v-else
        v-loading="loading"
        :data="data"
        :row-key="rowKey"
        :aria-label="ariaLabel"
        v-bind="$attrs"
      >
        <slot />
        <template #empty>
          <slot name="empty">
            <ZkEmpty
              size="sm"
              :title="error ? '加载失败' : emptyTitle"
              :hint="error ? '请稍后重试' : emptyHint"
            />
          </slot>
        </template>
      </el-table>
    </div>

    <div v-if="showPager && total > 0" class="zk-pager">
      <el-pagination
        background
        layout="total, sizes, prev, pager, next, jumper"
        :total="total"
        :current-page="pageNum"
        :page-size="pageSize"
        :page-sizes="pageSizes"
        :aria-label="`${ariaLabel}分页`"
        @current-change="$emit('page-change', $event)"
        @size-change="$emit('size-change', $event)"
      />
    </div>
  </div>
</template>

<script setup>
import ZkSkeleton from '@/components/ZkSkeleton.vue'
import ZkEmpty from '@/components/ZkEmpty.vue'

defineOptions({ inheritAttrs: false })

defineProps({
  data: { type: Array, default: () => [] },
  loading: { type: Boolean, default: false },
  loaded: { type: Boolean, default: true },
  total: { type: Number, default: 0 },
  pageNum: { type: Number, default: 1 },
  pageSize: { type: Number, default: 10 },
  pageSizes: { type: Array, default: () => [10, 20, 50] },
  rowKey: { type: String, default: 'id' },
  ariaLabel: { type: String, default: '数据列表' },
  minWidth: { type: Number, default: 1000 },
  skeletonCols: { type: Number, default: 8 },
  skeletonRows: { type: Number, default: 0 },
  emptyTitle: { type: String, default: '暂无数据' },
  emptyHint: { type: String, default: '当前没有匹配的记录' },
  error: { type: String, default: '' },
  scrollClass: { type: [String, Array, Object], default: '' },
  showPager: { type: Boolean, default: true }
})

defineEmits(['page-change', 'size-change'])
</script>

<style scoped>
.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  border-radius: 0 0 var(--zk-radius-lg) var(--zk-radius-lg);
  outline-offset: -2px;
}

.table-scroll:focus-visible {
  outline: 2px solid var(--zk-teal-dark);
  outline-offset: -2px;
}

.table-scroll :deep(.el-table) {
  min-width: var(--table-min-width, 1000px);
}

.table-scroll :deep(.el-table__body tr:hover > td.el-table__cell) {
  background-color: var(--el-table-row-hover-bg-color, #eef1ff);
  transition: background-color var(--zk-dur-fast) var(--zk-ease-out);
}

.table-scroll :deep(.el-table__row.row-overdue > td.el-table__cell) {
  animation: zk-flash 600ms var(--zk-ease-out) 1;
}

.table-skeleton {
  padding: 12px 16px 6px;
}
</style>
