---
title: 为包装组件使用 inheritAttrs: false
impact: HIGH
impactDescription: 默认情况下 Vue 将所有非 prop 属性应用到根元素，导致包装组件的可访问性和功能问题
type: best-practice
tags: [vue3, components, attrs, inheritAttrs, accessibility, wrapper-components]
---

# 为包装组件使用 inheritAttrs: false

## 规则

构建属性应该应用于内部元素而非根元素的包装组件时，始终设置 `inheritAttrs: false` 并显式将 `$attrs` 绑定到目标元素。

## 为什么这很重要

- 默认情况下，Vue 将所有非 prop 属性应用到根元素
- 包装组件通常有非语义的根（div 包装器、label 包装器）
- `id`、`aria-*`、`data-*` 和事件监听器等属性应该针对功能元素
- 没有 `inheritAttrs: false`，可访问性和功能可能出问题

## 错误示例

```vue
<!-- BaseInput.vue - 错误：attrs 到了包装 div，而不是 input -->
<template>
  <div class="input-wrapper">
    <label>{{ label }}</label>
    <input type="text" />
  </div>
</template>

<script setup>
defineProps(['label'])
</script>

<!-- 父组件使用 -->
<BaseInput
  id="email"
  placeholder="输入邮箱"
  aria-describedby="email-help"
  @focus="handleFocus"
/>

<!--
  结果：所有 attrs 都到了包装 div！
  <div class="input-wrapper" id="email" placeholder="输入邮箱" ...>
    <label>...</label>
    <input type="text" />  <!-- 没有 id、placeholder 或 aria！ -->
  </div>
-->
```

## 正确示例

```vue
<!-- BaseInput.vue - 正确：attrs 绑定到 input 元素 -->
<script setup>
defineProps(['label'])

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <div class="input-wrapper">
    <label>{{ label }}</label>
    <input type="text" v-bind="$attrs" />
  </div>
</template>

<!-- 父组件使用 -->
<BaseInput
  id="email"
  placeholder="输入邮箱"
  aria-describedby="email-help"
  @focus="handleFocus"
/>

<!--
  结果：Attrs 正确应用到 input
  <div class="input-wrapper">
    <label>...</label>
    <input type="text" id="email" placeholder="输入邮箱"
           aria-describedby="email-help" />
  </div>
-->
```

## 在不同语法中设置 inheritAttrs

### Script Setup（Vue 3.3+）

```vue
<script setup>
defineOptions({
  inheritAttrs: false
})
</script>
```

### Script Setup（Vue 3.3 之前）

```vue
<script>
export default {
  inheritAttrs: false
}
</script>

<script setup>
// 你的 setup 代码在这里
</script>
```

### 选项式 API

```vue
<script>
export default {
  inheritAttrs: false,
  // 其他选项...
}
</script>
```

## 常见的包装组件模式

### 表单输入包装器

```vue
<script setup>
import { useAttrs, computed } from 'vue'

defineProps({
  label: String,
  error: String
})

defineOptions({
  inheritAttrs: false
})

const attrs = useAttrs()

// 分离包装器和 input 的 class/style
const inputAttrs = computed(() => {
  const { class: _, style: __, ...rest } = attrs
  return rest
})
</script>

<template>
  <div class="form-field" :class="{ 'has-error': error }">
    <label v-if="label">{{ label }}</label>
    <input v-bind="inputAttrs" />
    <span v-if="error" class="error">{{ error }}</span>
  </div>
</template>
```

### 带图标的按钮包装器

```vue
<script setup>
defineProps({
  icon: String,
  iconPosition: {
    type: String,
    default: 'left'
  }
})

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <button class="icon-button" v-bind="$attrs">
    <span v-if="icon && iconPosition === 'left'" class="icon">{{ icon }}</span>
    <slot />
    <span v-if="icon && iconPosition === 'right'" class="icon">{{ icon }}</span>
  </button>
</template>
```

### 链接包装组件

```vue
<script setup>
defineProps({
  to: String,
  external: Boolean
})

defineOptions({
  inheritAttrs: false
})
</script>

<template>
  <a
    v-if="external"
    :href="to"
    target="_blank"
    rel="noopener noreferrer"
    v-bind="$attrs"
  >
    <slot />
  </a>
  <router-link v-else :to="to" v-bind="$attrs">
    <slot />
  </router-link>
</template>
```

## 何时不使用 inheritAttrs: false

- 根元素是单一语义元素的简单组件
- 根元素应该接收所有属性的组件
- 不包装其他功能元素的组件

```vue
<!-- SimpleCard.vue - 不需要 inheritAttrs: false -->
<template>
  <article class="card">
    <slot />
  </article>
</template>
<!-- 将 class、id 或 data-* 传递给根 article 是可以的 -->
```

## 参考

- [透传属性 - 禁用属性继承](https://vuejs.org/guide/components/attrs.html#disabling-attribute-inheritance)
- [使用 $attrs 在 Vue 3 中构建高级组件](https://www.thisdot.co/blog/build-advanced-components-in-vue-3-using-usdattrs)
