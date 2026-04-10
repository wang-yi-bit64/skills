---
title: 永远不要在 Methods 选项中使用箭头函数
impact: HIGH
impactDescription: 箭头函数阻止 Vue 将 `this` 绑定到组件实例
type: capability
tags: [vue3, vue2, options-api, methods, this-binding]
---

# 永远不要在 Methods 选项中使用箭头函数

**影响级别：高** - 在 `methods` 选项中使用箭头函数会导致 `this` 为 `undefined` 或指向错误的上下文，在尝试访问组件数据、计算属性或其他方法时导致运行时错误。

箭头函数从其封闭作用域词法绑定 `this`，而不是从定义它们的对象绑定。Vue 的 `methods` 选项需要普通函数，这样 Vue 才能将 `this` 绑定到组件实例。

## 任务清单

- [ ] 始终为选项式 API 中的方法使用普通函数语法
- [ ] 如果使用 ES6 简写，使用方法简写（推荐）
- [ ] 方法内部可以使用箭头函数作为回调

**错误示例：**
```javascript
export default {
  data() {
    return { count: 0 }
  },
  methods: {
    // 错误：箭头函数 - `this` 将是 undefined
    increment: () => {
      this.count++ // 错误：无法读取属性 'count'
    },
    // 错误：箭头函数赋值给属性
    decrement: () => {
      this.count--
    }
  }
}
```

**正确示例：**
```javascript
export default {
  data() {
    return { count: 0 }
  },
  methods: {
    // 正确：ES6 方法简写（推荐）
    increment() {
      this.count++ // 有效！this 指向组件实例
    },
    // 正确：传统函数表达式
    decrement: function() {
      this.count--
    },
    // 箭头函数在方法内部作为回调是允许的
    fetchData() {
      fetch('/api/data')
        .then(response => response.json())
        .then(data => {
          this.data = data // 箭头函数继承 fetchData 的 `this`
        })
    }
  }
}
```

## 参考资料
- [Vue.js Methods - 避免箭头函数](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#methods)
