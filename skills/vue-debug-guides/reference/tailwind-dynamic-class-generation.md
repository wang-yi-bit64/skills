---
title: Tailwind CSS 动态类名生成
impact: HIGH
impactDescription: 动态生成的 Tailwind 类名无法被检测到，导致生产环境中样式缺失
type: gotcha
tags: [vue3, tailwind, css, 动态类名, 生产构建]
---

# Tailwind CSS 动态类名生成

## 规则

永远不要使用字符串拼接或模板字面量动态构造 Tailwind CSS 类名。Tailwind 的构建过程无法检测动态生成的类名，导致生产环境中样式缺失。

## 为什么这很重要

- Tailwind 在构建时使用静态分析来确定包含哪些 CSS 类
- 动态构造的类名（例如 `bg-${color}-500`）对 Tailwind 的扫描器是不可见的
- 类在开发中配合 JIT 可以工作，但在生产构建中会静默失败
- 这是"本地工作但生产环境不工作"bug 的常见来源

## 错误代码

```vue
<script setup>
const props = defineProps({
  color: String, // 'red', 'blue', 'green'
  size: String   // 'sm', 'md', 'lg'
})
</script>

<template>
  <!-- 错误：Tailwind 无法检测这些类 -->
  <div :class="`bg-${color}-500 text-${size}`">
    Content
  </div>

  <!-- 错误：字符串拼接 -->
  <div :class="'p-' + padding">
    Content
  </div>

  <!-- 错误：数组中的模板字面量 -->
  <div :class="[`gap-x-${spacing}`]">
    Content
  </div>
</template>
```

## 正确代码

```vue
<script setup>
const props = defineProps({
  color: String,
  size: String
})

// 使用映射对象，包含完整的类名
const colorClasses = {
  red: 'bg-red-500',
  blue: 'bg-blue-500',
  green: 'bg-green-500'
}

const sizeClasses = {
  sm: 'text-sm p-2',
  md: 'text-base p-4',
  lg: 'text-lg p-6'
}
</script>

<template>
  <!-- 正确：Tailwind 可以检测的完整类名 -->
  <div :class="[colorClasses[color], sizeClasses[size]]">
    Content
  </div>
</template>
```

## 使用条件对象

```vue
<script setup>
const props = defineProps({
  variant: String // 'primary', 'secondary', 'danger'
})
</script>

<template>
  <!-- 正确：所有类名都是完整字符串 -->
  <button :class="{
    'bg-blue-500 hover:bg-blue-600': variant === 'primary',
    'bg-gray-500 hover:bg-gray-600': variant === 'secondary',
    'bg-red-500 hover:bg-red-600': variant === 'danger'
  }">
    Click me
  </button>
</template>
```

## 安全列表用于真正动态的类

如果你必须使用动态类，请将它们添加到 Tailwind 的安全列表中：

```javascript
// tailwind.config.js
module.exports = {
  safelist: [
    'bg-red-500',
    'bg-blue-500',
    'bg-green-500',
    // 或使用模式（谨慎使用 - 增加包体积）
    {
      pattern: /bg-(red|blue|green)-(100|500|900)/
    }
  ]
}
```

## 替代方案：CSS 自定义属性

对于真正动态的值，使用 CSS 自定义属性：

```vue
<script setup>
const props = defineProps({
  customColor: String // 任何十六进制颜色
})
</script>

<template>
  <!-- 对真正动态的值使用 CSS 变量 -->
  <div
    class="dynamic-bg"
    :style="{ '--dynamic-color': customColor }"
  >
    Content
  </div>
</template>

<style>
.dynamic-bg {
  background-color: var(--dynamic-color);
}
</style>
```

## 参考

- [Tailwind CSS 动态类名](https://tailwindcss.com/docs/content-configuration#dynamic-class-names)
- [Tailwind 安全列表](https://tailwindcss.com/docs/content-configuration#safelisting-classes)
