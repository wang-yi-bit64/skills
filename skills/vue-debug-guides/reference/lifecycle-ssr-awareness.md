---
title: Mounted 和 Unmounted 钩子在 SSR 期间不运行
impact: MEDIUM
impactDescription: 如果仅在 mounted 中的代码对功能至关重要，SSR 应用程序可能会失败
type: capability
tags: [vue3, lifecycle, ssr, server-side-rendering, nuxt, onMounted, mounted, hydration]
---

# Mounted 和 Unmounted 钩子在 SSR 期间不运行

**影响等级：中等** - 在服务器端渲染（SSR）期间，`mounted`、`onMounted`、`unmounted` 和 `onUnmounted` 等生命周期钩子在服务器上永远不会被调用。这可能导致服务器渲染和客户端渲染内容之间的差异、水合不匹配，以及如果关键逻辑仅放在这些钩子中会导致功能缺失。

在服务器上，只有 `beforeCreate`、`created` 及其组合式 API 等价物会运行。特定于客户端的操作（DOM 访问、浏览器 API、第三方库）必须在 mounted 钩子中，但你必须适当处理 SSR 情况。

## 任务清单

- [ ] 将特定于浏览器的代码（window、document、localStorage）放在 mounted/onMounted 中
- [ ] 确保关键数据获取发生在服务器上运行的钩子中（created）
- [ ] 处理客户端与服务器不同的内容的水合不匹配
- [ ] 使用 Nuxt 的 `<ClientOnly>` 包装器或条件渲染来处理仅客户端组件
- [ ] 在使用浏览器 API 之前检查浏览器环境

**错误示例：**
```javascript
// 错误：在 created 中访问浏览器 API - 破坏 SSR
export default {
  created() {
    // 这些在服务器上不存在！
    this.width = window.innerWidth // ReferenceError: window 未定义
    this.savedData = localStorage.getItem('data') // ReferenceError: localStorage 未定义
  }
}
```

```javascript
// 错误：关键初始化仅在 mounted 中 - 在服务器上不会运行
export default {
  data() {
    return { user: null }
  },
  async mounted() {
    // 这在服务器上不会运行 - 页面在没有用户数据的情况下渲染
    // 然后用水合用户数据 - 导致内容闪烁
    this.user = await fetchCurrentUser()
  }
}
```

**正确示例：**
```javascript
// 正确：在 created 中获取数据，在 mounted 中处理 DOM
export default {
  data() {
    return {
      user: null,
      windowWidth: 0
    }
  },
  async created() {
    // 这在服务器和客户端上都会运行
    this.user = await fetchCurrentUser()
  },
  mounted() {
    // 浏览器特定代码安全地放在 mounted 中
    this.windowWidth = window.innerWidth
    window.addEventListener('resize', this.handleResize)
  },
  unmounted() {
    window.removeEventListener('resize', this.handleResize)
  }
}
```

```vue
<!-- 正确：具有 SSR 意识的组合式 API -->
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const user = ref(null)
const windowWidth = ref(0)

// 这在服务器和客户端上都会运行（在 setup 期间）
user.value = await useFetch('/api/user')

// 这些只在客户端运行
onMounted(() => {
  windowWidth.value = window.innerWidth
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})

function handleResize() {
  windowWidth.value = window.innerWidth
}
</script>
```

## 检查浏览器环境

```javascript
// 正确：保护浏览器 API 访问
export default {
  data() {
    return { theme: 'light' }
  },
  created() {
    // 在访问浏览器 API 之前检查是否在浏览器中
    if (typeof window !== 'undefined') {
      this.theme = localStorage.getItem('theme') || 'light'
    }
  },
  mounted() {
    // mounted 只在浏览器中运行，所以这总是安全的
    this.applyTheme()
  }
}
```

## Nuxt.js 特定模式

```vue
<!-- 正确：使用 Nuxt 的 ClientOnly 处理特定于客户端的组件 -->
<template>
  <div>
    <!-- 这在服务器和客户端上都渲染 -->
    <h1>仪表板</h1>

    <!-- 这只在客户端渲染 - 没有水合不匹配 -->
    <ClientOnly>
      <ChartComponent :data="chartData" />
      <template #fallback>
        <p>加载图表中...</p>
      </template>
    </ClientOnly>
  </div>
</template>
```

```javascript
// 正确：使用 Nuxt 的 process.client/process.server
export default {
  created() {
    if (process.client) {
      // 只在浏览器中运行
      this.initAnalytics()
    }
    if (process.server) {
      // 只在服务器上运行
      this.logServerRequest()
    }
  }
}
```

## 处理水合不匹配

```vue
<script setup>
import { ref, onMounted } from 'vue'

// 从与服务器渲染相匹配的值开始
const currentTime = ref(null)

onMounted(() => {
  // 只在客户端更新为真实值
  // 这可以防止水合不匹配
  currentTime.value = new Date().toLocaleTimeString()
})
</script>

<template>
  <!-- 在服务器上渲染 null，然后在客户端更新 -->
  <span v-if="currentTime">{{ currentTime }}</span>
  <span v-else>加载中...</span>
</template>
```

## 参考

- [Vue.js SSR 指南](https://vuejs.org/guide/scaling-up/ssr.html)
- [Nuxt.js 生命周期](https://nuxt.com/docs/api/composables/use-nuxt-app#lifecycle-hooks)
- [Vue SSR 水合](https://vuejs.org/guide/scaling-up/ssr.html#client-hydration)
