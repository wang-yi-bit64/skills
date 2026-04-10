---
title: 避免在可复用的过渡组件中使用 Scoped Styles
impact: MEDIUM
impactDescription: 过渡包装组件中的 scoped styles 不会应用到插槽内容，导致过渡动画静默失败
type: gotcha
tags: [vue3, transition, scoped-css, slot, reusable-component]
---

# 避免在可复用的过渡组件中使用 Scoped Styles

**影响级别: MEDIUM** - 创建可复用的过渡包装组件时，使用 `<style scoped>` 将阻止过渡 CSS 类应用到插槽内容。scoped styles 只影响组件模板中直接存在的元素，不影响通过插槽传入的内容。你的过渡动画会静默失败。

## 任务清单

- [ ] 在可复用的过渡组件中，使用不带 `scoped` 的 `<style>`
- [ ] 或者，使用独特的类名前缀以避免全局冲突
- [ ] 或者，对过渡类使用带有 `:global()` 的 CSS 模块
- [ ] 测试组件在不同上下文中使用时过渡是否正常工作

**有问题的代码：**
```vue
<!-- MyFadeTransition.vue -->
<template>
  <Transition name="my-fade">
    <slot />
  </Transition>
</template>

<!-- 错误: Scoped styles 不会应用到插槽内容! -->
<style scoped>
.my-fade-enter-active,
.my-fade-leave-active {
  transition: opacity 0.3s ease;
}

.my-fade-enter-from,
.my-fade-leave-to {
  opacity: 0;
}
</style>
```

```vue
<!-- 使用该过渡的父组件 -->
<template>
  <MyFadeTransition>
    <div v-if="show">这不会动画!</div>
  </MyFadeTransition>
</template>

<!--
<div> 是插槽内容，所以 Vue 应用 .my-fade-* 类
不会匹配 scoped CSS 选择器
-->
```

**正确的代码：**
```vue
<!-- MyFadeTransition.vue -->
<template>
  <Transition name="my-fade">
    <slot />
  </Transition>
</template>

<!-- 正确: 不带 scoped 的 styles 应用到任何元素 -->
<style>
.my-fade-enter-active,
.my-fade-leave-active {
  transition: opacity 0.3s ease;
}

.my-fade-enter-from,
.my-fade-leave-to {
  opacity: 0;
}
</style>
```

## 替代方案：使用独特的带前缀的类名

为避免全局样式冲突，使用独特的前缀：

```vue
<!-- FadeTransition.vue -->
<template>
  <Transition name="v-fade-transition">
    <slot />
  </Transition>
</template>

<style>
/* 独特的前缀减少冲突风险 */
.v-fade-transition-enter-active,
.v-fade-transition-leave-active {
  transition: opacity 0.3s ease;
}

.v-fade-transition-enter-from,
.v-fade-transition-leave-to {
  opacity: 0;
}
</style>
```

## 替代方案：使用带 :global() 的 CSS 模块

```vue
<!-- FadeTransition.vue -->
<template>
  <Transition name="fade">
    <slot />
  </Transition>
</template>

<style module>
/* 对过渡类使用 :global() */
::global(.fade-enter-active),
::global(.fade-leave-active) {
  transition: opacity 0.3s ease;
}

::global(.fade-enter-from),
::global(.fade-leave-to) {
  opacity: 0;
}
</style>
```

## 替代方案：自定义过渡类

使用自定义类 prop 来应用 scoped 类：

```vue
<!-- FadeTransition.vue -->
<template>
  <Transition
    :enter-active-class="$style.enterActive"
    :leave-active-class="$style.leaveActive"
    :enter-from-class="$style.enterFrom"
    :leave-to-class="$style.leaveTo"
  >
    <slot />
  </Transition>
</template>

<style module>
.enterActive,
.leaveActive {
  transition: opacity 0.3s ease;
}

.enterFrom,
.leaveTo {
  opacity: 0;
}
</style>
```

## 完整的可复用过渡组件示例

```vue
<!-- transitions/SlideTransition.vue -->
<template>
  <Transition
    name="slide"
    :mode="mode"
    :appear="appear"
    @before-enter="$emit('before-enter', $event)"
    @enter="$emit('enter', $event)"
    @after-enter="$emit('after-enter', $event)"
    @before-leave="$emit('before-leave', $event)"
    @leave="$emit('leave', $event)"
    @after-leave="$emit('after-leave', $event)"
  >
    <slot />
  </Transition>
</template>

<script setup>
defineProps({
  mode: {
    type: String,
    default: 'out-in',
    validator: (v) => ['out-in', 'in-out', ''].includes(v)
  },
  appear: {
    type: Boolean,
    default: false
  }
})

defineEmits([
  'before-enter', 'enter', 'after-enter',
  'before-leave', 'leave', 'after-leave'
])
</script>

<!-- 不带 scoped 以便样式应用到插槽内容 -->
<style>
.slide-enter-active,
.slide-leave-active {
  transition: transform 0.3s ease, opacity 0.3s ease;
}

.slide-enter-from {
  opacity: 0;
  transform: translateX(-20px);
}

.slide-leave-to {
  opacity: 0;
  transform: translateX(20px);
}
</style>
```

使用方式：
```vue
<template>
  <SlideTransition>
    <div v-if="show" class="content">
      这将正确动画!
    </div>
  </SlideTransition>
</template>
```

## 为什么会这样

Vue 的 scoped styles 通过向元素和选择器添加独特的数据属性（如 `data-v-7ba5bd90`）来工作：

```css
/* 你写的 */
.my-fade-enter-active { ... }

/* Vue 生成的 (scoped) */
.my-fade-enter-active[data-v-7ba5bd90] { ... }
```

插槽内容来自父组件，获得父组件的数据属性，而不是过渡组件的属性。所以选择器永远不会匹配。

## 参考资料
- [Vue.js 可复用过渡](https://vuejs.org/guide/built-ins/transition.html#reusable-transitions)
- [Vue.js Scoped CSS](https://vuejs.org/api/sfc-css-features.html#scoped-css)
