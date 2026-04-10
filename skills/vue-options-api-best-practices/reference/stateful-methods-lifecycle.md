---
title: 在生命周期钩子中创建有状态方法
impact: MEDIUM
impactDescription: methods 中的防抖/节流等有状态函数会在所有组件实例之间共享
type: capability
tags: [vue3, options-api, debounce, throttle, lifecycle, cleanup]
---

# 在生命周期钩子中创建有状态方法

**影响级别：中等** - 如果直接在 `methods` 选项中定义防抖、节流或其他有状态函数，该组件的所有实例将共享相同的函数状态。这会导致组件列表中出现竞态条件和 bug。

当组件被重用时（例如在 v-for 中），每个实例都需要自己的防抖/节流函数。在 `created()` 钩子中定义这些函数，并在 `unmounted()` 中清理它们，以防止内存泄漏。

## 任务清单

- [ ] 永远不要直接在 `methods` 中定义防抖/节流函数
- [ ] 在 `created()` 生命周期钩子中创建有状态函数
- [ ] 在 `unmounted()` 中始终清理（取消定时器）

**错误示例：**
```javascript
import { debounce } from 'lodash-es'

export default {
  methods: {
    // 错误：所有组件实例共享这个防抖函数！
    // 如果在 v-for 中使用，点击一个按钮会影响所有实例
    handleClick: debounce(function() {
      this.performSearch()
    }, 500)
  }
}
```

**正确示例：**
```javascript
import { debounce } from 'lodash-es'

export default {
  created() {
    // 正确：每个实例获得自己的防抖函数
    this.debouncedSearch = debounce(this.performSearch, 500)
  },
  unmounted() {
    // 正确：清理以防止内存泄漏和陈旧调用
    this.debouncedSearch.cancel()
  },
  methods: {
    handleClick() {
      this.debouncedSearch()
    },
    performSearch() {
      // 实际搜索逻辑
    }
  }
}
```

## 参考资料
- [Vue.js 响应式基础 - 有状态方法](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#stateful-methods)
