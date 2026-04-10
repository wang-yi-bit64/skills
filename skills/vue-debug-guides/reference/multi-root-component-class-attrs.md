---
title: 多根组件的 Class 属性继承
impact: MEDIUM
impactDescription: 多根组件不会自动继承父组件的 class 和 style 属性
type: gotcha
tags: [vue3, components, fragments, multi-root, attrs, class, style]
---

# 多根组件的 Class 属性继承

## 规则

当 Vue 3 组件有多个根元素时，父组件的 class 和 style 绑定**不会**自动透传。你必须显式地将 `$attrs.class` 或 `$attrs.style` 绑定到目标元素。

## 为什么这很重要

- Vue 3 组件可以有多个根元素（片段）
- 与单根组件不同，多根组件没有自动属性透传
- 没有显式处理，从父组件传递的类和样式会被静默忽略
- Vue 会发出运行时警告，但样式/类 просто不会应用

## 错误示例

```vue
<!-- ChildComponent.vue - 错误：来自父组件的类不会应用 -->
<template>
  <header>头部</header>
  <main>内容</main>
  <footer>底部</footer>
</template>

<!-- 父组件使用 -->
<ChildComponent class="my-custom-class" />
<!-- 结果：my-custom-class 没有应用到任何元素 -->
```

## 正确示例

```vue
<!-- ChildComponent.vue - 正确：显式绑定 $attrs.class -->
<template>
  <header>头部</header>
  <main :class="$attrs.class" :style="$attrs.style">内容</main>
  <footer>底部</footer>
</template>

<!-- 或者将所有 attrs 绑定到一个元素 -->
<template>
  <header>头部</header>
  <main v-bind="$attrs">内容</main>
  <footer>底部</footer>
</template>
```

## 在 script setup 中访问 $attrs

```vue
<script setup>
import { useAttrs } from 'vue'
const attrs = useAttrs()
// attrs.class 和 attrs.style 可用
</script>

<template>
  <header>头部</header>
  <main :class="attrs.class">内容</main>
  <footer>底部</footer>
</template>
```

## 禁用自动继承

对于你想控制属性放置的单根组件：

```vue
<script>
export default {
  inheritAttrs: false
}
</script>

<script setup>
import { useAttrs } from 'vue'
const attrs = useAttrs()
</script>

<template>
  <div class="wrapper">
    <input v-bind="attrs" />
  </div>
</template>
```

## Vue 2 到 Vue 3 迁移注意事项

在 Vue 2 中，`$attrs` **不包括** `class` 和 `style`。在 Vue 3 中，`$attrs` 包含**所有**属性，包括 `class` 和 `style`。这是一个破坏性变更，影响你处理属性转发的方式。

## 参考

- [透传属性](https://vuejs.org/guide/components/attrs.html)
- [Vue 3 迁移指南 - $attrs 包含 class 和 style](https://v3-migration.vuejs.org/breaking-changes/attrs-includes-class-style)
