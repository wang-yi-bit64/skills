---
title: RouterView 过渡即使缺少 appear prop 也会始终应用
impact: LOW
impactDescription: 使用 RouterView 的初始页面加载会触发过渡动画，即使没有添加 appear prop，因为路由导航是异步的
type: gotcha
tags: [vue3, transition, vue-router, appear, initial-load, navigation]
---

# RouterView 过渡即使缺少 appear prop 也会始终应用

**影响级别: LOW** - 当将 `<Transition>` 与 Vue Router 的 `<RouterView>` 一起使用时，即使你没有添加 `appear` prop，进入过渡动画也会在初始页面加载时运行。这与普通 Transition 行为不同，后者需要在初始渲染时使用 `appear`。这是因为 Vue Router 的导航是异步的，导致组件在初始渲染后挂载。

## 任务清单

- [ ] 注意 RouterView 过渡总是在初始加载时动画
- [ ] 如果你不想在初始加载时动画，需要显式处理
- [ ] 不要添加 `appear` prop 期望它改变行为 - 它已经有效地启用了
- [ ] 考虑初始动画对你的用户体验是否期望

**预期行为（普通 Transition）：**
```vue
<template>
  <!-- 没有 appear: 初始渲染时没有动画 -->
  <Transition name="fade">
    <div v-if="show">内容</div>
  </Transition>

  <!-- 有 appear: 在初始渲染时动画 -->
  <Transition name="fade" appear>
    <div v-if="show">内容</div>
  </Transition>
</template>
```

**RouterView 行为（不同！）：**
```vue
<template>
  <!-- RouterView 过渡总是在初始加载时动画 -->
  <!-- appear prop 在这里没有效果 -->
  <RouterView v-slot="{ Component }">
    <Transition name="fade">
      <component :is="Component" />
    </Transition>
  </RouterView>
</template>

<!--
初始页面加载时:
1. Vue 渲染应用
2. Router 解析路由（异步）
3. 组件在初始渲染后挂载
4. 进入过渡触发（如同从 v-if="false" 切换到 v-if="true"）
-->
```

## 为什么会这样

Vue Router 导航是异步的。顺序是：

1. Vue 应用挂载时 RouterView 为空
2. Router 解析初始路由
3. 路由组件被插入到 RouterView
4. 此插入触发进入过渡

由于组件在初始渲染中不存在，之后才被"插入"，Vue 将其视为正常的进入过渡，而不是初始渲染。

## 如果你想禁用初始动画

```vue
<template>
  <RouterView v-slot="{ Component }">
    <Transition :name="isInitialLoad ? '' : 'fade'" mode="out-in">
      <component :is="Component" />
    </Transition>
  </RouterView>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'

const isInitialLoad = ref(true)
const router = useRouter()

// 首次导航完成后，启用过渡
router.isReady().then(() => {
  // 小延迟以确保初始渲染完成
  setTimeout(() => {
    isInitialLoad.value = false
  }, 0)
})
</script>
```

## 替代方案：使用 CSS 跳过首次动画

```vue
<template>
  <RouterView v-slot="{ Component }">
    <Transition name="fade" mode="out-in">
      <component :is="Component" :class="{ 'skip-initial': isInitialLoad }" />
    </Transition>
  </RouterView>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const isInitialLoad = ref(true)
const router = useRouter()

router.isReady().then(() => {
  isInitialLoad.value = false
})
</script>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* 在初始加载时跳过动画 */
.skip-initial.fade-enter-active {
  transition: none;
}
</style>
```

## 标准 RouterView 过渡模式

如果你接受初始动画（通常期望），使用标准模式：

```vue
<template>
  <RouterView v-slot="{ Component, route }">
    <Transition :name="route.meta.transition || 'fade'" mode="out-in">
      <component :is="Component" :key="route.path" />
    </Transition>
  </RouterView>
</template>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* 通过 meta 的路由特定过渡 */
.slide-enter-active,
.slide-leave-active {
  transition: transform 0.3s ease;
}

.slide-enter-from {
  transform: translateX(100%);
}

.slide-leave-to {
  transform: translateX(-100%);
}
</style>
```

```javascript
// router.js
const routes = [
  {
    path: '/',
    component: Home
  },
  {
    path: '/about',
    component: About,
    meta: { transition: 'slide' }  // 此路由的自定义过渡
  }
]
```

## 参考资料
- [Vue Router 过渡](https://router.vuejs.org/guide/advanced/transitions.html)
- [Vue.js Transition appear](https://vuejs.org/guide/built-ins/transition.html#transition-on-appear)
