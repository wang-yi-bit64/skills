---
title: 在 v-if 中访问属性前先检查 Null/Undefined
impact: MEDIUM
impactDescription: 访问 null/undefined 对象的属性会导致运行时错误和应用崩溃
type: capability
tags: [vue3, conditional-rendering, v-if, null-check, defensive-programming]
---

# 在 v-if 中访问属性前先检查 Null/Undefined

**影响程度：中等** - 在 `v-if` 条件中访问 null 或 undefined 对象的属性会导致"无法读取 undefined 的属性"运行时错误。这常见于异步加载数据时或访问可选对象属性而没有空值检查时。

## 任务清单

- [ ] 访问对象属性前始终检查对象是否存在
- [ ] 在 Vue 3 模板中使用可选链（?.）进行更简洁的空值检查
- [ ] 对于复杂的条件逻辑，考虑使用计算属性
- [ ] 显式处理加载状态，而不是依赖 undefined 检查

**错误：**
```html
<!-- 错误：在检查对象存在之前访问属性 -->
<template>
  <div v-if="user.isAdmin">
    管理面板
  </div>
  <!-- 如果 user 为 null/undefined 会报错：无法读取 undefined 的属性 'isAdmin' -->
</template>
```

```html
<!-- 错误：嵌套属性访问没有检查 -->
<template>
  <div v-if="order.customer.address.city === 'NYC'">
    本地配送可用
  </div>
  <!-- 如果任何层级为 undefined 都会报错 -->
</template>
```

```html
<!-- 错误：数组访问没有存在性检查 -->
<template>
  <div v-if="items[0].name === 'Featured'">
    {{ items[0].description }}
  </div>
  <!-- 如果 items 是空数组会报错 -->
</template>
```

**正确：**
```html
<!-- 正确：先用 && 检查对象存在 -->
<template>
  <div v-if="user && user.isAdmin">
    管理面板
  </div>
</template>
```

```html
<!-- 正确：可选链（Vue 3） -->
<template>
  <div v-if="user?.isAdmin">
    管理面板
  </div>
</template>
```

```html
<!-- 正确：嵌套属性的可选链 -->
<template>
  <div v-if="order?.customer?.address?.city === 'NYC'">
    本地配送可用
  </div>
</template>
```

```html
<!-- 正确：访问前检查数组长度 -->
<template>
  <div v-if="items.length > 0 && items[0].name === 'Featured'">
    {{ items[0].description }}
  </div>

  <!-- 或使用可选链 -->
  <div v-if="items?.[0]?.name === 'Featured'">
    {{ items[0].description }}
  </div>
</template>
```

```html
<!-- 正确：显式处理加载状态 -->
<template>
  <div v-if="isLoading">加载中...</div>
  <div v-else-if="error">错误：{{ error.message }}</div>
  <div v-else-if="user">
    <h1>欢迎，{{ user.name }}</h1>
    <div v-if="user.isAdmin">管理面板</div>
  </div>
  <div v-else>无用户数据</div>
</template>
```

## 使用计算属性进行复杂检查

```javascript
// 正确：将复杂检查移到计算属性
<script setup>
import { computed } from 'vue'

const props = defineProps(['user', 'permissions'])

const canAccessAdmin = computed(() => {
  return props.user?.isAdmin &&
         props.permissions?.includes('admin_panel') &&
         !props.user?.isDisabled
})

const userDisplayName = computed(() => {
  return props.user?.profile?.displayName ||
         props.user?.name ||
         '匿名用户'
})
</script>

<template>
  <div v-if="canAccessAdmin">
    管理面板
  </div>
  <span>{{ userDisplayName }}</span>
</template>
```

## 常见异步数据模式

```javascript
// 正确：正确处理异步数据加载
<script setup>
import { ref, onMounted } from 'vue'

const user = ref(null)
const isLoading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    user.value = await fetchUser()
  } catch (e) {
    error.value = e
  } finally {
    isLoading.value = false
  }
})
</script>

<template>
  <div v-if="isLoading">正在加载用户...</div>
  <div v-else-if="error">加载用户失败</div>
  <div v-else-if="user">
    <!-- 在这里安全访问 user 属性 -->
    <h1>{{ user.name }}</h1>
    <p v-if="user.bio">{{ user.bio }}</p>
  </div>
</template>
```

## 参考资料
- [Vue.js 条件渲染](https://vuejs.org/guide/essentials/conditional.html)
- [MDN - 可选链](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
