---
title: v-slot 只能用于组件或 template 标签
impact: HIGH
impactDescription: 在 HTML 元素上使用 v-slot 会导致编译错误
type: gotcha
tags: [vue3, 插槽, v-slot, 编译错误, 常见错误]
---

# v-slot 只能用于组件或 template 标签

**影响级别: HIGH** - `v-slot` 指令（及其简写 `#`）只能用于 Vue 组件或 `<template>` 标签。在原生 HTML 元素（如 `<div>` 或 `<span>`）上使用它会导致 Vue 编译错误。

## 任务清单

- [ ] 只在组件元素或 `<template>` 标签上使用 `v-slot`
- [ ] 当使用默认作用域插槽简写时，将其应用于组件本身
- [ ] 对于命名插槽，始终使用 `<template #name>` 语法

**错误：**
```vue
<template>
  <!-- 错误：在原生 HTML 元素上使用 v-slot -->
  <div v-slot:header>
    <h1>Title</h1>
  </div>

  <!-- 错误：在 HTML 元素上使用简写 -->
  <span #default="{ item }">
    {{ item.name }}
  </span>

  <!-- 错误：在普通 HTML 元素内部使用 v-slot -->
  <div>
    <p v-slot:content>Some text</p>
  </div>
</template>
```

这些会导致错误：`v-slot can only be used on components or <template> tags`

**正确：**
```vue
<template>
  <!-- 正确：在组件元素上使用 v-slot（默认作用域插槽） -->
  <MyComponent v-slot="{ item }">
    {{ item.name }}
  </MyComponent>

  <!-- 正确：命名插槽使用 template 标签 -->
  <BaseLayout>
    <template #header>
      <h1>Title</h1>
    </template>

    <template #default>
      <p>Main content</p>
    </template>

    <template #footer>
      <p>Footer content</p>
    </template>
  </BaseLayout>

  <!-- 正确：在组件上使用简写作为默认插槽 -->
  <FancyList #default="{ item }">
    <div>{{ item.name }}</div>
  </FancyList>
</template>
```

## 常见场景

### 在 HTML 中包装插槽内容

如果你需要在插槽内容周围添加 HTML 包装器，请将它们放在模板内部：

```vue
<!-- 错误 -->
<MyComponent>
  <div v-slot:header class="header-wrapper">
    <h1>Title</h1>
  </div>
</MyComponent>

<!-- 正确 -->
<MyComponent>
  <template #header>
    <div class="header-wrapper">
      <h1>Title</h1>
    </div>
  </template>
</MyComponent>
```

### 在同一元素上使用多个 v-slot

当有多个 v-slot 指令时会出现另一个错误 - 只有第一个被识别：

```vue
<!-- 错误：多个 v-slot 指令 -->
<MyComponent v-slot:header v-slot:footer>
  Content
</MyComponent>

<!-- 正确：为每个插槽使用单独的模板 -->
<MyComponent>
  <template #header>Header</template>
  <template #footer>Footer</template>
</MyComponent>
```

## 有效的 v-slot 位置

| 元素类型 | 允许使用 v-slot？ | 示例 |
|----------|------------------|------|
| 组件 | 是 | `<MyComponent v-slot="props">` |
| `<template>` | 是 | `<template #header>` |
| `<div>` | 否 | 编译错误 |
| `<span>` | 否 | 编译错误 |
| 任何 HTML 元素 | 否 | 编译错误 |

## 参考

- [Vue.js 插槽](https://vuejs.org/guide/components/slots.html)
- [DeepScan - vue-misused-v-slot](https://deepscan.io/docs/rules/vue-misused-v-slot)
