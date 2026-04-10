---
title: 不能混合使用 defineEmits 的运行时和类型声明
impact: HIGH
impactDescription: 在 defineEmits 中同时使用数组/对象语法和 TypeScript 泛型导致编译错误
type: gotcha
tags: [vue3, defineEmits, typescript, compilation-error, script-setup]
---

# 不能混合使用 defineEmits 的运行时和类型声明

**影响级别：高** - `defineEmits` 支持两种声明风格：运行时（数组/对象语法）和基于类型（TypeScript 泛型）。你不能同时使用两者。尝试这样做会导致编译时错误。

这是在学习 Vue 3 + TypeScript 时的常见错误。

## 任务清单

- [ ] 选择一种声明风格：运行时或基于类型
- [ ] 对于 TypeScript 项目，优先使用基于类型的声明
- [ ] 对于 JavaScript 项目，使用运行时（数组/对象）声明
- [ ] 使用泛型类型参数时永远不要传递参数

## 问题

**错误 - 混合两种风格：**
```vue
<script setup lang="ts">
// 错误：不能同时使用类型参数和运行时参数
const emit = defineEmits<{
  submit: [data: FormData]
}>(['submit'])  // 这个数组参数导致错误！
</script>
```

**编译器错误：**
```
defineEmits() cannot accept both type and non-type arguments at the same time.
Use one or the other.
```

**同样错误：**
```vue
<script setup lang="ts">
// 错误：对象语法同样有问题
const emit = defineEmits<{
  submit: [data: FormData]
}>({
  submit: (data) => !!data
})
</script>
```

## 正确：基于类型的声明（TypeScript）

```vue
<script setup lang="ts">
// 正确：只有类型参数，没有运行时参数
const emit = defineEmits<{
  submit: [data: FormData]
  cancel: []
  'update:modelValue': [value: string]
}>()

emit('submit', formData)  // TypeScript 验证这个
emit('cancel')
emit('unknown')  // TypeScript 错误：未知事件
</script>
```

**替代调用签名语法：**
```vue
<script setup lang="ts">
const emit = defineEmits<{
  (e: 'submit', data: FormData): void
  (e: 'cancel'): void
  (e: 'update:modelValue', value: string): void
}>()
</script>
```

## 正确：运行时声明（JavaScript 或简单情况）

**数组语法：**
```vue
<script setup>
// 正确：只有运行时数组，没有类型参数
const emit = defineEmits(['submit', 'cancel', 'update:modelValue'])

emit('submit', formData)
emit('cancel')
</script>
```

**带验证的对象语法：**
```vue
<script setup>
// 正确：运行时对象用于验证
const emit = defineEmits({
  submit: (data) => {
    if (!data?.email) {
      console.warn('Missing email')
      return false
    }
    return true
  },
  cancel: null  // 无验证
})
</script>
```

## 为基于类型的 Emits 添加验证

如果你想要 TypeScript 类型和运行时验证，分别定义验证器：

```vue
<script setup lang="ts">
interface FormData {
  email: string
  message: string
}

// 基于类型的声明用于 TypeScript
const emit = defineEmits<{
  submit: [data: FormData]
}>()

// 单独的验证函数
function emitSubmit(data: FormData) {
  if (!data.email.includes('@')) {
    console.warn('Invalid email format')
    return
  }
  emit('submit', data)
}
</script>

<template>
  <button @click="emitSubmit(formData)">Submit</button>
</template>
```

## 风格选择

| 风格 | 使用场景 | 好处 |
|------|----------|------|
| 基于类型 | TypeScript 项目 | 编译时检查、IDE 支持 |
| 数组 | JavaScript，简单事件 | 简单，不需要类型 |
| 对象 | 需要运行时验证 | 在运行时验证负载 |

**建议：** 在 TypeScript 项目中，使用基于类型的声明。它提供最佳开发体验，自动完成和类型检查。

## 同样适用于 defineProps

此限制也适用于 `defineProps`：

```vue
<script setup lang="ts">
// 错误：不能混合
const props = defineProps<{ name: string }>({ name: String })

// 正确：只有基于类型的
const props = defineProps<{ name: string }>()

// 正确：只有运行时的
const props = defineProps({ name: String })
</script>
```

## 参考资料
- [Vue.js SFC script setup - defineEmits](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits)
- [Vue.js TypeScript 与组合式 API](https://vuejs.org/guide/typescript/composition-api.html#typing-component-emits)
