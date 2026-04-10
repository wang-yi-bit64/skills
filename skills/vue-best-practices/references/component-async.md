---
title: 异步组件最佳实践
impact: MEDIUM
impactDescription: 不良的异步组件策略可能延迟 SSR 应用中的交互性并产生加载 UI 闪烁
type: best-practice
tags: [vue3, async-components, ssr, hydration, performance, ux]
---

# 异步组件最佳实践

**影响级别：中等** - 异步组件应该在不降低感知性能的情况下减少 JavaScript 成本。重点关注 SSR 中的水合时序和稳定的加载 UX。

## 任务清单

- 为非关键 SSR 组件树使用懒水合策略
- 仅导入你实际使用的水合帮助器
- 保持 `loadingComponent` 延迟接近默认的 `200ms`，除非真实 UX 数据另有建议
- 同时配置 `delay` 和 `timeout` 以获得可预测的加载行为

## 在 SSR 中使用懒水合策略

在 Vue 3.5+ 中，异步组件可以延迟水合直到空闲时间、可见性、媒体查询匹配或用户交互。

**错误：**
```vue
<script setup lang="ts">
import { defineAsyncComponent } from 'vue'

const AsyncComments = defineAsyncComponent({
  loader: () => import('./Comments.vue')
})
</script>
```

**正确：**
```vue
<script setup lang="ts">
import {
  defineAsyncComponent,
  hydrateOnVisible,
  hydrateOnIdle
} from 'vue'

const AsyncComments = defineAsyncComponent({
  loader: () => import('./Comments.vue'),
  hydrate: hydrateOnVisible({ rootMargin: '100px' })
})

const AsyncFooter = defineAsyncComponent({
  loader: () => import('./Footer.vue'),
  hydrate: hydrateOnIdle(5000)
})
</script>
```

## 防止加载动画闪烁

避免为通常快速解析的组件立即显示加载 UI。

**错误：**
```vue
<script setup lang="ts">
import { defineAsyncComponent } from 'vue'
import LoadingSpinner from './LoadingSpinner.vue'

const AsyncDashboard = defineAsyncComponent({
  loader: () => import('./Dashboard.vue'),
  loadingComponent: LoadingSpinner,
  delay: 0
})
</script>
```

**正确：**
```vue
<script setup lang="ts">
import { defineAsyncComponent } from 'vue'
import LoadingSpinner from './LoadingSpinner.vue'
import ErrorDisplay from './ErrorDisplay.vue'

const AsyncDashboard = defineAsyncComponent({
  loader: () => import('./Dashboard.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200,
  timeout: 30000
})
</script>
```

## 延迟指南

| 场景 | 推荐延迟 |
|----------|-------------------|
| 小组件，快速网络 | `200ms` |
| 已知的重型组件 | `100ms` |
| 后台或非关键 UI | `300-500ms` |
