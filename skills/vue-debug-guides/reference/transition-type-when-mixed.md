---
title: 混合使用 CSS 过渡和动画时需指定 Transition 类型
impact: MEDIUM
impactDescription: 当同时应用 CSS 过渡和动画时，Vue 可能会检测到错误的事件类型，导致时序问题
type: gotcha
tags: [vue3, transition, animation, css, type, timing]
---

# 混合使用 CSS 过渡和动画时需指定 Transition 类型

**影响程度：中等** - 当同一个元素同时应用了 CSS 过渡和 CSS 动画时（例如，由 Vue 触发的动画结合悬停过渡效果），Vue 无法自动判断应该监听哪个结束事件。你必须使用 `type` 属性明确告诉 Vue 优先使用哪种类型，值为 `"animation"` 或 `"transition"`。

## 任务清单

- [ ] 检查元素是否同时具有 `transition` 和 `animation` CSS 属性
- [ ] 确定哪个时序应该控制 Vue 认为过渡完成的时间
- [ ] 在 `<Transition>` 组件上添加 `type="animation"` 或 `type="transition"`
- [ ] 类型应匹配动画/过渡中较长的或更重要的那个

**问题代码：**
```vue
<template>
  <!-- 错误：transition 和 animation 同时存在，Vue 可能选错结束事件 -->
  <Transition name="bounce">
    <div v-if="show" class="box">
      悬停查看额外效果
    </div>
  </Transition>
</template>

<style>
/* Vue 触发的 CSS 动画 */
.bounce-enter-active {
  animation: bounce-in 0.5s;
}

.bounce-leave-active {
  animation: bounce-out 0.3s;
}

@keyframes bounce-in {
  0% { transform: scale(0); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}

@keyframes bounce-out {
  0% { transform: scale(1); }
  100% { transform: scale(0); }
}

/* 同一元素上的悬停过渡 */
.box {
  transition: background-color 0.2s ease, box-shadow 0.2s ease;
}

.box:hover {
  background-color: #f0f0f0;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}
</style>
```

**正确代码：**
```vue
<template>
  <!-- 正确：明确指定动画控制时序 -->
  <Transition name="bounce" type="animation">
    <div v-if="show" class="box">
      悬停查看额外效果
    </div>
  </Transition>
</template>

<style>
/* Vue 触发的 CSS 动画 - 这是我们关心的部分 */
.bounce-enter-active {
  animation: bounce-in 0.5s;
}

.bounce-leave-active {
  animation: bounce-out 0.3s;
}

@keyframes bounce-in {
  0% { transform: scale(0); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}

@keyframes bounce-out {
  0% { transform: scale(1); }
  100% { transform: scale(0); }
}

/* 悬停过渡 - 与 Vue 过渡时序无关 */
.box {
  transition: background-color 0.2s ease, box-shadow 0.2s ease;
}

.box:hover {
  background-color: #f0f0f0;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}
</style>
```

## 何时使用哪种类型

### 使用 `type="animation"` 的场景：
- 进入/离开效果使用 `@keyframes` 动画
- 动画时长比其他过渡长
- 需要精确控制多步骤动画

```vue
<Transition name="fancy" type="animation">
  <div v-if="show" class="animated-element" />
</Transition>

<style>
.fancy-enter-active {
  animation: fancy-entrance 1s ease-out;
}

.animated-element {
  /* 这个较短的过渡不应影响时序 */
  transition: color 0.2s;
}
</style>
```

### 使用 `type="transition"` 的场景：
- 进入/离开效果使用 CSS `transition` 属性
- 有装饰性动画但不应影响时序

```vue
<Transition name="slide" type="transition">
  <div v-if="show" class="sliding-element" />
</Transition>

<style>
.slide-enter-active,
.slide-leave-active {
  transition: transform 0.3s ease;
}

.slide-enter-from,
.slide-leave-to {
  transform: translateX(-100%);
}

/* 装饰性无限动画不应影响时序 */
.sliding-element {
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.8; }
}
</style>
```

## 不指定类型时的常见症状

1. 过渡过早结束（元素突然跳到最终位置）
2. 过渡挂起或花费太长时间完成
3. 动画完成前元素就消失了
4. 过渡应该完成后 CSS 类仍然应用在元素上

## 参考资料
- [Vue.js 过渡文档](https://vuejs.org/guide/built-ins/transition.html#css-based-transitions)
