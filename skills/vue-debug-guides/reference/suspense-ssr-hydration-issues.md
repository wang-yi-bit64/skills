---
title: Suspense SSR 水合问题和工作区
impact: HIGH
impactDescription: Suspense 与 SSR 水合有已知问题，特别是异步组件会导致闪烁或运行时崩溃
type: gotcha
tags: [vue3, suspense, ssr, 水合, hydration]
---

# Suspense SSR 水合问题和工作区

## 规则

`<Suspense>` 与 SSR 水合有已知问题，特别是异步组件。在初始水合期间，Suspense 可能无法正确将子组件包含在其"suspense 的遮罩"中，导致水合不匹配、闪烁或运行时崩溃。

## 为什么这很重要

在 SSR 应用程序中，水合不匹配会导致：
- 客户端重新渲染时的视觉闪烁
- 相关组件的状态丢失
- 开发中的控制台警告（生产中静默失败）
- 边缘情况下的潜在运行时崩溃
- 较差的用户体验，尤其是在较慢的网络上

## 错误代码

```vue
<template>
  <!-- 直接在 Suspense 中的异步组件可能导致水合失败 -->
  <Suspense>
    <AsyncDashboard />
    <template #fallback>
      Loading...
    </template>
  </Suspense>
</template>

<script setup>
import { defineAsyncComponent } from 'vue'

const AsyncDashboard = defineAsyncComponent(
  () => import('./Dashboard.vue')
)
</script>
```

## 正确代码

### 解决方案 1：用 Suspense 包装异步组件

```vue
<template>
  <!-- 每个异步组件包装在自己的 Suspense 中 -->
  <div class="dashboard">
    <Suspense>
      <AsyncHeader />
      <template #fallback><HeaderSkeleton /></template>
    </Suspense>

    <Suspense>
      <AsyncContent />
      <template #fallback><ContentSkeleton /></template>
    </Suspense>
  </div>
</template>
```

### 解决方案 2：使用 ClientOnly 包装器（Nuxt/SSR 框架）

```vue
<template>
  <!-- 防止问题异步组件的 SSR -->
  <ClientOnly>
    <Suspense>
      <AsyncDashboard />
      <template #fallback>
        Loading dashboard...
      </template>
    </Suspense>

    <template #fallback>
      <DashboardSkeleton />
    </template>
  </ClientOnly>
</template>
```

### 解决方案 3：使用适当的 Stale Time 预取（配合 TanStack Query）

```vue
<script setup>
import { useQuery, useQueryClient } from '@tanstack/vue-query'

// 重要：所有 useQuery 调用必须在任何 await 之前
const { data, suspense } = useQuery({
  queryKey: ['dashboard'],
  queryFn: fetchDashboardData,
  staleTime: 1000 * 60 * 5, // 5 分钟 - 防止水合后重新获取
})

// 在所有 useQuery 调用后等待 suspense
await suspense()

// 现在可以安全使用 data
</script>
```

### 解决方案 4：优雅处理水合错误

```vue
<script setup>
import { ref, onErrorCaptured, onMounted } from 'vue'

const hydrationError = ref(false)
const isClient = ref(false)

onMounted(() => {
  isClient.value = true
})

onErrorCaptured((err) => {
  if (err.message?.includes('hydration')) {
    hydrationError.value = true
    return false
  }
})
</script>

<template>
  <div v-if="hydrationError" class="hydration-recovery">
    <!-- 强制仅客户端重新渲染 -->
    <Suspense v-if="isClient">
      <AsyncContent />
      <template #fallback>Recovering...</template>
    </Suspense>
  </div>

  <Suspense v-else>
    <AsyncContent />
    <template #fallback>Loading...</template>
  </Suspense>
</template>
```

## 常见 SSR + Suspense 问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 水合不匹配 | 异步 chunk 未及时加载 | 用 Suspense 包装或使用 ClientOnly |
| Safari 上的空白闪烁 | 慢速 chunk 加载 | 预加载关键 chunk，使用骨架屏 |
| await 后使用 useQuery 错误 | await 后 Vue 上下文丢失 | 在任何 await 之前放置所有 useQuery 调用 |
| 水合后立即重新获取 | staleTime 太低 | 设置适当的 staleTime 值 |

## 关键点

1. Suspense + SSR 有已知的边缘情况 - 需要彻底测试
2. Safari 的 chunk 加载较慢，会触发更多水合问题
3. 使用数据获取库时，确保在 await suspense 之前设置查询
4. 为非关键异步内容考虑 ClientOnly 包装器
5. 设置适当的 staleTime 以防止水合后不必要的重新获取
6. 使用与服务器渲染内容结构匹配的骨架屏

## 参考

- [Vue.js Suspense 文档](https://vuejs.org/guide/built-ins/suspense)
- [Vue Issue #6638 - Suspense 水合](https://github.com/vuejs/core/issues/6638)
- [Vue Issue #7672 - defineAsyncComponent SSR](https://github.com/vuejs/core/issues/7672)
- [TanStack Query SSR 讨论](https://github.com/TanStack/query/discussions/4870)
