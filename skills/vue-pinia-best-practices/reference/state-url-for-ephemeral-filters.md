---
title: 使用 URL 状态存储可共享的过滤器而不是 Stores
impact: MEDIUM
impactDescription: 仅在 stores 中存储过滤器/搜索状态会在刷新时丢失状态并阻止链接共享
type: best-practice
tags: [vue3, state-management, url, router, filters, ux, vue-router]
---

# 使用 URL 状态存储可共享的过滤器而不是 Stores

**影响级别：中等** - 仅在 Pinia 或组件状态中存储过滤器、搜索查询、分页和排序等临时 UI 状态意味着用户在页面刷新时会丢失该状态，也无法共享指向特定过滤视图的链接。这会损害用户体验和 SEO。

对于代表数据"视图"的状态，使用 URL 查询参数而不是 stores 或与其结合使用。

## 任务清单

- [ ] 识别临时 UI 状态：过滤器、搜索、排序、分页、选项卡选择
- [ ] 将此类状态存储在 URL 查询参数中
- [ ] 双向同步 URL 状态与组件/store 状态
- [ ] 考虑使用 VueUse 的 `useRouteQuery` 获取类型安全的 URL 状态
- [ ] 保持 URL 状态最小化且人类可读

## 问题：仅使用 Store 的状态

```vue
<script setup>
import { ref } from 'vue'
import { useProductStore } from '@/stores/products'

const productStore = useProductStore()

// 仅在组件/store 中的过滤器状态
const selectedCategory = ref('all')
const priceRange = ref([0, 1000])
const sortBy = ref('newest')
const searchQuery = ref('')

// 这种方法的问题：
// 1. 用户刷新页面 → 过滤器重置为默认值
// 2. 用户收藏页面 → 书签不包含过滤器状态
// 3. 用户分享链接 → 朋友看到未过滤的视图
// 4. 后退按钮不会恢复之前的过滤器状态
</script>
```

## 解决方案：基于 URL 的状态

```vue
<script setup>
import { computed, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

// 从 URL 读取过滤器状态
const selectedCategory = computed({
  get: () => route.query.category || 'all',
  set: (value) => updateQuery({ category: value === 'all' ? undefined : value })
})

const sortBy = computed({
  get: () => route.query.sort || 'newest',
  set: (value) => updateQuery({ sort: value === 'newest' ? undefined : value })
})

const searchQuery = computed({
  get: () => route.query.q || '',
  set: (value) => updateQuery({ q: value || undefined })
})

const page = computed({
  get: () => parseInt(route.query.page) || 1,
  set: (value) => updateQuery({ page: value === 1 ? undefined : value })
})

// 辅助函数以更新 URL 而无需完整导航
function updateQuery(newParams) {
  router.push({
    query: {
      ...route.query,
      ...newParams
    }
  })
}
</script>

<template>
  <div>
    <input v-model="searchQuery" placeholder="搜索...">

    <select v-model="selectedCategory">
      <option value="all">所有类别</option>
      <option value="electronics">电子产品</option>
      <option value="clothing">服装</option>
    </select>

    <select v-model="sortBy">
      <option value="newest">最新</option>
      <option value="price-low">价格：从低到高</option>
      <option value="price-high">价格：从高到低</option>
    </select>

    <!-- URL 现在看起来像：/products?category=electronics&sort=price-low&q=phone -->
    <!-- 用户可以收藏、分享和刷新而不会丢失状态 -->
  </div>
</template>
```

## 使用 VueUse 获取更简洁的代码

VueUse 提供 `useRouteQuery` 用于类型安全的 URL 状态：

```vue
<script setup>
import { useRouteQuery } from '@vueuse/router'

// 自动与 URL 查询参数同步
const category = useRouteQuery('category', 'all')
const sort = useRouteQuery('sort', 'newest')
const search = useRouteQuery('q', '')
const page = useRouteQuery('page', 1, { transform: Number })
const showOutOfStock = useRouteQuery('inStock', false, { transform: Boolean })

// 数组也可以工作
const selectedTags = useRouteQuery('tags', [], {
  transform: (v) => Array.isArray(v) ? v : v ? [v] : []
})
</script>

<template>
  <input v-model="search" placeholder="搜索...">
  <select v-model="category">...</select>
  <input type="checkbox" v-model="showOutOfStock"> 显示缺货商品
</template>
```

## 混合方法：URL + Store

对于复杂状态，将 URL 与 store 同步：

```javascript
// stores/productFilters.js
import { defineStore } from 'pinia'
import { useRoute, useRouter } from 'vue-router'
import { watch } from 'vue'

export const useProductFiltersStore = defineStore('productFilters', () => {
  const route = useRoute()
  const router = useRouter()

  // 本地响应式状态
  const category = ref('all')
  const sortBy = ref('newest')
  const searchQuery = ref('')
  const page = ref(1)

  // Store 创建时从 URL 初始化
  function initFromUrl() {
    category.value = route.query.category || 'all'
    sortBy.value = route.query.sort || 'newest'
    searchQuery.value = route.query.q || ''
    page.value = parseInt(route.query.page) || 1
  }

  // 同步状态变化到 URL
  function syncToUrl() {
    router.replace({
      query: {
        category: category.value !== 'all' ? category.value : undefined,
        sort: sortBy.value !== 'newest' ? sortBy.value : undefined,
        q: searchQuery.value || undefined,
        page: page.value > 1 ? page.value : undefined
      }
    })
  }

  // 监听 URL 变化（后退/前进导航）
  watch(() => route.query, initFromUrl, { immediate: true })

  // 监听状态变化并同步到 URL
  watch([category, sortBy, searchQuery, page], syncToUrl)

  return {
    category,
    sortBy,
    searchQuery,
    page,
    initFromUrl
  }
})
```

## 什么放 URL vs Store

| 状态类型 | URL | Store | 备注 |
|------------|-----|-------|-------|
| 过滤器 | 是 | 可选 | 可共享、可收藏 |
| 搜索查询 | 是 | 可选 | SEO 好处 |
| 分页 | 是 | 可选 | 深度链接 |
| 排序顺序 | 是 | 可选 | 用户期望 |
| 选中的选项卡 | 是 | 可选 | 深度链接 |
| 模态框打开状态 | 可能 | 是 | 通常不可共享 |
| 表单草稿 | 否 | 是 | 私有、临时 |
| 用户会话 | 否 | 是 | 安全 |
| 购物车 | 否 | 是 | 需要持久化 |

## URL 状态的好处

1. **可共享**：用户可以分享确切的过滤视图
2. **可收藏**：保存特定搜索/过滤器
3. **浏览器历史**：后退/前进按预期工作
4. **SEO**：搜索引擎可以索引过滤页面
5. **刷新安全**：状态在页面重新加载后保留
6. **深度链接**：直接链接到特定状态

## 干净的 URL 最佳实践

```javascript
// 好：干净、可读的 URL
/products?category=electronics&sort=price&q=phone

// 避免：过于复杂的 URL
/products?filters=%7B%22category%22%3A%22electronics%22%7D
```

```javascript
// 使用默认值保持 URL 最小化
const sort = useRouteQuery('sort', 'newest')

// URL 显示：/products（使用默认排序时）
// URL 显示：/products?sort=price-low（更改时）
```

## 参考资料
- [VueUse - useRouteQuery](https://vueuse.org/router/useRouteQuery/)
- [Vue Router - 查询参数](https://router.vuejs.org/guide/essentials/passing-props.html#passing-props-to-route-components)
- [Mastering Pinia - URL 状态](https://masteringpinia.com/blog/top-5-mistakes-to-avoid-when-using-pinia)
