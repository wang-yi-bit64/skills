---
title: 自定义组件上的点击事件需要 Emit 或透传
impact: HIGH
impactDescription: 没有适当 emit 声明或属性透传的自定义组件上的原生点击事件无法工作
type: gotcha
tags: [vue3, events, components, emit, click, migration]
---

# 自定义组件上的点击事件需要 Emit 或透传

**影响级别：高** - 与原生 HTML 元素不同，自定义 Vue 组件不会自动转发原生 DOM 事件如 `click`。你必须显式发出事件，或依赖属性透传到单一根元素，或使用 `.native` 修饰符（仅限 Vue 2，在 Vue 3 中已移除）。这是一个常见的困惑和迁移问题来源。

## 任务清单

- [ ] 在子组件中使用 `defineEmits` 声明发出的事件
- [ ] 在需要时从子组件发出点击事件
- [ ] 理解单根组件自动将 attrs 转发到根
- [ ] 从 Vue 2 迁移到 Vue 3 时移除 `.native` 修饰符
- [ ] 对于多根组件，显式绑定 `$attrs` 或发出事件

**错误代码：**
```html
<!-- 错误：期望原生 click 在自定义组件上工作 -->
<template>
  <MyButton @click="handleClick">Click me</MyButton>
  <!-- 这可能不会按预期工作！ -->
</template>
```

```html
<!-- 错误：Vue 2 的 .native 修饰符在 Vue 3 中不存在 -->
<template>
  <MyButton @click.native="handleClick">Click me</MyButton>
  <!-- Vue 3 中错误：.native 修饰符已移除 -->
</template>
```

```html
<!-- 错误：没有 attr 绑定的多根组件 -->
<!-- MyButton.vue -->
<template>
  <span>Icon</span>
  <button>{{ label }}</button>
  <!-- 没有根元素接收 click！ -->
</template>
```

**正确代码：**
```html
<!-- 正确：子组件发出 click 事件 -->
<!-- MyButton.vue -->
<template>
  <button @click="$emit('click', $event)">
    <slot></slot>
  </button>
</template>

<script setup>
defineEmits(['click'])
</script>

<!-- Parent.vue -->
<template>
  <MyButton @click="handleClick">Click me</MyButton>
</template>
```

```html
<!-- 正确：带有自动透传的单一根元素 -->
<!-- MyButton.vue -->
<template>
  <button>
    <slot></slot>
  </button>
  <!-- 来自父级的 @click 自动透传到 button -->
</template>

<!-- Parent.vue -->
<template>
  <MyButton @click="handleClick">Click me</MyButton>
</template>
```

```html
<!-- 正确：带有显式 $attrs 绑定的多根组件 -->
<!-- MyButton.vue -->
<template>
  <span>Icon</span>
  <button v-bind="$attrs">
    <slot></slot>
  </button>
</template>

<script setup>
defineOptions({
  inheritAttrs: false
})
</script>
```

## 组件事件不会冒泡

```javascript
// 重要：组件发出的事件不会冒泡
// 你只能监听直接子组件的事件

// 错误：尝试捕获孙子事件
<GrandParent @child-event="handle">  <!-- 不会收到！ -->
  <Parent>
    <Child @click="$emit('child-event')" />
  </Parent>
</GrandParent>

// 正确：每一层都必须中继事件
<GrandParent @child-event="handle">
  <Parent @child-event="$emit('child-event', $event)">
    <Child @click="$emit('child-event')" />
  </Parent>
</GrandParent>
```

## Vue 3 原生事件行为

```javascript
// 在 Vue 3 中，如果你声明 emits 中的事件：
defineEmits(['click'])

// 那么组件上的 @click 只监听发出的事件
// 不是原生 click 事件

// 如果你没有在 emits 中声明 'click'：
defineEmits(['custom-event'])

// 那么单根组件上的 @click 会：
// 1. 作为原生监听器透传到根元素
// 2. 在原生 click 时触发
```

## 组合式 API Emit 模式

```vue
<script setup>
// 定义此组件发出哪些事件
const emit = defineEmits(['click', 'update', 'delete'])

function handleClick(event) {
  // 做组件逻辑
  processClick()

  // 然后向父级发出
  emit('click', event)
}
</script>

<template>
  <button @click="handleClick">
    <slot></slot>
  </button>
</template>
```

## 从 Vue 2 迁移

```html
<!-- Vue 2：使用 .native 用于组件上的原生事件 -->
<MyComponent @click.native="handleClick" />

<!-- Vue 3：移除 .native，确保组件处理事件 -->
<MyComponent @click="handleClick" />

<!-- 确保 MyComponent 满足以下之一：
     1. 有接收透传 attrs 的单根
     2. 显式发出 'click' 事件
     3. 在目标元素上使用 v-bind="$attrs" -->
```

## 参考资料
- [Vue.js 组件事件](https://vuejs.org/guide/components/events.html)
- [Vue.js 透传属性](https://vuejs.org/guide/components/attrs.html)
- [Vue 3 迁移 - .native 修饰符已移除](https://v3-migration.vuejs.org/breaking-changes/v-on-native-modifier-removed.html)
