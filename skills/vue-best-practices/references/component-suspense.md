---
title: Suspense 组件最佳实践
impact: MEDIUM
impactDescription: Suspense 协调异步依赖与回退 UI；配置错误导致缺少加载状态或混乱的 UX
type: best-practice
tags: [vue3, suspense, async-components, async-setup, loading, fallback, router, transition, keepalive]
---

# Suspense 组件最佳实践

**影响级别：中等** - `<Suspense>` 协调异步依赖（异步组件或异步 setup）并在它们解析时渲染回退。配置错误导致缺少加载状态、空渲染或微妙的 UX bug。

## 任务清单

- 将默认和回退插槽内容包装在单个根节点中
- 当需要回退出现在回退时使用 `timeout`
- 当需要 Suspense 重新触发时使用 `:key` 强制根替换
- 在嵌套 Suspense 边界上添加 `suspensible`（Vue 3.3+）
- 使用 `@pending`、`@resolve` 和 `@fallback` 进行程序化加载状态
- 按此顺序嵌套 `RouterView` -> `Transition` -> `KeepAlive` -> `Suspense`
- 在生产环境中保持 Suspense 使用集中化和文档化

## 默认和回退插槽中的单个根

Suspense 在两个插槽中都追踪单个直接子元素。将多个元素包装在单个元素或组件中。

**错误：**
```vue
<template>
  <Suspense>
    <AsyncHeader />
    <AsyncList />

    <template #fallback>
      <LoadingSpinner />
      <LoadingHint />
    </template>
  </Suspense>
</template>
```

**正确：**
```vue
<template>
  <Suspense>
    <div>
      <AsyncHeader />
      <AsyncList />
    </div>

    <template #fallback>
      <div>
        <LoadingSpinner />
        <LoadingHint />
      </div>
    </template>
  </Suspense>
</template>
```

## 回退时序（`timeout`）

当 Suspense 已解析且新的异步工作开始时，之前的内容保持可见直到超时过期。使用 `timeout="0"` 进行即时回退或使用短延迟避免闪烁。

**错误：**
```vue
<template>
  <Suspense>
    <component :is="currentView" :key="viewKey" />

    <template #fallback>
      Loading...
    </template>
  </Suspense>
</template>
```

**正确：**
```vue
<template>
  <Suspense :timeout="200">
    <component :is="currentView" :key="viewKey" />

    <template #fallback>
      Loading...
    </template>
  </Suspense>
</template>
```

## 待处理状态仅在根替换时重新触发

一旦解析，Suspense 仅在默认插槽的根节点更改时重新进入待处理。如果异步工作在树深处发生，则不会出现回退。

**错误：**
```vue
<template>
  <Suspense>
    <TabContainer>
      <AsyncDashboard v-if="tab === 'dashboard'" />
      <AsyncSettings v-else />
    </TabContainer>

    <template #fallback>
      Loading...
    </template>
  </Suspense>
</template>
```

**正确：**
```vue
<template>
  <Suspense>
    <component :is="tabs[tab]" :key="tab" />

    <template #fallback>
      Loading...
    </template>
  </Suspense>
</template>
```

## 为嵌套 Suspense 使用 `suspensible`（Vue 3.3+）

嵌套 Suspense 边界需要在内部边界上使用 `suspensible`，以便父组件可以协调加载状态。没有它，内部异步内容可能渲染空节点直到解析。

**错误：**
```vue
<template>
  <Suspense>
    <LayoutShell>
      <Suspense>
        <AsyncWidget />
        <template #fallback>Loading widget...</template>
      </Suspense>
    </LayoutShell>

    <template #fallback>Loading layout...</template>
  </Suspense>
</template>
```

**正确：**
```vue
<template>
  <Suspense>
    <LayoutShell>
      <Suspense suspensible>
        <AsyncWidget />
        <template #fallback>Loading widget...</template>
      </Suspense>
    </LayoutShell>

    <template #fallback>Loading layout...</template>
  </Suspense>
</template>
```

## 使用 Suspense 事件追踪加载

使用 `@pending`、`@resolve` 和 `@fallback` 进行分析、全局加载指示器或在 Suspense 边界外协调 UI。

```vue
<script setup>
import { ref } from 'vue'

const isLoading = ref(false)

const onPending = () => {
  isLoading.value = true
}

const onResolve = () => {
  isLoading.value = false
}
</script>

<template>
  <LoadingBar v-if="isLoading" />

  <Suspense @pending="onPending" @resolve="onResolve">
    <AsyncPage />
    <template #fallback>
      <PageSkeleton />
    </template>
  </Suspense>
</template>
```

## 与 RouterView、Transition、KeepAlive 一起使用的推荐嵌套顺序

当组合这些组件时，嵌套顺序应该是 `RouterView` -> `Transition` -> `KeepAlive` -> `Suspense`，以便每个包装器正确工作。

**错误：**
```vue
<template>
  <RouterView v-slot="{ Component }">
    <Suspense>
      <KeepAlive>
        <Transition mode="out-in">
          <component :is="Component" />
        </Transition>
      </KeepAlive>
    </Suspense>
  </RouterView>
</template>
```

**正确：**
```vue
<template>
  <RouterView v-slot="{ Component }">
    <Transition mode="out-in">
      <KeepAlive>
        <Suspense>
          <component :is="Component" />
          <template #fallback>Loading...</template>
        </Suspense>
      </KeepAlive>
    </Transition>
  </RouterView>
</template>
```

## 在生产环境中谨慎使用 Suspense

在生产代码中，保持 Suspense 边界最少，记录使用位置，并制定回退加载策略以防需要替换或重构。
