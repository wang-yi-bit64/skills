---
title: 始终通过 Props 传递 v-for 数据给组件
impact: MEDIUM
impactDescription: 组件有隔离的作用域 - v-for 迭代数据不会自动在子组件内部可用
type: gotcha
tags: [vue3, v-for, 组件, props, 列表渲染]
---

# 始终通过 Props 传递 v-for 数据给组件

**影响级别: MEDIUM** - Vue 组件设计上具有隔离的作用域。当使用 `v-for` 渲染组件时，迭代变量（例如 `item`）不会自动在子组件内部可用。你必须通过 props 显式传递数据。

这种隔离是有意的 - 它保持组件可复用且数据依赖显式。忘记传递 props 会导致 `undefined` 数据或关于缺少属性的错误。

## 任务清单

- [ ] 始终显式绑定迭代数据到组件 props
- [ ] 如果组件需要，同时传递 item 和 index
- [ ] 使用 v-for 渲染组件时始终包含唯一的 `:key`
- [ ] 在子组件中定义相应的 props 以接收数据

**错误：**
```html
<!-- 错误：组件无法访问 'todo' - 它不在作用域内 -->
<TodoItem v-for="todo in todos" :key="todo.id" />

<!-- 在 TodoItem.vue 内部：this.todo 或 todo 是 undefined！-->
```

```html
<!-- 错误：提供了 key 但没有传递数据 -->
<UserCard
  v-for="user in users"
  :key="user.id"
/>
<!-- UserCard 没有用户数据可显示 -->
```

**正确：**
```html
<!-- 正确：显式将 item 作为 prop 传递 -->
<TodoItem
  v-for="todo in todos"
  :key="todo.id"
  :todo="todo"
/>
```

```html
<!-- 正确：传递多个数据片段 -->
<UserCard
  v-for="(user, index) in users"
  :key="user.id"
  :user="user"
  :index="index"
  :is-first="index === 0"
/>
```

```vue
<!-- 子组件：UserCard.vue -->
<script setup>
defineProps({
  user: {
    type: Object,
    required: true
  },
  index: {
    type: Number,
    required: true
  },
  isFirst: {
    type: Boolean,
    default: false
  }
})
</script>

<template>
  <div class="user-card">
    <span>{{ index + 1 }}. {{ user.name }}</span>
    <span v-if="isFirst">(First User)</span>
  </div>
</template>
```

## 为什么需要显式 Props？

1. **清晰的数据流**：使依赖显式且可追踪
2. **可复用性**：组件在任何地方都可以工作，而不仅仅在特定的 v-for 循环内
3. **类型安全**：Props 可以用类型和必需检查进行验证
4. **可维护性**：更容易理解组件需要什么数据

## 参考

- [Vue.js 列表渲染 - v-for 与组件](https://vuejs.org/guide/essentials/list.html#v-for-with-a-component)
