---
title: Suspense 没有内置错误处理
impact: HIGH
impactDescription: Suspense 组件本身不提供错误处理；异步错误需要使用 errorCaptured 或 onErrorCaptured
type: best-practice
tags: [vue3, suspense, 错误处理, errorCaptured, 异步组件]
---

# Suspense 没有内置错误处理

## 规则

`<Suspense>` 不通过组件本身提供错误处理。你必须在父组件中使用 `errorCaptured` 选项或 `onErrorCaptured()` 钩子来实现错误处理，以捕获异步错误。

## 为什么这很重要

如果没有显式的错误处理，Suspense 组件中的异步错误将作为未捕获的错误传播，可能导致应用程序崩溃或使用户卡在加载状态上。与 React 的 Error Boundaries 不同，Vue 的 Suspense 需要手动实现错误边界。

## 错误代码

```vue
<script setup>
// 没有错误处理 - 异步错误将作为未捕获的错误传播
</script>

<template>
  <Suspense>
    <AsyncComponent />
    <template #fallback>
      Loading...
    </template>
  </Suspense>
</template>
```

## 正确代码

```vue
<script setup>
import { ref, onErrorCaptured } from 'vue'
import AsyncComponent from './AsyncComponent.vue'

const error = ref(null)

onErrorCaptured((err) => {
  error.value = err
  return false // 阻止错误进一步传播
})
</script>

<template>
  <div v-if="error" class="error-state">
    <p>Something went wrong: {{ error.message }}</p>
    <button @click="error = null">Retry</button>
  </div>

  <Suspense v-else>
    <AsyncComponent />
    <template #fallback>
      Loading...
    </template>
  </Suspense>
</template>
```

## 可复用的错误边界模式

```vue
<!-- ErrorBoundary.vue -->
<script setup>
import { ref, onErrorCaptured } from 'vue'

const props = defineProps({
  fallback: {
    type: String,
    default: 'Something went wrong'
  }
})

const emit = defineEmits(['error'])

const error = ref(null)

onErrorCaptured((err, instance, info) => {
  error.value = { err, instance, info }
  emit('error', { err, instance, info })
  return false
})

const reset = () => {
  error.value = null
}

defineExpose({ reset })
</script>

<template>
  <slot v-if="!error" />
  <slot v-else name="error" :error="error" :reset="reset">
    <div class="error-boundary">
      {{ fallback }}
      <button @click="reset">Retry</button>
    </div>
  </slot>
</template>
```

```vue
<!-- 使用方式 -->
<template>
  <ErrorBoundary @error="logError">
    <Suspense>
      <AsyncDashboard />
      <template #fallback>Loading dashboard...</template>
    </Suspense>

    <template #error="{ error, reset }">
      <DashboardError :error="error" @retry="reset" />
    </template>
  </ErrorBoundary>
</template>
```

## 关键点

1. 在生产环境中始终用错误处理逻辑包装 `<Suspense>`
2. 组合式 API 使用 `onErrorCaptured`，选项式 API 使用 `errorCaptured` 选项
3. 从错误处理器返回 `false` 以停止传播
4. 考虑创建可复用的 `ErrorBoundary` 组件以减少样板代码
5. 为用户提供重试失败操作的方法

## 参考

- [Vue.js Suspense 文档](https://vuejs.org/guide/built-ins/suspense#error-handling)
- [Vue.js onErrorCaptured](https://vuejs.org/api/composition-api-lifecycle#onerrorcaptured)
