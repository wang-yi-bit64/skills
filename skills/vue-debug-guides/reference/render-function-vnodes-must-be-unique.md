---
title: 渲染函数中的 VNode 必须是唯一的
impact: HIGH
impactDescription: 重用 vnode 引用会导致渲染 bug 和意外行为
type: gotcha
tags: [vue3, render-function, vnode, composition-api]
---

# 渲染函数中的 VNode 必须是唯一的

**影响等级：高** - 在渲染函数树中多次重用相同的 vnode 引用会导致渲染 bug，只有一个实例出现或更新行为异常。

组件渲染树中的每个 vnode 必须是唯一的。你不能多次使用同一个 vnode 对象。如果你需要多次渲染相同的元素，每次使用工厂函数或通过循环调用 `h()` 来创建单独的 vnode。

## 任务清单

- [ ] 永远不要在同一个树中将 vnode 存储在变量中多次使用
- [ ] 使用工厂函数或 `.map()` 创建多个相似的 vnodes
- [ ] 每次 `h()` 调用都创建一个新 vnode，所以为每个需要的实例调用它
- [ ] 在将 vnode 创建提取到辅助函数时要特别小心

**错误示例：**
```javascript
import { h } from 'vue'

export default {
  setup() {
    return () => {
      // 错误：相同的 vnode 引用使用了两次
      const p = h('p', 'Hello')
      return h('div', [p, p]) // Bug！重复的 vnode 引用
    }
  }
}
```

```javascript
import { h } from 'vue'

export default {
  setup() {
    return () => {
      // 错误：在树的不同部分重用 vnode
      const icon = h('span', { class: 'icon' }, '★')
      return h('div', [
        h('button', [icon, ' 保存']),    // 使用 icon
        h('button', [icon, ' 删除'])   // 重用相同的 icon - Bug！
      ])
    }
  }
}
```

**正确示例：**
```javascript
import { h } from 'vue'

export default {
  setup() {
    return () => {
      // 正确：每次使用创建新 vnode
      return h('div', [
        h('p', 'Hello'),
        h('p', 'Hello')
      ])
    }
  }
}
```

```javascript
import { h } from 'vue'

export default {
  setup() {
    return () => {
      // 正确：工厂函数每次创建新 vnode
      const createIcon = () => h('span', { class: 'icon' }, '★')
      return h('div', [
        h('button', [createIcon(), ' 保存']),
        h('button', [createIcon(), ' 删除'])
      ])
    }
  }
}
```

```javascript
import { h } from 'vue'

export default {
  setup() {
    return () => {
      // 正确：使用 map 创建多个 vnodes
      return h('div',
        Array.from({ length: 20 }).map(() => h('p', 'Hello'))
      )
    }
  }
}
```

```javascript
import { h } from 'vue'

export default {
  setup() {
    const items = ['Apple', 'Banana', 'Cherry']

    return () => h('ul',
      // 正确：每次迭代创建一个新 vnode
      items.map((item, index) =>
        h('li', { key: index }, item)
      )
    )
  }
}
```

## 为什么 VNode 必须是唯一的

VNode 是 Vue 虚拟 DOM 算法用于 diff 和打补丁的轻量级 JavaScript 对象。当相同的 vnode 引用多次出现时：
- Vue 无法区分实例
- diff 算法产生不正确的结果
- 可能只渲染一个实例，或更新可能损坏 DOM

每个 vnode 维护其自己在树中的身份和位置，这对于：
- 更新期间正确的 DOM 打补丁
- 适当的生命周期钩子执行
- 基于 key 的列表对账的准确性

## 参考

- [Vue.js 渲染函数 - Vnode 必须是唯一的](https://vuejs.org/guide/extras/render-function.html#vnodes-must-be-unique)
