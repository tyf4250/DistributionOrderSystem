# SearchForm 搜索表单组件

一个通用的搜索表单组件，用于列表页的搜索功能，支持多种表单控件类型和灵活配置。

## 功能特性

- ✅ 支持多种表单控件：输入框、下拉选择、日期选择、日期范围选择
- ✅ 支持自定义插槽
- ✅ 支持表单验证
- ✅ 支持折叠/展开功能
- ✅ 支持响应式布局
- ✅ 与 Element Plus 完美集成

## 基本用法

```vue
<template>
  <div class="app-container">
    <SearchForm
      :form-items="formItems"
      :initial-data="queryParams"
      @search="handleSearch"
      @reset="handleReset"
    />
    
    <!-- 表格等其他内容 -->
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import SearchForm from '@/components/SearchForm'

// 查询参数
const queryParams = reactive({
  name: '',
  status: '',
  createTime: []
})

// 表单配置
const formItems = ref([
  {
    type: 'input',
    label: '名称',
    prop: 'name',
    placeholder: '请输入名称',
    width: '240px'
  },
  {
    type: 'select',
    label: '状态',
    prop: 'status',
    placeholder: '请选择状态',
    options: [
      { label: '启用', value: '1' },
      { label: '禁用', value: '0' }
    ]
  },
  {
    type: 'daterange',
    label: '创建时间',
    prop: 'createTime',
    width: '308px'
  }
])

// 搜索处理
const handleSearch = (params) => {
  console.log('搜索参数:', params)
  // 调用API获取数据
}

// 重置处理
const handleReset = () => {
  console.log('重置表单')
  // 重置数据
}
</script>
```

## Props 配置

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| formItems | 表单配置项数组 | Array | [] |
| showSearch | 是否显示搜索表单 | Boolean | true |
| inline | 是否行内显示 | Boolean | true |
| labelWidth | 标签宽度 | String | '68px' |
| size | 组件尺寸 | String | 'default' |
| searchText | 搜索按钮文本 | String | '搜索' |
| resetText | 重置按钮文本 | String | '重置' |
| showCollapse | 是否显示折叠按钮 | Boolean | false |
| defaultCollapsed | 默认折叠状态 | Boolean | true |
| initialData | 初始表单数据 | Object | {} |

## FormItem 配置

每个表单项的配置对象支持以下属性：

### 通用属性

| 属性 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| type | 控件类型 | String | 'input' |
| label | 标签文本 | String | - |
| prop | 字段名 | String | - |
| placeholder | 占位符 | String | - |
| width | 宽度 | String | '240px' |
| clearable | 是否可清空 | Boolean | true |
| rules | 验证规则 | Array | - |
| defaultValue | 默认值 | Any | - |

### 特定类型属性

#### select 类型
- `options`: 选项数组，格式: `[{label, value}]`
- `filterable`: 是否可搜索

#### date 类型
- `dateType`: 日期类型，如 'date', 'datetime'
- `valueFormat`: 值格式

#### daterange 类型
- `rangeSeparator`: 范围分隔符
- `startPlaceholder`: 开始日期占位符
- `endPlaceholder`: 结束日期占位符
- `defaultTime`: 默认时间

#### slot 类型
- `slotName`: 插槽名称

## 事件

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| search | 点击搜索按钮时触发 | 过滤后的表单数据 |
| reset | 点击重置按钮时触发 | - |
| update:modelValue | 表单数据变化时触发 | 当前表单数据 |

## 方法

通过 ref 可以调用组件的方法：

```vue
<template>
  <SearchForm ref="searchFormRef" />
</template>

<script setup>
import { ref } from 'vue'

const searchFormRef = ref()

// 调用搜索方法
const handleExternalSearch = () => {
  searchFormRef.value.handleSearch()
}

// 调用重置方法
const handleExternalReset = () => {
  searchFormRef.value.handleReset()
}
</script>
```

## 完整示例

```vue
<template>
  <div class="app-container">
    <SearchForm
      ref="searchFormRef"
      :form-items="formItems"
      :initial-data="queryParams"
      :show-collapse="true"
      @search="handleSearch"
      @reset="handleReset"
    >
      <!-- 自定义插槽 -->
      <template #customSlot>
        <el-input v-model="queryParams.customField" placeholder="自定义字段" />
      </template>
    </SearchForm>
    
    <el-table :data="tableData">
      <!-- 表格列 -->
    </el-table>
    
    <Pagination
      v-show="total > 0"
      :total="total"
      v-model:page="queryParams.pageNum"
      v-model:limit="queryParams.pageSize"
      @pagination="getList"
    />
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import SearchForm from '@/components/SearchForm'
import Pagination from '@/components/Pagination'

// 查询参数
const queryParams = reactive({
  pageNum: 1,
  pageSize: 20,
  name: '',
  status: '',
  type: '',
  createTime: [],
  customField: ''
})

// 表单配置
const formItems = ref([
  {
    type: 'input',
    label: '用户名称',
    prop: 'name',
    placeholder: '请输入用户名称',
    width: '240px'
  },
  {
    type: 'select',
    label: '状态',
    prop: 'status',
    placeholder: '请选择状态',
    options: [
      { label: '启用', value: '1' },
      { label: '禁用', value: '0' }
    ]
  },
  {
    type: 'select',
    label: '类型',
    prop: 'type',
    placeholder: '请选择类型',
    options: [
      { label: '类型1', value: '1' },
      { label: '类型2', value: '2' },
      { label: '类型3', value: '3' }
    ]
  },
  {
    type: 'daterange',
    label: '创建时间',
    prop: 'createTime',
    width: '308px'
  },
  {
    type: 'slot',
    label: '自定义字段',
    prop: 'customField',
    slotName: 'customSlot'
  }
])

// 表格数据
const tableData = ref([])
const total = ref(0)

// 搜索处理
const handleSearch = (params) => {
  queryParams.pageNum = 1
  getList(params)
}

// 重置处理
const handleReset = () => {
  queryParams.pageNum = 1
  getList()
}

// 获取列表数据
const getList = async (searchParams = {}) => {
  const params = {
    ...queryParams,
    ...searchParams
  }
  
  // 调用API
  // const res = await api.getList(params)
  // tableData.value = res.rows
  // total.value = res.total
}

onMounted(() => {
  getList()
})
</script>
```