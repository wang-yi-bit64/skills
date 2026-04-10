---
title: Script Setup 中的变量默认不是响应式的
impact: HIGH
impactDescription: 忘记用 ref() 或 reactive() 包装变量会导致 script setup 中响应式静默失效
type: gotcha
tags: [vue3, sfc, script-setup, 响应式, ref, 组合式 api]
---

# Script Setup 中的变量默认不是响应式的

**影响级别: HIGH** - 与选项式 API 的 `data()` 自动使属性具有响应性不同，在 `<script setup>` 中声明的变量是普通的 JavaScript 值。你必须显式使用 `ref()` 或 `reactive()` 来使它们具有响应性。忘记这一点会导致值改变时 UI 不更新。

## 任务清单

- [ ] 始终用 `ref()` 包装原始值（字符串、数字、布尔值）
- [ ] 当不需要重新赋值整个对象时，使用 `reactive()` 处理对象
- [ ] 记住在 script 中访问 ref 时使用 `.value`（在模板中不需要）
- [ ] 使用 Vue 的 `computed()`，而不是普通函数，来处理派生的响应式状态

**有问题的代码：**
```vue
<script setup>
// 错误：这些不是响应式的！
let count = 0
let message = 'Hello'
let user = { name: 'John', age: 30 }

function increment() {
  count++  // 这个改变不会更新 UI！
}

function updateMessage() {
  message = 'World'  // UI 不会反映这个变化！
}
</script>

<template>
  <div>
    <!-- 始终显示初始值 -->
    <p>Count: {{ count }}</p>
    <p>Message: {{ message }}</p>
    <button @click="increment">Increment</button>
    <button @click="updateMessage">Update</button>
  </div>
</template>
```

**正确的代码：**
```vue
<script setup>
import { ref, reactive, computed } from 'vue'

// 正确：用 ref() 包装原始值
const count = ref(0)
const message = ref('Hello')

// 正确：用 reactive() 处理对象
const user = reactive({ name: 'John', age: 30 })

// 正确：用 computed 处理派生状态
const doubleCount = computed(() => count.value * 2)

function increment() {
  count.value++  // 在 script 中使用 .value
}

function updateMessage() {
  message.value = 'World'
}

function updateUser() {
  user.name = 'Jane'  // reactive 对象不需要 .value
}
</script>

<template>
  <div>
    <!-- 在模板中不需要 .value - Vue 会自动解包 -->
    <p>Count: {{ count }}</p>
    <p>Double: {{ doubleCount }}</p>
    <p>Message: {{ message }}</p>
    <p>User: {{ user.name }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>
```

## 常见错误：普通 Computed

```vue
<script setup>
import { ref } from 'vue'

const items = ref([1, 2, 3, 4, 5])

// 错误：普通函数，不是响应式的 - 当 items 改变时不会更新
const total = items.value.reduce((sum, n) => sum + n, 0)

// 错误：箭头函数 - 重新计算但 Vue 不会跟踪它
const getTotal = () => items.value.reduce((sum, n) => sum + n, 0)
</script>

<template>
  <!-- total 永远不会更新，getTotal 可以工作但不是最优的 -->
  <p>Total: {{ total }}</p>
</template>
```

```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref([1, 2, 3, 4, 5])

// 正确：computed() 会跟踪依赖并缓存结果
const total = computed(() => items.value.reduce((sum, n) => sum + n, 0))
</script>

<template>
  <p>Total: {{ total }}</p>  <!-- 当 items 改变时会更新 -->
</template>
```

## 何时使用 ref() vs reactive()

```vue
<script setup>
import { ref, reactive } from 'vue'

// 使用 ref() 的场景：
// - 原始值（字符串、数字、布尔值）
// - 你可能完全重新赋值的值
const count = ref(0)
const isLoading = ref(false)
const selectedId = ref<number | null>(null)

// 使用 reactive() 的场景：
// - 你会改变但不会重新赋值的对象/数组
// - 当你想避免 .value 时
const form = reactive({
  name: '',
  email: '',
  errors: []
})

// 注意：无法重新赋值 reactive 对象
const user = reactive({ name: 'John' })
// user = { name: 'Jane' }  // 这会破坏响应性！
// user.name = 'Jane'       // 这可以

// 如果你需要重新赋值对象，使用 ref()
const userData = ref({ name: 'John' })
userData.value = { name: 'Jane' }  // 这可以
</script>
```

## 模板自动解包

Vue 会在模板中自动解包 ref：

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const user = ref({ name: 'John' })
</script>

<template>
  <!-- 所有这些都可以工作 - 不需要 .value -->
  <p>{{ count }}</p>
  <p>{{ user.name }}</p>
  <input v-model="count" type="number">
  <button @click="count++">Increment</button>
</template>
```

但在行内编写的事件处理器中，你可能仍然需要 `.value`：

```vue
<template>
  <!-- 这可以工作（Vue 处理它） -->
  <button @click="count++">+1</button>

  <!-- 对于复杂逻辑，可能需要 .value -->
  <button @click="() => { count.value = Math.max(0, count.value - 1) }">
    -1 (min 0)
  </button>
</template>
```

## 参考

- [Vue.js 响应式基础](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
- [Vue.js ref()](https://vuejs.org/api/reactivity-core.html#ref)
- [Vue.js reactive()](https://vuejs.org/api/reactivity-core.html#reactive)
