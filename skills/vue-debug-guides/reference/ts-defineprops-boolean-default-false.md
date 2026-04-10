---
title: 布尔类型 Props 默认为 false，而非 undefined
impact: MEDIUM
impactDescription: TypeScript 期望可选布尔值为 undefined，但 Vue 将其默认为 false，导致类型混乱
type: gotcha
tags: [vue3, typescript, props, boolean, defineProps]
---

# 布尔类型 Props 默认为 false，而非 undefined

**影响程度：中等** - 使用基于类型的 `defineProps` 时，可选布尔类型 props（用 `?` 标记）的行为与 TypeScript 期望的不同。Vue 对布尔类型 props 有特殊处理：缺少布尔类型 prop 时默认为 `false`，而不是 `undefined`。这可能会造成混淆，因为 TypeScript 认为类型是 `boolean | undefined`。

## 任务清单

- [ ] 理解 Vue 的布尔类型转换使缺失的布尔值为 `false`
- [ ] 使用 `withDefaults()` 明确布尔类型的默认值
- [ ] 如果 `undefined` 是一个有意义的状态，考虑使用非布尔类型
- [ ] 为团队记录这个 Vue 特有行为

## 这个陷阱

```vue
<script setup lang="ts">
interface Props {
  disabled?: boolean  // TypeScript 看到的是: boolean | undefined
}

const props = defineProps<Props>()

// TypeScript 认为 props.disabled 可能是 undefined
if (props.disabled === undefined) {
  console.log('这永远不会执行！')
  // Vue 的布尔类型转换意味着 disabled 是 false，而不是 undefined
}
</script>

<template>
  <!-- 当使用时没有传入该 prop -->
  <MyComponent />
  <!-- disabled 是 false，而不是 undefined -->
</template>
```

## 为什么会这样

Vue 具有继承自 HTML 布尔属性的特殊"布尔类型转换"行为：

```vue
<!-- 以下所有情况都使 disabled = true -->
<MyComponent disabled />
<MyComponent :disabled="true" />
<MyComponent disabled="" />

<!-- 这种情况使 disabled = false（不是 undefined） -->
<MyComponent />

<!-- 明确设置为 false -->
<MyComponent :disabled="false" />
```

这是设计如此，以匹配 HTML 的工作方式：
```html
<!-- HTML：存在意味着 true，缺失意味着 false -->
<button disabled>无法点击</button>
<button>可以点击</button>
```

## 解决方案

### 解决方案 1：使用 withDefaults 明确

让你的意图更清晰：

```vue
<script setup lang="ts">
interface Props {
  disabled?: boolean
}

// 明确记录默认值
const props = withDefaults(defineProps<Props>(), {
  disabled: false  // 现在很清楚这默认为 false
})
</script>
```

### 解决方案 2：使用三态类型

如果你实际需要区分"未设置"和"明确为 false"：

```vue
<script setup lang="ts">
interface Props {
  // 使用联合类型而不是可选布尔值
  state?: 'enabled' | 'disabled' | undefined

  // 或显式使用 undefined
  toggleState?: boolean | undefined
}

const props = withDefaults(defineProps<Props>(), {
  state: undefined,  // 可以是 undefined
  toggleState: undefined
})

// 现在你可以检查 undefined
if (props.state === undefined) {
  // 使用父组件的状态
} else if (props.state === 'disabled') {
  // 明确禁用
}
</script>
```

### 解决方案 3：使用 null 表示"未设置"

```vue
<script setup lang="ts">
interface Props {
  // null = 未设置，false = 明确关闭，true = 明确开启
  selected: boolean | null
}

const props = withDefaults(defineProps<Props>(), {
  selected: null
})

// 三种不同的状态
if (props.selected === null) {
  console.log('未指定选择')
} else if (props.selected) {
  console.log('已选择')
} else {
  console.log('明确未选择')
}
</script>
```

## 布尔类型转换顺序

当 Boolean 和 String 同时有效时，Vue 也有特殊行为：

```typescript
// 运行时声明中的顺序很重要！
defineProps({
  // Boolean 在前：空字符串变为 true
  disabled: [Boolean, String]
})

// <MyComponent disabled /> → disabled = true
// <MyComponent disabled="" /> → disabled = true
```

```typescript
defineProps({
  // String 在前：空字符串保持为字符串
  disabled: [String, Boolean]
})

// <MyComponent disabled /> → disabled = ''
// <MyComponent disabled="" /> → disabled = ''
```

使用基于类型的声明时，Boolean 对于缺失的 props 始终优先。

## 常见错误模式

```vue
<!-- Parent.vue -->
<script setup lang="ts">
const userPreferences = ref({
  darkMode: undefined as boolean | undefined
})

// 获取偏好设置...
onMounted(async () => {
  userPreferences.value = await fetchPreferences()
})
</script>

<template>
  <!-- 错误：undefined 变为 false，而不是"继承系统偏好" -->
  <ThemeToggle :darkMode="userPreferences.darkMode" />
</template>
```

**修复：**

```vue
<script setup lang="ts">
const userPreferences = ref<{
  darkMode: boolean | null
}>({
  darkMode: null  // 使用 null 表示"尚未加载"
})
</script>

<template>
  <!-- 现在 ThemeToggle 可以区分 null 和 false -->
  <ThemeToggle :darkMode="userPreferences.darkMode" />
</template>
```

## TypeScript 类型准确性

Vue 类型系统处理了这个问题，但可能会造成混淆：

```typescript
interface Props {
  disabled?: boolean
}

const props = defineProps<Props>()

// 编译时：boolean | undefined
// 运行时：boolean（由于 Vue 的布尔类型转换，从不会是 undefined）

// TypeScript 在这里技术上是"错误的"，但使用 withDefaults
// 或明确的 false 默认值可以帮助对齐期望
```

## 参考资料
- [Vue.js Props - 布尔类型转换](https://vuejs.org/guide/components/props.html#boolean-casting)
- [GitHub Issue: 布尔类型 props 默认为 false](https://github.com/vuejs/core/issues/8576)
- [TypeScript Vue 3 Props](https://madewithlove.com/blog/typescript-vue-3-and-strongly-typed-props/)
