---
title: 为嵌套过渡指定明确的时长
impact: MEDIUM
impactDescription: 具有不同时序的嵌套过渡可能在 Vue 仅检测到根元素过渡结束时提前结束
type: gotcha
tags: [vue3, transition, animation, duration, nested, timing]
---

# 为嵌套过渡指定明确的时长

**影响级别: MEDIUM** - 当过渡包含具有不同动画时序的嵌套子元素时，Vue 默认只监听**根**过渡元素上的第一个 `transitionend` 或 `animationend` 事件。这意味着如果内部元素有更长的或延迟的动画，当根元素的过渡完成时它们可能会被切断。

## 任务清单

- [ ] 识别你的过渡是否包含具有不同动画时长的嵌套元素
- [ ] 使用 `:duration` prop 指定 Vue 应等待的总时间
- [ ] 如果进入和离开时长远不同，考虑分别指定
- [ ] 测试动画以确保嵌套元素完全完成

**有问题的代码：**
```vue
<template>
  <!-- 错误: 内部元素有更长的动画会被切断 -->
  <Transition name="nested">
    <div v-if="show" class="outer">
      <div class="inner">Hello</div>
    </div>
  </Transition>
</template>

<style>
.nested-enter-active .outer,
.nested-leave-active .outer {
  transition: opacity 0.3s ease;
}

.nested-enter-active .inner,
.nested-leave-active .inner {
  /* 这个 0.5s 动画在 outer 完成时 0.3s 被切断! */
  transition: transform 0.5s ease 0.2s; /* 0.2s 延迟 + 0.5s = 0.7s 总计 */
}

.nested-enter-from .outer,
.nested-leave-to .outer {
  opacity: 0;
}

.nested-enter-from .inner,
.nested-leave-to .inner {
  transform: translateX(-30px);
}
</style>
```

**正确的代码：**
```vue
<template>
  <!-- 正确: 明确的时长确保所有嵌套动画完成 -->
  <Transition name="nested" :duration="700">
    <div v-if="show" class="outer">
      <div class="inner">Hello</div>
    </div>
  </Transition>
</template>

<style>
.nested-enter-active .outer,
.nested-leave-active .outer {
  transition: opacity 0.3s ease;
}

.nested-enter-active .inner,
.nested-leave-active .inner {
  /* 现在这个动画会完全完成 */
  transition: transform 0.5s ease 0.2s;
}

.nested-enter-from .outer,
.nested-leave-to .outer {
  opacity: 0;
}

.nested-enter-from .inner,
.nested-leave-to .inner {
  transform: translateX(-30px);
}
</style>
```

## 不同的进入和离开时长

```vue
<template>
  <!-- 正确: 分别指定进入和离开时长 -->
  <Transition
    name="complex"
    :duration="{ enter: 500, leave: 800 }"
  >
    <div v-if="show" class="container">
      <h1 class="title">标题</h1>
      <p class="content">带有交错动画的内容</p>
    </div>
  </Transition>
</template>

<style>
/* 进入: 标题先，然后内容 */
.complex-enter-active .title {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.complex-enter-active .content {
  transition: opacity 0.3s ease 0.2s, transform 0.3s ease 0.2s;
}

/* 离开: 内容先，然后标题（反向顺序）*/
.complex-leave-active .content {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.complex-leave-active .title {
  transition: opacity 0.5s ease 0.3s, transform 0.5s ease 0.3s;
}

.complex-enter-from .title,
.complex-enter-from .content,
.complex-leave-to .title,
.complex-leave-to .content {
  opacity: 0;
  transform: translateY(20px);
}
</style>
```

## 编排的交错动画

```vue
<template>
  <Transition name="stagger" :duration="800">
    <div v-if="show" class="card">
      <img class="card-image" src="..." />
      <h2 class="card-title">标题</h2>
      <p class="card-body">正文...</p>
      <button class="card-action">操作</button>
    </div>
  </Transition>
</template>

<style>
/* 交错的进入: 图片 -> 标题 -> 正文 -> 操作 */
.stagger-enter-active .card-image { transition: all 0.3s ease; }
.stagger-enter-active .card-title { transition: all 0.3s ease 0.1s; }
.stagger-enter-active .card-body { transition: all 0.3s ease 0.2s; }
.stagger-enter-active .card-action { transition: all 0.3s ease 0.3s; }
/* 总计: 0.3s 延迟 + 0.3s 动画 = 0.6s，但使用 800ms 以保持安全 */

.stagger-enter-from .card-image,
.stagger-enter-from .card-title,
.stagger-enter-from .card-body,
.stagger-enter-from .card-action {
  opacity: 0;
  transform: translateY(10px);
}
</style>
```

## 计算时长

使用此公式计算正确的时长：
```
duration = max(delay + animation_duration) for all nested elements
```

示例：
- 元素 A: 无延迟，300ms 时长 = 300ms 总计
- 元素 B: 100ms 延迟，300ms 时长 = 400ms 总计
- 元素 C: 200ms 延迟，500ms 时长 = 700ms 总计

**必需的 `:duration`**：700（或者稍微高一点以保持安全余量）

## 参考资料
- [Vue.js Transition - 嵌套过渡](https://vuejs.org/guide/built-ins/transition.html#nested-transitions-and-explicit-transition-durations)
