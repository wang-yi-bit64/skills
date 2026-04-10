---
title: 在渲染函数中将插槽作为函数传递，而不是直接作为子元素
impact: HIGH
impactDescription: 错误地传递插槽内容会导致插槽不渲染或被当作 props 处理
type: gotcha
tags: [vue3, render-function, slots, children, vnode]
---

# 在渲染函数中将插槽作为函数传递，而不是直接作为子元素

**影响等级：高** - 当使用 `h()` 创建组件 vnodes 时，子元素必须作为插槽函数传递，而不是作为直接子元素。直接传递子元素可能导致它们被解释为 props 或渲染失败。

## 任务清单

- [ ] 将插槽内容作为函数传递：`{ default: () => [...] }`
- [ ] 当只传递插槽时使用 `null` 作为 props 以避免误解
- [ ] 对于仅默认插槽，可以直接传递单个函数
- [ ] 对于命名插槽，使用带有插槽函数属性的对象

**错误示例：**
```js
import { h } from 'vue'
import MyComponent from './MyComponent.vue'

// 错误：子数组可能被误解
h(MyComponent, [
  h('span', '插槽内容')  // 可能不会按预期渲染
])

// 错误：命名插槽作为直接属性
h(MyComponent, {
  header: h('h1', '标题'),  // 这是一个 prop，不是插槽！
  default: h('p', '内容')  // 这也是一个 prop
})
```

**正确示例：**
```js
import { h } from 'vue'
import MyComponent from './MyComponent.vue'

// 正确：默认插槽作为函数
h(MyComponent, null, {
  default: () => h('span', '插槽内容')
})

// 正确：单个默认插槽简写
h(MyComponent, null, () => h('span', '插槽内容'))

// 正确：命名插槽作为函数
h(MyComponent, null, {
  header: () => h('h1', '标题'),
  default: () => h('p', '内容'),
  footer: () => [
    h('span', '底部项目 1'),
    h('span', '底部项目 2')
  ]
})

// 正确：带 props 和插槽
h(MyComponent, { size: 'large' }, {
  default: () => '按钮文本'
})
```

## 为什么是函数？

Vue 3 中的插槽是用于惰性求值的函数：

```js
// 插槽由子组件在需要时调用
// 这启用了：
// 1. 作用域插槽（传递数据回来）
// 2. 条件渲染（如果未使用则不调用插槽）
// 3. 正确的响应性追踪

h(MyList, { items }, {
  // 作用域插槽 - 从子组件接收数据
  item: ({ item, index }) => h('li', `${index}: ${item.name}`)
})
```

## null Props 陷阱

当只传递插槽时，始终使用 `null` 作为 props：

```js
// 错误：插槽对象被解释为 props！
h(MyComponent, {
  default: () => 'Hello'
})
// MyComponent 接收：props.default = () => 'Hello'

// 正确：null 表示"没有 props，下一个参数是插槽"
h(MyComponent, null, {
  default: () => 'Hello'
})
// MyComponent 正确接收插槽
```

## 从父组件转发插槽

```js
export default {
  setup(props, { slots }) {
    return () => h(ChildComponent, null, {
      // 转发来自父组件的所有插槽
      ...slots,

      // 或者转发特定插槽
      default: slots.default,
      header: slots.header
    })
  }
}
```

## 渲染函数中的作用域插槽

```js
// 父组件：通过插槽从子组件接收数据
h(DataTable, { data: items }, {
  row: (slotProps) => h('tr', [
    h('td', slotProps.item.name),
    h('td', slotProps.item.value)
  ])
})

// 子组件（DataTable）：用数据调用插槽
export default {
  props: ['data'],
  setup(props, { slots }) {
    return () => h('table', [
      h('tbody',
        props.data.map(item =>
          // 将数据传递给插槽函数
          slots.row?.({ item })
        )
      )
    ])
  }
}
```

## 常见模式

```js
// 包装组件转发插槽
h('div', { class: 'wrapper' }, [
  h(InnerComponent, null, slots)
])

// 条件插槽渲染
h('div', [
  slots.header?.(),  // 可选链 - 只在提供了插槽时渲染
  h('main', slots.default?.()),
  slots.footer?.()
])

// 带备用内容的插槽
h('div', [
  slots.default?.() ?? h('p', '当插槽未提供时的默认内容')
])
```

## 参考

- [Vue.js 渲染函数 - 传递插槽](https://vuejs.org/guide/extras/render-function.html#passing-slots)
- [Vue.js 渲染函数 - 子元素](https://vuejs.org/guide/extras/render-function.html#children)
