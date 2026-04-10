---
title: 不要依赖内部 VNode 属性
impact: MEDIUM
impactDescription: 使用未文档化的 vnode 属性会导致代码在 Vue 更新时损坏
type: gotcha
tags: [vue3, render-function, vnode, internal-api]
---

# 不要依赖内部 VNode 属性

**影响等级：中等** - `VNode` 接口包含 Vue 渲染系统使用的许多内部属性。依赖除了文档化的公共属性之外的任何属性会导致你的代码在 Vue 内部实现变更时损坏。

只使用文档化的 vnode 属性：`type`、`props`、`children` 和 `key`。所有其他属性都是内部实现细节，可能在 Vue 版本之间未经通知而变更。

## 任务清单

- [ ] 只访问文档化的 vnode 属性：`type`、`props`、`children`、`key`
- [ ] 永远不要访问 `el`、`component`、`shapeFlag`、`patchFlag` 等属性
- [ ] 如果你需要 DOM 元素访问，改用模板 refs
- [ ] 将 vnodes 视为用于渲染的不透明数据结构，而不是检查对象

**错误示例：**
```javascript
import { h } from 'vue'

export default {
  setup(props, { slots }) {
    return () => {
      const slotContent = slots.default?.()

      // 错误：访问内部属性
      if (slotContent?.[0]?.el) {
        // el 是一个内部属性
        console.log(slotContent[0].el.tagName)
      }

      // 错误：使用 shapeFlag 内部属性
      if (slotContent?.[0]?.shapeFlag & 1) {
        // 这是内部实现
      }

      return h('div', slotContent)
    }
  }
}
```

```javascript
// 错误：通过 vnode 检查组件实例
const vnode = h(MyComponent)
console.log(vnode.component) // 内部属性
console.log(vnode.appContext) // 内部属性
```

**正确示例：**
```javascript
import { h } from 'vue'

export default {
  setup(props, { slots }) {
    return () => {
      const slotContent = slots.default?.()

      // 正确：只使用文档化的属性
      if (slotContent?.[0]) {
        const vnode = slotContent[0]
        console.log(vnode.type)     // 安全：元素类型或组件
        console.log(vnode.props)    // 安全：props 对象
        console.log(vnode.children) // 安全：子元素
        console.log(vnode.key)      // 安全：key prop
      }

      return h('div', slotContent)
    }
  }
}
```

```javascript
import { h, ref, onMounted } from 'vue'

export default {
  setup() {
    // 正确：使用模板 refs 进行 DOM 访问
    const divRef = ref(null)

    onMounted(() => {
      // 安全访问 DOM 元素的方式
      console.log(divRef.value.tagName)
    })

    return () => h('div', { ref: divRef }, 'Content')
  }
}
```

## 文档化的 VNode 属性

| 属性 | 类型 | 描述 |
|----------|------|-------------|
| `type` | `string \| Component` | 元素标签名或组件定义 |
| `props` | `object \| null` | 传递给 vnode 的 props |
| `children` | `any` | 子 vnodes、文本或插槽 |
| `key` | `string \| number \| null` | 用于列表渲染的 key |

## 安全的 VNode 检查模式

```javascript
import { h, isVNode } from 'vue'

export default {
  setup(props, { slots }) {
    return () => {
      const children = slots.default?.() || []

      // 安全：检查某物是否是 vnode
      children.forEach(child => {
        if (isVNode(child)) {
          // 安全：检查 vnode 类型
          if (typeof child.type === 'string') {
            console.log('元素：', child.type)
          } else if (typeof child.type === 'object') {
            console.log('组件：', child.type.name)
          }

          // 安全：读取 props
          if (child.props?.class) {
            console.log('有 class：', child.props.class)
          }
        }
      })

      return h('div', children)
    }
  }
}
```

## 为什么这很重要

Vue 的内部 vnode 结构可能因以下原因变更：
- 性能优化
- 新功能实现
- Bug 修复
- Tree-shaking 改进

依赖内部属性的代码在升级 Vue 版本时会静默损坏或抛出错误。文档化的属性是 Vue 公共 API 的一部分，保证保持稳定。

## 参考

- [Vue.js 渲染函数 API](https://vuejs.org/api/render-function.html)
- [Vue.js 渲染函数 - 虚拟 DOM](https://vuejs.org/guide/extras/render-function.html#the-virtual-dom)
