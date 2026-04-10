---
title: 谨慎处理 Teleport SSR 水合
impact: HIGH
impactDescription: Teleport 内容在 SSR/SSG 应用程序中导致水合不匹配
type: gotcha
tags: [vue3, teleport, ssr, nuxt, 水合]
---

# 谨慎处理 Teleport SSR 水合

**影响级别: HIGH** - Teleport 在 SSR 期间需要特殊处理。Teleport 的内容不是服务器渲染的 HTML 字符串的一部分，会导致水合不匹配，可能破坏应用程序或导致内容消失。

这对于 Nuxt、Quasar SSR 和自定义 Vue SSR 设置来说是关键问题。

## 任务清单

- [ ] 将 Teleport 包装在 `<ClientOnly>` 组件中（Nuxt）以实现仅客户端渲染
- [ ] 对于非 Nuxt SSR，使用基于挂载状态的条件渲染
- [ ] 在 Vue 3.5+ 中有意的不匹配时使用 `data-allow-mismatch` 属性
- [ ] 彻底测试 SSR 应用程序的水合问题

**问题 - SSR 水合不匹配：**
```vue
<template>
  <!-- 服务器对 Teleport 内容不渲染任何内容 -->
  <!-- 客户端期望 Teleport 内容在 #modals 处 -->
  <!-- = 水合不匹配 -->
  <Teleport to="#modals">
    <div v-if="showModal" class="modal">
      Modal content
    </div>
  </Teleport>
</template>
```

常见错误消息：
```
[Vue warn]: Hydration children mismatch in <div>:
server rendered element contains fewer child nodes than client vdom.
```

**解决方案 1：Nuxt ClientOnly：**
```vue
<template>
  <button @click="showModal = true">Open Modal</button>

  <!-- 仅在客户端渲染，避免 SSR -->
  <ClientOnly>
    <Teleport to="body">
      <div v-if="showModal" class="modal">
        Modal content
      </div>
    </Teleport>
  </ClientOnly>
</template>
```

**解决方案 2：手动客户端检测：**
```vue
<template>
  <button @click="showModal = true">Open Modal</button>

  <!-- 仅在组件挂载到客户端后渲染 -->
  <Teleport v-if="isMounted" to="body">
    <div v-if="showModal" class="modal">
      Modal content
    </div>
  </Teleport>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const showModal = ref(false)
const isMounted = ref(false)

onMounted(() => {
  isMounted.value = true
})
</script>
```

**解决方案 3：Vue 3.5+ data-allow-mismatch：**
```vue
<template>
  <!-- 抑制有意不匹配的水合警告 -->
  <div data-allow-mismatch>
    <Teleport to="body">
      <div v-if="showModal" class="modal">
        Modal content
      </div>
    </Teleport>
  </div>
</template>
```

## SSR 与多个 Teleport

多个 Teleport 到同一目标可能导致额外的水合问题：

```vue
<!-- Parent.vue -->
<template>
  <!-- 第一个 Teleport -->
  <Teleport to="#modals">
    <NotificationBanner />
  </Teleport>

  <ChildComponent />
</template>

<!-- ChildComponent.vue -->
<template>
  <!-- 第二个 Teleport 到同一目标 - 顺序很重要！ -->
  <Teleport to="#modals">
    <Modal />
  </Teleport>
</template>
```

对于 SSR，确保一致的顺序或分别包装在 `ClientOnly` 中。

## Element Plus 和 UI 库 SSR

许多 UI 库在内部使用 Teleport。使用 Teleport 的 Element Plus 组件包括：
- ElDialog
- ElDrawer
- ElTooltip
- ElDropdown
- ElSelect
- ElDatePicker

```vue
<template>
  <!-- 这些需要特殊的 SSR 处理 -->
  <ClientOnly>
    <ElDialog v-model="visible">
      Dialog content
    </ElDialog>
  </ClientOnly>
</template>
```

## 已知 Vue 问题

- 片段中禁用的 Teleport 可能导致水合不匹配（Vue issue #6152）
- 嵌套 Teleport 可能导致应用程序在水合时崩溃（Vue issue #5242）

## 参考

- [Vue.js SSR - Teleports](https://vuejs.org/guide/scaling-up/ssr.html#teleports)
- [Element Plus SSR 指南](https://element-plus.org/en-US/guide/ssr.html)
- [Nuxt ClientOnly 组件](https://nuxt.com/docs/api/components/client-only)
