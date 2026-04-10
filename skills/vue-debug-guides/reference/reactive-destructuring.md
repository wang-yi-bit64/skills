---
title: 永远不要直接解构 reactive() 对象
impact: HIGH
impactDescription: 解构 reactive 对象会破坏响应性 - 变化不会触发更新
type: capability
tags: [vue3, reactivity, reactive, composition-api, destructuring]
---

# 永远不要直接解构 reactive() 对象

**影响等级：高** - 解构 `reactive()` 对象会破坏响应式连接。更新解构的变量不会触发 UI 更新，导致显示陈旧数据。

Vue 的 `reactive()` 使用 JavaScript Proxy 来追踪属性访问。当你解构时，你从 Proxy 中提取原始值，失去了响应式连接。当从组合式函数或导入状态解构时，这尤其危险。

## 任务清单

- [ ] 如果你需要响应性，永远不要直接解构响应式对象
- [ ] 在解构之前使用 `toRefs()` 将响应式对象属性转换为 refs
- [ ] 考虑使用 `ref()` 而不是 `reactive()` 来完全避免这个陷阱
- [ ] 从组合式函数导入状态时，检查它是否是响应式的再解构

**错误示例：**
```javascript
import { reactive } from 'vue'

const state = reactive({
  count: 0,
  name: 'Vue'
})

// 错误：解构破坏响应性
const { count, name } = state

// 这些更新在原始状态上工作...
state.count++  // state.count 现在是 1

// ...但解构的变量不会更新
console.log(count)  // 仍然是 0！失去响应性
```

```javascript
// 错误：从组合式函数解构
function useCounter() {
  const state = reactive({ count: 0 })
  return state
}

const { count } = useCounter()  // count 现在是一个非响应式原始值
```

**正确示例：**
```javascript
import { reactive, toRefs } from 'vue'

const state = reactive({
  count: 0,
  name: 'Vue'
})

// 正确：使用 toRefs() 保持响应性
const { count, name } = toRefs(state)

state.count++
console.log(count.value)  // 1 - 响应性保留！（注意：现在需要 .value）
```

```javascript
// 正确：从组合式函数返回 toRefs
function useCounter() {
  const state = reactive({ count: 0 })
  return toRefs(state)  // 现在安全地解构
}

const { count } = useCounter()  // count 现在是一个 ref，响应性保留
```

```javascript
// 替代方案：完全避免这个问题，直接使用 ref()
import { ref } from 'vue'

const count = ref(0)
const name = ref('Vue')

// 不需要解构，没有陷阱
```

## 参考

- [Vue.js 响应式基础 - reactive()](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#reactive)
- [Vue.js 响应式 API - toRefs()](https://vuejs.org/api/reactivity-utilities.html#torefs)
