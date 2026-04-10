---
title: SFC Script 块必须只使用默认导出
impact: HIGH
impactDescription: SFC script 块中的命名导出将静默失败或导致构建错误 - Vue 期望只有一个默认导出
type: gotcha
tags: [vue3, sfc, 导出, script 块, 组合式 API]
---

# SFC Script 块必须只使用默认导出

**影响级别: HIGH** - Vue 单文件组件期望 `<script>` 块只有一个默认导出。为组件使用命名导出会导致构建失败或运行时错误，因为 Vue 的工具设计是处理每个 `.vue` 文件的单一默认导出的组件定义。

## 任务清单

- [ ] 在 `<script>` 块中始终使用 `export default`（选项式 API）
- [ ] 使用 `<script setup>`，它会自动处理导出（组合式 API）
- [ ] 将共享工具函数移到单独的 `.js`/`.ts` 文件中，而不是组件的 script 块
- [ ] 如果需要导出类型，请在 `<script setup>` 旁边使用单独的 `<script>` 块

**有问题的代码：**
```vue
<!-- MyComponent.vue -->
<script>
// 错误：命名导出对组件本身不起作用
export const MyComponent = {
  data() {
    return { count: 0 }
  }
}

// 错误：从组件脚本导出多个内容
export const CONSTANT = 42
export function helper() { }
</script>

<template>
  <div>{{ count }}</div>
</template>
```

**正确的代码：**
```vue
<!-- MyComponent.vue - 选项式 API -->
<script>
// 正确：单一默认导出
export default {
  data() {
    return { count: 0 }
  }
}
</script>

<template>
  <div>{{ count }}</div>
</template>
```

```vue
<!-- MyComponent.vue - 组合式 API 使用 script setup -->
<script setup>
// 正确：不需要导出，组件会被自动导出
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <div>{{ count }}</div>
</template>
```

## 与 Script Setup 一起导出类型

对于 TypeScript，请使用单独的常规 script 块来导出类型：

```vue
<script lang="ts">
// 常规 script 块用于导出
export interface User {
  id: number
  name: string
}

export type Status = 'pending' | 'active' | 'inactive'
</script>

<script setup lang="ts">
// Setup script 用于组件逻辑
import { ref } from 'vue'

const users = ref<User[]>([])
</script>

<template>
  <ul>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

## 跨组件共享工具函数

不要在组件 script 块中放置共享代码。创建单独的文件：

```typescript
// utils/constants.ts
export const ITEMS_PER_PAGE = 20
export const API_BASE_URL = '/api/v1'

// utils/helpers.ts
export function formatDate(date: Date): string {
  return date.toLocaleDateString()
}

export function formatCurrency(amount: number): string {
  return `$${amount.toFixed(2)}`
}
```

```vue
<!-- ProductList.vue -->
<script setup>
// 正确：从外部文件导入共享工具函数
import { ITEMS_PER_PAGE } from '@/utils/constants'
import { formatCurrency } from '@/utils/helpers'
import { ref } from 'vue'

const products = ref([])
</script>
```

## 为什么存在此限制

Vue 的 SFC 编译器和构建工具期望：

1. **每个文件一个组件**：`.vue` 文件格式设计为单组件定义
2. **可预测的结构**：Volar、vue-tsc 和打包插件等工具假定默认导出
3. **热模块替换**：HMR 依赖于每个文件单一组件的约定

```javascript
// Vue 工具内部如何处理 SFC
import MyComponent from './MyComponent.vue'
// ^ 始终期望默认导出是组件
```

## 常见错误：通过 SFC 导出复用代码

```vue
<!-- 错误模式：尝试从组件复用代码 -->
<script>
// 这不会按预期工作
export const sharedLogic = () => { ... }

export default {
  // 组件定义
}
</script>
```

请改用组合式函数：

```typescript
// composables/useSharedLogic.ts
export function useSharedLogic() {
  // 共享响应式逻辑
  const state = ref(0)
  const increment = () => state.value++

  return { state, increment }
}
```

```vue
<!-- ComponentA.vue -->
<script setup>
import { useSharedLogic } from '@/composables/useSharedLogic'

const { state, increment } = useSharedLogic()
</script>
```

## 参考

- [Vue.js SFC 规范](https://vuejs.org/api/sfc-spec.html)
- [Vue.js 组合式 API - 组合式函数](https://vuejs.org/guide/reusability/composables.html)
