# 透传事件监听器是累加的

## 规则

当事件监听器作为透传属性传递给组件时，它会被添加到根元素上相同类型的现有监听器中——两者都会触发。这与 props 不同，props 的值会被替换。注意组件的内部处理程序和父级的处理程序都会执行。

## 为什么这很重要

- 开发者可能期望事件监听器像 props 一样覆盖
- 两个处理程序都执行，可能导致双重提交、重复 API 调用
- 执行顺序：先内部处理程序，然后透传处理程序
- 这实际上对组合很有用，但如果意外可能会导致错误

## 错误代码

```vue
<!-- BaseButton.vue - 潜在的双重操作错误 -->
<template>
  <button @click="internalClick">
    <slot />
  </button>
</template>

<script setup>
const emit = defineEmits(['action'])

function internalClick() {
  // 这先运行
  emit('action')
  console.log('Internal click handler')
}
</script>

<!-- Parent.vue -->
<template>
  <BaseButton @click="parentClick">Submit</BaseButton>
</template>

<script setup>
function parentClick() {
  // 这也会运行（在内部之后）
  submitForm()  // 可能导致双重提交！
  console.log('Parent click handler')
}
</script>

<!--
  结果：两个处理程序都触发！
  控制台输出：
  1. "Internal click handler"
  2. "Parent click handler"

  如果两个都触发 API 调用，你会得到重复请求
-->
```

## 正确代码

### 选项 1：使用 inheritAttrs: false 阻止透传

```vue
<!-- BaseButton.vue - 显式控制事件处理 -->
<script setup>
defineOptions({
  inheritAttrs: false
})

const emit = defineEmits(['click'])

function handleClick(event) {
  // 组件控制所有点击行为
  console.log('Handled internally')
  emit('click', event)  // 如需要显式转发
}
</script>

<template>
  <button @click="handleClick">
    <slot />
  </button>
</template>
```

### 选项 2：记录累加行为

```vue
<!-- BaseButton.vue - 为组合设计 -->
<script setup>
/**
 * BaseButton - 一个可组合的按钮组件
 *
 * 注意：传递给此组件的点击处理程序是累加的。
 * 内部处理程序先运行，然后是任何父级 @click 处理程序。
 * 如果你只想响应 action，使用 @action 事件。
 */
const emit = defineEmits(['action'])

function internalClick() {
  // 内部逻辑（例如，波纹效果、分析）
  emit('action')
}
</script>

<template>
  <button @click="internalClick">
    <slot />
  </button>
</template>

<!-- Parent.vue - 使用自定义事件代替 -->
<template>
  <!-- 使用 @action 而不是 @click 以避免双重处理 -->
  <BaseButton @action="handleAction">Submit</BaseButton>
</template>
```

### 选项 3：必要时使用 stopPropagation

```vue
<!-- BaseButton.vue - 必要时停止事件传播 -->
<script setup>
const props = defineProps({
  stopPropagation: Boolean
})

function handleClick(event) {
  if (props.stopPropagation) {
    event.stopPropagation()
  }
  // 内部处理...
}
</script>

<template>
  <button @click="handleClick">
    <slot />
  </button>
</template>
```

## 有意使用累加行为

累加行为可用于扩展功能：

```vue
<!-- EnhancedButton.vue - 利用累加监听器 -->
<template>
  <button
    @click="trackClick"
    @focus="trackFocus"
  >
    <slot />
  </button>
</template>

<script setup>
function trackClick() {
  analytics.track('button_click')
  // 父级的 @click 也会运行 - 这是故意的！
}

function trackFocus() {
  analytics.track('button_focus')
}
</script>

<!-- Parent.vue -->
<template>
  <!-- 分析和表单提交都会发生 -->
  <EnhancedButton @click="submitForm">Submit</EnhancedButton>
</template>
```

## 执行顺序

```vue
<script setup>
// 组件
function componentHandler() {
  console.log('1. Component handler (first)')
}
</script>

<template>
  <button @click="componentHandler">Click</button>
</template>

<!-- 父级传递 @click -->
<!-- 执行顺序：
     1. componentHandler（在组件中定义）
     2. parentHandler（作为透传传递）
-->
```

## 最佳实践

1. **对于 UI 组件**：使用 `inheritAttrs: false` 并发出自定义事件
2. **对于 HOC/包装器**：记录监听器是累加的
3. **对于分析/跟踪**：有意利用累加行为
4. **避免副作用**：不要假设你的处理程序是唯一运行的

## 参考资料

- [透传属性 - v-on 监听器继承](https://vuejs.org/guide/components/attrs.html#v-on-listener-inheritance)
- [组件事件](https://vuejs.org/guide/components/events.html)
