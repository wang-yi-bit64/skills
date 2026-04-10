---
title: 修复 "No Active Pinia" 错误 - Store 设置时机
impact: HIGH
impactDescription: 在 app.use(pinia) 之前使用 Pinia stores 会导致 "getActivePinia was called but there was no active Pinia" 错误
type: gotcha
tags: [vue3, pinia, state-management, setup, initialization, error]
---

# 修复 "No Active Pinia" 错误 - Store 设置时机

**影响级别：高** - 错误 "getActivePinia() was called but there was no active Pinia" 是最常见的 Pinia 错误之一。当你在 Pinia 安装到 Vue 应用之前尝试使用 store 时会发生此错误，导致应用程序崩溃。

## 任务清单

- [ ] 确保 `app.use(pinia)` 在 `app.mount()` 之前调用
- [ ] 如果 router guards 使用 stores，确保 `app.use(pinia)` 在 `app.use(router)` 之前调用
- [ ] 永远不要在模块级（顶层）代码中调用 `useXxxStore()`
- [ ] 仅在 setup 函数、composables 中或应用初始化后调用 `useXxxStore()`
- [ ] 检查 `<script setup>` vs `<script>` - 后者运行过早

## 错误信息

```
[🍍]: "getActivePinia()" was called but there was no active Pinia.
Did you forget to install pinia?
```

## 常见原因 1：插件顺序错误

```javascript
// main.js - 错误的顺序
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import router from './router'  // Router 在导航守卫中使用 store
import App from './App.vue'

const app = createApp(App)

// 错误：Router 首先安装，但它的守卫使用 stores
app.use(router)  // Router 守卫调用 useAuthStore() - 失败！
app.use(createPinia())
app.mount('#app')
```

**修复：首先安装 Pinia：**

```javascript
// main.js - 正确的顺序
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import router from './router'
import App from './App.vue'

const app = createApp(App)

// 正确：在任何使用 stores 的东西之前安装 Pinia
app.use(createPinia())
app.use(router)  // 现在 router 守卫可以安全使用 stores
app.mount('#app')
```

## 常见原因 2：模块级 Store 使用

```javascript
// api.js - 错误：模块级 store 使用
import { useAuthStore } from '@/stores/auth'

// 此代码在模块导入时立即运行！
const authStore = useAuthStore()  // 错误：还没有活动的 Pinia

export function fetchUser() {
  return fetch('/api/user', {
    headers: {
      Authorization: `Bearer ${authStore.token}`
    }
  })
}
```

**修复：在函数内部调用 useStore：**

```javascript
// api.js - 正确：store 在函数内部使用
import { useAuthStore } from '@/stores/auth'

export function fetchUser() {
  // Store 在函数调用时访问，而不是模块加载时
  const authStore = useAuthStore()

  return fetch('/api/user', {
    headers: {
      Authorization: `Bearer ${authStore.token}`
    }
  })
}
```

## 常见原因 3：Script 标签缺少 "setup"

```vue
<!-- 错误：<script> 在组件 setup 之前运行 -->
<script>
import { useUserStore } from '@/stores/user'

// 这运行过早，在组件 setup 之前
const userStore = useUserStore()  // 错误！

export default {
  // ...
}
</script>
```

**修复：使用 `<script setup>` 或移动到 setup 函数：**

```vue
<!-- 正确：<script setup> 在正确的时间运行 -->
<script setup>
import { useUserStore } from '@/stores/user'

// 这在组件 setup 期间运行，Pinia 是活动的
const userStore = useUserStore()  // 有效！
</script>
```

```vue
<!-- 正确：带 setup 函数的 Options API -->
<script>
import { useUserStore } from '@/stores/user'

export default {
  setup() {
    // 在组件初始化期间调用
    const userStore = useUserStore()  // 有效！
    return { userStore }
  }
}
</script>
```

## 常见原因 4：mapStores 带括号

```vue
<script>
import { mapStores } from 'pinia'
import { useProductsStore } from '@/stores/products'

export default {
  computed: {
    // 错误：调用了函数而不是传递它
    ...mapStores(useProductsStore())  // 错误！
  }
}
</script>
```

**修复：传递函数引用，而不是结果：**

```vue
<script>
import { mapStores } from 'pinia'
import { useProductsStore } from '@/stores/products'

export default {
  computed: {
    // 正确：不带括号传递函数
    ...mapStores(useProductsStore)  // 不带括号！
  }
}
</script>
```

## 常见原因 5：Pinia 之前的 Router 守卫

```javascript
// router/index.js - 错误
import { createRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const router = createRouter({ /* ... */ })

// 此守卫立即注册
router.beforeEach((to) => {
  // 当这在应用启动期间运行时，Pinia 可能还没准备好
  const authStore = useAuthStore()  // 可能失败！

  if (to.meta.requiresAuth && !authStore.isLoggedIn) {
    return '/login'
  }
})
```

**修复：使用延迟 store 访问或确保插件顺序：**

```javascript
// router/index.js - 正确
import { createRouter } from 'vue-router'

const router = createRouter({ /* ... */ })

router.beforeEach(async (to) => {
  // 动态导入以避免模块级执行
  const { useAuthStore } = await import('@/stores/auth')
  const authStore = useAuthStore()

  if (to.meta.requiresAuth && !authStore.isLoggedIn) {
    return '/login'
  }
})

// 或者确保 main.js 有正确的顺序：
// app.use(pinia)
// app.use(router)
```

## 调试检查清单

当你看到 "No active Pinia" 时：

1. **检查 main.js 顺序**：`app.use(pinia)` 在其他插件之前吗？
2. **搜索顶层 useStore 调用**：setup 函数之外有任何 store 使用吗？
3. **检查 script 标签**：使用 `<script>` 而不是 `<script setup>` 吗？
4. **检查 mapStores 使用**：使用 `useStore()` 而不是 `useStore` 吗？
5. **检查导入链**：早期导入是否触发了 store 使用？

## 安全模式：有条件的 Store 访问

```javascript
// 用于可能在 Pinia 准备好之前运行的代码
import { getActivePinia } from 'pinia'

export function safelyUseStore() {
  const pinia = getActivePinia()

  if (!pinia) {
    console.warn('Pinia 尚未初始化')
    return null
  }

  const { useUserStore } = await import('@/stores/user')
  return useUserStore()
}
```

## 参考资料
- [Vue Land FAQ - No Active Pinia](https://vue-land.github.io/faq/no-active-pinia)
- [Pinia - 在组件外部使用 Store](https://pinia.vuejs.org/core-concepts/outside-component-usage.html)
- [Pinia - 入门指南](https://pinia.vuejs.org/getting-started.html)
