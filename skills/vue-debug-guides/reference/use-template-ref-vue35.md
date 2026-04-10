---
title: 在 Vue 3.5+ 中使用 useTemplateRef 处理模板 Refs
impact: MEDIUM
impactDescription: 传统 ref 模式因名称匹配要求容易出错
type: best-practice
tags: [vue3, vue35, template-refs, useTemplateRef, composition-api]
---

# 在 Vue 3.5+ 中使用 useTemplateRef 处理模板 Refs

**影响程度：中等** - 在 Vue 3.5 之前，模板 refs 需要声明一个 `ref()`，其名称必须与模板中 ref 属性的值完全匹配。这种脆弱的连接在重构时可能会静默断开。Vue 3.5 的 `useTemplateRef()` 通过显式绑定和更好的 TypeScript 支持消除了这个问题。

传统模式在名称不匹配时不会产生错误或警告——ref 只是静默保持为 null，导致令人困惑的调试过程。

## 任务清单

- [ ] 在 Vue 3.5+ 项目中使用 `useTemplateRef('ref-name')`
- [ ] 第一个参数必须与模板中 ref 属性值完全匹配
- [ ] IDE 支持为可用的 ref 名称提供自动补全
- [ ] TypeScript 自动推断元素类型

**错误（传统模式）：**
```vue
<script setup>
import { ref, onMounted } from 'vue'

// 脆弱：变量名必须与模板 ref 值完全匹配
const input = ref(null)

// 危险：重构后名称可能不匹配
const inputElement = ref(null) // 变量已重命名...

onMounted(() => {
  // 没有错误 - 只是静默为 null！
  inputElement.value?.focus() // 什么都不做
})
</script>

<template>
  <!-- 但模板仍使用旧名称 -->
  <input ref="input" />
</template>
```

```vue
<script setup>
import { ref } from 'vue'

// 拼写错误：'inupt' 而不是 'input' - 没有警告！
const inupt = ref(null)
</script>

<template>
  <input ref="input" />
  <!-- inupt.value 永远是 null -->
</template>
```

**正确（Vue 3.5+）：**
```vue
<script setup>
import { useTemplateRef, onMounted } from 'vue'

// 正确：显式绑定 - 参数匹配模板 ref
const inputElement = useTemplateRef('my-input')

onMounted(() => {
  inputElement.value?.focus()
})
</script>

<template>
  <!-- ref 名称通过 useTemplateRef 参数显式连接 -->
  <input ref="my-input" />
</template>
```

```vue
<script setup>
import { useTemplateRef, onMounted } from 'vue'

// 好处：
// 1. 变量名与 ref 属性独立
// 2. IDE 自动补全可用的 ref 名称
// 3. TypeScript 推断正确的元素类型
// 4. 参数中的拼写错误会导致可见错误

const searchInput = useTemplateRef('search-box')
const submitButton = useTemplateRef('submit-btn')

onMounted(() => {
  // TypeScript 知道这些是 HTMLInputElement 和 HTMLButtonElement
  searchInput.value?.focus()
  submitButton.value?.disabled = false
})
</script>

<template>
  <input ref="search-box" type="search" />
  <button ref="submit-btn">提交</button>
</template>
```

## 限制：v-for Refs

`useTemplateRef()` **不能**与 `v-for` refs 一起使用。循环中收集多个元素引用时必须使用传统的 `ref()` 模式。

```vue
<script setup>
import { ref, onMounted } from 'vue'

// v-for refs 需要传统模式
const itemRefs = ref([])

onMounted(() => {
  // itemRefs.value 是 DOM 元素数组
  itemRefs.value.forEach(el => {
    console.log(el.textContent)
  })
})
</script>

<template>
  <ul>
    <li v-for="item in items" ref="itemRefs" :key="item.id">
      {{ item.text }}
    </li>
  </ul>
</template>
```

**为什么存在此限制：** 使用 `v-for` 时，Vue 会用元素数组填充 ref。`useTemplateRef()` API 是为单个元素引用设计的，不支持 `v-for` 所需的数组填充机制。

## 迁移指南

```vue
<!-- 之前（Vue < 3.5） -->
<script setup>
import { ref } from 'vue'
const myElement = ref(null) // 名称必须匹配模板
</script>
<template>
  <div ref="myElement"></div>
</template>

<!-- 之后（Vue 3.5+） -->
<script setup>
import { useTemplateRef } from 'vue'
const element = useTemplateRef('my-element') // 任意变量名
</script>
<template>
  <div ref="my-element"></div>
</template>
```

## 参考资料
- [Vue.js 模板 Refs - 组合式 API](https://vuejs.org/guide/essentials/template-refs.html#accessing-the-refs)
- [Vue 3.5 发布说明](https://blog.vuejs.org/posts/vue-3-5)
