# Table 表格组件

一个功能丰富的通用表格组件，基于 Element Plus 的 el-table 封装，支持选择、排序、分页、自定义列等功能。

## 功能特性

- ✅ 支持数据展示和分页
- ✅ 支持行选择和序号列
- ✅ 支持排序功能
- ✅ 支持自定义列渲染
- ✅ 支持字典标签和时间格式化
- ✅ 支持操作列和自定义操作
- ✅ 支持工具栏和导出功能
- ✅ 支持响应式布局

## 基本用法

```vue
<template>
  <div class="app-container">
    <Table
      :data="tableData"
      :columns="columns"
      :loading="loading"
      :total="total"
      :page="queryParams.pageNum"
      :limit="queryParams.pageSize"
      @pagination="handlePagination"
      @selection-change="handleSelectionChange"
    />
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import Table from '@/components/Table'

// 表格数据
const tableData = ref([])
const loading = ref(false)
const total = ref(0)

// 查询参数
const queryParams = reactive({
  pageNum: 1,
  pageSize: 20
})

// 列配置
const columns = ref([
  {
    prop: 'name',
    label: '名称',
    width: '200',
    showOverflowTooltip: true
  },
  {
    prop: 'status',
    label: '状态',
    width: '100',
    dictOptions: [
      { label: '启用', value: '1' },
      { label: '禁用', value: '0' }
    ]
  },
  {
    prop: 'createTime',
    label: '创建时间',
    width: '180',
    dateFormat: '{y}-{m}-{d} {h}:{i}:{s}'
  }
])

// 分页处理
const handlePagination = (pagination) => {
  queryParams.pageNum = pagination.page
  queryParams.pageSize = pagination.limit
  getList()
}

// 选择变化处理
const handleSelectionChange = (selection) => {
  console.log('选中行:', selection)
}

// 获取数据
const getList = async () => {
  loading.value = true
  try {
    // 调用API获取数据
    // const res = await api.getList(queryParams)
    // tableData.value = res.rows
    // total.value = res.total
  } finally {
    loading.value = false
  }
}
</script>
```

## Props 配置

### 基础配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| data | 表格数据 | Array | [] |
| columns | 列配置数组 | Array | [] |
| loading | 加载状态 | Boolean | false |
| border | 是否显示边框 | Boolean | true |
| stripe | 是否显示斑马纹 | Boolean | true |
| size | 表格尺寸 | String | 'default' |
| height | 表格高度 | String/Number | - |
| maxHeight | 表格最大高度 | String/Number | - |
| rowKey | 行数据的 Key | String | 'id' |
| defaultSort | 默认排序 | Object | - |
| showHeader | 是否显示表头 | Boolean | true |
| highlightCurrentRow | 是否高亮当前行 | Boolean | false |

### 选择列配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| showSelection | 是否显示选择列 | Boolean | false |
| selectionWidth | 选择列宽度 | String/Number | '50' |
| selectionAlign | 选择列对齐方式 | String | 'center' |
| reserveSelection | 是否保留选择 | Boolean | false |

### 序号列配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| showIndex | 是否显示序号列 | Boolean | false |
| indexLabel | 序号列标题 | String | '序号' |
| indexWidth | 序号列宽度 | String/Number | '60' |
| indexAlign | 序号列对齐方式 | String | 'center' |

### 操作列配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| showAction | 是否显示操作列 | Boolean | true |
| actionLabel | 操作列标题 | String | '操作' |
| actionWidth | 操作列宽度 | String/Number | '150' |
| actionAlign | 操作列对齐方式 | String | 'center' |
| actionFixed | 操作列固定 | String/Boolean | false |
| actionClassName | 操作列类名 | String | 'small-padding fixed-width' |
| showView | 是否显示查看按钮 | Boolean | false |
| showEdit | 是否显示编辑按钮 | Boolean | false |
| showDelete | 是否显示删除按钮 | Boolean | false |

### 工具栏配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| showToolbar | 是否显示工具栏 | Boolean | true |
| showRefresh | 是否显示刷新按钮 | Boolean | true |
| showExport | 是否显示导出按钮 | Boolean | false |

### 分页配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| showPagination | 是否显示分页 | Boolean | true |
| total | 总条数 | Number | 0 |
| page | 当前页码 | Number | 1 |
| limit | 每页大小 | Number | 20 |

## Column 配置

每个列的配置对象支持以下属性：

| 属性 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| prop | 字段名 | String | - |
| label | 列标题 | String | - |
| width | 列宽度 | String/Number | - |
| minWidth | 最小宽度 | String/Number | - |
| align | 列对齐方式 | String | 'center' |
| headerAlign | 表头对齐方式 | String | 'center' |
| sortable | 是否可排序 | Boolean/String | false |
| sortOrders | 排序顺序 | Array | ['descending', 'ascending'] |
| showOverflowTooltip | 是否显示提示 | Boolean | true |
| fixed | 是否固定列 | String/Boolean | false |
| className | 列类名 | String | - |
| dictOptions | 字典选项 | Array | - |
| dateFormat | 时间格式 | String | - |
| slotName | 插槽名称 | String | - |
| render | 自定义渲染组件 | Component | - |

## 事件

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| selection-change | 选择变化时触发 | 选中的行数据 |
| sort-change | 排序变化时触发 | 排序信息 |
| row-click | 行点击时触发 | row, column, event |
| row-dblclick | 行双击时触发 | row, column, event |
| refresh | 点击刷新按钮时触发 | - |
| export | 点击导出按钮时触发 | - |
| view | 点击查看按钮时触发 | 行数据 |
| edit | 点击编辑按钮时触发 | 行数据 |
| delete | 点击删除按钮时触发 | 行数据 |
| pagination | 分页变化时触发 | 分页信息 |
| update:page | 页码变化时触发 | 新页码 |
| update:limit | 每页大小变化时触发 | 新大小 |

## 插槽

### 工具栏插槽

- `toolbar-left`: 工具栏左侧内容
- `toolbar-right`: 工具栏右侧内容

### 操作列插槽

- `action`: 操作列内容，参数：{ row, index }

### 自定义列插槽

使用 `slotName` 配置自定义列插槽：

```vue
<Table :columns="columns">
  <template #statusColumn="{ row }">
    <el-tag :type="row.status === '1' ? 'success' : 'danger'">
      {{ row.status === '1' ? '启用' : '禁用' }}
    </el-tag>
  </template>
</Table>

<script setup>
const columns = [
  {
    prop: 'status',
    label: '状态',
    slotName: 'statusColumn'
  }
]
</script>
```

## 方法

通过 ref 可以调用组件的方法：

```vue
<template>
  <Table ref="tableRef" />
</template>

<script setup>
import { ref } from 'vue'

const tableRef = ref()

// 清空选择
const clearSelection = () => {
  tableRef.value.clearSelection()
}

// 切换行选择状态
const toggleRowSelection = (row, selected) => {
  tableRef.value.toggleRowSelection(row, selected)
}

// 设置当前行
const setCurrentRow = (row) => {
  tableRef.value.setCurrentRow(row)
}
</script>
```

## 完整示例

```vue
<template>
  <div class="app-container">
    <Table
      ref="tableRef"
      :data="tableData"
      :columns="columns"
      :loading="loading"
      :total="total"
      :page="queryParams.pageNum"
      :limit="queryParams.pageSize"
      :show-selection="true"
      :show-index="true"
      :show-export="true"
      @pagination="handlePagination"
      @selection-change="handleSelectionChange"
      @sort-change="handleSortChange"
      @refresh="handleRefresh"
      @export="handleExport"
      @view="handleView"
      @edit="handleEdit"
      @delete="handleDelete"
    >
      <!-- 自定义操作列 -->
      <template #action="{ row }">
        <el-button link type="primary" icon="View" @click="handleView(row)">
          查看
        </el-button>
        <el-button link type="primary" icon="Edit" @click="handleEdit(row)">
          编辑
        </el-button>
        <el-button link type="danger" icon="Delete" @click="handleDelete(row)">
          删除
        </el-button>
        <el-button link type="warning" icon="Key" @click="handleResetPwd(row)">
          重置密码
        </el-button>
      </template>

      <!-- 自定义工具栏 -->
      <template #toolbar-left>
        <el-button type="primary" icon="Plus" @click="handleAdd">
          新增
        </el-button>
        <el-button type="danger" icon="Delete" :disabled="!selectedRows.length" @click="handleBatchDelete">
          批量删除
        </el-button>
      </template>
    </Table>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import Table from '@/components/Table'

// 表格数据
const tableData = ref([])
const loading = ref(false)
const total = ref(0)
const selectedRows = ref([])

// 查询参数
const queryParams = reactive({
  pageNum: 1,
  pageSize: 20
})

// 列配置
const columns = ref([
  {
    prop: 'userId',
    label: '用户ID',
    width: '80'
  },
  {
    prop: 'userName',
    label: '用户名',
    width: '120',
    showOverflowTooltip: true
  },
  {
    prop: 'nickName',
    label: '昵称',
    width: '120',
    showOverflowTooltip: true
  },
  {
    prop: 'deptName',
    label: '部门',
    width: '120',
    showOverflowTooltip: true
  },
  {
    prop: 'status',
    label: '状态',
    width: '100',
    dictOptions: [
      { label: '启用', value: '0' },
      { label: '禁用', value: '1' }
    ]
  },
  {
    prop: 'createTime',
    label: '创建时间',
    width: '180',
    dateFormat: '{y}-{m}-{d} {h}:{i}:{s}'
  }
])

// 事件处理
const handlePagination = (pagination) => {
  queryParams.pageNum = pagination.page
  queryParams.pageSize = pagination.limit
  getList()
}

const handleSelectionChange = (selection) => {
  selectedRows.value = selection
}

const handleSortChange = (sort) => {
  console.log('排序变化:', sort)
  getList()
}

const handleRefresh = () => {
  getList()
}

const handleExport = () => {
  console.log('导出数据')
}

const handleView = (row) => {
  console.log('查看:', row)
}

const handleEdit = (row) => {
  console.log('编辑:', row)
}

const handleDelete = (row) => {
  console.log('删除:', row)
}

const handleAdd = () => {
  console.log('新增')
}

const handleBatchDelete = () => {
  console.log('批量删除:', selectedRows.value)
}

const handleResetPwd = (row) => {
  console.log('重置密码:', row)
}

// 获取数据
const getList = async () => {
  loading.value = true
  try {
    // 调用API获取数据
    // const res = await api.getList(queryParams)
    // tableData.value = res.rows
    // total.value = res.total
  } finally {
    loading.value = false
  }
}
</script>
```