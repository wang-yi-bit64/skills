---
title: defineEmits 必须在 script setup 顶层使用
impact: HIGH
impactDescription: 在函数内使用 defineEmits 导致编译错误 - 宏必须在模块作用域
type: gotcha
tags: [vue3, defineEmits, script-setup, macros, composition-api]
---

# defineEmits 必须在 script setup 顶层使用

**影响级别：高** - `defineEmits()` 宏只能直接在 `<script setup>` 顶层使用。它不能放在函数、条件语句或任何其他嵌套作用域中。Vue 的编译器在编译期间将这些宏提升到模块作用域。

这适用于所有 Vue 宏：`defineProps`、`defineEmits`、`defineExpose`、`defineOptions` 和 `defineSlots`。

## 任务清单

- [ ] 将 `defineEmits()` 直接放在 `<script setup>` 中，而不是函数内
- [ ] 不要在条件或循环中包装宏调用
- [ ] 不要在宏参数中引用局部变量
- [ ] 存储 emit 函数并在组件中重用

## 问题

**错误 - 在函数内：**
```vue
<script setup>
function useEvents() {
  // 错误：defineEmits 不能在函数内使用
  const emit = defineEmits(['submit', 'cancel'])
  return emit
}

const emit = useEvents() // 这在编译时失败
</script>
```

**错误 - 在条件内：**
```vue
<script setup>
if (someCondition) {
  // 错误：不能在条件中使用 defineEmits
  const emit = defineEmits(['eventA'])
} else {
  const emit = defineEmits(['eventB'])
}
</script>
```

**错误 - 引用局部变量：**
```vue
<script setup>
const eventNames = ['submit', 'cancel']

// 错误：不能引用局部变量
const emit = defineEmits(eventNames)
</script>
```

## 正确用法

**正确 - 顶层声明：**
```vue
<script setup>
// 正确：defineEmits 在 script setup 顶层
const emit = defineEmits(['submit', 'cancel', 'update'])

function handleSubmit() {
  emit('submit', data)
}

function handleCancel() {
  emit('cancel')
}
</script>
```

**正确 - 带 TypeScript 类型：**
```vue
<script setup lang="ts">
// 正确：顶层基于类型的声明
const emit = defineEmits<{
  submit: [data: FormData]
  cancel: []
  'update:modelValue': [value: string]
}>()

function handleSubmit(data: FormData) {
  emit('submit', data)
}
</script>
```

**正确 - 使用常量数组（编译时常量）：**
```vue
<script setup>
// 正确：字面量数组没问题
const emit = defineEmits(['submit', 'cancel'])
</script>
```

## 为什么存在此限制

Vue 的编译器在编译时而不是运行时处理 `<script setup>` 宏。参数必须可静态分析，以便 Vue 可以：

1. 生成正确的组件选项
2. 提供 TypeScript 类型推断
3. 启用事件自动完成的 IDE 支持
4. 验证发出的事件

因为宏在编译期间被从 `<script setup>` 提升，它无法访问只在运行时存在的内容。

## 在组合式函数中使用 emit

如果你想在组合式函数中共享 emit 逻辑，将 emit 函数作为参数传递：

**正确 - 将 emit 传递给组合式函数：**
```vue
<script setup>
const emit = defineEmits(['submit', 'cancel', 'validate'])

// 将 emit 传递给组合式函数
const { handleSubmit, handleCancel } = useFormEvents(emit)
</script>
```

```js
// composables/useFormEvents.js
export function useFormEvents(emit) {
  function handleSubmit(data) {
    emit('submit', data)
  }

  function handleCancel() {
    emit('cancel')
  }

  return { handleSubmit, handleCancel }
}
```

## ESLint 规则

`eslint-plugin-vue` 提供 `vue/valid-define-emits` 规则来捕获这些错误：

```js
// eslint.config.js
export default [
  {
    rules: {
      'vue/valid-define-emits': 'error'
    }
  }
]
```

此规则报告：
- `defineEmits` 在函数内使用
- `defineEmits` 引用局部变量
- 同一组件中多个 `defineEmits` 调用
- 在 `<script setup>` 外使用 `defineEmits`

## 参考资料
- [Vue.js SFC script setup](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits)
- [ESLint vue/valid-define-emits](https://eslint.vuejs.org/rules/valid-define-emits)
