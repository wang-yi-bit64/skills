---
title: 始终在 v-for 循环中提供唯一键
impact: HIGH
impactDescription: 缺少或不正确的键会导致难以调试的 bug，特别是列表项有状态、组件或动画时
type: gotcha
tags: [vue3, v-for, 列表渲染, key, 状态, 组件]
---

# 始终在 v-for 循环中提供唯一键

**影响级别: HIGH** - 没有正确的键，Vue 无法在列表更改时跟踪元素身份。这会导致组件状态丢失、动画不正确、表单输入值在项之间跳跃，以及极难调试的 bug。

`key` 属性告诉 Vue 你的数据与它渲染的 DOM 元素的关系。当数据顺序更改时（通过排序、过滤、添加或删除），Vue 使用键来确定要更新、删除或创建什么。没有唯一键，Vue 会在原地重用 DOM 元素，这可能导致一个项的状态错误地出现在另一个项上。

## 任务清单

- [ ] 始终用唯一、稳定标识符（数据库 ID、UUID）提供 `:key`
- [ ] 永远不要使用数组索引作为键 - 添加/删除项时索引会移动
- [ ] 只使用原始值（字符串或数字）- 永远不要使用对象作为键
- [ ] 在 `<template v-for>` 上，将 key 放在 `<template>` 标签本身上（Vue 3 变更）
- [ ] 在 v-for 中使用组件时，键是必需的，不是可选的

**错误：**
```html
<!-- 错误：没有提供 key -->
<li v-for="item in items">{{ item.name }}</li>

<!-- 错误：使用数组索引作为 key - 列表更改时会移动 -->
<li v-for="(item, index) in items" :key="index">
  <input v-model="item.value" />
</li>

<!-- 错误：对象作为 key -->
<li v-for="item in items" :key="item">{{ item.name }}</li>

<!-- 错误（Vue 3）：key 在子元素上而不是 template 上 -->
<template v-for="item in items">
  <li :key="item.id">{{ item.name }}</li>
</template>
```

```javascript
// Bug 演示：使用索引作为 key
// 初始：['Alice', 'Bob', 'Charlie'] 在索引 [0, 1, 2]
// 删除 'Bob' 后：['Alice', 'Charlie'] 在索引 [0, 1]
// Charlie 现在有索引 1，所以 Vue 为 Charlie 重用 Bob 的 DOM/组件状态！
```

**正确：**
```html
<!-- 正确：用唯一标识符作为 key -->
<li v-for="item in items" :key="item.id">
  {{ item.name }}
</li>

<!-- 正确：配合组件使用 -->
<MyComponent
  v-for="item in items"
  :key="item.id"
  :item="item"
/>

<!-- 正确（Vue 3）：key 在 template 标签上 -->
<template v-for="item in items" :key="item.id">
  <li>{{ item.name }}</li>
  <span>{{ item.description }}</span>
</template>

<!-- 正确：带状态元素 -->
<div v-for="user in users" :key="user.id">
  <input v-model="user.email" />
  <select v-model="user.role">
    <option value="admin">Admin</option>
    <option value="user">User</option>
  </select>
</div>
```

## 何时键是关键的

当 v-for 循环包含以下内容时，键是绝对必需的：
- 有本地状态的组件
- 表单元素（`<input>`、`<select>`、`<textarea>`）
- 有初始化逻辑的元素（挂载/创建钩子）
- 动画或过渡
- 直接 DOM 操作

## 参考

- [Vue.js 列表渲染 - Key](https://vuejs.org/guide/essentials/list.html#maintaining-state-with-key)
- [Vue 3 迁移指南 - Template 上的 Key](https://v3-migration.vuejs.org/breaking-changes/key-attribute)
