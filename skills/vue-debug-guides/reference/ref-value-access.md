---
title: 在 JavaScript 中访问 ref() 时始终使用 .value
impact: HIGH
impactDescription: 忘记 .value 会导致响应式状态更新中的静默失败和 bug
type: capability
tags: [vue3, reactivity, ref, composition-api]
---

# 在 JavaScript 中访问 ref() 时始终使用 .value

**影响等级：高** - 忘记 `.value` 会导致静默失败，其中状态更新不触发响应性，导致难以调试的问题。

在 Vue 3 的组合式 API 中使用 `ref()` 时，响应式值被包装在对象中，必须在 JavaScript 代码中通过 `.value` 访问。然而，在模板中，Vue 自动解包 refs，所以那里不需要 `.value`。这种不一致是常见的 bug 来源。

## 任务清单

- [ ] 在 `<script>` 或 `.js`/`.ts` 文件中读取或写入 ref 值时始终使用 `.value`
- [ ] 在 `<template>` 中永远不要使用 `.value` - Vue 在那里自动解包
- [ ] 传递 refs 给函数时，决定是传递 ref 对象还是 `.value`
- [ ] 使用 IDE/TypeScript 早期捕获缺失的 `.value` 错误

**错误示例：**
```javascript
import { ref } from 'vue'

const count = ref(0)

// 这些不像预期那样工作
count++           // 试图递增 ref 对象，而不是值
count = 5         // 重新赋值变量，失去响应性
console.log(count) // 记录 "[object Object]"，而不是数字

const items = ref([1, 2, 3])
items.push(4)     // 错误：push 不是函数
```

**正确示例：**
```javascript
import { ref } from 'vue'

const count = ref(0)

// 在 JavaScript 中始终使用 .value
count.value++           // 正确地递增到 1
count.value = 5         // 正确地设置为 5
console.log(count.value) // 记录 "5"

const items = ref([1, 2, 3])
items.value.push(4)     // 正确地将 4 添加到数组
```

```vue
<template>
  <!-- 在模板中，不需要 .value - Vue 自动解包 -->
  <p>{{ count }}</p>
  <button @click="count++">递增</button>
</template>
```

## 参考

- [Vue.js 响应式基础 - ref()](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#ref)
