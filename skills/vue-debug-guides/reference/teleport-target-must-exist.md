---
title: Teleport 目标必须在挂载前存在
impact: HIGH
impactDescription: 如果目标元素在组件挂载时不存在，Teleport 将静默失败或抛出错误
type: gotcha
tags: [vue3, teleport, 模态框, dom, 生命周期]
---

# Teleport 目标必须在挂载前存在

**影响级别: HIGH** - `<Teleport>` 组件挂载时，teleport 的 `to` 目标必须已存在于 DOM 中。如果目标不存在，Vue 会抛出错误，teleport 的内容将不会渲染。

这在使用模态框、工具提示或其他 teleport UI 元素时是 bug 的常见来源，特别是针对 Vue 渲染的元素时。

## 任务清单

- [ ] 确保在 `<Teleport>` 挂载之前 teleport 目标存在于 DOM 中
- [ ] 将 teleport 容器（例如 `#modals`、`#tooltips`）放在 Vue 应用外部的 `index.html` 中
- [ ] 如果目标是 Vue 渲染的元素，确保它们在 Teleport 之前挂载
- [ ] 当目标是同一组件树中稍后渲染时，使用 Vue 3.5+ 的 `defer` 属性

**错误：**
```vue
<template>
  <!-- 错误：当 Teleport 挂载时目标还不存在 -->
  <Teleport to="#modal-container">
    <div class="modal">Modal content</div>
  </Teleport>

  <!-- 目标在 Teleport 之后定义 -->
  <div id="modal-container"></div>
</template>
```

**正确 - 方案 1：index.html 中的外部容器：**
```html
<!-- index.html -->
<body>
  <div id="app"></div>
  <!-- 容器在 Vue 应用挂载前存在 -->
  <div id="modals"></div>
  <div id="tooltips"></div>
</body>
```

```vue
<template>
  <!-- 安全：#modals 在任何 Vue 组件挂载前存在 -->
  <Teleport to="#modals">
    <div v-if="showModal" class="modal">Modal content</div>
  </Teleport>
</template>
```

**正确 - 方案 2：Teleport 到 body：**
```vue
<template>
  <!-- 安全：body 始终存在 -->
  <Teleport to="body">
    <div v-if="showModal" class="modal">Modal content</div>
  </Teleport>
</template>
```

**正确 - 方案 3：Vue 3.5+ defer 属性：**
```vue
<template>
  <!-- 在 Vue 3.5+ 中可用：defer 在其他部分挂载后解析目标 -->
  <Teleport defer to="#late-container">
    <div class="modal">Modal content</div>
  </Teleport>

  <!-- 目标在模板中稍后渲染 -->
  <div id="late-container"></div>
</template>
```

## defer 属性限制（Vue 3.5+）

`defer` 属性只等待同一挂载/更新 tick 中渲染的元素：

```vue
<template>
  <!-- 错误：如果目标异步挂载，defer 不会帮助 -->
  <Teleport defer to="#async-container">
    <div>Content</div>
  </Teleport>

  <!-- 如果这个组件异步加载，defer 不会生效 -->
  <Suspense>
    <AsyncComponent />  <!-- 包含 #async-container -->
  </Suspense>
</template>
```

## 常见模式

### 推荐：集中式 Teleport 容器
```html
<!-- index.html -->
<body>
  <div id="app"></div>

  <!-- Teleport 目标在 Vue 应用外部 -->
  <div id="modals" aria-live="polite"></div>
  <div id="notifications" aria-live="assertive"></div>
  <div id="tooltips"></div>
</body>
```

## 参考

- [Vue.js Teleport - 与 Vue 渲染目标一起使用](https://vuejs.org/guide/built-ins/teleport.html#using-with-vue-rendered-targets)
- [Vue.js Teleport - 延迟 Teleport](https://vuejs.org/guide/built-ins/teleport.html#deferred-teleport)
