---
title: 当元素卸载时模板 Ref 变为 null
impact: MEDIUM
impactDescription: 当条件渲染的元素被移除时，Ref 变为 null，如果不处理会导致错误
type: gotcha
tags: [vue3, 模板ref, v-if, 监听器, 条件渲染]
---

# 当元素卸载时模板 Ref 变为 null

**影响级别: MEDIUM** - 当在 `v-if` 中使用模板 ref 时，当元素卸载时 ref 变为 `null`。访问这些 ref 的监听器和效果必须处理 null 情况以避免运行时错误。

这对于 `watchEffect` 来说特别棘手，因为它自动运行，并且可能在 ref 为 null 时执行。

## 任务清单

- [ ] 使用 v-if 时始终在访问 ref 属性之前检查 null
- [ ] 在监听器中显式处理 null 情况（元素卸载或尚未挂载）
- [ ] 如果需要持久化的 ref 访问，考虑 v-show 是否更合适
- [ ] 在不确定的上下文中使用可选链（?.）访问 ref 属性

**错误：**
```vue
<script setup>
import { ref, watchEffect } from 'vue'

const inputEl = ref(null)
const showInput = ref(true)

// 错误：无 null 检查 - 当 v-if 为 false 时会出错
watchEffect(() => {
  inputEl.value.focus() // 当 showInput 为 false 时 TypeError
})
</script>

<template>
  <input v-if="showInput" ref="inputEl" />
  <button @click="showInput = !showInput">Toggle</button>
</template>
```

**正确：**
```vue
<script setup>
import { ref, watchEffect } from 'vue'

const inputEl = ref(null)
const showInput = ref(true)

// 正确：同时处理挂载和卸载状态
watchEffect(() => {
  if (inputEl.value) {
    inputEl.value.focus()
  } else {
    // 元素尚未挂载，或已被 v-if 卸载
    console.log('Input element not available')
  }
})
</script>

<template>
  <input v-if="showInput" ref="inputEl" />
  <button @click="showInput = !showInput">Toggle</button>
</template>
```

```vue
<script setup>
import { ref, watch } from 'vue'

const inputEl = ref(null)
const showInput = ref(true)

// 正确：监听 ref 并显式处理 null
watch(inputEl, (el) => {
  if (el) {
    el.focus()
  }
})
</script>

<template>
  <input v-if="showInput" ref="inputEl" />
</template>
```

```vue
<script setup>
import { useTemplateRef, watchEffect } from 'vue'

// Vue 3.5+ 方法
const input = useTemplateRef('my-input')

// 正确：使用可选链进行安全访问
watchEffect(() => {
  input.value?.focus()
})
</script>

<template>
  <input v-if="showInput" ref="my-input" />
</template>
```

```vue
<script setup>
import { ref, onMounted } from 'vue'

const inputEl = ref(null)
const showInput = ref(true)

// 替代方案：如果需要一致的 ref 访问，使用 v-show
// v-show 保持元素在 DOM 中，只是用 CSS 隐藏它
</script>

<template>
  <!-- 元素始终存在于 DOM 中，ref 从不为 null -->
  <input v-show="showInput" ref="inputEl" />
</template>
```

## 参考

- [Vue.js 模板 Ref](https://vuejs.org/guide/essentials/template-refs.html)
