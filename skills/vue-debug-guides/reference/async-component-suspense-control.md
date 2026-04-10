---
title: Suspense 覆盖异步组件的加载和错误选项
impact: MEDIUM
impactDescription: 异步组件的 loading/error 选项在父级 Suspense 下被忽略，导致缺失加载指示器和错误 UI
type: gotcha
tags: [vue3, suspense, async-components, loading, error-handling]
---

# Suspense 覆盖异步组件的加载和错误选项

**影响级别：中等** - 当异步组件在父级 `<Suspense>` 内部渲染时，其 `loadingComponent`、`errorComponent`、`delay` 和 `timeout` 选项不会运行。父级 Suspense 改为控制加载和错误体验。

## 任务清单

- [ ] 确认异步组件是否在 `<Suspense>` 边界内
- [ ] 当组件必须管理自己的加载/错误 UI 时使用 `suspensible: false`
- [ ] 或者将加载/错误 UI 移到父级 `<Suspense>` fallback 和错误边界（`onErrorCaptured`）
- [ ] 为失败的加载提供重试路径

**错误代码：**
```vue
<script setup>
import { defineAsyncComponent } from 'vue'

const AsyncDashboard = defineAsyncComponent({
  loader: () => import('./Dashboard.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  timeout: 3000
})
</script>

<template>
  <Suspense>
    <AsyncDashboard />
    <template #fallback>Loading...</template>
  </Suspense>
</template>
```

**正确代码（组件管理自己的状态）：**
```vue
<script setup>
import { defineAsyncComponent } from 'vue'

const AsyncDashboard = defineAsyncComponent({
  loader: () => import('./Dashboard.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  timeout: 3000,
  suspensible: false
})
</script>

<template>
  <AsyncDashboard />
</template>
```

**正确代码（父级 Suspense 拥有加载/错误 UI）：**
```vue
<script setup>
import { onErrorCaptured, ref } from 'vue'
import AsyncDashboard from './AsyncDashboard.vue'

const error = ref(null)

onErrorCaptured((err) => {
  error.value = err
  return false
})
</script>

<template>
  <ErrorDisplay v-if="error" :error="error" />

  <Suspense v-else>
    <AsyncDashboard />
    <template #fallback>
      <LoadingSpinner />
    </template>
  </Suspense>
</template>
```
