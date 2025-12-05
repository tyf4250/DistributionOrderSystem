<template>
  <div class="demo-container">
    <h2>Table 组件演示</h2>
    
    <div class="demo-section">
      <h3>基础表格</h3>
      <Table
        :data="basicData"
        :columns="basicColumns"
        :loading="basicLoading"
        :total="basicTotal"
        :page="basicPage"
        :limit="basicLimit"
        @pagination="handleBasicPagination"
      />
    </div>

    <div class="demo-section">
      <h3>带选择和序号的表格</h3>
      <Table
        :data="selectionData"
        :columns="selectionColumns"
        :loading="selectionLoading"
        :total="selectionTotal"
        :page="selectionPage"
        :limit="selectionLimit"
        :show-selection="true"
        :show-index="true"
        @pagination="handleSelectionPagination"
        @selection-change="handleSelectionChange"
      />
      <div class="demo-result">
        <p>选中行数: {{ selectedRows.length }}</p>
      </div>
    </div>

    <div class="demo-section">
      <h3>带操作按钮的表格</h3>
      <Table
        :data="actionData"
        :columns="actionColumns"
        :loading="actionLoading"
        :total="actionTotal"
        :page="actionPage"
        :limit="actionLimit"
        :show-view="true"
        :show-edit="true"
        :show-delete="true"
        @pagination="handleActionPagination"
        @view="handleView"
        @edit="handleEdit"
        @delete="handleDelete"
      />
    </div>

    <div class="demo-section">
      <h3>自定义操作列的表格</h3>
      <Table
        :data="customActionData"
        :columns="customActionColumns"
        :loading="customActionLoading"
        :total="customActionTotal"
        :page="customActionPage"
        :limit="customActionLimit"
        @pagination="handleCustomActionPagination"
      >
        <template #action="{ row }">
          <el-button link type="primary" icon="View" @click="handleCustomView(row)">
            查看详情
          </el-button>
          <el-button link type="warning" icon="Edit" @click="handleCustomEdit(row)">
            编辑信息
          </el-button>
          <el-button link type="danger" icon="Delete" @click="handleCustomDelete(row)">
            删除记录
          </el-button>
          <el-button link type="success" icon="Check" @click="handleCustomApprove(row)">
            审核通过
          </el-button>
        </template>
      </Table>
    </div>

    <div class="demo-section">
      <h3>自定义列渲染的表格</h3>
      <Table
        :data="customColumnData"
        :columns="customColumnColumns"
        :loading="customColumnLoading"
        :total="customColumnTotal"
        :page="customColumnPage"
        :limit="customColumnLimit"
        @pagination="handleCustomColumnPagination"
      >
        <template #statusColumn="{ row }">
          <el-tag :type="row.status === '1' ? 'success' : 'danger'">
            {{ row.status === '1' ? '启用' : '禁用' }}
          </el-tag>
        </template>
        
        <template #progressColumn="{ row }">
          <el-progress :percentage="row.progress" :status="row.progress === 100 ? 'success' : ''" />
        </template>
      </Table>
    </div>

    <div class="demo-section">
      <h3>带工具栏的表格</h3>
      <Table
        ref="toolbarTableRef"
        :data="toolbarData"
        :columns="toolbarColumns"
        :loading="toolbarLoading"
        :total="toolbarTotal"
        :page="toolbarPage"
        :limit="toolbarLimit"
        :show-selection="true"
        :show-export="true"
        @pagination="handleToolbarPagination"
        @selection-change="handleToolbarSelectionChange"
        @refresh="handleToolbarRefresh"
        @export="handleToolbarExport"
      >
        <template #toolbar-left>
          <el-button type="primary" icon="Plus" @click="handleToolbarAdd">
            新增
          </el-button>
          <el-button 
            type="danger" 
            icon="Delete" 
            :disabled="!toolbarSelectedRows.length" 
            @click="handleToolbarBatchDelete"
          >
            批量删除
          </el-button>
        </template>

        <template #toolbar-right>
          <el-button type="info" icon="Setting" @click="handleToolbarSetting">
            设置
          </el-button>
        </template>
      </Table>
      <div class="demo-result">
        <p>选中行数: {{ toolbarSelectedRows.length }}</p>
        <el-button @click="clearToolbarSelection">清空选择</el-button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import Table from './index.vue'

// 基础表格
const basicData = ref([
  { id: 1, name: '张三', status: '1', createTime: '2023-01-01 10:00:00' },
  { id: 2, name: '李四', status: '0', createTime: '2023-01-02 11:00:00' },
  { id: 3, name: '王五', status: '1', createTime: '2023-01-03 12:00:00' }
])
const basicLoading = ref(false)
const basicTotal = ref(3)
const basicPage = ref(1)
const basicLimit = ref(20)

const basicColumns = ref([
  {
    prop: 'name',
    label: '姓名',
    width: '120'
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

const handleBasicPagination = (pagination) => {
  basicPage.value = pagination.page
  basicLimit.value = pagination.limit
  console.log('基础表格分页:', pagination)
}

// 带选择和序号的表格
const selectionData = ref([
  { id: 1, name: '项目A', type: '开发', progress: 80 },
  { id: 2, name: '项目B', type: '测试', progress: 60 },
  { id: 3, name: '项目C', type: '完成', progress: 100 }
])
const selectionLoading = ref(false)
const selectionTotal = ref(3)
const selectionPage = ref(1)
const selectionLimit = ref(20)
const selectedRows = ref([])

const selectionColumns = ref([
  {
    prop: 'name',
    label: '项目名称',
    width: '200'
  },
  {
    prop: 'type',
    label: '类型',
    width: '120'
  },
  {
    prop: 'progress',
    label: '进度',
    width: '120'
  }
])

const handleSelectionPagination = (pagination) => {
  selectionPage.value = pagination.page
  selectionLimit.value = pagination.limit
  console.log('选择表格分页:', pagination)
}

const handleSelectionChange = (selection) => {
  selectedRows.value = selection
  console.log('选择变化:', selection)
}

// 带操作按钮的表格
const actionData = ref([
  { id: 1, title: '文章标题1', author: '作者A', views: 100 },
  { id: 2, title: '文章标题2', author: '作者B', views: 200 },
  { id: 3, title: '文章标题3', author: '作者C', views: 300 }
])
const actionLoading = ref(false)
const actionTotal = ref(3)
const actionPage = ref(1)
const actionLimit = ref(20)

const actionColumns = ref([
  {
    prop: 'title',
    label: '标题',
    width: '200',
    showOverflowTooltip: true
  },
  {
    prop: 'author',
    label: '作者',
    width: '120'
  },
  {
    prop: 'views',
    label: '浏览量',
    width: '100',
    sortable: true
  }
])

const handleActionPagination = (pagination) => {
  actionPage.value = pagination.page
  actionLimit.value = pagination.limit
  console.log('操作表格分页:', pagination)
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

// 自定义操作列的表格
const customActionData = ref([
  { id: 1, orderNo: 'ORD001', amount: 100.50, status: 'pending' },
  { id: 2, orderNo: 'ORD002', amount: 200.00, status: 'completed' },
  { id: 3, orderNo: 'ORD003', amount: 150.75, status: 'cancelled' }
])
const customActionLoading = ref(false)
const customActionTotal = ref(3)
const customActionPage = ref(1)
const customActionLimit = ref(20)

const customActionColumns = ref([
  {
    prop: 'orderNo',
    label: '订单号',
    width: '150'
  },
  {
    prop: 'amount',
    label: '金额',
    width: '120'
  },
  {
    prop: 'status',
    label: '状态',
    width: '100',
    dictOptions: [
      { label: '待处理', value: 'pending' },
      { label: '已完成', value: 'completed' },
      { label: '已取消', value: 'cancelled' }
    ]
  }
])

const handleCustomActionPagination = (pagination) => {
  customActionPage.value = pagination.page
  customActionLimit.value = pagination.limit
  console.log('自定义操作表格分页:', pagination)
}

const handleCustomView = (row) => {
  console.log('自定义查看:', row)
}

const handleCustomEdit = (row) => {
  console.log('自定义编辑:', row)
}

const handleCustomDelete = (row) => {
  console.log('自定义删除:', row)
}

const handleCustomApprove = (row) => {
  console.log('审核通过:', row)
}

// 自定义列渲染的表格
const customColumnData = ref([
  { id: 1, task: '任务A', status: '1', progress: 30 },
  { id: 2, task: '任务B', status: '0', progress: 80 },
  { id: 3, task: '任务C', status: '1', progress: 100 }
])
const customColumnLoading = ref(false)
const customColumnTotal = ref(3)
const customColumnPage = ref(1)
const customColumnLimit = ref(20)

const customColumnColumns = ref([
  {
    prop: 'task',
    label: '任务名称',
    width: '150'
  },
  {
    prop: 'status',
    label: '状态',
    width: '100',
    slotName: 'statusColumn'
  },
  {
    prop: 'progress',
    label: '进度',
    width: '200',
    slotName: 'progressColumn'
  }
])

const handleCustomColumnPagination = (pagination) => {
  customColumnPage.value = pagination.page
  customColumnLimit.value = pagination.limit
  console.log('自定义列表格分页:', pagination)
}

// 带工具栏的表格
const toolbarTableRef = ref()
const toolbarData = ref([
  { id: 1, product: '产品A', price: 100, stock: 50 },
  { id: 2, product: '产品B', price: 200, stock: 30 },
  { id: 3, product: '产品C', price: 150, stock: 20 }
])
const toolbarLoading = ref(false)
const toolbarTotal = ref(3)
const toolbarPage = ref(1)
const toolbarLimit = ref(20)
const toolbarSelectedRows = ref([])

const toolbarColumns = ref([
  {
    prop: 'product',
    label: '产品名称',
    width: '150'
  },
  {
    prop: 'price',
    label: '价格',
    width: '100',
    sortable: true
  },
  {
    prop: 'stock',
    label: '库存',
    width: '100',
    sortable: true
  }
])

const handleToolbarPagination = (pagination) => {
  toolbarPage.value = pagination.page
  toolbarLimit.value = pagination.limit
  console.log('工具栏表格分页:', pagination)
}

const handleToolbarSelectionChange = (selection) => {
  toolbarSelectedRows.value = selection
  console.log('工具栏表格选择变化:', selection)
}

const handleToolbarRefresh = () => {
  console.log('刷新工具栏表格')
}

const handleToolbarExport = () => {
  console.log('导出工具栏表格数据')
}

const handleToolbarAdd = () => {
  console.log('新增产品')
}

const handleToolbarBatchDelete = () => {
  console.log('批量删除:', toolbarSelectedRows.value)
}

const handleToolbarSetting = () => {
  console.log('表格设置')
}

const clearToolbarSelection = () => {
  toolbarTableRef.value?.clearSelection()
  toolbarSelectedRows.value = []
}
</script>

<style scoped>
.demo-container {
  padding: 20px;
}

.demo-section {
  margin-bottom: 40px;
  padding: 20px;
  border: 1px solid #eaeaea;
  border-radius: 4px;
}

.demo-section h3 {
  margin-top: 0;
  color: #333;
  border-bottom: 1px solid #eaeaea;
  padding-bottom: 10px;
}

.demo-result {
  margin-top: 20px;
  padding: 10px;
  background: #f5f5f5;
  border-radius: 4px;
}

.demo-result p {
  margin: 0 0 10px 0;
}
</style>