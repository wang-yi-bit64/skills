---
title: 混合命名插槽和作用域插槽时使用显式默认模板
impact: HIGH
impactDescription: 在组件上混合 v-slot 与内部命名插槽会导致作用域不明确和编译错误
type: gotcha
tags: [vue3, 插槽, 作用域插槽, 命名插槽, 编译错误]
---

# 混合命名插槽和作用域插槽时使用显式默认模板

**影响级别: HIGH** - 当组件同时使用默认作用域插槽和命名插槽时，你必须为默认插槽使用显式 `<template #default>`。在组件元素上直接使用 `v-slot` 同时在内部使用命名插槽模板会导致作用域不明确和编译错误。

## 任务清单

- [ ] 当使用命名插槽以及带属性的默认插槽时，始终使用显式 `<template #default>`
- [ ] 永远不要在组件元素上混合 `v-slot` 和内部的 `<template #name>`
- [ ] 保持插槽作用域清晰明确

**错误：**
```vue
<script setup>
import MyComponent from './MyComponent.vue'
</script>

<template>
  <!-- 错误：在组件上使用 v-slot + 内部命名模板会导致不明确 -->
  <MyComponent v-slot="{ message }">
    <p>{{ message }}</p>

    <template #footer>
      <!-- 不明确：'message' 在这里可用吗？Vue 无法确定 -->
      <p>Footer: {{ message }}</p>
    </template>
  </MyComponent>
</template>
```

这会导致编译错误，因为 Vue 无法确定：
1. 默认插槽中的 `message` 是否应该在 footer 插槽中可用
2. 非模板内容应用哪个作用域

**正确：**
```vue
<script setup>
import MyComponent from './MyComponent.vue'
</script>

<template>
  <!-- 正确：每个插槽使用显式模板，作用域明确 -->
  <MyComponent>
    <template #default="{ message }">
      <p>{{ message }}</p>
    </template>

    <template #footer>
      <!-- 明确：footer 插槽有自己的作用域，无法访问默认插槽的 'message' -->
      <p>Footer content here</p>
    </template>
  </MyComponent>
</template>
```

**正确 - 当 Footer 也有属性时：**
```vue
<script setup>
import MyComponent from './MyComponent.vue'
</script>

<template>
  <MyComponent>
    <template #default="{ message }">
      <p>{{ message }}</p>
    </template>

    <template #footer="{ year }">
      <!-- 每个插槽接收自己的属性 -->
      <p>Copyright {{ year }}</p>
    </template>
  </MyComponent>
</template>
```

## 规则

当你有**任何**命名插槽（`<template #name>`）时，始终为**所有**插槽使用显式模板，包括默认插槽。这使作用域边界清晰，防止编译错误。

| 模式 | 有效？ | 说明 |
|------|--------|------|
| 只在组件上使用 `v-slot` | 是 | 单一默认作用域插槽 |
| 只有命名模板 | 是 | 多个命名插槽 |
| 在组件上使用 `v-slot` + 命名模板 | 否 | 作用域不明确 |
| 所有显式模板 | 是 | 每个插槽作用域清晰 |

## 参考

- [Vue.js 插槽 - 命名作用域插槽](https://vuejs.org/guide/components/slots.html#named-scoped-slots)
