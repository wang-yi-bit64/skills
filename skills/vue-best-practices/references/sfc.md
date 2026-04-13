---
title: 单文件组件结构、样式和模板模式
impact: MEDIUM
impactDescription: 一致的 SFC 结构和样式选择提高可维护性、工具支持度和渲染性能
type: best-practice
tags: [vue2, vue2.7, sfc, scoped-css, styles, template, v-html, v-for, v-if, v-show]
---

# 单文件组件结构、样式和模板模式

**影响级别：中等** - 使用具有一致结构和高效样式的 SFC，保持组件更易于维护，避免不必要的渲染开销。

## ⚠️ Vue 2.7 SFC 限制

- **单根节点要求：** Vue 2.x 组件必须有单一根节点
- **模板引用：** 使用传统 `ref` 方式，不支持 `useTemplateRef()`
- **defineModel：** 不支持，需使用 `modelValue` + `update:modelValue` 模式

## 任务清单

- 使用 `.vue` SFC 而不是分离的 `.js`/`.ts` 和 `.css` 文件作为组件
- 默认将模板、脚本和样式放在同一个 SFC 中
- 在模板和文件名中使用 PascalCase 作为组件名
- 优先使用组件作用域样式
- 在 scoped CSS 中优先使用类选择器（而不是元素选择器）以提高性能
- 在 `:style` 绑定中使用 camelCase 键以保持一致性和 IDE 支持
- 正确使用 `v-for` 和 `v-if`（Vue 2 中 v-for 优先级高于 v-if）
- 永远不要对不受信任/用户提供的内容使用 `v-html`
- 根据切换频率和初始渲染成本选择 `v-if` vs `v-show`
- **Vue 2 必须有单一根节点**

## Vue 2 单根节点要求

**错误：**
```vue
<template>
  <div>A</div>
  <div>B</div>
</template>
```

**正确：**
```vue
<template>
  <div>
    <div>A</div>
    <div>B</div>
  </div>
</template>
```

## 将模板、脚本和样式放在一起

**错误：**
```
components/
├── UserCard.vue
├── UserCard.js
└── UserCard.css
```

**正确：**
```vue
<!-- components/UserCard.vue -->
<script setup>
import { computed } from 'vue'

const props = defineProps({
  user: { type: Object, required: true }
})

const displayName = computed(() =>
  `${props.user.firstName} ${props.user.lastName}`
)
</script>

<template>
  <div class="user-card">
    <h3 class="name">{{ displayName }}</h3>
  </div>
</template>

<style scoped>
.user-card {
  padding: 1rem;
}

.name {
  margin: 0;
}
</style>
```

## 组件名使用 PascalCase

**错误：**
```vue
<script setup>
import userProfile from './user-profile.vue'
</script>

<template>
  <user-profile :user="currentUser" />
</template>
```

**正确：**
```vue
<script setup>
import UserProfile from './UserProfile.vue'
</script>

<template>
  <UserProfile :user="currentUser" />
</template>
```

## SFC 中 `<Style>` 块的最佳实践

### 优先使用组件作用域样式

- 为属于组件的样式使用 `<style scoped>`。
- 将**全局 CSS** 放在专用文件中（例如 `src/assets/main.css`），用于重置、排版、token 等。
- 谨慎使用 `::v-deep` 或 `/deep/`（仅用于边缘情况）。

**错误：**

```vue
<style>
/* ❌ 泄露到各处 */
button { border-radius: 999px; }
</style>
```

**正确：**

```vue
<style scoped>
.button { border-radius: 999px; }
</style>
```

### 在 scoped CSS 中使用类选择器

**错误：**
```vue
<template>
  <article>
    <h1>{{ title }}</h1>
    <p>{{ subtitle }}</p>
  </article>
</template>

<style scoped>
article { max-width: 800px; }
h1 { font-size: 2rem; }
p { line-height: 1.6; }
</style>
```

**正确：**
```vue
<template>
  <article class="article">
    <h1 class="article-title">{{ title }}</h1>
    <p class="article-subtitle">{{ subtitle }}</p>
  </article>
</template>

<style scoped>
.article { max-width: 800px; }
.article-title { font-size: 2rem; }
.article-subtitle { line-height: 1.6; }
</style>
```

## Vue 2 模板引用

```vue
<script setup>
import { ref, onMounted } from 'vue'

const inputRef = ref(null)

onMounted(() => {
  inputRef.value?.focus()
})
</script>

<template>
  <input ref="inputRef" />
</template>
```

## 在 `:style` 绑定中使用 camelCase

**错误：**
```vue
<template>
  <div :style="{ 'font-size': fontSize + 'px', 'background-color': bg }">
    Content
  </div>
</template>
```

**正确：**
```vue
<template>
  <div :style="{ fontSize: fontSize + 'px', backgroundColor: bg }">
    Content
  </div>
</template>
```

## 正确使用 `v-for` 和 `v-if`

### Vue 2 中 v-for 优先级高于 v-if

在 Vue 2 中，同一元素上的 `v-for` 和 `v-if`，`v-for` 会先执行。这与 Vue 3 不同。

**错误（Vue 2 会执行 v-for 后再过滤）：**
```vue
<li v-for="user in users" v-if="user.active" :key="user.id">
  {{ user.name }}
</li>
```

**正确：**
```vue
<script setup>
import { computed } from 'vue'

const activeUsers = computed(() => users.value.filter(u => u.active))
</script>

<template>
  <li v-for="user in activeUsers" :key="user.id">
    {{ user.name }}
  </li>
</template>
```

### 始终提供稳定的 `:key`

- 优先使用原始类型键（`string | number`）。
- 避免使用对象作为键。

**正确：**

```vue
<li v-for="item in items" :key="item.id">
  <input v-model="item.text" />
</li>
```

## 永远不要用 `v-html` 渲染不受信任的 HTML

**错误：**
```vue
<template>
  <!-- 危险：不受信任的输入可以注入脚本 -->
  <article v-html="userProvidedContent"></article>
</template>
```

**正确：**
```vue
<script setup>
import { computed } from 'vue'
import DOMPurify from 'dompurify'

const props = defineProps({
  trustedHtml?: string
  plainText: string
})

const safeHtml = computed(() => DOMPurify.sanitize(props.trustedHtml ?? ''))
</script>

<template>
  <!-- 首选：转义插值 -->
  <p>{{ props.plainText }}</p>

  <!-- 仅用于受信任/已清理的 HTML -->
  <article v-html="safeHtml"></article>
</template>
```

## 根据切换行为选择 `v-if` vs `v-show`

**错误：**
```vue
<template>
  <!-- 频繁切换时 v-if 导致重复挂载/卸载 -->
  <ComplexPanel v-if="isPanelOpen" />

  <!-- 很少显示的内容用 v-show 会付出初始渲染成本 -->
  <AdminPanel v-show="isAdmin" />
</template>
```

**正确：**
```vue
<template>
  <!-- 频繁切换：保持在 DOM 中，切换 display -->
  <ComplexPanel v-show="isPanelOpen" />

  <!-- 罕见条件：仅在 true 时延迟渲染 -->
  <AdminPanel v-if="isAdmin" />
</template>
```
