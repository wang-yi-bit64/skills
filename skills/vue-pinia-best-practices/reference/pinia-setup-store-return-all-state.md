---
title: 在 Pinia Setup Stores 中返回所有状态属性
impact: HIGH
impactDescription: 在 setup stores 中不返回状态属性会破坏 SSR、DevTools 和插件兼容性
type: gotcha
tags: [vue3, pinia, state-management, setup-stores, ssr, devtools]
---

# 在 Pinia Setup Stores 中返回所有状态属性

**影响级别：高** - 当使用 Pinia 的 setup store 语法（组合式 API 风格）时，你**必须**从 setup 函数返回所有状态属性。未返回的私有状态会破坏服务端渲染（SSR）、Vue DevTools 检查和 Pinia 插件。

这是可能导致生产环境中静默失败的关键陷阱。

## 任务清单

- [ ] 从 setup stores 返回所有响应式状态属性
- [ ] 不要通过省略来创建"私有"状态
- [ ] 如果需要私有状态，使用前缀约定（例如 `_internal`）
- [ ] 使用 DevTools 测试 stores 以验证所有状态可见
- [ ] 验证 SSR 水合包含所有必要的状态

## 问题：Setup Stores 中的私有状态

```javascript
// stores/user.js - 错误：私有状态破坏 SSR/DevTools
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  // 公共状态
  const name = ref('')
  const email = ref('')

  // "私有"状态 - 未返回
  const authToken = ref('')  // 不会为 SSR 序列化！
  const lastFetchTime = ref(null)  // 不会出现在 DevTools 中！

  const isLoggedIn = computed(() => !!authToken.value)

  async function login(credentials) {
    const response = await fetch('/api/login', {
      method: 'POST',
      body: JSON.stringify(credentials)
    })
    const data = await response.json()

    authToken.value = data.token  // 此状态在 SSR 中不会转移到客户端！
    name.value = data.name
    email.value = data.email
    lastFetchTime.value = Date.now()
  }

  // 错误：未返回 authToken 和 lastFetchTime
  return {
    name,
    email,
    isLoggedIn,
    login
  }
})
```

**破坏的内容：**

1. **SSR 水合**：`authToken` 和 `lastFetchTime` 不会被序列化并发送到客户端
2. **DevTools**：这些属性不会出现在 store 检查器中
3. **插件**：持久化插件不会保存这些属性
4. **时间旅行调试**：无法追踪隐藏状态的变化

## 解决方案：返回所有内容

```javascript
// stores/user.js - 正确：所有状态都返回
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  // 所有状态属性
  const name = ref('')
  const email = ref('')
  const authToken = ref('')
  const lastFetchTime = ref(null)

  // Getters
  const isLoggedIn = computed(() => !!authToken.value)

  // Actions
  async function login(credentials) {
    const response = await fetch('/api/login', {
      method: 'POST',
      body: JSON.stringify(credentials)
    })
    const data = await response.json()

    authToken.value = data.token
    name.value = data.name
    email.value = data.email
    lastFetchTime.value = Date.now()
  }

  function logout() {
    authToken.value = ''
    name.value = ''
    email.value = ''
  }

  // 正确：返回所有状态、getters 和 actions
  return {
    // 状态
    name,
    email,
    authToken,
    lastFetchTime,
    // Getters
    isLoggedIn,
    // Actions
    login,
    logout
  }
})
```

## 如果你需要"私有"状态

使用命名约定而不是真正隐藏状态：

```javascript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  // 约定：下划线前缀表示"内部"状态
  // 仍然返回，但表示它不用于外部使用
  const _authToken = ref('')
  const _lastFetchTime = ref(null)

  // 公共状态
  const name = ref('')
  const email = ref('')

  const isLoggedIn = computed(() => !!_authToken.value)

  // 返回所有内容 - 约定传达意图
  return {
    // "私有" - 谨慎使用
    _authToken,
    _lastFetchTime,
    // 公共
    name,
    email,
    isLoggedIn
  }
})
```

## Options Stores 没有这个问题

使用 Options API 语法时，所有状态都会自动追踪：

```javascript
// stores/user.js - Options 语法：所有状态自动追踪
import { defineStore } from 'pinia'

export const useUserStore = defineStore('user', {
  state: () => ({
    name: '',
    email: '',
    authToken: '',  // 自动包含
    lastFetchTime: null  // 自动包含
  }),

  getters: {
    isLoggedIn: (state) => !!state.authToken
  },

  actions: {
    async login(credentials) {
      // ...
    }
  }
})
```

## Setup Stores 如何映射到状态

理解映射有助于避免错误：

```javascript
defineStore('example', () => {
  // ref() 成为状态
  const count = ref(0)  // → state.count

  // computed() 成为 getters
  const double = computed(() => count.value * 2)  // → getters.double

  // 普通函数成为 actions
  function increment() {  // → actions.increment
    count.value++
  }

  // 关键：必须返回所有这些
  return { count, double, increment }
})
```

## 调试：验证所有状态都返回

```javascript
// 测试 DevTools 能看到所有状态
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

// 在 DevTools 控制台或测试中：
console.log(userStore.$state)
// 应该包含所有响应式状态属性

// 检查返回了什么
console.log(Object.keys(userStore))
// 应该包括：name, email, authToken, lastFetchTime, isLoggedIn, login, logout
```

## 参考资料
- [Pinia - Setup Stores](https://pinia.vuejs.org/core-concepts/#setup-stores)
- [Pinia - SSR](https://pinia.vuejs.org/ssr/)
- [Mastering Pinia - 常见错误](https://masteringpinia.com/blog/top-5-mistakes-to-avoid-when-using-pinia)
