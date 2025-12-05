<template>
  <div class="demo-container">
    <h2>SearchForm 组件演示</h2>
    
    <div class="demo-section">
      <h3>基础用法</h3>
      <SearchForm
        :form-items="basicFormItems"
        :initial-data="basicQueryParams"
        @search="handleBasicSearch"
        @reset="handleBasicReset"
      />
      <div class="demo-result">
        <p>搜索参数: {{ JSON.stringify(basicSearchParams) }}</p>
      </div>
    </div>

    <div class="demo-section">
      <h3>带折叠功能</h3>
      <SearchForm
        :form-items="collapseFormItems"
        :initial-data="collapseQueryParams"
        :show-collapse="true"
        @search="handleCollapseSearch"
        @reset="handleCollapseReset"
      />
      <div class="demo-result">
        <p>搜索参数: {{ JSON.stringify(collapseSearchParams) }}</p>
      </div>
    </div>

    <div class="demo-section">
      <h3>自定义插槽</h3>
      <SearchForm
        :form-items="slotFormItems"
        :initial-data="slotQueryParams"
        @search="handleSlotSearch"
        @reset="handleSlotReset"
      >
        <template #customField>
          <el-input v-model="slotQueryParams.customField" placeholder="自定义输入框" />
        </template>
        <template #customSelect>
          <el-select v-model="slotQueryParams.customSelect" placeholder="自定义选择框">
            <el-option label="选项1" value="1" />
            <el-option label="选项2" value="2" />
          </el-select>
        </template>
      </SearchForm>
      <div class="demo-result">
        <p>搜索参数: {{ JSON.stringify(slotSearchParams) }}</p>
      </div>
    </div>

    <div class="demo-section">
      <h3>表单验证</h3>
      <SearchForm
        :form-items="validateFormItems"
        :initial-data="validateQueryParams"
        @search="handleValidateSearch"
        @reset="handleValidateReset"
      />
      <div class="demo-result">
        <p>搜索参数: {{ JSON.stringify(validateSearchParams) }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import SearchForm from './index.vue'

// 基础用法
const basicQueryParams = reactive({
  name: '',
  status: '',
  createTime: []
})

const basicSearchParams = ref({})

const basicFormItems = ref([
  {
    type: 'input',
    label: '名称',
    prop: 'name',
    placeholder: '请输入名称'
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
    prop: 'createTime'
  }
])

const handleBasicSearch = (params) => {
  basicSearchParams.value = params
  console.log('基础搜索:', params)
}

const handleBasicReset = () => {
  basicSearchParams.value = {}
  console.log('基础重置')
}

// 折叠功能
const collapseQueryParams = reactive({
  field1: '',
  field2: '',
  field3: '',
  field4: '',
  field5: ''
})

const collapseSearchParams = ref({})

const collapseFormItems = ref([
  {
    type: 'input',
    label: '字段1',
    prop: 'field1'
  },
  {
    type: 'input',
    label: '字段2',
    prop: 'field2'
  },
  {
    type: 'input',
    label: '字段3',
    prop: 'field3'
  },
  {
    type: 'input',
    label: '字段4',
    prop: 'field4'
  },
  {
    type: 'input',
    label: '字段5',
    prop: 'field5'
  }
])

const handleCollapseSearch = (params) => {
  collapseSearchParams.value = params
  console.log('折叠搜索:', params)
}

const handleCollapseReset = () => {
  collapseSearchParams.value = {}
  console.log('折叠重置')
}

// 自定义插槽
const slotQueryParams = reactive({
  name: '',
  customField: '',
  customSelect: ''
})

const slotSearchParams = ref({})

const slotFormItems = ref([
  {
    type: 'input',
    label: '名称',
    prop: 'name'
  },
  {
    type: 'slot',
    label: '自定义输入',
    prop: 'customField',
    slotName: 'customField'
  },
  {
    type: 'slot',
    label: '自定义选择',
    prop: 'customSelect',
    slotName: 'customSelect'
  }
])

const handleSlotSearch = (params) => {
  slotSearchParams.value = params
  console.log('插槽搜索:', params)
}

const handleSlotReset = () => {
  slotSearchParams.value = {}
  console.log('插槽重置')
}

// 表单验证
const validateQueryParams = reactive({
  requiredField: '',
  emailField: '',
  phoneField: ''
})

const validateSearchParams = ref({})

const validateFormItems = ref([
  {
    type: 'input',
    label: '必填字段',
    prop: 'requiredField',
    rules: [
      { required: true, message: '请输入必填字段', trigger: 'blur' }
    ]
  },
  {
    type: 'input',
    label: '邮箱',
    prop: 'emailField',
    rules: [
      { type: 'email', message: '请输入正确的邮箱地址', trigger: 'blur' }
    ]
  },
  {
    type: 'input',
    label: '手机号',
    prop: 'phoneField',
    rules: [
      { pattern: /^1[3-9]\d{9}$/, message: '请输入正确的手机号', trigger: 'blur' }
    ]
  }
])

const handleValidateSearch = (params) => {
  validateSearchParams.value = params
  console.log('验证搜索:', params)
}

const handleValidateReset = () => {
  validateSearchParams.value = {}
  console.log('验证重置')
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
  margin: 0;
  font-family: monospace;
}
</style>