---
title: Transition 组件最佳实践
impact: MEDIUM
impactDescription: Transition 为单个元素或组件设置动画；错误的结构或 key 阻止动画
type: best-practice
tags: [vue3, transition, animation, performance, keys]
---

# Transition 组件最佳实践

**影响级别：中等** - `<Transition>` 为单个元素或组件的进入/离开设置动画。它是切换 UI 状态、交换视图或一次为一个组件设置动画的理想选择。

## 任务清单

- 在 `<Transition>` 内包装单个元素或组件
- 在切换相同元素类型时提供 `key`
- 当需要顺序交换时使用 `mode="out-in"`
- 优先使用 `transform` 和 `opacity` 以获得平滑动画

## 为单个根元素使用 Transition

`<Transition>` 仅支持一个直接子元素。将多个节点包装在单个元素或组件中。

**错误：**
```vue
<template>
  <Transition name="fade">
    <h3>Title</h3>
    <p>Description</p>
  </Transition>
</template>
```

**正确：**
```vue
<template>
  <Transition name="fade">
    <div>
      <h3>Title</h3>
      <p>Description</p>
    </div>
  </Transition>
</template>
```

## 强制相同元素类型之间的过渡

当标签类型不更改时，Vue 重用相同的 DOM 元素。添加 `key` 以便 Vue 将其视为新元素并触发进入/离开。

**错误：**
```vue
<template>
  <Transition name="fade">
    <p v-if="isActive">Active</p>
    <p v-else>Inactive</p>
  </Transition>
</template>
```

**正确：**
```vue
<template>
  <Transition name="fade" mode="out-in">
    <p v-if="isActive" key="active">Active</p>
    <p v-else key="inactive">Inactive</p>
  </Transition>
</template>
```

## 使用 `mode` 避免交换期间重叠

交换组件或视图时，使用 `mode="out-in"` 防止两者同时可见。

**错误：**
```vue
<template>
  <Transition name="fade">
    <component :is="currentView" />
  </Transition>
</template>
```

**正确：**
```vue
<template>
  <Transition name="fade" mode="out-in">
    <component :is="currentView" :key="currentView" />
  </Transition>
</template>
```

## 为性能使用 `transform` 和 `opacity` 设置动画

避免触发布局的属性如 `height`、`margin` 或 `top`。使用 `transform` 和 `opacity` 以获得平滑的 GPU 友好过渡。

**错误：**
```css
.slide-enter-active,
.slide-leave-active {
  transition: height 0.3s ease;
}

.slide-enter-from,
.slide-leave-to {
  height: 0;
}
```

**正确：**
```css
.slide-enter-active,
.slide-leave-active {
  transition: transform 0.3s ease, opacity 0.3s ease;
}

.slide-enter-from {
  transform: translateX(-12px);
  opacity: 0;
}

.slide-leave-to {
  transform: translateX(12px);
  opacity: 0;
}
```
