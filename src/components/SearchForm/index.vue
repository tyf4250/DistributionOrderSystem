<template>
  <div class="search-form-container">
    <el-form
      ref="formRef"
      :model="formData"
      :inline="inline"
      :label-width="labelWidth"
      :size="size"
      v-show="showSearch"
      class="search-form"
    >
      <template v-for="item in formItems" :key="item.prop">
        <!-- 输入框 -->
        <el-form-item
          v-if="item.type === 'input' || !item.type"
          :label="item.label"
          :prop="item.prop"
          :rules="item.rules"
        >
          <el-input
            v-model="formData[item.prop]"
            :placeholder="item.placeholder || `请输入${item.label}`"
            :clearable="item.clearable !== false"
            :style="{ width: item.width || '240px' }"
            @keyup.enter="handleSearch"
          />
        </el-form-item>

        <!-- 下拉选择框 -->
        <el-form-item
          v-else-if="item.type === 'select'"
          :label="item.label"
          :prop="item.prop"
          :rules="item.rules"
        >
          <el-select
            v-model="formData[item.prop]"
            :placeholder="item.placeholder || `请选择${item.label}`"
            :clearable="item.clearable !== false"
            :style="{ width: item.width || '240px' }"
            :filterable="item.filterable"
          >
            <el-option
              v-for="option in item.options"
              :key="option.value"
              :label="option.label"
              :value="option.value"
            />
          </el-select>
        </el-form-item>

        <!-- 日期选择器 -->
        <el-form-item
          v-else-if="item.type === 'date'"
          :label="item.label"
          :prop="item.prop"
          :rules="item.rules"
        >
          <el-date-picker
            v-model="formData[item.prop]"
            :type="item.dateType || 'date'"
            :placeholder="item.placeholder || `请选择${item.label}`"
            :clearable="item.clearable !== false"
            :style="{ width: item.width || '240px' }"
            :value-format="item.valueFormat || 'YYYY-MM-DD'"
          />
        </el-form-item>

        <!-- 日期范围选择器 -->
        <el-form-item
          v-else-if="item.type === 'daterange'"
          :label="item.label"
          :prop="item.prop"
          :rules="item.rules"
          :style="{ width: item.width || '308px' }"
        >
          <el-date-picker
            v-model="formData[item.prop]"
            type="daterange"
            :range-separator="item.rangeSeparator || '-'"
            :start-placeholder="item.startPlaceholder || '开始日期'"
            :end-placeholder="item.endPlaceholder || '结束日期'"
            :clearable="item.clearable !== false"
            :value-format="item.valueFormat || 'YYYY-MM-DD'"
            :default-time="item.defaultTime || [new Date(2000, 1, 1, 0, 0, 0), new Date(2000, 1, 1, 23, 59, 59)]"
            style="width: 100%"
          />
        </el-form-item>

        <!-- 自定义插槽 -->
        <el-form-item
          v-else-if="item.type === 'slot'"
          :label="item.label"
          :prop="item.prop"
          :rules="item.rules"
        >
          <slot :name="item.slotName || item.prop" :formData="formData" />
        </el-form-item>
      </template>

      <!-- 操作按钮 -->
      <el-form-item>
        <el-button type="primary" icon="Search" @click="handleSearch">
          {{ searchText }}
        </el-button>
        <el-button icon="Refresh" @click="handleReset">
          {{ resetText }}
        </el-button>
        <el-button
          v-if="showCollapse"
          type="text"
          :icon="isCollapsed ? 'ArrowDown' : 'ArrowUp'"
          @click="toggleCollapse"
        >
          {{ isCollapsed ? '展开' : '收起' }}
        </el-button>
      </el-form-item>
    </el-form>
  </div>
</template>

<script setup>
import { ref, reactive, watch, computed, onMounted } from 'vue'

const props = defineProps({
  // 表单配置项
  formItems: {
    type: Array,
    required: true,
    default: () => []
  },
  // 是否显示搜索表单
  showSearch: {
    type: Boolean,
    default: true
  },
  // 是否行内显示
  inline: {
    type: Boolean,
    default: true
  },
  // 标签宽度
  labelWidth: {
    type: String,
    default: '68px'
  },
  // 组件尺寸
  size: {
    type: String,
    default: 'default'
  },
  // 搜索按钮文本
  searchText: {
    type: String,
    default: '搜索'
  },
  // 重置按钮文本
  resetText: {
    type: String,
    default: '重置'
  },
  // 是否显示折叠按钮
  showCollapse: {
    type: Boolean,
    default: false
  },
  // 默认折叠状态
  defaultCollapsed: {
    type: Boolean,
    default: true
  },
  // 初始表单数据
  initialData: {
    type: Object,
    default: () => ({})
  }
})

const emit = defineEmits(['search', 'reset', 'update:modelValue'])

// 表单引用
const formRef = ref()

// 表单数据
const formData = reactive({})

// 折叠状态
const isCollapsed = ref(props.defaultCollapsed)

// 初始化表单数据
const initFormData = () => {
  // 清空表单数据
  Object.keys(formData).forEach(key => {
    delete formData[key]
  })
  
  // 设置初始值
  props.formItems.forEach(item => {
    if (item.prop) {
      formData[item.prop] = props.initialData[item.prop] ?? (item.defaultValue !== undefined ? item.defaultValue : '')
    }
  })
}

// 搜索处理
const handleSearch = async () => {
  try {
    // 表单验证
    if (formRef.value) {
      const valid = await formRef.value.validate()
      if (!valid) return
    }
    
    // 过滤空值
    const searchParams = {}
    Object.keys(formData).forEach(key => {
      if (formData[key] !== '' && formData[key] !== null && formData[key] !== undefined) {
        searchParams[key] = formData[key]
      }
    })
    
    emit('search', searchParams)
  } catch (error) {
    // 验证失败，不执行搜索
    console.log('表单验证失败:', error)
  }
}

// 重置处理
const handleReset = () => {
  if (formRef.value) {
    formRef.value.resetFields()
  }
  initFormData()
  emit('reset')
}

// 切换折叠状态
const toggleCollapse = () => {
  isCollapsed.value = !isCollapsed.value
}

// 监听表单数据变化
watch(formData, (newVal) => {
  emit('update:modelValue', newVal)
}, { deep: true })

// 监听表单配置项变化
watch(() => props.formItems, () => {
  initFormData()
}, { immediate: true })

// 监听初始数据变化
watch(() => props.initialData, () => {
  initFormData()
}, { deep: true })

// 组件挂载时初始化
onMounted(() => {
  initFormData()
})

// 暴露方法给父组件
defineExpose({
  formRef,
  formData,
  handleSearch,
  handleReset,
  toggleCollapse
})
</script>

<style scoped>
.search-form-container {
  background: #fff;
  padding: 16px;
  margin-bottom: 16px;
  border-radius: 4px;
}

.search-form {
  margin-bottom: 0;
}

:deep(.el-form-item) {
  margin-bottom: 16px;
}

:deep(.el-form-item__label) {
  font-weight: normal;
}
</style>