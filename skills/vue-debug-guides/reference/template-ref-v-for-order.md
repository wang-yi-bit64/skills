---
title: v-for 中的模板 Ref 数组顺序不保证与源数组一致
impact: MEDIUM
impactDescription: 从 v-for 收集的 ref 可能与源数组顺序不一致，导致基于索引的 bug
type: gotcha
tags: [vue3, template-refs, v-for, arrays, ordering]
---

# v-for 中的模板 Ref 数组顺序不保证与源数组一致

**影响级别: MEDIUM** - 在 `v-for` 中使用模板 ref 时，Vue 会将元素引用收集到一个数组中。但是，此数组不能保证与源数组具有相同的顺序。依赖基于索引的访问可能导致微妙的 bug。

这个陷阱并不明显，当开发者认为 ref 数组与其数据顺序匹配时，会导致难以调试的问题。

> **警告: `useTemplateRef()` 在 Vue 3.5 中不能与 v-for ref 一起使用**
>
> `useTemplateRef()` API 在与 v-for 中的 ref 一起使用时返回 `null`。这是一个已知的限制。你必须使用带有匹配模板 ref 名称的旧版 `ref()` 模式：
>
> ```ts
> // 与 v-for 一起使用不工作 - 返回 null
> const itemRefs = useTemplateRef('items')
>
> // 与 v-for 一起使用有效 - 改用此模式
> const items = ref([])  // 名称必须与模板中的 ref="items" 匹配
> ```
>
> 本规则中的示例为了说明目的展示了 `useTemplateRef()`，但实际上你应该对 v-for 场景使用旧版 `ref()` 模式，直到此限制得到解决。

## 任务清单

- [ ] 永远不要假设 ref 数组索引与源数据数组索引匹配
- [ ] 使用 data 属性或其他标识符将 ref 与数据关联
- [ ] 对于需要有序访问的复杂场景，考虑使用函数 ref
- [ ] 使用动态列表操作（添加、删除、重排）测试以验证行为

**错误示例：**
```vue
<script setup>
import { ref, useTemplateRef, onMounted } from 'vue'

const items = ref(['First', 'Second', 'Third'])
const itemRefs = useTemplateRef('items')

onMounted(() => {
  // 错误: 假设 itemRefs[0] 对应 items[0]
  // 顺序不能保证匹配!
  items.value.forEach((item, index) => {
    console.log(`${item}: `, itemRefs.value[index]) // 可能是错误的元素!
  })
})
</script>

<template>
  <ul>
    <li v-for="item in items" ref="items" :key="item">
      {{ item }}
    </li>
  </ul>
</template>
```

**正确示例：**
```vue
<script setup>
import { ref, useTemplateRef, onMounted } from 'vue'

const items = ref([
  { id: 1, text: 'First' },
  { id: 2, text: 'Second' },
  { id: 3, text: 'Third' }
])
const itemRefs = useTemplateRef('items')

onMounted(() => {
  // 正确: 使用 data 属性来识别元素
  itemRefs.value.forEach(el => {
    const id = el.dataset.id
    const item = items.value.find(i => i.id === Number(id))
    console.log(`${item.text}: `, el)
  })
})
</script>

<template>
  <ul>
    <li
      v-for="item in items"
      ref="items"
      :key="item.id"
      :data-id="item.id"
    >
      {{ item.text }}
    </li>
  </ul>
</template>
```

```vue
<script setup>
import { ref, onMounted, onBeforeUpdate } from 'vue'

const items = ref(['First', 'Second', 'Third'])
const itemRefs = ref(new Map())

// 正确: 使用函数 ref 以获得精确控制
function setItemRef(el, item) {
  if (el) {
    itemRefs.value.set(item, el)
  } else {
    itemRefs.value.delete(item)
  }
}

// 在每次更新前重置以处理移除的项
onBeforeUpdate(() => {
  itemRefs.value.clear()
})

onMounted(() => {
  // 通过关联的数据项访问 ref
  items.value.forEach(item => {
    const el = itemRefs.value.get(item)
    console.log(`${item}: `, el)
  })
})
</script>

<template>
  <ul>
    <li
      v-for="item in items"
      :key="item"
      :ref="(el) => setItemRef(el, item)"
    >
      {{ item }}
    </li>
  </ul>
</template>
```

```vue
<script setup>
import { ref, useTemplateRef, onMounted } from 'vue'

const items = ref(['First', 'Second', 'Third'])
const itemRefs = useTemplateRef('items')

// 正确: 如果顺序很重要，按 DOM 位置对 ref 排序
onMounted(() => {
  const sortedRefs = [...itemRefs.value].sort((a, b) => {
    // 使用 compareDocumentPosition 按 DOM 顺序排序
    return a.compareDocumentPosition(b) & Node.DOCUMENT_POSITION_FOLLOWING ? -1 : 1
  })

  // 现在 sortedRefs 匹配视觉/DOM 顺序
  sortedRefs.forEach((el, index) => {
    console.log(`位置 ${index}: `, el.textContent)
  })
})
</script>

<template>
  <ul>
    <li v-for="item in items" ref="items" :key="item">
      {{ item }}
    </li>
  </ul>
</template>
```

## 参考资料
- [Vue.js 模板 Refs - v-for 中的 Refs](https://vuejs.org/guide/essentials/template-refs.html#refs-inside-v-for)
