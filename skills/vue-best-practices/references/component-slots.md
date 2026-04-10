---
title: 组件插槽最佳实践
impact: MEDIUM
impactDescription: 糟糕的插槽 API 设计导致空的 DOM 包装器、弱的 TypeScript 安全性、脆弱的默认值和不必要的组件开销
type: best-practice
tags: [vue3, slots, components, typescript, composables]
---

# 组件插槽最佳实践

**影响级别：中等** - 插槽是 Vue 中的核心组件 API 表面。有意构建它们，使模板保持可预测、类型化和高性能。

## 任务清单

- 为具名插槽使用简写语法（`#` 而不是 `v-slot:`）
- 仅在插槽内容存在时有条件地渲染可选插槽包装器元素（`$slots` 检查）
- 在 TypeScript 组件中使用 `defineSlots` 类型化作用域插槽契约
- 为可选插槽提供回退内容
- 对于纯逻辑复用，优先使用组合式函数而不是无渲染组件

## 具名插槽的简写语法

**错误：**
```vue
<MyComponent>
  <template v-slot:header> ... </template>
</MyComponent>
```

**正确：**
```vue
<MyComponent>
  <template #header> ... </template>
</MyComponent>
```

## 有条件地渲染可选插槽包装器

当包装器元素添加间距、边框或布局约束时，使用 `$slots` 检查。

**错误：**
```vue
<!-- Card.vue -->
<template>
  <article class="card">
    <header class="card-header">
      <slot name="header" />
    </header>

    <section class="card-body">
      <slot />
    </section>

    <footer class="card-footer">
      <slot name="footer" />
    </footer>
  </article>
</template>
```

**正确：**
```vue
<!-- Card.vue -->
<template>
  <article class="card">
    <header v-if="$slots.header" class="card-header">
      <slot name="header" />
    </header>

    <section v-if="$slots.default" class="card-body">
      <slot />
    </section>

    <footer v-if="$slots.footer" class="card-footer">
      <slot name="footer" />
    </footer>
  </article>
</template>
```

## 使用 defineSlots 类型化作用域插槽 Props

在 `<script setup lang="ts">` 中使用 `defineSlots`，使插槽消费者获得自动完成和静态检查。

**错误：**
```vue
<!-- ProductList.vue -->
<script setup lang="ts">
interface Product {
  id: number
  name: string
}

defineProps<{ products: Product[] }>()
</script>

<template>
  <ul>
    <li v-for="(product, index) in products" :key="product.id">
      <slot :product="product" :index="index" />
    </li>
  </ul>
</template>
```

**正确：**
```vue
<!-- ProductList.vue -->
<script setup lang="ts">
interface Product {
  id: number
  name: string
}

defineProps<{ products: Product[] }>()

defineSlots<{
  default(props: { product: Product; index: number }): any
  empty(): any
}>()
</script>

<template>
  <ul v-if="products.length">
    <li v-for="(product, index) in products" :key="product.id">
      <slot :product="product" :index="index" />
    </li>
  </ul>
  <slot v-else name="empty" />
</template>
```

## 提供插槽回退内容

当父组件省略可选插槽时，回退内容使组件具有弹性。

**错误：**
```vue
<!-- SubmitButton.vue -->
<template>
  <button type="submit" class="btn-primary">
    <slot />
  </button>
</template>
```

**正确：**
```vue
<!-- SubmitButton.vue -->
<template>
  <button type="submit" class="btn-primary">
    <slot>Submit</slot>
  </button>
</template>
```

## 对于纯逻辑复用，优先使用组合式函数

无渲染组件仍对基于插槽的组合有用，但对于纯逻辑复用，组合式函数通常更简洁。

**错误：**
```vue
<!-- MouseTracker.vue -->
<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const x = ref(0)
const y = ref(0)

function onMove(event: MouseEvent) {
  x.value = event.pageX
  y.value = event.pageY
}

onMounted(() => window.addEventListener('mousemove', onMove))
onUnmounted(() => window.removeEventListener('mousemove', onMove))
</script>

<template>
  <slot :x="x" :y="y" />
</template>
```

**正确：**
```ts
// composables/useMouse.ts
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  function onMove(event: MouseEvent) {
    x.value = event.pageX
    y.value = event.pageY
  }

  onMounted(() => window.addEventListener('mousemove', onMove))
  onUnmounted(() => window.removeEventListener('mousemove', onMove))

  return { x, y }
}
```

```vue
<!-- MousePosition.vue -->
<script setup lang="ts">
import { useMouse } from '@/composables/useMouse'

const { x, y } = useMouse()
</script>

<template>
  <p>{{ x }}, {{ y }}</p>
</template>
```
