---
title: 遵循组合式函数命名约定和返回模式
impact: MEDIUM
impactDescription: 不一致的组合式函数模式导致混乱的 API 和解构时的响应性问题
type: best-practice
tags: [vue3, composables, composition-api, naming, conventions, refs]
---

# 遵循组合式函数命名约定和返回模式

**影响级别：中等** - Vue 组合式函数应遵循既定约定：名称前缀为"use"并返回包含 refs（不是响应式对象）的普通对象。返回响应式对象会导致解构时响应性丢失，而不一致的命名使代码更难理解。

## 任务清单

- [ ] 用"use"前缀命名组合式函数（例如，`useMouse`、`useFetch`、`useAuth`）
- [ ] 返回包含 refs 的普通对象，而不是响应式对象
- [ ] 允许解构和对象样式访问
- [ ] 为消费者记录返回的 refs

**错误代码：**
```javascript
// 错误：没有"use"前缀 - 不清楚这是组合式函数
export function mousePosition() {
  const x = ref(0)
  const y = ref(0)
  return { x, y }
}

// 错误：返回响应式对象 - 解构会丢失响应性
export function useMouse() {
  const state = reactive({
    x: 0,
    y: 0
  })
  // 当消费者解构时：const { x, y } = useMouse()
  // x 和 y 变成普通值，而不是响应式的！
  return state
}

// 错误：直接返回单个 ref - API 不一致
export function useCounter() {
  const count = ref(0)
  return count  // 消费者必须在各处使用 .value
}
```

**正确代码：**
```javascript
// 正确："use"前缀并返回包含 refs 的普通对象
export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  function update(event) {
    x.value = event.pageX
    y.value = event.pageY
  }

  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))

  // 返回包含 refs 的普通对象
  return { x, y }
}

// 消费者可以解构并保持响应性
const { x, y } = useMouse()
watch(x, (newX) => console.log('x changed:', newX))  // 工作！

// 或者按对象使用
const mouse = useMouse()
console.log(mouse.x.value)
```

## 使用 reactive() 包装器实现自动解包

如果消费者喜欢自动解包（不需要 `.value`），可以包装结果：

```javascript
import { reactive } from 'vue'
import { useMouse } from './composables/useMouse'

// 在 reactive() 中包装会链接 refs
const mouse = reactive(useMouse())

// 现在访问不需要 .value
console.log(mouse.x)  // 自动解包，仍然响应式

// 但不要从这里解构！
const { x } = reactive(useMouse())  // 错误：再次丢失响应性
```

## 模式：同时返回状态和操作

```javascript
// 带状态和方法组合式函数
export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  const doubleCount = computed(() => count.value * 2)

  function increment() {
    count.value++
  }

  function decrement() {
    count.value--
  }

  function reset() {
    count.value = initialValue
  }

  // 在普通对象中返回所有 refs 和函数
  return {
    count,
    doubleCount,
    increment,
    decrement,
    reset
  }
}

// 使用
const { count, doubleCount, increment, reset } = useCounter(10)
```

## 命名约定示例

| 好名称 | 坏名称 | 原因 |
|--------|--------|------|
| `useFetch` | `fetch` | 与原生 fetch 冲突 |
| `useAuth` | `authStore` | "Store" 暗示 Pinia/Vuex |
| `useLocalStorage` | `localStorage` | 与原生 API 冲突 |
| `useFormValidation` | `validateForm` | 听起来像一次性函数 |
| `useWindowSize` | `getWindowSize` | "get" 暗示同步 getter |

## 参考资料
- [Vue.js 组合式函数 - 约定和最佳实践](https://vuejs.org/guide/reusability/composables.html#conventions-and-best-practices)
- [Vue.js 组合式函数 - 返回值](https://vuejs.org/guide/reusability/composables.html#return-values)
