---
title: 永远不要同时使用 .passive 和 .prevent
impact: HIGH
impactDescription: 冲突的修饰符导致 .prevent 被忽略并触发浏览器警告
type: gotcha
tags: [vue3, events, modifiers, scroll, touch, performance]
---

# 永远不要同时使用 .passive 和 .prevent

**影响等级：高** - `.passive` 修饰符告诉浏览器你不会调用 `preventDefault()`，而 `.prevent` 正是做这件事。一起使用它们会导致 `.prevent` 被忽略并触发浏览器控制台警告。这是一个逻辑矛盾，会导致事件处理失效。

## 任务清单

- [ ] 切勿在同一事件上组合 `.passive` 和 `.prevent`
- [ ] 对于你希望获得更好性能的 scroll/touch 事件使用 `.passive`
- [ ] 当你需要阻止浏览器默认操作时使用 `.prevent`
- [ ] 如果你需要条件性阻止，在 JavaScript 中处理，不使用 `.passive`

**错误示例：**
```html
<!-- 错误：冲突的修饰符 -->
<template>
  <div @scroll.passive.prevent="handleScroll">
    <!-- .prevent 将被忽略 -->
    <!-- 浏览器显示警告 -->
  </div>
</template>
```

```html
<!-- 错误：在触摸事件上 -->
<template>
  <div @touchstart.passive.prevent="handleTouch">
    <!-- 无法阻止默认 - passive 已经承诺不会 -->
  </div>
</template>
```

```html
<!-- 错误：在 wheel 事件上 -->
<template>
  <div @wheel.passive.prevent="handleWheel">
    <!-- 损坏：尽管有 .prevent 还是会滚动 -->
  </div>
</template>
```

**正确示例：**
```html
<!-- 正确：使用 .passive 提高性能（不需要阻止） -->
<template>
  <div @scroll.passive="handleScroll">
    <!-- 适合用于滚动追踪而不阻塞 -->
  </div>
</template>
```

```html
<!-- 正确：当你需要阻止默认行为时使用 .prevent -->
<template>
  <form @submit.prevent="handleSubmit">
    <!-- 正确阻止表单提交 -->
  </form>
</template>
```

```html
<!-- 正确：对于你需要阻止的触摸事件 -->
<template>
  <div @touchmove="handleTouchMove">
    <!-- 在 JS 中条件性地处理阻止 -->
  </div>
</template>

<script setup>
function handleTouchMove(event) {
  if (shouldPreventScroll.value) {
    event.preventDefault()
  }
  // ... 处理触摸
}
</script>
```

## 理解 .passive

```javascript
// .passive 告诉浏览器：
// "我承诺不会调用 preventDefault()"

// 这允许浏览器：
// 1. 立即开始滚动而不等待 JS
// 2. 提高滚动性能，尤其是在移动设备上
// 3. 减少卡顿和抖动

// 等价于：
element.addEventListener('scroll', handler, { passive: true })
```

## 何时使用 .passive

```html
<!-- .passive 的好用例 -->

<!-- 滚动追踪分析 -->
<div @scroll.passive="trackScrollPosition">

<!-- 触摸手势检测（不需要阻止） -->
<div @touchmove.passive="detectGesture">

<!-- Wheel 事件监控 -->
<div @wheel.passive="monitorWheel">
```

## 何时使用 .prevent（不使用 .passive）

```html
<!-- .prevent 的好用例 -->

<!-- 表单提交 -->
<form @submit.prevent="handleSubmit">

<!-- 带自定义导航的链接点击 -->
<a @click.prevent="navigate">

<!-- 阻止上下文菜单 -->
<div @contextmenu.prevent="showCustomMenu">
```

## 浏览器警告

当你组合 `.passive` 和 `.prevent` 时，浏览器控制台显示：
```
[Intervention] Unable to preventDefault inside passive event listener
due to target being treated as passive.
```

## 参考

- [Vue.js 事件处理 - 事件修饰符](https://vuejs.org/guide/essentials/event-handling.html#event-modifiers)
- [MDN - 使用被动监听器提高滚动性能](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#improving_scrolling_performance_with_passive_listeners)
