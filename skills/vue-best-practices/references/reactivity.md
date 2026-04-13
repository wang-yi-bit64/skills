---
title: 响应式核心模式（ref、reactive、Vue.set）
impact: MEDIUM
impactDescription: 清晰的响应式选择保持状态可预测，减少 Vue 2.7 应用中不必要的更新
type: efficiency
tags: [vue2, vue2.7, reactivity, ref, reactive, Vue.set, computed, watch, watchEffect, best-practice]
---

# 响应式核心模式（ref、reactive、Vue.set）

**影响级别：中等** - 首先选择正确的响应式原语，用 `computed` 派生值，仅在副作用时使用侦听器。

## ⚠️ Vue 2.7 响应式限制

Vue 2.7 的响应式系统基于 `Object.defineProperty`，有以下限制：
- **无法检测对象属性的添加/删除：** 需使用 `Vue.set()` / `Vue.delete()` 或 `this.$set()` / `this.$delete()`
- **无法检测数组索引直接赋值：** `arr[0] = newValue` 不会触发更新
- **无法检测数组长度修改：** `arr.length = 0` 不会触发更新
- **响应式解构：** 从 `reactive()` 解构会失去响应性，需使用 `toRefs()`

## 任务清单

- 正确声明响应式状态
  - 为对象/数组/map/set 选择正确的响应式声明方法
- 遵循 `reactive` 最佳实践
  - 避免直接从 `reactive()` 解构
  - 正确侦听 `reactive`
- 遵循 `computed` 最佳实践
  - 优先使用 `computed` 而不是通过 watcher 赋值的派生 ref
  - 将过滤/排序派生逻辑移出模板
  - 使用 `computed` 处理可复用的 class/style 逻辑
  - 保持计算属性 getter 纯（无副作用），将副作用放入 watcher
- 遵循 watcher 最佳实践
  - 使用 `immediate: true` 而不是重复的初始调用
  - 清理 watcher 的异步副作用
- 遵循 Vue 2 响应式限制的处理方式
  - 使用 `Vue.set()` 添加响应式属性
  - 使用 `splice()` 或 `Vue.set()` 修改数组元素

## 正确声明响应式状态

### 为对象/数组选择正确的响应式声明方法

当经常**替换整个值**（`state.value = newObj`）且仍希望内部具有深度响应式时，使用 `ref()`，通常用于：

- 频繁重新赋值的状态（替换获取的对象/列表、重置为默认值、切换预设）。
- 组合式函数返回值，其中更新主要通过 `.value` 重新赋值发生。

当主要**变更属性**且完全替换不常见时，使用 `reactive()`，通常用于：

- "单一状态对象"模式（stores/表单）：`state.count++`、`state.items.push(...)`、`state.user.name = ...`。
- 希望避免 `.value` 并就地更新嵌套字段的情况。

```ts
import { reactive } from 'vue'

const state = reactive({
  count: 0,
  user: { name: 'Alice', age: 30 }
})

state.count++ // ✅ 响应式
state.user.age = 31 // ✅ 响应式
// ❌ 避免替换响应式对象引用：
// state = reactive({ count: 1 })
```

## Vue 2 响应式限制处理

### 添加新属性必须使用 `Vue.set()`

**错误：**
```ts
import { reactive } from 'vue'

const state = reactive({
  user: { name: 'Alice' }
})

// ❌ Vue 2 无法检测新属性添加
state.user.age = 30
```

**正确：**
```ts
import { reactive } from 'vue'
import Vue from 'vue'

const state = reactive({
  user: { name: 'Alice' }
})

// ✅ 使用 Vue.set 添加新属性
Vue.set(state.user, 'age', 30)

// 或在选项式 API 中
this.$set(this.user, 'age', 30)
```

### 修改数组元素必须使用 `splice()` 或 `Vue.set()`

**错误：**
```ts
import { ref } from 'vue'

const items = ref(['a', 'b', 'c'])

// ❌ Vue 2 无法检测索引赋值
items.value[0] = 'x'
```

**正确：**
```ts
import { ref } from 'vue'
import Vue from 'vue'

const items = ref(['a', 'b', 'c'])

// ✅ 方法 1：使用 splice
items.value.splice(0, 1, 'x')

// ✅ 方法 2：使用 Vue.set
Vue.set(items.value, 0, 'x')
```

### 清空数组

**错误：**
```ts
const items = ref(['a', 'b', 'c'])

// ❌ Vue 2 无法检测长度修改
items.value.length = 0
```

**正确：**
```ts
const items = ref(['a', 'b', 'c'])

// ✅ 使用 splice 清空
items.value.splice(0, items.value.length)

// ✅ 或重新赋值
items.value = []
```

## `reactive` 最佳实践

### 避免直接从 `reactive()` 解构

**错误：**

```ts
import { reactive } from 'vue'

const state = reactive({ count: 0 })
const { count } = state // ❌ 与响应式断开连接
```

**正确：**
```ts
import { reactive, toRefs } from 'vue'

const state = reactive({ count: 0 })
const { count } = toRefs(state) // ✅ count 是一个 ref
```

### 正确侦听 reactive

**错误：**

向 `watch()` 传递非 getter 值：

```ts
import { reactive, watch } from 'vue'

const state = reactive({ count: 0 })

// ❌ watch 期望 getter、ref、响应式对象或这些的数组
watch(state.count, () => { /* ... */ })
```

**正确：**

使用 `toRefs()` 保持响应式，并在 `watch()` 中使用 getter：

```ts
import { reactive, toRefs, watch } from 'vue'

const state = reactive({ count: 0 })
const { count } = toRefs(state) // ✅ count 是一个 ref

watch(count, () => { /* ... */ }) // ✅
watch(() => state.count, () => { /* ... */ }) // ✅
```

## `computed` 最佳实践

### 优先使用 `computed` 而不是通过 watcher 赋值的派生 ref

**错误：**
```ts
import { ref, watchEffect } from 'vue'

const items = ref([{ price: 10 }, { price: 20 }])
const total = ref(0)

watchEffect(() => {
  total.value = items.value.reduce((sum, item) => sum + item.price, 0)
})
```

**正确：**
```ts
import { ref, computed } from 'vue'

const items = ref([{ price: 10 }, { price: 20 }])
const total = computed(() =>
  items.value.reduce((sum, item) => sum + item.price, 0)
)
```

### 将过滤/排序派生逻辑移出模板

**错误：**
```vue
<template>
  <li v-for="item in items.filter(item => item.active)" :key="item.id">
    {{ item.name }}
  </li>

  <li v-for="item in getSortedItems()" :key="item.id">
    {{ item.name }}
  </li>
</template>

<script setup>
import { ref } from 'vue'

const items = ref([
  { id: 1, name: 'B', active: true },
  { id: 2, name: 'A', active: false }
])

function getSortedItems() {
  return [...items.value].sort((a, b) => a.name.localeCompare(b.name))
}
</script>
```

**正确：**
```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref([
  { id: 1, name: 'B', active: true },
  { id: 2, name: 'A', active: false }
])

const visibleItems = computed(() =>
  items.value
    .filter(item => item.active)
    .sort((a, b) => a.name.localeCompare(b.name))
)
</script>

<template>
  <li v-for="item in visibleItems" :key="item.id">
    {{ item.name }}
  </li>
</template>
```

### 使用 `computed` 处理可复用的 class/style 逻辑

**错误：**
```vue
<template>
  <button :class="{ btn: true, 'btn-primary': type === 'primary' && !disabled, 'btn-disabled': disabled }">
    {{ label }}
  </button>
</template>
```

**正确：**
```vue
<script setup>
import { computed } from 'vue'

const props = defineProps({
  type: { type: String, default: 'primary' },
  disabled: Boolean,
  label: String
})

const buttonClasses = computed(() => ({
  btn: true,
  [`btn-${props.type}`]: !props.disabled,
  'btn-disabled': props.disabled
}))
</script>

<template>
  <button :class="buttonClasses">
    {{ label }}
  </button>
</template>
```

### 保持计算属性 getter 纯（无副作用），将副作用放入 watcher

计算属性 getter 应仅派生值。不变更、不 API 调用、不存储写入、不事件触发。

**错误：**

在 computed 内部有副作用：

```ts
const count = ref(0)

const doubled = computed(() => {
  // ❌ 副作用
  if (count.value > 10) console.warn('Too big!')
  return count.value * 2
})
```

**正确：**

纯 computed + `watch()` 处理副作用：

```ts
const count = ref(0)
const doubled = computed(() => count.value * 2)

watch(count, (value) => {
  if (value > 10) console.warn('Too big!')
})
```

## Watcher 最佳实践

### 使用 `immediate: true` 而不是重复的初始调用

**错误：**
```ts
import { ref, watch, onMounted } from 'vue'

const userId = ref(1)

function loadUser(id) {
  // ...
}

onMounted(() => loadUser(userId.value))
watch(userId, (id) => loadUser(id))
```

**正确：**
```ts
import { ref, watch } from 'vue'

const userId = ref(1)

watch(
  userId,
  (id) => loadUser(id),
  { immediate: true }
)
```

### 清理 watcher 的异步副作用

当响应快速变更（搜索框、过滤器）时，取消前一个请求。

**正确：**

```ts
const query = ref('')
const results = ref<string[]>([])

watch(query, async (q, _prev, onCleanup) => {
  const controller = new AbortController()
  onCleanup(() => controller.abort())

  const res = await fetch(`/api/search?q=${encodeURIComponent(q)}`, {
    signal: controller.signal,
  })

  results.value = await res.json()
})
```
