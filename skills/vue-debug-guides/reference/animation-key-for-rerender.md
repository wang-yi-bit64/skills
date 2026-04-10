---
title: 使用 Key 属性强制重新渲染动画
impact: MEDIUM
impactDescription: 没有 key 属性时，Vue 会重用 DOM 元素，AutoAnimate 等动画库无法检测变化来进行动画
type: gotcha
tags: [vue3, animation, key, autoanimate, rerender, dom]
---

# 使用 Key 属性强制重新渲染动画

**影响级别：中等** - Vue 通过尽可能重用 DOM 元素来优化性能。但是，这种优化可能会阻止动画库（如 AutoAnimate）检测变化，因为元素是在原地更新而不是重新创建。添加 `:key` 属性会强制 Vue 将已更改的元素视为新的，从而触发正确的动画。

## 任务清单

- [ ] 为应该在内容变化时动画的元素添加 `:key`
- [ ] 使用唯一且会变化的值作为 key（不要使用索引）
- [ ] 对于路由过渡，在 `<router-view>` 上添加 `:key="$route.fullPath"`
- [ ] 将 `v-auto-animate` 应用到带 key 的子元素的父元素上

**问题代码：**
```vue
<template>
  <!-- 错误：文本变化但没有动画 -->
  <div v-auto-animate>
    <p>{{ message }}</p>  <!-- 没有 key - 元素被重用 -->
  </div>

  <!-- 错误：图片源变化但没有动画 -->
  <div v-auto-animate>
    <img :src="imageUrl" />  <!-- 没有 key - 元素被重用 -->
  </div>

  <!-- 错误：路由变化没有动画 -->
  <router-view v-auto-animate />  <!-- 没有 key -->
</template>

<script setup>
import { ref } from 'vue'

const message = ref('Hello')
const imageUrl = ref('/images/photo1.jpg')

// 更改这些不会触发动画，因为 Vue 更新现有元素而不是替换它们
</script>
```

**正确代码：**
```vue
<template>
  <!-- 正确：Key 强制重新渲染，触发动画 -->
  <div v-auto-animate>
    <p :key="message">{{ message }}</p>
  </div>

  <!-- 正确：图片源变化时有动画 -->
  <div v-auto-animate>
    <img :key="imageUrl" :src="imageUrl" />
  </div>

  <!-- 正确：路由变化正确动画 -->
  <router-view :key="$route.fullPath" v-auto-animate />
</template>

<script setup>
import { ref } from 'vue'

const message = ref('Hello')
const imageUrl = ref('/images/photo1.jpg')

// 现在更改这些会触发动画
function updateMessage() {
  message.value = 'World'  // 为新的 <p> 触发 enter 动画
}
</script>
```

## 为什么这样有效

当 Vue 检测到 `:key` 变化时：
1. 它认为旧元素和新元素是不同的
2. 旧元素被移除（触发 leave 动画）
3. 创建新元素（触发 enter 动画）

没有 `:key` 时：
1. Vue 看到相同位置的相同元素类型
2. 它在原地更新元素的属性
3. 没有 DOM 添加/移除发生，因此没有动画触发

## 常见用例

### 动画文本内容变化

```vue
<template>
  <div v-auto-animate>
    <h1 :key="title">{{ title }}</h1>
    <p :key="description">{{ description }}</p>
  </div>
</template>
```

### 动画动态组件

```vue
<template>
  <div v-auto-animate>
    <component :is="currentComponent" :key="currentComponent" />
  </div>
</template>
```

### 动画路由过渡

```vue
<template>
  <router-view v-slot="{ Component, route }">
    <div v-auto-animate>
      <component :is="Component" :key="route.fullPath" />
    </div>
  </router-view>
</template>
```

## 使用 Vue 内置 Transition

相同原则适用于 Vue 的 `<Transition>` 组件：

```vue
<template>
  <!-- 正确：Key 在内容变化时触发过渡 -->
  <Transition name="fade" mode="out-in">
    <p :key="message">{{ message }}</p>
  </Transition>

  <!-- 正确：条件内容使用不同的 key -->
  <Transition name="fade" mode="out-in">
    <div v-if="isLoading" key="loading">Loading...</div>
    <div v-else key="content">{{ content }}</div>
  </Transition>
</template>
```

## 注意：性能影响

使用 `:key` 会强制完全重新创建组件。对于频繁变化的数据：
- keyed 元素下的整个组件树被销毁并重新创建
- 任何组件状态都会丢失
- 考虑动画是否值得性能成本

```vue
<!-- 对复杂组件要谨慎 -->
<ComplexDashboard :key="refreshTrigger" />
<!-- 这会销毁并重新创建整个仪表板！ -->
```

## 参考资料
- [Vue.js 动画技术](https://vuejs.org/guide/extras/animation.html)
- [Vue 使用 AutoAnimate](https://auto-animate.formkit.com/#usage-vue)
- [Vue.js v-for 与 key](https://vuejs.org/guide/essentials/list.html#maintaining-state-with-key)
