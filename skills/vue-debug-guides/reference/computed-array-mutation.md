---
title: 避免在计算属性中对数组使用修改方法
impact: HIGH
impactDescription: 计算属性中的数组修改方法会修改源数据导致意外行为
type: capability
tags: [vue3, computed, arrays, mutation, sort, reverse]
---

# 避免在计算属性中对数组使用修改方法

**影响级别：高** - JavaScript 数组方法如 `reverse()`、`sort()`、`splice()`、`push()`、`pop()`、`shift()` 和 `unshift()` 会修改原始数组。在计算属性内对响应式数组直接使用它们会修改你的源数据，导致意外副作用和错误。

## 任务清单

- [ ] 在使用修改方法之前始终创建数组副本
- [ ] 使用展开运算符 `[...array]` 或 `slice()` 复制数组
- [ ] 优先使用非修改替代方法（如果有）
- [ ] 注意哪些数组方法修改 vs 返回新数组

**错误代码：**
```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref([3, 1, 4, 1, 5, 9, 2, 6])
const users = ref([
  { name: 'Alice', age: 30 },
  { name: 'Bob', age: 25 }
])

// 错误：sort() 修改原始数组！
const sortedItems = computed(() => {
  return items.value.sort((a, b) => a - b)
})

// 错误：reverse() 修改原始数组！
const reversedItems = computed(() => {
  return items.value.reverse()
})

// 错误：两个数组现在指向相同的修改数据
// items.value 和 sortedItems.value 是同一个数组
// items.value 和 reversedItems.value 是同一个数组

// 错误：链式修改
const sortedUsers = computed(() => {
  return users.value.sort((a, b) => a.age - b.age)
})
</script>

<template>
  <!-- 原始数组被破坏了！ -->
  <div>Original: {{ items }}</div>
  <div>Sorted: {{ sortedItems }}</div>
</template>
```

**正确代码：**
```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref([3, 1, 4, 1, 5, 9, 2, 6])
const users = ref([
  { name: 'Alice', age: 30 },
  { name: 'Bob', age: 25 }
])

// 正确：展开运算符先创建副本
const sortedItems = computed(() => {
  return [...items.value].sort((a, b) => a - b)
})

// 正确：slice() 也创建副本
const reversedItems = computed(() => {
  return items.value.slice().reverse()
})

// 正确：排序前先复制
const sortedUsers = computed(() => {
  return [...users.value].sort((a, b) => a.age - b.age)
})

// 正确：使用 toSorted() (ES2023) - 非修改
const sortedItemsModern = computed(() => {
  return items.value.toSorted((a, b) => a - b)
})

// 正确：使用 toReversed() (ES2023) - 非修改
const reversedItemsModern = computed(() => {
  return items.value.toReversed()
})
</script>

<template>
  <!-- 原始数组保持完整 -->
  <div>Original: {{ items }}</div>
  <div>Sorted: {{ sortedItems }}</div>
  <div>Reversed: {{ reversedItems }}</div>
</template>
```

## 修改 vs 非修改数组方法

| 修改方法（避免在 Computed 中使用） | 非修改方法（安全） |
|-----------------------------------|-------------------|
| `sort()` | `toSorted()` (ES2023) |
| `reverse()` | `toReversed()` (ES2023) |
| `splice()` | `toSpliced()` (ES2023) |
| `push()` | `concat()` |
| `pop()` | `slice(0, -1)` |
| `shift()` | `slice(1)` |
| `unshift()` | `[item, ...array]` |
| `fill()` | 使用新值的 `map()` |

## ES2023 非修改替代方法

现代 JavaScript（ES2023）提供了常见数组方法的非修改版本：

```javascript
// 这些返回新数组，对计算属性安全
const sorted = array.toSorted((a, b) => a - b)
const reversed = array.toReversed()
const spliced = array.toSpliced(1, 2, 'new')
const withReplaced = array.with(0, 'newFirst')
```

## 嵌套数组的深拷贝

对于可能修改嵌套属性的对象数组：

```javascript
const items = ref([{ name: 'A', values: [1, 2, 3] }])

// 浅拷贝 - 嵌套数组仍然共享
const copied = computed(() => [...items.value])

// 如果需要修改嵌套结构，进行深拷贝
const deepCopied = computed(() => {
  return JSON.parse(JSON.stringify(items.value))
  // 或使用 structuredClone()：
  // return structuredClone(items.value)
})
```

## 参考资料
- [Vue.js 计算属性 - 避免修改计算值](https://vuejs.org/guide/essentials/computed.html#avoid-mutating-computed-value)
- [MDN 数组方法](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
