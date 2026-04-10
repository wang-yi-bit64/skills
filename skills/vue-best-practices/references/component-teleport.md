---
title: Teleport 组件最佳实践
impact: MEDIUM
impactDescription: Teleport 在组件的 DOM 位置之外渲染内容，这对于覆盖层至关重要但会影响样式和布局
type: best-practice
tags: [vue3, teleport, modal, overlay, positioning, responsive]
---

# Teleport 组件最佳实践

**影响级别：中等** - `<Teleport>` 在 DOM 的不同位置渲染组件模板的一部分，同时保持 Vue 组件层次结构。为覆盖层（模态框、toasts、工具提示）或任何必须逃离堆叠上下文、overflow 或固定定位约束的 UI 使用它。

## 任务清单

- 将覆盖层传送到 `body` 或应用根外部的专用容器
- 为相似的 UI 保持共享目标（`#modals`、`#notifications`），并使用顺序或 z-index 控制层叠
- 为应该在小屏幕上内联渲染的响应式布局使用 `:disabled`
- 记住 props、emits 和 provide/inject 仍然通过 teleport 工作
- 避免依赖父堆叠上下文或 teleported UI 的 transforms

## 将覆盖层从变换容器中传送出来

当祖先有 `transform`、`filter` 或 `perspective` 时，固定定位覆盖层可能表现得像本地定位。Teleport 逃离该上下文。

**错误：**
```vue
<template>
  <div class="animated-container">
    <button @click="open = true">Open</button>

    <!-- 损坏：固定定位被限制在变换的父元素内 -->
    <div v-if="open" class="modal">Modal</div>
  </div>
</template>

<style>
.animated-container {
  transform: translateZ(0);
}

.modal {
  position: fixed;
  inset: 0;
  z-index: 9999;
}
</style>
```

**正确：**
```vue
<template>
  <div class="animated-container">
    <button @click="open = true">Open</button>

    <Teleport to="body">
      <div v-if="open" class="modal">Modal</div>
    </Teleport>
  </div>
</template>
```

## 使用 `disabled` 进行响应式布局

使用 `:disabled` 在移动端内联渲染，在较大屏幕上传送：

```vue
<script setup>
import { useMediaQuery } from '@vueuse/core'

const isMobile = useMediaQuery('(max-width: 768px)')
</script>

<template>
  <Teleport to="body" :disabled="isMobile">
    <nav class="sidebar">Navigation</nav>
  </Teleport>
</template>
```

## 逻辑层次结构被保留

Teleport 更改 DOM 位置，而非 Vue 组件树。Props、emits、slots 和 provide/inject 仍然工作：

```vue
<template>
  <Teleport to="body">
    <ChildPanel :message="message" @close="open = false" />
  </Teleport>
</template>
```

## 多个 Teleport 到同一目标

Teleport 到同一目标按声明顺序追加：

```vue
<template>
  <Teleport to="#notifications">
    <div>First</div>
  </Teleport>

  <Teleport to="#notifications">
    <div>Second</div>
  </Teleport>
</template>
```

使用共享容器保持堆叠可预测，仅在需要显式层叠时应用 z-index。
