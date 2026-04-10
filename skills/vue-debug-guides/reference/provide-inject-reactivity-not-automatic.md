---
title: Provide/Inject 值默认不是响应式的
impact: HIGH
impactDescription: 提供的原始值会失去响应性，导致注入组件在源值变化时不会更新
type: gotcha
tags: [vue3, provide-inject, reactivity, composition-api, options-api]
---

# Provide/Inject 值默认不是响应式的

**影响等级：高** - 一个常见的误解是 provide/inject 自动维护响应性。默认情况下，提供的原始值**不是**响应式的。如果提供的值在提供者中发生变化，注入的组件**不会**被更新。

## 任务清单

- [ ] 在提供之前始终将原始值包装在 `ref()` 中
- [ ] 在 Options API `provide()` 中使用 `computed()` 处理响应式数据
- [ ] 提供时永远不要解构 refs - 直接传递 ref
- [ ] 理解提供的 refs 在注入器中**不会**自动解包

## 问题：原始值失去响应性

**错误 - 原始值失去响应性：**
```vue
<!-- Provider.vue -->
<script setup>
import { ref, provide } from 'vue'

const count = ref(0)

// 错误：提供解包后的值会失去响应性
provide('count', count.value) // 提供的是 0，不是响应式值

function increment() {
  count.value++ // 注入器不会看到这个变化
}
</script>
```

```vue
<!-- Injector.vue -->
<script setup>
import { inject } from 'vue'

const count = inject('count') // 得到 0，永远是静态的
</script>

<template>
  <!-- 这将始终显示 0 -->
  <div>Count: {{ count }}</div>
</template>
```

**正确 - 提供 ref 本身：**
```vue
<!-- Provider.vue -->
<script setup>
import { ref, provide } from 'vue'

const count = ref(0)

// 正确：提供 ref，而不是值
provide('count', count)

function increment() {
  count.value++ // 注入器会看到这个变化
}
</script>
```

```vue
<!-- Injector.vue -->
<script setup>
import { inject } from 'vue'

// ref 按原样注入，保持响应性
const count = inject('count')
</script>

<template>
  <!-- 在脚本中访问 .value，在模板中自动解包 -->
  <div>Count: {{ count }}</div>
</template>
```

## Options API：使用 computed() 实现响应性

在 Options API 中，带普通属性的 `provide` 选项**不是**响应式的：

**错误 - Options API 不使用 computed：**
```js
export default {
  data() {
    return {
      message: 'Hello'
    }
  },
  // 错误：这不是响应式的
  provide() {
    return {
      message: this.message // 提供 'Hello' 作为静态字符串
    }
  }
}
```

**正确 - 在 Options API 中使用 computed()：**
```js
import { computed } from 'vue'

export default {
  data() {
    return {
      message: 'Hello'
    }
  },
  provide() {
    return {
      // 正确：包装在 computed 中以实现响应性
      message: computed(() => this.message)
    }
  }
}
```

## 理解 Inject 中 Ref 的行为

当你提供一个 ref 时，它按原样注入，**不会**自动解包：

```vue
<!-- Provider.vue -->
<script setup>
import { ref, provide } from 'vue'

const user = ref({ name: 'John' })
provide('user', user)
</script>
```

```vue
<!-- Injector.vue -->
<script setup>
import { inject } from 'vue'

const user = inject('user')

// 在脚本中，使用 .value 访问
console.log(user.value.name) // 'John'

function updateName(newName) {
  user.value.name = newName // 可以工作，但应该在提供者中处理变更
}
</script>

<template>
  <!-- 在模板中，在顶层自动解包 -->
  <div>{{ user.name }}</div>
</template>
```

## 提供响应式对象

使用 `reactive()` 创建的响应式对象在提供时保持响应性：

```vue
<!-- Provider.vue -->
<script setup>
import { reactive, provide } from 'vue'

const state = reactive({
  count: 0,
  message: 'Hello'
})

provide('state', state)
</script>
```

```vue
<!-- Injector.vue -->
<script setup>
import { inject } from 'vue'

const state = inject('state')
// state.count 和 state.message 是响应式的
</script>
```

## 常见错误：解构破坏响应性

**错误 - 解构提供的响应式状态：**
```vue
<script setup>
import { inject } from 'vue'

// 错误：解构会失去响应性
const { count, message } = inject('state')
// count 和 message 现在是静态值
</script>
```

**正确 - 保持引用完整：**
```vue
<script setup>
import { inject, toRefs } from 'vue'

const state = inject('state')
// 直接使用 state.count 和 state.message

// 或者如果你需要解构的响应式 refs，使用 toRefs
const { count, message } = toRefs(state)
</script>
```

## 调试提示

如果你的注入值没有更新：

1. 检查你提供的是 `ref.value` 而不是 `ref`
2. 检查你是否解构了一个响应式对象
3. 在 Options API 中，确保你使用了 `computed()`
4. 使用 Vue DevTools 检查提供的值

## 参考

- [Vue.js Provide/Inject - 处理响应性](https://vuejs.org/guide/components/provide-inject.html#working-with-reactivity)
- [如何使 provide/inject 具有响应性 - LogRocket 博客](https://blog.logrocket.com/how-to-make-provide-inject-reactive/)
- [GitHub Issue: Inject/Provide 不是响应式的](https://github.com/vuejs/vue/issues/7017)
