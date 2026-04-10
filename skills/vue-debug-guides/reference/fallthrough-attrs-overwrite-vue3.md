---
title: Vue 3 中透传属性会覆盖显式属性
impact: HIGH
impactDescription: Vue 3 中透传属性会覆盖根元素上的显式属性（class 和 style 除外）
type: gotcha
tags: [vue3, components, attrs, fallthrough, migration, vue2]
---

# Vue 3 中透传属性会覆盖显式属性

## 规则

在 Vue 3 中，透传属性会覆盖根元素上显式设置的属性（`class` 和 `style` 除外，它们会被合并）。这是从 Vue 2 的一个破坏性变更。要保留显式属性值，请使用 `inheritAttrs: false` 并在显式属性之前手动绑定 `$attrs`。

## 为什么这很重要

- 从 Vue 2 到 Vue 3 的静默行为变更
- 可能导致迁移代码库中的意外属性值
- 只有 `class` 和 `style` 会智能合并；其他属性会被覆盖
- 影响组件组合模式和包装组件

## 错误示例

```vue
<!-- Parent.vue -->
<template>
  <Child msg="Passed from Parent" />
</template>

<!-- Child.vue - 意外行为 -->
<template>
  <GrandChild msg="Set in Child" />
</template>

<!--
  Vue 3 结果：GrandChild 接收 msg="Passed from Parent"
  透传属性覆盖了显式属性！

  Vue 2 结果：GrandChild 接收 msg="Set in Child"
  显式属性优先
-->
```

### 另一个常见的数据属性案例

```vue
<!-- Parent.vue -->
<template>
  <Button data-testid="parent-button" />
</template>

<!-- Button.vue - 错误：显式的 data-testid 被覆盖 -->
<template>
  <button data-testid="submit-btn">提交</button>
</template>

<!-- 结果：<button data-testid="parent-button">提交</button> -->
<!-- 组件预期的测试 ID 丢失了！ -->
```

## 正确示例

### 方案 1：使用 inheritAttrs: false 控制属性顺序

```vue
<!-- Child.vue - 正确：控制属性优先级 -->
<script setup>
defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <!-- v-bind="$attrs" 放前面，显式属性放后面 -->
  <GrandChild v-bind="$attrs" msg="Set in Child" />
</template>

<!--
  结果：GrandChild 接收 msg="Set in Child"
  因为显式属性在最后，所以覆盖了透传属性
-->
```

### 方案 2：从透传中排除特定属性

```vue
<script setup>
import { computed, useAttrs } from 'vue'

defineOptions({
  inheritAttrs: false
})

const attrs = useAttrs()

// 过滤出你想要显式控制的属性
const filteredAttrs = computed(() => {
  const { msg, ...rest } = attrs
  return rest
})
</script>

<template>
  <GrandChild v-bind="filteredAttrs" msg="Set in Child" />
</template>
```

### 方案 3：对于包装组件，声明为 prop

```vue
<!-- Button.vue - 最佳：声明你需要控制的属性 -->
<script setup>
const props = defineProps({
  dataTestid: {
    type: String,
    default: 'submit-btn'
  }
})

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <button :data-testid="dataTestid" v-bind="$attrs">
    <slot />
  </button>
</template>
```

## class 和 style 是特殊的

与其他属性不同，`class` 和 `style` 是合并而非覆盖：

```vue
<!-- Parent.vue -->
<template>
  <Button class="large" style="color: red" />
</template>

<!-- Button.vue -->
<template>
  <button class="btn" style="padding: 10px">提交</button>
</template>

<!--
  结果：<button class="btn large" style="padding: 10px; color: red">
  class 和 style 都被合并了，而非覆盖
-->
```

## Vue 2 到 Vue 3 迁移检查清单

迁移依赖属性优先级的组件时：

1. 识别在根元素上设置显式属性的组件
2. 检查父组件是否传递相同的属性
3. 如果显式值应该优先：
   - 添加 `inheritAttrs: false`
   - 在显式属性之前使用 `v-bind="$attrs"`

## 参考

- [透传属性](https://vuejs.org/guide/components/attrs.html)
- [Vue 3 迁移指南 - 属性强制行为](https://v3-migration.vuejs.org/breaking-changes/)
- [Vue 透传属性从 Vue 2 到 Vue 3 的行为变化](https://lukes.tips/posts/vue-3-fallthough-attributes-changes/)
