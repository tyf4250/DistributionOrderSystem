<template>
  <div class="table-container">
    <!-- 表格工具栏 -->
    <div v-if="showToolbar" class="table-toolbar">
      <div class="toolbar-left">
        <slot name="toolbar-left">
          <!-- 默认工具栏左侧内容 -->
        </slot>
      </div>
      <div class="toolbar-right">
        <slot name="toolbar-right">
          <!-- 默认工具栏右侧内容 -->
          <el-button v-if="showRefresh" type="primary" icon="Refresh" @click="handleRefresh">
            刷新
          </el-button>
          <el-button v-if="showExport" type="warning" icon="Download" @click="handleExport">
            导出
          </el-button>
        </slot>
      </div>
    </div>

    <!-- 表格主体 -->
    <el-table
      ref="tableRef"
      v-loading="loading"
      :data="tableData"
      :border="border"
      :stripe="stripe"
      :size="size"
      :height="height"
      :max-height="maxHeight"
      :row-key="rowKey"
      :default-sort="defaultSort"
      :show-header="showHeader"
      :highlight-current-row="highlightCurrentRow"
      @selection-change="handleSelectionChange"
      @sort-change="handleSortChange"
      @row-click="handleRowClick"
      @row-dblclick="handleRowDblClick"
    >
      <!-- 选择列 -->
      <el-table-column
        v-if="showSelection"
        type="selection"
        :width="selectionWidth"
        :align="selectionAlign"
        :reserve-selection="reserveSelection"
      />

      <!-- 序号列 -->
      <el-table-column
        v-if="showIndex"
        type="index"
        :label="indexLabel"
        :width="indexWidth"
        :align="indexAlign"
      />

      <!-- 动态列 -->
      <template v-for="column in columns" :key="column.prop">
        <el-table-column
          :prop="column.prop"
          :label="column.label"
          :width="column.width"
          :min-width="column.minWidth"
          :align="column.align || 'center'"
          :header-align="column.headerAlign || 'center'"
          :sortable="column.sortable"
          :sort-orders="column.sortOrders || ['descending', 'ascending']"
          :show-overflow-tooltip="column.showOverflowTooltip !== false"
          :fixed="column.fixed"
          :class-name="column.className"
        >
          <template #default="scope">
            <!-- 自定义渲染 -->
            <template v-if="column.render">
              <component 
                :is="column.render" 
                :row="scope.row" 
                :index="scope.$index" 
                :column="column"
              />
            </template>
            
            <!-- 插槽渲染 -->
            <template v-else-if="column.slotName">
              <slot :name="column.slotName" :row="scope.row" :index="scope.$index" :column="column" />
            </template>
            
            <!-- 字典标签渲染 -->
            <template v-else-if="column.dictOptions">
              <dict-tag :options="column.dictOptions" :value="scope.row[column.prop]" />
            </template>
            
            <!-- 时间格式化渲染 -->
            <template v-else-if="column.dateFormat">
              <span>{{ parseTime(scope.row[column.prop], column.dateFormat) }}</span>
            </template>
            
            <!-- 默认文本渲染 -->
            <template v-else>
              <span>{{ scope.row[column.prop] }}</span>
            </template>
          </template>
        </el-table-column>
      </template>

      <!-- 操作列 -->
      <el-table-column
        v-if="showAction"
        :label="actionLabel"
        :width="actionWidth"
        :align="actionAlign"
        :fixed="actionFixed"
        :class-name="actionClassName"
      >
        <template #default="scope">
          <slot name="action" :row="scope.row" :index="scope.$index">
            <!-- 默认操作按钮 -->
            <el-button
              v-if="showView"
              link
              type="primary"
              icon="View"
              @click="handleView(scope.row)"
            >
              查看
            </el-button>
            <el-button
              v-if="showEdit"
              link
              type="primary"
              icon="Edit"
              @click="handleEdit(scope.row)"
            >
              编辑
            </el-button>
            <el-button
              v-if="showDelete"
              link
              type="danger"
              icon="Delete"
              @click="handleDelete(scope.row)"
            >
              删除
            </el-button>
          </slot>
        </template>
      </el-table-column>
    </el-table>

    <!-- 分页组件 -->
    <div v-if="showPagination" class="pagination-wrapper">
      <Pagination
        v-show="total > 0"
        :total="total"
        v-model:page="currentPage"
        v-model:limit="pageSize"
        @pagination="handlePagination"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { parseTime } from '@/utils/ruoyi'
import Pagination from '@/components/Pagination'

const props = defineProps({
  // 表格数据
  data: {
    type: Array,
    default: () => []
  },
  // 列配置
  columns: {
    type: Array,
    default: () => []
  },
  // 加载状态
  loading: {
    type: Boolean,
    default: false
  },
  // 是否显示边框
  border: {
    type: Boolean,
    default: true
  },
  // 是否显示斑马纹
  stripe: {
    type: Boolean,
    default: true
  },
  // 表格尺寸
  size: {
    type: String,
    default: 'default'
  },
  // 表格高度
  height: {
    type: [String, Number],
    default: null
  },
  // 表格最大高度
  maxHeight: {
    type: [String, Number],
    default: null
  },
  // 行数据的 Key
  rowKey: {
    type: String,
    default: 'id'
  },
  // 默认排序
  defaultSort: {
    type: Object,
    default: null
  },
  // 是否显示表头
  showHeader: {
    type: Boolean,
    default: true
  },
  // 是否高亮当前行
  highlightCurrentRow: {
    type: Boolean,
    default: false
  },
  
  // 选择列配置
  showSelection: {
    type: Boolean,
    default: false
  },
  selectionWidth: {
    type: [String, Number],
    default: '50'
  },
  selectionAlign: {
    type: String,
    default: 'center'
  },
  reserveSelection: {
    type: Boolean,
    default: false
  },
  
  // 序号列配置
  showIndex: {
    type: Boolean,
    default: false
  },
  indexLabel: {
    type: String,
    default: '序号'
  },
  indexWidth: {
    type: [String, Number],
    default: '60'
  },
  indexAlign: {
    type: String,
    default: 'center'
  },
  
  // 操作列配置
  showAction: {
    type: Boolean,
    default: true
  },
  actionLabel: {
    type: String,
    default: '操作'
  },
  actionWidth: {
    type: [String, Number],
    default: '150'
  },
  actionAlign: {
    type: String,
    default: 'center'
  },
  actionFixed: {
    type: [String, Boolean],
    default: false
  },
  actionClassName: {
    type: String,
    default: 'small-padding fixed-width'
  },
  
  // 默认操作按钮
  showView: {
    type: Boolean,
    default: false
  },
  showEdit: {
    type: Boolean,
    default: false
  },
  showDelete: {
    type: Boolean,
    default: false
  },
  
  // 工具栏配置
  showToolbar: {
    type: Boolean,
    default: true
  },
  showRefresh: {
    type: Boolean,
    default: true
  },
  showExport: {
    type: Boolean,
    default: false
  },
  
  // 分页配置
  showPagination: {
    type: Boolean,
    default: true
  },
  total: {
    type: Number,
    default: 0
  },
  page: {
    type: Number,
    default: 1
  },
  limit: {
    type: Number,
    default: 20
  }
})

const emit = defineEmits([
  'selection-change',
  'sort-change',
  'row-click',
  'row-dblclick',
  'refresh',
  'export',
  'view',
  'edit',
  'delete',
  'pagination',
  'update:page',
  'update:limit'
])

// 表格引用
const tableRef = ref()

// 当前页和每页大小
const currentPage = computed({
  get: () => props.page,
  set: (val) => emit('update:page', val)
})

const pageSize = computed({
  get: () => props.limit,
  set: (val) => emit('update:limit', val)
})

// 表格数据
const tableData = computed(() => props.data)

// 选择变化处理
const handleSelectionChange = (selection) => {
  emit('selection-change', selection)
}

// 排序变化处理
const handleSortChange = (sort) => {
  emit('sort-change', sort)
}

// 行点击处理
const handleRowClick = (row, column, event) => {
  emit('row-click', row, column, event)
}

// 行双击处理
const handleRowDblClick = (row, column, event) => {
  emit('row-dblclick', row, column, event)
}

// 刷新处理
const handleRefresh = () => {
  emit('refresh')
}

// 导出处理
const handleExport = () => {
  emit('export')
}

// 查看处理
const handleView = (row) => {
  emit('view', row)
}

// 编辑处理
const handleEdit = (row) => {
  emit('edit', row)
}

// 删除处理
const handleDelete = (row) => {
  emit('delete', row)
}

// 分页处理
const handlePagination = (pagination) => {
  emit('pagination', pagination)
}

// 清空选择
const clearSelection = () => {
  tableRef.value?.clearSelection()
}

// 切换行选择状态
const toggleRowSelection = (row, selected) => {
  tableRef.value?.toggleRowSelection(row, selected)
}

// 设置当前行
const setCurrentRow = (row) => {
  tableRef.value?.setCurrentRow(row)
}

// 暴露方法给父组件
defineExpose({
  tableRef,
  clearSelection,
  toggleRowSelection,
  setCurrentRow
})
</script>

<style scoped>
.table-container {
  background: #fff;
  border-radius: 4px;
  overflow: hidden;
}

.table-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  border-bottom: 1px solid #eaeaea;
}

.toolbar-left,
.toolbar-right {
  display: flex;
  align-items: center;
  gap: 8px;
}

.pagination-wrapper {
  padding: 16px;
  text-align: right;
  border-top: 1px solid #eaeaea;
}

:deep(.el-table) {
  width: 100%;
}

:deep(.el-table .cell) {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

:deep(.small-padding .cell) {
  padding-left: 5px;
  padding-right: 5px;
}

:deep(.fixed-width) {
  width: auto;
}
</style>