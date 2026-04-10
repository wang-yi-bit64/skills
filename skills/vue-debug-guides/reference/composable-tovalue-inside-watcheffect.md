---
title: 在 watchEffect 中使用 toValue() 访问 MaybeRef 值
impact: HIGH
impactDescription: 在 watchEffect 中直接访问 MaybeRef 不会建立正确的响应式依赖
type: capability
tags: [vue3, composables, watchEffect, MaybeRef, toValue, 响应式]
---

# 在 watchEffect 中使用 toValue() 访问 MaybeRef 值

**影响级别: HIGH** - 当组合式函数接收 `MaybeRef` 或 `MaybeRefOrGetter` 作为参数时，在 `watchEffect` 内部直接访问它们不会建立正确的响应式依赖。你需要使用 `toValue()` 来正确跟踪依赖。

## 任务清单

- [ ] 在 watchEffect 中使用 `toValue()` 访问 MaybeRef 参数
- [ ] 在组合式函数中使用 `toValue()` 处理 MaybeRef/MaybeRefOrGetter
- [ ] 使用 `isRef()` 检查并相应处理

**错误代码：**
```javascript
import { watchEffect } from 'vue'

// 错误：直接访问 ref 不建立依赖
function useSearch(query) {
  watchEffect(() => {
    // 错误：query 是 MaybeRef，但直接访问它
    // 不会在 query 改变时触发重新运行
    const results = searchAPI(query.value) // 如果 query 是 ref
    // 或者如果 query 是 ref，query.value 也不会被跟踪
  })
}

// 错误：在 watchEffect 中对 MaybeRef 使用 .value
function useFilteredItems(items) {
  watchEffect(() => {
    // 问题：items 可能是 ref 或普通值
    const filtered = items.value?.filter(i => i.active) // 仅在 items 是 ref 时工作
  })
}
```

**正确代码：**
```javascript
import { watchEffect, toValue, isRef } from 'vue'

// 正确：使用 toValue() 处理 MaybeRef
function useSearch(query) {
  watchEffect(() => {
    // toValue() 正确处理 ref 和普通值
    const q = toValue(query)
    const results = searchAPI(q)
  })
}

// 正确：完整的 MaybeRef/MaybeRefOrGetter 支持
export function useFilteredItems(items) {
  watchEffect(() => {
    // toValue() 处理任何类型的值
    const currentItems = toValue(items)
    if (!currentItems) return

    const filtered = currentItems.filter(item => item.active)
    console.log('Filtered:', filtered.length)
  })
}

// 使用 - ref 或普通值都可以
const items = ref([...])
const filtered = useFilteredItems(items) // 正确跟踪

const plainArray = [...]
const filtered2 = useFilteredItems(plainArray) // 也正确工作
```

## toValue() 的工作原理

```javascript
import { ref, toValue } from 'vue'

const count = ref(1)

// toValue() 统一处理所有类型
toValue(ref(1))    // => 1（解包 ref）
toValue(1)         // => 1（保持原始值）
toValue(() => 2)    // => 2（调用 getter 函数）

// 对于 MaybeRefOrGetter
const getter = () => computeExpensiveValue()
toValue(getter)    // => 调用函数并返回结果
```

## 在 watchEffect 外部使用 toValue()

```javascript
import { computed, watchEffect, toValue } from 'vue'

export function useDebouncedValue(value, delay = 300) {
  const debounced = ref(value.value)

  // 在 watchEffect 中使用 toValue()
  watchEffect(() => {
    const current = toValue(value)

    // 防抖逻辑
    setTimeout(() => {
      debounced.value = current
    }, delay)
  })

  // 也可用于 computed
  const upper = computed(() => toValue(value).toUpperCase())

  return { debounced, upper }
}
```

## 组合式函数示例：useLocalStorage

```javascript
import { ref, watchEffect, toValue } from 'vue'

export function useLocalStorage(key, initialValue) {
  // MaybeRefOrGetter 模式
  const storageValue = ref(
    typeof initialValue === 'function' ? initialValue() : initialValue
  )

  // 在 watchEffect 中使用 toValue() 正确跟踪
  watchEffect(() => {
    const value = toValue(storageValue)
    localStorage.setItem(key, JSON.stringify(value))
  })

  // 从 localStorage 初始化
  const stored = localStorage.getItem(key)
  if (stored !== null) {
    storageValue.value = JSON.parse(stored)
  }

  return storageValue
}

// 使用
const theme = useLocalStorage('theme', 'light') // ref
const count = useLocalStorage('count', () => 0) // getter
```

## 参考

- [Vue.js toValue()](https://vuejs.org/api/reactivity-core.html#tovalue)
- [VueUse - toValue](https://vueuse.org/core/toValue/)
