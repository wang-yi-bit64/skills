---
title: Vue 组合式 API 运行一次，不像 React Hooks
impact: MEDIUM
impactDescription: 理解这个差异防止过度工程和不适用于 Vue 的 React 模式
type: gotcha
tags: [vue3, composition-api, react-hooks, setup, stale-closure]
---

# Vue 组合式 API 运行一次，不像 React Hooks

**影响级别：中等** - Vue 的 `setup()` 或 `<script setup>` 每个组件实例只执行一次，而 React Hooks 在每次渲染时运行。来自 React 的开发者经常应用不必要的适得其反的模式（依赖数组、过度记忆化、useCallback）。

理解这个根本差异对于编写惯用 Vue 代码至关重要。Vue 的方法消除了困扰 React 应用程序的整类错误（过时闭包、穷尽依赖）。

## 任务清单

- [ ] 不要实现"依赖数组" - Vue 自动跟踪依赖
- [ ] 不要包装"useCallback"等效的函数 - Vue 中不需要
- [ ] 不要使用"useMemo"模式 - Vue 的 `computed()` 自动处理
- [ ] 理解 Vue 中的闭包不会像 React 中那样"过时"
- [ ] 不要担心"调用顺序" - Vue 组合式函数可以有条件

**在 Vue 中要避免的 React 模式：**
```javascript
// 这些模式在 Vue 中是不必要的 - 它们解决 React 特定问题

// 错误：尝试实现依赖数组（React 模式）
watch(
  [dep1, dep2, dep3],  // Vue 在 watchEffect 中自动跟踪依赖
  () => {
    // ...
  }
)
// 除非你特别想控制哪些依赖触发监视器，
// 否则优先使用 watchEffect() 自动跟踪

// 错误：像 useCallback 一样记忆化回调
const memoizedHandler = computed(() => {
  return () => doSomething(state.value)
})
// 在 Vue 中，只需正常定义函数 - 不需要记忆化

// 错误：担心过时闭包
function useData() {
  const data = ref(null)

  // 在 React 中，这可能捕获过时的 'data' - Vue 中不会！
  // Vue refs 总是最新的
  const handler = () => {
    console.log(data.value)  // 总是获取当前值
  }

  return { data, handler }
}
```

**正确的 Vue 模式：**
```javascript
import { ref, computed, watchEffect } from 'vue'

// 正确：使用 watchEffect 自动依赖跟踪
const query = ref('')
const filter = ref('all')

watchEffect(() => {
  // Vue 自动检测这依赖于 query 和 filter
  // 不需要依赖数组！
  fetchResults(query.value, filter.value)
})

// 正确：computed() 自动处理记忆化
const expensiveResult = computed(() => {
  // 只在实际依赖变化时重新计算
  return heavyComputation(data.value)
})

// 正确：函数不需要记忆化
function handleClick() {
  count.value++
}
// 直接使用即可 - 不需要 useCallback 包装
// <button @click="handleClick">

// 正确：闭包总是访问当前值
const count = ref(0)
const message = ref('')

function logState() {
  // 这总是记录当前值，从不过时
  console.log(`Count: ${count.value}, Message: ${message.value}`)
}

setTimeout(() => {
  logState()  // 即使稍后调用也获取当前值
}, 5000)
```

## Vue 相比 React Hooks 的优势

```javascript
// 1. 没有过时闭包问题
const count = ref(0)

onMounted(() => {
  setInterval(() => {
    // React 中：需要 useRef 或依赖数组以避免过时值
    // Vue 中：count.value 总是最新的
    console.log(count.value)
  }, 1000)
})

// 2. 组合式函数可以有条件
if (featureEnabled) {
  const { data } = useSomeFeature()  // 这在 Vue 中是可以的！
}
// React 中："Hooks 不能有条件" - Vue 中不是问题

// 3. 没有穷尽依赖 linting 麻烦
watchEffect(() => {
  // 使用任何响应式值 - Vue 自动全部跟踪
  // 没有 ESLint 规则大喊缺少依赖
  doSomething(a.value, b.value, c.value)
})

// 4. 默认情况下子组件不需要记忆化
// Vue 的响应式系统只更新实际变化的内容
// 大多数情况下不需要 React.memo() 等效物
```

## Vue 模式何时不同

```javascript
// Setup 运行一次 - 所以初始化发生一次
<script setup>
import { ref, onMounted } from 'vue'

// 此代码在组件创建时运行一次
const data = ref(null)
console.log('Setup running')  // 只记录一次

onMounted(() => {
  console.log('Mounted')  // 只记录一次
})

// 如果你需要某些东西在每次响应式变化时运行，
// 使用 watch 或 watchEffect
watchEffect(() => {
  // 当依赖变化时这运行
  console.log('Data changed:', data.value)
})
</script>
```

## 参考资料
- [组合式 API 常见问题 - 与 React Hooks 的关系](https://vuejs.org/guide/extras/composition-api-faq.html#relationship-with-react-hooks)
- [响应式基础](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
