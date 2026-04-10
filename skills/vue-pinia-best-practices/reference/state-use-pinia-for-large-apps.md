---
title: 大型 Vue 应用使用 Pinia
impact: MEDIUM
impactDescription: 手写的响应式 stores 缺少生产应用所需的 DevTools 集成、TypeScript 支持和调试功能
type: best-practice
tags: [vue3, pinia, state-management, devtools, architecture, scalability]
---

# 大型 Vue 应用使用 Pinia

**影响级别：中等** - 虽然 Vue 的组合式 API 允许使用 `reactive()` 和 `ref()` 创建简单的响应式 stores，但这些手写解决方案缺少大规模生产应用所需的工具、约定和调试功能。Pinia 是 Vue 官方状态管理解决方案，任何非平凡的应用都应使用它。

## 任务清单

- [ ] 在跨多个组件共享状态的应用中使用 Pinia
- [ ] 当团队协作需要一致模式时使用 Pinia
- [ ] 当你需要 Vue DevTools 状态调试时使用 Pinia
- [ ] 手写 `reactive()` 仅对简单、单开发者应用可接受
- [ ] 从 Vuex 迁移到 Pinia（Vuex 处于维护模式）

## 何时手写状态可以接受

简单的响应式状态适用于：
- 原型和概念验证
- 共享状态最少的非常小的应用
- 范围有限的单开发者项目
- 学习目的

```javascript
// 简单手写 store - 小应用可以
import { reactive, readonly } from 'vue'

export const store = reactive({
  count: 0,
  increment() {
    this.count++
  }
})
```

## 何时使用 Pinia

当你有以下任何需求时使用 Pinia：

### 1. DevTools 集成

Pinia 提供丰富的 Vue DevTools 支持：
- 状态变化时间线
- 状态检查和编辑
- 时间旅行调试
- Action 追踪

```javascript
// Pinia store - 在 DevTools 中完全可见
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0 }),
  actions: {
    increment() {
      this.count++  // 在 DevTools 时间线中追踪
    }
  }
})
```

### 2. TypeScript 支持

Pinia 有出色的 TypeScript 推断：

```typescript
// 无需额外配置即可获得完整类型推断
import { defineStore } from 'pinia'

export const useUserStore = defineStore('user', {
  state: () => ({
    name: '',
    age: 0,
    preferences: {
      theme: 'light' as 'light' | 'dark'
    }
  }),

  getters: {
    // 返回类型被推断
    displayName: (state) => state.name || 'Anonymous'
  },

  actions: {
    // 完整参数类型检查
    setUser(name: string, age: number) {
      this.name = name
      this.age = age
    }
  }
})

// 用法完全类型化
const userStore = useUserStore()
userStore.name  // string
userStore.displayName  // string
userStore.setUser('John', 30)  // 类型检查
```

### 3. 团队协作

Pinia 强制执行帮助团队的约定：

```javascript
// 所有 stores 的一致结构
// stores/products.js
export const useProductsStore = defineStore('products', {
  state: () => ({ /* ... */ }),
  getters: { /* ... */ },
  actions: { /* ... */ }
})

// stores/cart.js - 相同结构
export const useCartStore = defineStore('cart', {
  state: () => ({ /* ... */ }),
  getters: { /* ... */ },
  actions: { /* ... */ }
})
```

### 4. 热模块替换（HMR）

Pinia 开箱即用地支持 HMR - 状态在开发期间持久化：

```javascript
// 状态在代码更改期间保持
// 每次编辑后无需重新登录或重新创建状态
```

### 5. 服务端渲染（SSR）

Pinia 正确处理 SSR 状态：

```javascript
// 自动的每请求状态隔离
// 用于水合的状态序列化
// 无跨请求污染
```

### 6. 插件生态系统

Pinia 支持常见需求的插件：

```javascript
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)

// 现在 stores 可以持久化到 localStorage
export const useSettingsStore = defineStore('settings', {
  state: () => ({
    theme: 'light',
    language: 'en'
  }),
  persist: true  // 自动保存/恢复
})
```

## Pinia vs 手写对比

| 功能 | 手写 `reactive()` | Pinia |
|---------|-------------------------|-------|
| DevTools 集成 | 否 | 是 |
| TypeScript 推断 | 手动 | 自动 |
| HMR 支持 | 否 | 是 |
| SSR 支持 | 手动 | 内置 |
| 插件 | 否 | 是 |
| 时间旅行调试 | 否 | 是 |
| 学习曲线 | 较低 | 稍高 |
| 捆绑大小 | 更小 | ~1KB |
| 团队约定 | 无 | 强制执行 |

## 从 Vuex 迁移

Vuex 现在处于维护模式。迁移到 Pinia 以获取新功能：

```javascript
// Vuex（遗留）
export default createStore({
  state: { count: 0 },
  mutations: {
    INCREMENT(state) { state.count++ }
  },
  actions: {
    increment({ commit }) { commit('INCREMENT') }
  }
})

// Pinia（推荐）
export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0 }),
  actions: {
    increment() { this.count++ }  // 不需要 mutations！
  }
})
```

**Pinia 相比 Vuex 的优势：**
- 不需要 mutations（更简单的心智模型）
- 更好的 TypeScript 支持
- 没有嵌套模块的复杂性
- 更小的捆绑大小
- 可用的组合式 API 风格

## Pinia Store 风格

选择适合你团队的风格：

### Options 风格（类似于 Options API）

```javascript
export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0 }),
  getters: {
    double: (state) => state.count * 2
  },
  actions: {
    increment() { this.count++ }
  }
})
```

### Setup 风格（组合式 API）

```javascript
export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const double = computed(() => count.value * 2)
  function increment() { count.value++ }

  return { count, double, increment }
})
```

## 快速入门

```bash
npm install pinia
```

```javascript
// main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const app = createApp(App)
app.use(createPinia())
app.mount('#app')
```

## 参考资料
- [Vue.js - 状态管理](https://vuejs.org/guide/scaling-up/state-management.html)
- [Pinia 文档](https://pinia.vuejs.org/)
- [Pinia vs Vuex](https://pinia.vuejs.org/introduction.html#comparison-with-vuex)
