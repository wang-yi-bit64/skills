---
title: 从 setup() 返回渲染函数，而不是直接返回 VNode
impact: HIGH
impactDescription: 直接从 setup 返回 vnode 会使其变为静态；返回函数可以启用响应式更新
type: gotcha
tags: [vue3, render-function, composition-api, setup, reactivity]
---

# 从 setup() 返回渲染函数，而不是直接返回 VNode

**影响等级：高** - 当将渲染函数与组合式 API 一起使用时，你必须返回一个返回 vnodes 的函数，而不是直接返回 vnodes。直接返回 vnodes 会创建一个静态渲染，在响应式状态变化时永远不会更新。

## 任务清单

- [ ] 在使用渲染函数时始终从 setup() 返回箭头函数
- [ ] 永远不要直接从 setup() 返回 h() 调用
- [ ] 确保在返回的函数内部访问响应式值

**错误示例：**
```js
import { h, ref } from 'vue'

export default {
  setup() {
    const count = ref(0)
    const increment = () => count.value++

    // 错误：返回一个静态 vnode，只创建一次
    // 点击按钮更新 count.value，但 DOM 永远不会改变！
    return h('div', [
      h('p', `Count: ${count.value}`),  // 在 setup 时捕获 count.value (0)
      h('button', { onClick: increment }, '递增')
    ])
  }
}
```

**正确示例：**
```js
import { h, ref } from 'vue'

export default {
  setup() {
    const count = ref(0)
    const increment = () => count.value++

    // 正确：返回渲染函数
    // Vue 在每次响应式更新时调用此函数
    return () => h('div', [
      h('p', `Count: ${count.value}`),  // 每次渲染时重新求值
      h('button', { onClick: increment }, '递增')
    ])
  }
}
```

## 为什么这会发生

```js
// Vue 内部做了什么：

// 错误方法 - setup 运行一次：
const result = setup()
// result 是一个 vnode { type: 'div', children: [...] }
// Vue 只渲染一次，然后没有办法重新渲染

// 正确方法 - setup 返回一个函数：
const renderFn = setup()
// renderFn 是 () => h('div', ...)
// Vue 在挂载时调用 renderFn()
// Vue 在依赖变化时再次调用 renderFn()
```

## 常见错误：混合模板和渲染函数

```vue
<script setup>
import { h, ref } from 'vue'

const count = ref(0)

// 错误：无法在带模板的 script setup 中使用渲染函数
// 这个 h() 调用什么也不做
const node = h('div', count.value)
</script>

<template>
  <!-- 使用模板，渲染函数被忽略 -->
  <div>{{ count }}</div>
</template>
```

如果你需要组合式 API 的渲染函数，不要使用 `<script setup>`：

```vue
<script>
import { h, ref } from 'vue'

export default {
  setup() {
    const count = ref(0)
    return () => h('div', count.value)
  }
}
</script>
<!-- 没有模板 - 使用渲染函数 -->
```

## 在使用渲染函数时暴露值

```js
import { h, ref } from 'vue'

export default {
  setup(props, { expose }) {
    const count = ref(0)
    const reset = () => { count.value = 0 }

    // 暴露方法给父组件 refs
    expose({ reset })

    // 仍然返回渲染函数
    return () => h('div', count.value)
  }
}
```

## 结合插槽

```js
import { h, ref } from 'vue'

export default {
  setup(props, { slots }) {
    const count = ref(0)

    return () => h('div', [
      h('p', `Count: ${count.value}`),
      // 插槽也必须在渲染函数内部调用
      slots.default?.()
    ])
  }
}
```

## 参考

- [Vue.js 与组合式 API 的渲染函数](https://vuejs.org/guide/extras/render-function.html#render-functions-jsx)
- [Vue.js 组合式 API setup()](https://vuejs.org/api/composition-api-setup.html)
