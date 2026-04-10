---
title: 永远不要在选项式 API 生命周期钩子中使用箭头函数
impact: HIGH
impactDescription: 生命周期钩子中的箭头函数会破坏 `this` 绑定到组件实例
type: capability
tags: [vue3, vue2, options-api, lifecycle, arrow-functions, this-binding, mounted, created]
---

# 永远不要在选项式 API 生命周期钩子中使用箭头函数

**影响级别：高** - 在选项式 API 的生命周期钩子中使用箭头函数会阻止 Vue 将 `this` 绑定到组件实例。这会导致 `this` 为 `undefined` 或引用错误的上下文，在访问组件数据、方法或其他属性时导致运行时错误。

箭头函数从其封闭作用域词法绑定 `this`。Vue 的选项式 API 生命周期钩子（created、mounted、updated、unmounted 等）需要普通函数，这样 Vue 才能在运行时将 `this` 设置为组件实例。

## 任务清单

- [ ] 始终为选项式 API 生命周期钩子使用普通函数语法
- [ ] 使用 ES6 方法简写（推荐）以获得更简洁的代码
- [ ] 生命周期钩子内部可以使用箭头函数作为回调

**错误示例：**
```javascript
export default {
  data() {
    return { message: 'Hello' }
  },
  // 错误：箭头函数 - `this` 将是 undefined
  created: () => {
    console.log(this.message) // 错误：无法读取未定义的属性 'message'
  },
  // 错误：mounted 使用箭头函数
  mounted: () => {
    this.initializePlugin() // 错误：this.initializePlugin 不是函数
  },
  // 错误：beforeUnmount 使用箭头函数
  beforeUnmount: () => {
    this.cleanup() // 会失败！
  },
  methods: {
    initializePlugin() { /* ... */ },
    cleanup() { /* ... */ }
  }
}
```

**正确示例：**
```javascript
export default {
  data() {
    return { message: 'Hello' }
  },
  // 正确：ES6 方法简写（推荐）
  created() {
    console.log(this.message) // 有效！this 指向组件实例
  },
  // 正确：普通函数表达式
  mounted: function() {
    this.initializePlugin() // 有效！
  },
  // 正确：方法简写
  beforeUnmount() {
    this.cleanup() // 有效！
  },
  methods: {
    initializePlugin() {
      // 箭头函数在生命周期钩子内部作为回调是允许的
      this.$nextTick(() => {
        this.isReady = true // 箭头函数继承 mounted 的 `this`
      })
    },
    cleanup() { /* ... */ }
  }
}
```

## 所有受影响的生命周期钩子

以下选项式 API 钩子**不能**使用箭头函数：
- `beforeCreate`
- `created`
- `beforeMount`
- `mounted`
- `beforeUpdate`
- `updated`
- `beforeUnmount`（Vue 3）/ `beforeDestroy`（Vue 2）
- `unmounted`（Vue 3）/ `destroyed`（Vue 2）
- `activated`
- `deactivated`
- `errorCaptured`
- `renderTracked`
- `renderTriggered`

## 参考资料
- [Vue.js 生命周期钩子](https://vuejs.org/guide/essentials/lifecycle.html)
- [Vue.js 选项生命周期](https://vuejs.org/api/options-lifecycle.html)
