---
title: 理解和修复 SSR 水合不匹配
impact: HIGH
impactDescription: 水合不匹配导致视觉闪烁、性能损失和功能损坏
type: gotcha
tags: [vue3, ssr, 水合, 调试, nuxt, 服务端渲染]
---

# 理解和修复 SSR 水合不匹配

**影响级别: HIGH** - 水合不匹配发生在客户端渲染的 HTML 与服务器渲染的内容不同时。Vue 会尝试通过丢弃并重新渲染不匹配的节点来恢复，这会导致性能下降、视觉闪烁，以及可能破坏的事件处理程序。

了解常见原因可以帮助你有效地预防和调试这些问题。

## 任务清单

- [ ] 验证 HTML 结构是否正确嵌套（div 不能在 p 内，a 标签不能嵌套）
- [ ] 将随机值生成移到 onMounted 或使用种子随机数
- [ ] 仅在客户端格式化日期/时间
- [ ] 对于有意的的不匹配，使用 `data-allow-mismatch`（Vue 3.5+）
- [ ] 在开发工具中检查浏览器修改的 HTML

## 原因 1：无效的 HTML 嵌套

浏览器会自动纠正无效 HTML，创建与 Vue 期望不同的 DOM。

**错误：**
```vue
<template>
  <!-- 错误：<div> 不能在 <p> 内部 -->
  <p>
    <div>This will break hydration</div>
  </p>

  <!-- 错误：<a> 不能在 <a> 内部 -->
  <a href="/parent">
    <a href="/child">Nested link</a>
  </a>

  <!-- 错误：块级元素在行内元素中 -->
  <span>
    <div>Block in inline</div>
  </span>
</template>
```

浏览器会将第一个示例转换为：
```html
<p></p>
<div>This will break hydration</div>
<p></p>
```

**正确：**
```vue
<template>
  <!-- 正确：使用适当的嵌套 -->
  <div>
    <div>This works fine</div>
  </div>

  <!-- 正确：带有事件处理的单一链接 -->
  <a href="/parent" @click="handleParentClick">
    <span @click.stop="handleChildClick">Nested action</span>
  </a>

  <!-- 正确：块级元素包装器 -->
  <div>
    <div>Block in block</div>
  </div>
</template>
```

## 原因 2：渲染中的随机值

服务器和客户端生成不同的随机值。

**错误：**
```vue
<template>
  <!-- 错误：服务器和客户端的 ID 不同 -->
  <div :id="'field-' + Math.random()">
    Form field
  </div>

  <!-- 错误：随机顺序不同 -->
  <div v-for="item in shuffledItems" :key="item.id">
    {{ item.name }}
  </div>
</template>

<script setup>
import { computed } from 'vue'

const items = [/* ... */]

// 错误：随机排序在服务器和客户端运行不同
const shuffledItems = computed(() =>
  [...items].sort(() => Math.random() - 0.5)
)
</script>
```

**正确 - 仅客户端随机：**
```vue
<template>
  <div :id="fieldId">
    Form field
  </div>

  <div v-for="item in displayItems" :key="item.id">
    {{ item.name }}
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const items = [/* ... */]

// 正确：从确定性值开始
const fieldId = ref('field-default')
const displayItems = ref(items) // 服务器上的原始顺序

onMounted(() => {
  // 仅在客户端随机化
  fieldId.value = 'field-' + Math.random().toString(36).slice(2)
  displayItems.value = [...items].sort(() => Math.random() - 0.5)
})
</script>
```

**正确 - 种子随机数：**
```javascript
// utils/seededRandom.js
export function createSeededRandom(seed) {
  return function() {
    seed = (seed * 9301 + 49297) % 233280
    return seed / 233280
  }
}

// 在服务器和客户端使用相同的种子
const seed = 12345 // 可以基于用户 ID、页面等
const random = createSeededRandom(seed)
```

## 原因 3：时区和日期差异

服务器可能与客户端处于不同时区。

**错误：**
```vue
<template>
  <!-- 错误：服务器时间 != 客户端时间 -->
  <span>{{ new Date().toLocaleTimeString() }}</span>

  <!-- 错误：服务器以服务器时区格式化日期 -->
  <span>{{ formatDate(article.createdAt) }}</span>
</template>

<script setup>
function formatDate(date) {
  return new Date(date).toLocaleDateString()
}
</script>
```

**正确：**
```vue
<template>
  <!-- 正确：渲染占位符，在客户端更新 -->
  <span>{{ displayTime || 'Loading...' }}</span>

  <!-- 正确：使用 UTC 或延迟到客户端 -->
  <span>{{ formattedDate }}</span>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const props = defineProps(['article'])
const displayTime = ref(null)
const isClient = ref(false)

onMounted(() => {
  displayTime.value = new Date().toLocaleTimeString()
  isClient.value = true
})

// 正确：服务器渲染 UTC，客户端转换为本地
const formattedDate = computed(() => {
  if (!props.article?.createdAt) return ''

  if (isClient.value) {
    // 客户端：用户的本地时区
    return new Date(props.article.createdAt).toLocaleDateString()
  } else {
    // 服务器：一致的 UTC 格式
    return new Date(props.article.createdAt).toISOString().split('T')[0]
  }
})
</script>
```

## 原因 4：浏览器扩展和修改

浏览器扩展可以向 DOM 注入内容。

**缓解措施：**
```vue
<template>
  <!-- 对扩展可能修改的区域使用 data-allow-mismatch -->
  <head data-allow-mismatch>
    <title>{{ pageTitle }}</title>
  </head>
</template>
```

## Vue 3.5+ 抑制有意的的不匹配

```vue
<template>
  <!-- 抑制特定类型的不匹配 -->
  <div data-allow-mismatch="text">
    {{ clientOnlyText }}
  </div>

  <!-- 抑制此元素的所有不匹配 -->
  <div data-allow-mismatch>
    <ComplexClientComponent />
  </div>
</template>
```

有效的 `data-allow-mismatch` 值：
- `text` - 文本内容不匹配
- `children` - 子元素不匹配
- `class` - class 属性不匹配
- `style` - style 属性不匹配
- `attribute` - 其他属性不匹配
- （无值）- 所有不匹配

## 调试水合不匹配

```javascript
// 在开发中启用详细的水合不匹配警告
// vite.config.js
export default {
  define: {
    __VUE_PROD_HYDRATION_MISMATCH_DETAILS__: true
  }
}
```

```vue
<script setup>
import { onMounted } from 'vue'

// 调试：比较服务器 HTML 与客户端期望
onMounted(() => {
  const serverHTML = document.getElementById('app').innerHTML
  console.log('Server rendered:', serverHTML)
})
</script>
```

## 常见错误消息

| 错误 | 可能原因 |
|------|----------|
| "Hydration text content mismatch" | 服务器/客户端文本不同（日期、随机数） |
| "Hydration children mismatch" | 无效的 HTML 嵌套、条件渲染 |
| "Hydration attribute mismatch" | 具有不同值的动态属性 |
| "Hydration node mismatch" | 渲染的元素完全不同 |

## 参考

- [Vue.js SSR 指南 - 水合不匹配](https://vuejs.org/guide/scaling-up/ssr.html#hydration-mismatch)
- [Nuxt 水合最佳实践](https://nuxt.com/docs/guide/best-practices/hydration)
- [data-allow-mismatch RFC](https://github.com/vuejs/core/pull/9562)
