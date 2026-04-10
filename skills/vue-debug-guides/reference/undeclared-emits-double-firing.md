---
title: 未声明的 Emits 会导致事件触发两次
impact: HIGH
impactDescription: 未声明就重新触发的原生事件会触发两次 - 一次来自 emit()，一次来自根元素上的原生监听器
type: gotcha
tags: [vue3, emits, defineEmits, events, native-events, fallthrough]
---

# 未声明的 Emits 会导致事件触发两次

**影响程度：高** - 当组件重新触发原生 DOM 事件（如 `click`）而未在 `emits` 中声明时，事件可能触发两次。这是因为未声明的事件监听器成为 `$attrs` 的一部分，并穿透到根元素，在那里监听原生事件，而你的 `emit()` 调用也会触发。

这是在包装原生元素或从 Vue 2 迁移到 Vue 3 时的常见 bug。

## 任务清单

- [ ] 在 `defineEmits()` 或 `emits` 选项中声明所有发出的事件
- [ ] 重新触发原生事件时（click、input、change 等）要特别注意
- [ ] 如果组件包装原生元素，检查是否触发两次
- [ ] 理解未声明的监听器会穿透到 `$attrs`

## 问题

**错误 - 未声明 emit 导致触发两次：**
```vue
<!-- MyButton.vue -->
<script setup>
// 没有 defineEmits 声明！
</script>

<template>
  <!-- 来自父组件的原生 click 监听器穿透到 button -->
  <!-- 加之我们重新触发了 click -->
  <button @click="$emit('click', $event)">
    <slot></slot>
  </button>
</template>
```

```vue
<!-- Parent.vue -->
<template>
  <!-- 这个处理器每次点击触发两次！ -->
  <MyButton @click="handleClick">点击我</MyButton>
</template>

<script setup>
function handleClick() {
  console.log('点击了') // 输出两次！
}
</script>
```

**发生了什么：**
1. 用户点击按钮
2. 原生 click 事件在 button 元素上触发
3. `@click` 穿透到 button（因为 'click' 不在 emits 中），触发 `handleClick`
4. 按钮的 `@click="$emit('click', $event)"` 也触发，发射组件事件
5. 父组件的 `@click="handleClick"` 收到发射的事件，再次触发 `handleClick`

## 解决方案

**正确 - 声明 emit：**
```vue
<!-- MyButton.vue -->
<script setup>
// 声明 'click' 为组件事件
const emit = defineEmits(['click'])
</script>

<template>
  <!-- 现在父组件中的 @click="handleClick" 只监听 emit() -->
  <button @click="emit('click', $event)">
    <slot></slot>
  </button>
</template>
```

```vue
<!-- Parent.vue -->
<template>
  <!-- 现在只触发一次 -->
  <MyButton @click="handleClick">点击我</MyButton>
</template>
```

当你在 `emits` 中声明 `click` 时：
- Vue 知道组件上的 `@click` 是监听组件事件
- 监听器**不会**穿透到根元素
- 只有你显式的 `emit('click')` 触发父组件的处理程序

## 选项式 API 版本

**正确 - 使用 emits 选项：**
```vue
<script>
export default {
  emits: ['click', 'input', 'change'],

  methods: {
    handleClick(event) {
      this.$emit('click', event)
    }
  }
}
</script>
```

## 常见场景

### 包装表单输入

```vue
<!-- CustomInput.vue -->
<script setup>
// 声明你重新触发的所有事件
const emit = defineEmits(['input', 'change', 'focus', 'blur'])
</script>

<template>
  <input
    @input="emit('input', $event)"
    @change="emit('change', $event)"
    @focus="emit('focus', $event)"
    @blur="emit('blur', $event)"
  />
</template>
```

### 包装器组件

```vue
<!-- IconButton.vue -->
<script setup>
const emit = defineEmits(['click'])
</script>

<template>
  <button @click="emit('click', $event)">
    <Icon :name="icon" />
    <slot></slot>
  </button>
</template>
```

## 替代方案：不重新触发，让它穿透

如果你的组件有单个根元素且你需要原生事件行为：

```vue
<!-- MyButton.vue -->
<script setup>
// 不声明 'click' - 让它自然穿透
const emit = defineEmits(['custom-action'])
</script>

<template>
  <!-- 来自父组件的原生 @click 穿透到这个 button -->
  <button>
    <slot></slot>
  </button>
</template>
```

```vue
<!-- Parent.vue -->
<template>
  <!-- 这个原生 click 穿透到 button -->
  <MyButton @click="handleClick">点击我</MyButton>
</template>
```

这样可以工作是因为：
- 你没有显式重新触发 'click'
- 原生 click 监听器穿透到单个根 button
- 点击按钮时原生 click 触发一次

## 调试触发两次

```vue
<script setup>
function handleClick(event) {
  console.log('事件类型:', event?.type)
  console.log('是原生的:', event instanceof Event)
  console.trace('点击处理器被调用')
}
</script>
```

如果你看到两个来自不同来源的堆栈跟踪，就说明有触发两次的问题。

## 参考资料
- [Vue 3 迁移 - emits 选项](https://v3-migration.vuejs.org/breaking-changes/emits-option)
- [Vue.js 组件事件](https://vuejs.org/guide/components/events.html)
- [Vue.js 穿透属性](https://vuejs.org/guide/components/attrs.html)
