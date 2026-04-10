---
title: 作用域 CSS 无法直接为插槽内容添加样式
impact: HIGH
impactDescription: 插槽内容接收父组件的作用域，而不是子组件的作用域，导致样式意外失效
type: gotcha
tags: [vue3, sfc, 作用域css, 插槽, 深度选择器]
---

# 作用域 CSS 无法直接为插槽内容添加样式

**影响级别: HIGH** - 当父组件通过插槽传递内容时，该内容接收父组件的作用域样式属性，而不是子组件的。这意味着子组件无法使用常规作用域 CSS 为插槽内容添加样式。

## 任务清单

- [ ] 在包装组件中使用 `:deep()` 选择器为插槽内容添加样式
- [ ] 或者，使用 `:slotted()` 伪选择器来定位插槽元素
- [ ] 对于复杂的插槽样式，考虑使用 CSS 模块或非作用域样式
- [ ] 当存在样式假设时，记录预期的插槽内容结构

**有问题的代码：**
```vue
<!-- Card.vue（子组件） -->
<template>
  <div class="card">
    <div class="card-body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.card-body {
  padding: 1rem;
}

/* 错误：不会应用到插槽内容！ */
.card-body h2 {
  color: #333;
  margin-bottom: 0.5rem;
}

.card-body p {
  color: #666;
}
</style>
```

```vue
<!-- Parent.vue -->
<template>
  <Card>
    <!-- 这些 h2 和 p 不会被 Card 的作用域 CSS 样式化 -->
    <h2>Card Title</h2>
    <p>Card description text.</p>
  </Card>
</template>
```

**正确的代码：**
```vue
<!-- Card.vue - 使用 :slotted() -->
<template>
  <div class="card">
    <div class="card-body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.card-body {
  padding: 1rem;
}

/* 正确：:slotted() 定位插槽内容 */
::slotted(h2) {
  color: #333;
  margin-bottom: 0.5rem;
}

::slotted(p) {
  color: #666;
}
</style>
```

## 使用 :deep() 替代方案

```vue
<!-- Card.vue - 使用 :deep() -->
<style scoped>
.card-body {
  padding: 1rem;
}

/* :deep() 同样适用于插槽内容 */
.card-body :deep(h2) {
  color: #333;
}

.card-body :deep(p) {
  color: #666;
}
</style>
```

## 为什么会出现这种情况

插槽内容在父组件的作用域中编译：

```vue
<!-- 父模板编译为：-->
<Card>
  <h2 data-v-parent123>Card Title</h2>
  <p data-v-parent123>Card description</p>
</Card>

<!-- Card 模板编译为：-->
<div class="card" data-v-card456>
  <div class="card-body" data-v-card456>
    <slot />  <!-- 内容插入时没有 data-v-card456 -->
  </div>
</div>
```

`<h2>` 有 `data-v-parent123`，但 Card 的作用域 CSS 期望 `data-v-card456`。

## :slotted() 与 :deep() 用于插槽的比较

两者都可以使用，但有细微差别：

```vue
<style scoped>
/* :slotted() - 专门用于插槽内容 */
/* 只定位直接的插槽元素 */
::slotted(h2) {
  color: blue;
}

/* :deep() - 更通用的深度选择器 */
/* 可以定位插槽内容中的嵌套元素 */
.card-body :deep(h2) {
  color: blue;
}

/* 对于插槽内容中的嵌套元素，必须使用 :deep() */
::slotted(.wrapper h2) { }  /* 嵌套的 h2 不生效 */
.card-body :deep(.wrapper h2) { }  /* 嵌套的可以 */
</style>
```

## 与命名插槽结合使用

```vue
<template>
  <div class="card">
    <header class="card-header">
      <slot name="header" />
    </header>
    <div class="card-body">
      <slot />
    </div>
    <footer class="card-footer">
      <slot name="footer" />
    </footer>
  </div>
</template>

<style scoped>
/* 为特定插槽内容添加样式 */
.card-header :slotted(h1),
.card-header :slotted(h2) {
  margin: 0;
  font-size: 1.25rem;
}

.card-body :slotted(p) {
  margin-bottom: 1rem;
}

.card-footer :slotted(button) {
  margin-right: 0.5rem;
}
</style>
```

## 性能提示：使用类

元素选择器与 `:slotted()` 一起使用可能会较慢：

```vue
<style scoped>
/* 较慢：元素选择器 */
::slotted(p) {
  color: gray;
}

/* 较快：类选择器 */
::slotted(.card-text) {
  color: gray;
}
</style>
```

## 何时使用非作用域样式

对于复杂的插槽样式，非作用域样式可能更清晰：

```vue
<template>
  <article class="article-card">
    <slot />
  </article>
</template>

<style>
/* 使用唯一前缀的非作用域样式来处理复杂内容 */
.article-card h1,
.article-card h2,
.article-card h3 {
  font-family: Georgia, serif;
  line-height: 1.2;
}

.article-card p {
  line-height: 1.6;
}

.article-card img {
  max-width: 100%;
}

.article-card blockquote {
  border-left: 3px solid #ccc;
  padding-left: 1rem;
}
</style>
```

## 参考

- [Vue.js 作用域 CSS - 插槽选择器](https://vuejs.org/api/sfc-css-features.html#slotted-selectors)
- [Vue.js 深度选择器](https://vuejs.org/api/sfc-css-features.html#deep-selectors)
