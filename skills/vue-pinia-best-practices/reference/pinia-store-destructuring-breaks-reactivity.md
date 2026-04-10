---
title: 解构 Pinia Stores 时使用 storeToRefs
impact: HIGH
impactDescription: 直接解构 Pinia stores 会破坏响应性 - 状态变化不会触发 UI 更新
type: gotcha
tags: [vue3, pinia, state-management, reactivity, destructuring]
---

# 解构 Pinia Stores 时使用 storeToRefs

**影响级别：高** - Pinia stores 被包装在 `reactive` 中，所以直接解构会提取非响应式值。Store 的变化不会反映在你的组件中，导致 UI 过时和令人困惑的 bug。

这是使用 Pinia 时最常见的错误之一，特别是对于从 Vuex 或其他状态管理库迁移的开发者。

## 任务清单

- [ ] 永远不要直接从 Pinia store 解构状态或 getters
- [ ] 使用 `storeToRefs()` 提取响应式状态和 getters
- [ ] 直接解构 actions（它们不需要响应式）
- [ ] 记住：`storeToRefs` 用于状态/getters，直接解构用于 actions

## 问题：直接解构

```vue
<script setup>
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

// 错误：直接解构会破坏响应性
const { name, email, isLoggedIn } = userStore

// 稍后，当 store 更新时...
userStore.login({ name: 'John', email: 'john@example.com' })

// name 和 email 仍然是旧值！
// UI 不会更新，因为这些不再是响应式的
console.log(name) // undefined（或初始值）
</script>

<template>
  <!-- 当 store 变化时这不会更新 -->
  <div>{{ name }}</div>
</template>
```

## 解决方案：使用 storeToRefs

```vue
<script setup>
import { storeToRefs } from 'pinia'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

// 正确：对状态和 getters 使用 storeToRefs
const { name, email, isLoggedIn } = storeToRefs(userStore)

// Actions 可以直接解构（它们只是函数）
const { login, logout } = userStore

// 现在当 store 更新时...
login({ name: 'John', email: 'john@example.com' })

// name 和 email 是自动更新的响应式 refs
console.log(name.value) // 'John'
</script>

<template>
  <!-- 这会响应式更新 -->
  <div>{{ name }}</div>
  <button @click="logout">Logout</button>
</template>
```

## 理解为什么这会发生

Pinia stores 是响应式对象（像 `reactive()`）。当你解构时：

```javascript
const store = useCounterStore()
// store 是一个响应式 Proxy

const { count } = store
// count 现在只是一个原始数字（0），不是响应式的
// 这就像：const count = 0

// vs 使用 storeToRefs
const { count } = storeToRefs(store)
// count 现在是一个保持与 store 连接的 ref
// 这就像：const count = computed(() => store.count)
```

## 完整模式：状态、Getters 和 Actions

```vue
<script setup>
import { storeToRefs } from 'pinia'
import { useCartStore } from '@/stores/cart'

const cartStore = useCartStore()

// 状态和 getters：使用 storeToRefs
const {
  items,           // 状态
  itemCount,       // getter
  totalPrice,      // getter
  isEmpty          // getter
} = storeToRefs(cartStore)

// Actions：直接解构
const {
  addItem,
  removeItem,
  clearCart
} = cartStore
</script>

<template>
  <div v-if="isEmpty">购物车为空</div>
  <div v-else>
    <p>{{ itemCount }} 件商品 - ${{ totalPrice }}</p>
    <ul>
      <li v-for="item in items" :key="item.id">
        {{ item.name }}
        <button @click="removeItem(item.id)">移除</button>
      </li>
    </ul>
    <button @click="clearCart">清空全部</button>
  </div>
</template>
```

## 替代方案：不解构

如果你喜欢，可以完全避免解构：

```vue
<script setup>
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()
// 直接使用 userStore.name、userStore.login() 等
</script>

<template>
  <div>{{ userStore.name }}</div>
  <button @click="userStore.logout()">Logout</button>
</template>
```

这对在模板中频繁使用的 stores 更冗长，但可以正常工作。

## 常见错误：混合 storeToRefs 和 Actions

```vue
<script setup>
import { storeToRefs } from 'pinia'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

// 错误：不要在 storeToRefs 中包含 actions
// Actions 只是函数，storeToRefs 会跳过它们
const { name, login } = storeToRefs(userStore)
// login 是 undefined！Actions 不包含在 storeToRefs 结果中

// 正确：分开状态/getters 和 actions
const { name } = storeToRefs(userStore)
const { login } = userStore
</script>
```

## TypeScript 提示

使用 TypeScript 时，类型能正确工作：

```typescript
import { storeToRefs } from 'pinia'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

// name 是 Ref<string>，email 是 Ref<string>
const { name, email } = storeToRefs(userStore)

// login 是 (credentials: Credentials) => Promise<void>
const { login } = userStore
```

## 参考资料
- [Pinia - 从 Store 解构](https://pinia.vuejs.org/core-concepts/#destructuring-from-a-store)
- [Pinia API - storeToRefs](https://pinia.vuejs.org/api/modules/pinia.html#storetorefs)
