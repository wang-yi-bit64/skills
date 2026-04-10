---
title: 在计算属性中使用 reverse() 或 sort() 前先复制数组
impact: MEDIUM
impactDescription: reverse() 和 sort() 会改变原始数组，导致计算属性 getter 中意外的副作用
type: gotcha
tags: [vue3, v-for, computed, 数组, 变更, 列表渲染]
---

# 在计算属性中使用 reverse() 或 sort() 前先复制数组

**影响级别: MEDIUM** - `reverse()` 和 `sort()` 方法会原地变更原始数组。当直接在计算属性 getter 中使用时，这会导致源数组被修改，导致无限响应式循环或不正确的数据状态。

计算属性应该是纯的 - 它们计算值而没有副作用。在计算属性 getter 内部变更源数据违反了这一原则，导致不可预测的行为。

## 任务清单

- [ ] 在计算属性中对 `reverse()` 或 `sort()` 调用前始终创建数组副本
- [ ] 使用展开运算符 `[...array]` 或 `Array.from(array)` 或 `array.slice()` 来复制
- [ ] 这适用于在计算属性 getter 中使用的任何原地变更方法
- [ ] 考虑使用 `toSorted()` 和 `toReversed()`（ES2023），它们返回新数组

**错误：**
```javascript
const numbers = ref([1, 2, 3, 4, 5])

// 错误：变更原始数组
const reversedNumbers = computed(() => {
  return numbers.value.reverse()  // 修改了 numbers.value！
})

// 错误：sort 有相同问题
const sortedItems = computed(() => {
  return items.value.sort((a, b) => a.name.localeCompare(b.name))
})
```

**正确：**
```javascript
const numbers = ref([1, 2, 3, 4, 5])

// 正确：先用展开运算符创建副本
const reversedNumbers = computed(() => {
  return [...numbers.value].reverse()
})

// 正确：排序前先复制
const sortedItems = computed(() => {
  return [...items.value].sort((a, b) => a.name.localeCompare(b.name))
})

// 正确：使用 slice() 复制
const reversedNumbers = computed(() => {
  return numbers.value.slice().reverse()
})

// 正确：ES2023 非变更方法（如果支持）
const reversedNumbers = computed(() => {
  return numbers.value.toReversed()
})

const sortedItems = computed(() => {
  return items.value.toSorted((a, b) => a.price - b.price)
})
```

## 也适用于模板中使用的方法

当在嵌套 v-for 循环中使用方法过滤/排序时，相同规则适用：

```javascript
// 正确：不变更的方法
function getSortedChildren(parent) {
  return [...parent.children].sort((a, b) => a.order - b.order)
}
```

```html
<ul v-for="parent in parents" :key="parent.id">
  <li v-for="child in getSortedChildren(parent)" :key="child.id">
    {{ child.name }}
  </li>
</ul>
```

## 参考

- [Vue.js 列表渲染 - 显示过滤/排序结果](https://vuejs.org/guide/essentials/list.html#displaying-filtered-sorted-results)
