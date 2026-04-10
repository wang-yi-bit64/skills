---
title: 插槽名称是保留的，不会包含在插槽属性中
impact: LOW
impactDescription: 当期望在作用域插槽属性中看到 'name' 时，它是保留的，会导致混淆
type: gotcha
tags: [vue3, 插槽, 作用域插槽, 保留属性, 命名]
---

# 插槽名称是保留的，不会包含在插槽属性中

**影响级别: LOW** - 当使用作用域插槽时，`<slot>` 元素上的 `name` 属性是保留的，用于标识插槽。它不会作为插槽属性的一部分传递给父组件。

## 任务清单

- [ ] 不要期望在插槽属性中看到 `name` - 它是保留的
- [ ] 如果需要传递名称值，使用不同的属性名
- [ ] 记住只有显式绑定的属性才会成为插槽属性

**错误的期望：**
```vue
<!-- ChildComponent.vue -->
<template>
  <div>
    <slot name="header" title="Welcome"></slot>
  </div>
</template>
```

```vue
<!-- ParentComponent.vue -->
<ChildComponent>
  <template #header="props">
    <!-- props = { title: "Welcome" } -->
    <!-- 'name' 不包含在内！ -->
    {{ props.name }}  <!-- undefined -->
    {{ props.title }} <!-- "Welcome" -->
  </template>
</ChildComponent>
```

**如果需要传递"名称"值：**
```vue
<!-- ChildComponent.vue -->
<template>
  <div>
    <!-- 使用不同的属性名，如 'slotName' 或 'label' -->
    <slot name="header" :label="slotLabel" :title="title"></slot>
  </div>
</template>

<script setup>
const slotLabel = 'header'
const title = 'Welcome'
</script>
```

```vue
<!-- ParentComponent.vue -->
<ChildComponent>
  <template #header="{ label, title }">
    <h2>{{ title }}</h2>
    <span>Section: {{ label }}</span>
  </template>
</ChildComponent>
```

## 什么会作为插槽属性传递

| `<slot>` 上的属性 | 传递给父组件？ |
|------------------|---------------|
| `name` | 否（保留用于插槽标识） |
| `:text="message"` | 是，作为 `text` |
| `:count="5"` | 是，作为 `count` |
| `v-bind="object"` | 是，展开对象属性 |
| `class="..."` | 否（没有用 `:` 绑定） |

## 多个命名插槽示例

```vue
<!-- TabPanel.vue -->
<template>
  <div class="tabs">
    <slot name="tab1" :active="activeTab === 1" :label="'First Tab'"></slot>
    <slot name="tab2" :active="activeTab === 2" :label="'Second Tab'"></slot>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const activeTab = ref(1)
</script>
```

```vue
<!-- 使用方式 -->
<TabPanel>
  <template #tab1="{ active, label }">
    <!-- 'name' 不可用，但 'label' 是可用的 -->
    <button :class="{ active }">{{ label }}</button>
  </template>

  <template #tab2="{ active, label }">
    <button :class="{ active }">{{ label }}</button>
  </template>
</TabPanel>
```

## 参考

- [Vue.js 插槽 - 作用域插槽](https://vuejs.org/guide/components/slots.html#scoped-slots)
