---
title: v-for 范围迭代从 1 开始，而不是 0
impact: LOW
impactDescription: 与从 0 开始的 JavaScript 数组不同，v-for 与数字一起使用时从 1 开始
type: gotcha
tags: [vue3, v-for, 列表渲染, 范围]
---

# v-for 范围迭代从 1 开始，而不是 0

**影响级别: LOW** - 当使用 `v-for` 与数字（范围迭代）时，迭代从 `1` 开始，而不是 `0`。这与典型的 JavaScript 行为不同，数组是从 0 开始索引的。

这个陷阱通常在生成的数字用于计算或数组索引时导致 off-by-one 错误。

## 任务清单

- [ ] 记住 `v-for="n in 10"` 生成 1 到 10，而不是 0 到 9
- [ ] 当使用范围值进行数组索引时，减去 1：`items[n - 1]`
- [ ] 如果你需要从 0 开始的索引，考虑创建计算数组

**错误的假设：**
```html
<!-- 开发者期望 0-9，但得到 1-10 -->
<span v-for="n in 10">{{ n }}</span>
<!-- 输出: 1 2 3 4 5 6 7 8 9 10 -->

<!-- 错误：用于数组访问时的 off-by-one 错误 -->
<li v-for="n in items.length" :key="n">
  {{ items[n].name }}  <!-- 错误！当长度为 10 时 items[10] 是 undefined -->
</li>
```

**正确：**
```html
<!-- 正确理解：基于 1 的范围 -->
<span v-for="n in 10" :key="n">{{ n }}</span>
<!-- 输出: 1 2 3 4 5 6 7 8 9 10 -->

<!-- 正确：调整索引用于数组访问 -->
<li v-for="n in items.length" :key="n">
  {{ items[n - 1].name }}  <!-- n-1 转换为基于 0 -->
</li>

<!-- 更好：直接迭代数组 -->
<li v-for="(item, index) in items" :key="item.id">
  {{ index + 1 }}. {{ item.name }}  <!-- index 是基于 0 的，加 1 用于显示 -->
</li>
```

```html
<!-- 用于重复元素（不涉及数组）的范围 -->
<div v-for="n in 3" :key="n" class="skeleton-row">
  Loading placeholder {{ n }} of 3...
</div>
<!-- 输出: Loading placeholder 1 of 3, 2 of 3, 3 of 3 -->
```

## 范围迭代何时有用

- 渲染固定数量的占位符/骨架屏元素
- 创建分页按钮：`v-for="page in totalPages"`
- 生成星级评分：`v-for="star in 5"`
- 重复模板结构设定次数

## 参考

- [Vue.js 列表渲染 - v-for 与范围](https://vuejs.org/guide/essentials/list.html#v-for-with-a-range)
