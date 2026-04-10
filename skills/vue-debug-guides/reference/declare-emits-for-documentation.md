---
title: 始终声明 Emits 以便文档记录和验证
impact: MEDIUM
impactDescription: 未声明的 emits 导致警告，破坏 TypeScript 类型推断，并阻止事件验证
type: best-practice
tags: [vue3, emits, defineEmits, component-events, typescript, documentation]
---

# 始终声明 Emits 以便文档记录和验证

**影响级别：中等** - 用 `defineEmits()` 或 `emits` 选项声明发出的事件在技术上是可选的，但强烈建议使用。没有声明，Vue 显示运行时警告，TypeScript 无法推断事件类型，你失去验证事件负载的能力。

声明的 emits 也作为自我文档，使组件可以发出哪些事件立即清晰。

## 任务清单

- [ ] 在 `<script setup>` 中使用 `defineEmits()` 声明所有事件
- [ ] 不使用 `<script setup>` 时使用 `emits` 选项
- [ ] 为事件负载添加 TypeScript 类型
- [ ] 考虑为复杂负载添加验证函数
- [ ] 记录每个事件的用途

## 警告

当你发出而未声明时：

```vue
<script setup>
// 没有 defineEmits 声明
function handleClick() {
  emit('select', item) // Vue 在开发模式警告
}
</script>
```

Vue 警告：
```
[Vue warn]: Component emitted event "select" but it is neither declared
in the emits option nor as an "onSelect" prop.
```

## 基本声明

**正确 - 数组语法：**
```vue
<script setup>
const emit = defineEmits(['submit', 'cancel', 'update'])

function handleSubmit() {
  emit('submit', formData)
}

function handleCancel() {
  emit('cancel')
}
</script>
```

**正确 - 选项式 API：**
```js
export default {
  emits: ['submit', 'cancel', 'update'],

  methods: {
    handleSubmit() {
      this.$emit('submit', this.formData)
    }
  }
}
```

## TypeScript 类型化 Emits

**正确 - 基于类型的声明（TypeScript 推荐）：**
```vue
<script setup lang="ts">
interface User {
  id: number
  name: string
}

const emit = defineEmits<{
  submit: [data: FormData]
  cancel: []
  'update:modelValue': [value: string]
  select: [user: User, index: number]
}>()

// 现在 TypeScript 强制正确的负载
emit('submit', formData) // OK
emit('submit') // 错误：期望 1 个参数
emit('select', user) // 错误：期望 2 个参数
emit('unknown') // 错误：未知事件
</script>
```

**替代语法（Vue 3.3+）：**
```vue
<script setup lang="ts">
const emit = defineEmits<{
  (e: 'submit', data: FormData): void
  (e: 'cancel'): void
  (e: 'update:modelValue', value: string): void
}>()
</script>
```

## 事件验证

你可以在运行时验证事件负载：

**正确 - 验证函数：**
```vue
<script setup>
const emit = defineEmits({
  // 无验证，只有声明
  cancel: null,

  // 验证负载
  submit: (payload) => {
    if (!payload.email) {
      console.warn('Submit event requires email')
      return false
    }
    return true
  },

  // 带类型检查的验证
  click: (id) => typeof id === 'number'
})
</script>
```

从验证器返回 `false` 会记录控制台警告，但不会阻止事件被发出。

## 声明 Emits 的好处

### 1. 透传属性分离

没有声明，原生事件监听器会透传到根元素：

```vue
<!-- ParentComponent.vue -->
<ChildComponent @click="handleClick" />
```

```vue
<!-- ChildComponent.vue - 没有 emits 声明 -->
<template>
  <!-- 原生点击监听器透传到按钮 -->
  <button>Click me</button>
</template>
```

有声明，Vue 知道它是组件事件：

```vue
<script setup>
// 现在 Vue 知道 'click' 是组件事件，不是原生的
const emit = defineEmits(['click'])
</script>
```

### 2. 自我文档

```vue
<script setup>
// 清晰的契约：此组件发出这些事件
const emit = defineEmits<{
  'row-click': [row: TableRow]
  'row-select': [row: TableRow, selected: boolean]
  'page-change': [page: number]
  'sort-change': [column: string, direction: 'asc' | 'desc']
}>()
</script>
```

### 3. IDE 支持

有声明，你的 IDE 可以：
- 使用组件时自动完成事件名称
- 显示事件负载类型
- 警告事件名称中的拼写错误
- 导航到事件定义

## 模板中 $emit vs 脚本中 emit

```vue
<script setup>
// $emit 在模板中可用，但是...
// 在 <script setup> 中需要 emit()
const emit = defineEmits(['submit'])

function handleSubmit() {
  // $emit 在这里不工作 - 使用 emit()
  emit('submit', data)
}
</script>

<template>
  <!-- $emit 在模板中工作 -->
  <button @click="$emit('submit', data)">Submit</button>

  <!-- 或者使用声明的 emit 函数 -->
  <button @click="emit('submit', data)">Submit</button>
</template>
```

## 参考资料
- [Vue.js 组件事件 - 声明发出的事件](https://vuejs.org/guide/components/events.html#declaring-emitted-events)
- [Vue.js 组件事件 - 事件验证](https://vuejs.org/guide/components/events.html#events-validation)
- [Vue 3 迁移 - emits 选项](https://v3-migration.vuejs.org/breaking-changes/emits-option)
