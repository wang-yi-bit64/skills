---
title: Vue 3 中 TransitionGroup 不再渲染默认包装元素
impact: MEDIUM
impactDescription: 从 Vue 2 迁移到 Vue 3 可能破坏依赖默认 span 包装的布局
type: gotcha
tags: [vue3, transition-group, migration, vue2, breaking-change, wrapper-element]
---

# Vue 3 中 TransitionGroup 不再渲染默认包装元素

**影响级别: MEDIUM** - 在 Vue 2 中，`<transition-group>` 始终渲染一个包装元素（默认为 `<span>`），但在 Vue 3 中，由于 fragment 支持，默认不渲染包装元素。这个破坏性变更在从 Vue 2 迁移时可能导致布局问题和样式破坏。

如果代码依赖包装元素进行样式或布局，你必须在 Vue 3 中显式指定 `tag` prop。

## 任务清单

- [ ] 从 Vue 2 迁移时，为所有 `<TransitionGroup>` 组件添加显式的 `tag` prop
- [ ] 检查针对包装元素的 CSS 选择器
- [ ] 更新期望包装元素的父组件样式
- [ ] 考虑在 Vue 3 中是否实际需要包装元素

**Vue 2 行为（默认包装元素）：**
```vue
<template>
  <transition-group name="list">
    <div v-for="item in items" :key="item.id">{{ item }}</div>
  </transition-group>
</template>

<!-- 渲染为: -->
<span>  <!-- Vue 2 中的默认包装 -->
  <div>Item 1</div>
  <div>Item 2</div>
</span>
```

**Vue 3 行为（默认无包装）：**
```vue
<template>
  <TransitionGroup name="list">
    <div v-for="item in items" :key="item.id">{{ item }}</div>
  </TransitionGroup>
</template>

<!-- 渲染为 (fragment): -->
<div>Item 1</div>
<div>Item 2</div>
<!-- 没有包装元素! -->
```

**Vue 3 - 显式指定包装器：**
```vue
<template>
  <!-- 使用 tag prop 指定包装元素 -->
  <TransitionGroup name="list" tag="ul">
    <li v-for="item in items" :key="item.id">{{ item }}</li>
  </TransitionGroup>
</template>

<!-- 渲染为: -->
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>
```

## 迁移场景

### 依赖于包装器的布局

**在 Vue 3 中会破坏的 Vue 2 代码：**
```vue
<template>
  <transition-group class="grid-container" name="list">
    <div v-for="item in items" :key="item.id">{{ item }}</div>
  </transition-group>
</template>

<style>
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
</style>
```

在 Vue 3 中，class 不会被应用到任何元素，因为没有包装元素。

**为 Vue 3 修复：**
```vue
<template>
  <TransitionGroup class="grid-container" name="list" tag="div">
    <div v-for="item in items" :key="item.id">{{ item }}</div>
  </TransitionGroup>
</template>
```

### 语义 HTML 列表

**Vue 2:**
```vue
<transition-group tag="ul" name="list">
  <li v-for="item in items" :key="item.id">{{ item }}</li>
</transition-group>
```

**Vue 3（相同的语法，但现在 tag 更重要）：**
```vue
<TransitionGroup tag="ul" name="list">
  <li v-for="item in items" :key="item.id">{{ item }}</li>
</TransitionGroup>
```

### 何时不需要包装器

Vue 3 的 fragment 支持意味着你可能根本不需要包装器：

```vue
<template>
  <div class="parent-with-styles">
    <!-- 如果父元素处理布局，则不需要 tag -->
    <TransitionGroup name="fade">
      <span v-for="item in items" :key="item.id">{{ item }}</span>
    </TransitionGroup>
  </div>
</template>

<style>
.parent-with-styles {
  display: flex;
  gap: 8px;
}
</style>
```

## DOM 模板语法

使用 DOM 模板（非 SFC）时，记得使用 kebab-case：

```html
<!-- DOM 模板 -->
<transition-group tag="ul" name="list">
  <li v-for="item in items" :key="item.id">{{ item }}</li>
</transition-group>

<!-- 不要使用 -->
<TransitionGroup tag="ul" name="list">  <!-- 在 DOM 模板中不起作用 -->
```

## 参考资料
- [Vue 3 迁移指南 - TransitionGroup 根元素](https://v3-migration.vuejs.org/breaking-changes/transition-group.html)
- [Vue.js TransitionGroup](https://vuejs.org/guide/built-ins/transition-group.html)
