---
title: Provide 必须在 Setup 期间同步调用
impact: HIGH
impactDescription: 异步调用或条件调用 provide() 可能静默失败或导致不一致的注入行为
type: gotcha
tags: [vue3, provide-inject, composition-api, async, setup]
---

# Provide 必须在 Setup 期间同步调用

**影响等级：高** - `provide()` 函数必须在组件的 `setup()` 阶段同步调用。异步调用（回调内、Promise 内或 await 后）会静默失败，后代组件将不会收到提供的值。

## 任务清单

- [ ] 始终在 `setup()` 或 `<script setup>` 的顶层调用 `provide()`
- [ ] 切勿在异步回调或 await 语句之后调用 `provide()`
- [ ] 对于异步数据，先提供一个 ref，然后再更新其值
- [ ] 对于动态数据，使用立即 `provide()` 和响应式容器

## 问题：异步 Provide 静默失败

**错误 - 在异步操作后 Provide：**
```vue
<script setup>
import { provide } from 'vue'

// 错误：provide() 在 await 后调用 - 不会工作
onMounted(async () => {
  const userData = await fetchUser()
  provide('user', userData) // 静默失败！
})
</script>
```

**错误 - 在回调中 Provide：**
```vue
<script setup>
import { provide } from 'vue'

// 错误：provide() 在回调中 - 不会工作
setTimeout(() => {
  provide('config', { theme: 'dark' }) // 静默失败！
}, 0)
</script>
```

**错误 - 在 setup 中 await 后 Provide：**
```vue
<script setup>
import { provide } from 'vue'

const response = await fetch('/api/config')
const config = await response.json()

// 错误：这在 await 之后，setup 上下文可能丢失
provide('config', config) // 可能不能可靠工作
</script>
```

## 解决方案：同步 Provide，异步更新

**正确 - 立即提供，稍后更新：**
```vue
<script setup>
import { provide, ref, onMounted } from 'vue'

// 立即用初始值提供
const user = ref(null)
const isLoading = ref(true)
const error = ref(null)

provide('userState', {
  user,
  isLoading,
  error
})

// 稍后异步更新 ref 值
onMounted(async () => {
  try {
    const userData = await fetchUser()
    user.value = userData
  } catch (e) {
    error.value = e
  } finally {
    isLoading.value = false
  }
})
</script>
```

```vue
<!-- Consumer component -->
<script setup>
import { inject } from 'vue'

const { user, isLoading, error } = inject('userState')
</script>

<template>
  <div v-if="isLoading">加载中...</div>
  <div v-else-if="error">错误：{{ error.message }}</div>
  <div v-else>欢迎，{{ user?.name }}</div>
</template>
```

## 模式：异步数据提供者

为异步提供的数据创建可复用模式：

```vue
<!-- AsyncDataProvider.vue -->
<script setup>
import { provide, ref, onMounted, watch } from 'vue'

const props = defineProps({
  fetchFn: {
    type: Function,
    required: true
  },
  provideKey: {
    type: [String, Symbol],
    required: true
  },
  immediate: {
    type: Boolean,
    default: true
  }
})

const data = ref(null)
const isLoading = ref(false)
const error = ref(null)

async function load() {
  isLoading.value = true
  error.value = null

  try {
    data.value = await props.fetchFn()
  } catch (e) {
    error.value = e
  } finally {
    isLoading.value = false
  }
}

// 同步提供
provide(props.provideKey, {
  data,
  isLoading,
  error,
  reload: load
})

// 异步获取
if (props.immediate) {
  onMounted(load)
}
</script>

<template>
  <slot />
</template>
```

用法：

```vue
<template>
  <AsyncDataProvider
    :fetch-fn="() => api.getUser(userId)"
    provide-key="userData"
  >
    <UserProfile />
  </AsyncDataProvider>
</template>
```

## 为什么这会发生

Vue 的 `provide()` 依赖于当前组件实例上下文，这只在 setup 期间同步可用。Setup 完成后：

1. Setup 上下文被清除
2. `provide()` 找不到当前实例
3. 调用静默失败（不抛出错误）

## 检查 Setup 上下文

你可以验证 setup 上下文是否可用：

```js
import { getCurrentInstance } from 'vue'

function debugProvide(key, value) {
  const instance = getCurrentInstance()

  if (!instance) {
    console.error(
      `provide() 在 setup 上下文之外调用。` +
      `Key: ${String(key)}。这会静默失败。`
    )
    return
  }

  provide(key, value)
}
```

## 应用级 Provide（例外）

`app.provide()` 可以在应用初始化期间随时调用：

```js
// main.js
import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App)

// 这可以工作 - 应用级 provide
app.provide('appConfig', { version: '1.0.0' })

// 在挂载前即使是异步也可以
fetchConfig().then(config => {
  app.provide('apiConfig', config)
  app.mount('#app')
})
```

但一旦应用挂载后，就不应该调用 `app.provide()`。

## 参考

- [Vue.js 组合式 API - provide()](https://vuejs.org/api/composition-api-dependency-injection.html#provide)
- [Vue.js Provide/Inject 指南](https://vuejs.org/guide/components/provide-inject.html)
