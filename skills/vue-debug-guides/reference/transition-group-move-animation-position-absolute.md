---
title: TransitionGroup 移动动画需要为离开的项设置 position: absolute
impact: HIGH
impactDescription: 没有 position: absolute，周围的元素会跳转到新位置而不是平滑动画
type: gotcha
tags: [vue3, transition-group, animation, move-transition, css, list-animation]
---

# TransitionGroup 移动动画需要为离开的项设置 position: absolute

**影响级别: HIGH** - 当从 `<TransitionGroup>` 列表中添加或删除项目时，周围的元素会立即"跳"到新位置而不是平滑动画。这会造成糟糕的用户体验，是列表动画中最常见的错误之一。

解决方案是在 `leave-active` 类上设置 `position: absolute`，使离开的项脱离布局流，允许其他元素平滑地动画到新位置。

## 任务清单

- [ ] 添加 `.list-move` 类（或 `.[name]-move`）以实现平滑重新定位
- [ ] 在 `.list-leave-active` 类上设置 `position: absolute`
- [ ] 如有需要，确保父容器具有 `position: relative`
- [ ] 使用快速添加/删除操作测试以验证平滑动画

**错误示例 - 元素跳转而不是移动：**
```vue
<template>
  <TransitionGroup name="list" tag="ul">
    <li v-for="item in items" :key="item.id">
      {{ item.name }}
    </li>
  </TransitionGroup>
</template>

<style>
/* 不完整: 缺少 move 类和 position absolute */
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}
</style>
```

**正确示例 - 平滑移动过渡：**
```vue
<template>
  <TransitionGroup name="list" tag="ul">
    <li v-for="item in items" :key="item.id">
      {{ item.name }}
    </li>
  </TransitionGroup>
</template>

<style>
/* 正确: 完整的类集合以实现平滑动画 */

/* 对移动元素应用过渡 */
.list-move,
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}

/* 关键: 将离开的项移出布局流 */
.list-leave-active {
  position: absolute;
}
</style>
```

## 为什么这样工作

Vue 内部使用的 FLIP 动画技术需要计算元素位置。当一个项离开时：

1. 没有 `position: absolute`：离开的项仍然占据 DOM 中的空间
2. 其他项必须等待离开的项完全移除才能移动
3. 结果：项在离开动画完成后跳转到新位置

使用 `position: absolute`：

1. 离开的项立即脱离正常布局流
2. 其他项可以开始移动到腾出的空间
3. 结果：离开动画和移动动画同时发生

## 视觉图示

```
没有 position: absolute:
[A] [B] [C] [D]  <- 移除 B
[A]     [C] [D]  <- B 淡出，C/D 等待
[A] [C] [D]      <- B 消失，C/D 立即跳转

使用 position: absolute:
[A] [B] [C] [D]  <- 移除 B
[A][B][C] [D]    <- B 淡出（绝对定位），C/D 向左滑动
[A] [C] [D]      <- 平滑完成
```

## 其他注意事项

**容器宽度：** 使用 `position: absolute` 时，项可能需要明确的宽度：

```css
.list-leave-active {
  position: absolute;
  width: 100%; /* 或特定宽度以在离开期间保持布局 */
}
```

**堆叠上下文：** 具有 `position: absolute` 的离开项可能堆叠在其他元素之上：

```css
.list-leave-active {
  position: absolute;
  z-index: -1; /* 可选: 放在其他项后面 */
}
```

## 参考资料
- [Vue.js TransitionGroup 移动过渡](https://vuejs.org/guide/built-ins/transition-group.html#move-transitions)
- [FLIP 动画技术](https://aerotwist.com/blog/flip-your-animations/)
