---
title: 在 Emits 中声明原生事件名称会阻止原生监听器
impact: MEDIUM
impactDescription: 在 emits 中声明 'click' 等原生事件会阻止原生 DOM 事件监听器工作
type: gotcha
tags: [vue3, emits, native-events, click, event-collision]
---

# 在 Emits 中声明原生事件名称会阻止原生监听器

**影响等级：中等** - 当你在组件的 `emits` 选项中声明原生 DOM 事件名称（如 `click`、`input`、`focus`）时，该事件的监听器将**只**响应你组件的 `emit()` 调用。它们将不再响应根元素上的实际原生 DOM 事件。

这可能导致点击在你的组件上似乎停止工作的意外行为。

## 任务清单

- [ ] 理解声明原生事件名称会改变监听器行为
- [ ] 声明事件时总要 emit 它
- [ ] 如果你想要透传行为，不要声明原生事件
- [ ] 在添加 emits 声明后测试 click/input 处理

## 问题

**错误 - 声明但不 emit：**
```vue
<!-- ClickableCard.vue -->
<script setup>
// 声明了 'click' 但从不 emit 它！
const emit = defineEmits(['click', 'select'])
</script>

<template>
  <div class="card">
    <slot></slot>
  </div>
</template>
```

```vue
<!-- Parent.vue -->
<template>
  <!-- 这永远不会触发！原生点击被阻止 -->
  <ClickableCard @click="handleClick">
    点击我
  </ClickableCard>
</template>
```

**为什么失败：**
1. `click` 在 `emits` 中声明
2. Vue 将 `@click` 视为组件事件监听器
3. `<div>` 上的原生点击不会触发组件事件
4. 由于 `emit('click')` 从未被调用，处理器永远不会触发

## 解决方案

**方案 1：显式 emit 事件：**
```vue
<!-- ClickableCard.vue -->
<script setup>
const emit = defineEmits(['click', 'select'])
</script>

<template>
  <!-- 在 div 被点击时显式 emit click -->
  <div class="card" @click="emit('click', $event)">
    <slot></slot>
  </div>
</template>
```

**方案 2：不声明原生事件（使用透传）：**
```vue
<!-- ClickableCard.vue -->
<script setup>
// 只声明自定义事件，不声明原生事件
const emit = defineEmits(['select', 'custom-action'])
</script>

<template>
  <!-- 来自父组件的原生 @click 透传到这个 div -->
  <div class="card">
    <slot></slot>
  </div>
</template>
```

```vue
<!-- Parent.vue -->
<template>
  <!-- 原生点击透传并工作 -->
  <ClickableCard @click="handleClick">
    点击我
  </ClickableCard>
</template>
```

## 受影响的原生事件

这适用于你可能声明的任何原生 DOM 事件：

| 事件 | 声明时的行为 |
|-------|----------------------|
| `click` | 只响应 `emit('click')`，不响应原生点击 |
| `input` | 只响应 `emit('input')`，不响应原生输入 |
| `change` | 只响应 `emit('change')`，不响应原生变更 |
| `focus` | 只响应 `emit('focus')`，不响应原生聚焦 |
| `blur` | 只响应 `emit('blur')`，不响应原生失焦 |
| `submit` | 只响应 `emit('submit')`，不响应原生表单提交 |
| `keydown` | 只响应 `emit('keydown')`，不响应原生按键 |

## 何时这是故意的

有时候你确实想要拦截原生事件：

```vue
<!-- CustomInput.vue -->
<script setup>
// 故意拦截 'input' 来转换值
const emit = defineEmits(['input', 'update:modelValue'])

function handleInput(event) {
  const transformedValue = event.target.value.toUpperCase()
  emit('input', transformedValue) // emit 转换后的值，而不是原始事件
  emit('update:modelValue', transformedValue)
}
</script>

<template>
  <input @input="handleInput" />
</template>
```

在这里，声明 `input` 是正确的，因为你想要在将原生事件传递给父组件之前拦截并转换它。

## 调试技巧

如果你的点击处理器不触发：

1. 检查事件是否在 `emits` 中声明
2. 如果声明了，确保你在某处调用了 `emit('click')`
3. 如果你想要原生行为，从 `emits` 声明中移除
4. 使用 Vue DevTools 查看正在 emit 哪些事件

```vue
<script setup>
const emit = defineEmits(['click'])

function handleClick(event) {
  console.log('收到原生点击，现在 emit 组件事件')
  emit('click', event)
}
</script>

<template>
  <div @click="handleClick">点击我</div>
</template>
```

## 参考

- [Vue.js 组件事件](https://vuejs.org/guide/components/events.html)
- [Vue.js 透传属性](https://vuejs.org/guide/components/attrs.html)
