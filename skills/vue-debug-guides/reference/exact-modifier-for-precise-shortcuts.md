---
title: 使用 .exact 修饰符实现精确的键盘/鼠标快捷键
impact: MEDIUM
impactDescription: 没有 .exact 时，即使按下其他修饰键也会触发快捷键，导致意外行为
type: best-practice
tags: [vue3, events, keyboard, modifiers, shortcuts, accessibility]
---

# 使用 .exact 修饰符实现精确的键盘/鼠标快捷键

**影响等级：中等** - 默认情况下，Vue 的修饰键处理器（`.ctrl`、`.alt`、`.shift`、`.meta`）即使在其他修饰键也按下的情况下也会触发。使用 `.exact` 可以要求仅按下指定的修饰键，防止意外触发快捷键。

## 任务清单

- [ ] 需要精确修饰符组合时使用 `.exact`
- [ ] 没有 `.exact`：`@click.ctrl` 对 Ctrl+点击 AND Ctrl+Shift+点击都触发
- [ ] 有 `.exact`：`@click.ctrl.exact` 仅对 Ctrl+点击触发
- [ ] 使用 `@click.exact` 表示不带修饰键的普通点击

**错误示例：**
```html
<!-- 错误：即使有其他修饰键也会触发 -->
<template>
  <button @click.ctrl="copyItem">复制</button>
  <!-- 对 Ctrl+Shift+点击、Ctrl+Alt+点击等也会触发 -->

  <button @click.ctrl.shift="copyAll">复制全部</button>
  <!-- 用户期望 Ctrl+Shift，但 Ctrl+Shift+Alt 也会触发 -->
</template>
```

```html
<!-- 错误：没有 .exact 的冲突快捷键 -->
<template>
  <div>
    <button @click.ctrl="copy">复制 (Ctrl+点击)</button>
    <button @click.ctrl.shift="copyAll">复制全部 (Ctrl+Shift+点击)</button>
    <!-- 用户执行 Ctrl+Shift+点击时两个都会触发！ -->
  </div>
</template>
```

**正确示例：**
```html
<!-- 正确：使用 .exact 实现精确修饰符匹配 -->
<template>
  <button @click.ctrl.exact="copyItem">复制（仅 Ctrl）</button>
  <!-- 仅在 Ctrl+点击时触发，Ctrl+Shift+点击不会触发 -->

  <button @click.ctrl.shift.exact="copyAll">复制全部（仅 Ctrl+Shift）</button>
  <!-- 仅在 Ctrl+Shift+点击时触发，Ctrl+Shift+Alt+点击不会触发 -->
</template>
```

```html
<!-- 正确：不带任何修饰键的普通点击 -->
<template>
  <button @click.exact="selectItem">选择</button>
  <!-- 仅在没有任何修饰键按下时触发 -->
  <!-- Ctrl+点击、Shift+点击等不会触发此按钮 -->
</template>
```

```html
<!-- 正确：无冲突的快捷键 -->
<template>
  <div class="editor">
    <div
      @click.exact="selectItem"
      @click.ctrl.exact="addToSelection"
      @click.shift.exact="extendSelection"
      @click.ctrl.shift.exact="selectRange"
    >
      点击、Ctrl+点击、Shift+点击 或 Ctrl+Shift+点击
    </div>
  </div>
</template>
```

## 行为对比

```javascript
// 没有 .exact
@click.ctrl="handler"
// 触发条件：Ctrl+点击、Ctrl+Shift+点击、Ctrl+Alt+点击、Ctrl+Shift+Alt+点击
// 不触发：点击（没有 Ctrl）

// 有 .exact
@click.ctrl.exact="handler"
// 触发条件：仅 Ctrl+点击
// 不触发：Ctrl+Shift+点击、Ctrl+Alt+点击、点击

// 只有 .exact（没有其他修饰符）
@click.exact="handler"
// 触发条件：没有任何修饰键的普通点击
// 不触发：Ctrl+点击、Shift+点击、Alt+点击
```

## 实际示例：文件浏览器选择

```vue
<template>
  <ul class="file-list">
    <li
      v-for="file in files"
      :key="file.id"
      @click.exact="selectSingle(file)"
      @click.ctrl.exact="toggleSelection(file)"
      @click.shift.exact="selectRange(file)"
      @click.ctrl.shift.exact="addRangeToSelection(file)"
      :class="{ selected: isSelected(file) }"
    >
      {{ file.name }}
    </li>
  </ul>
</template>

<script setup>
// 每种点击类型都有明确的、不重叠的行为
function selectSingle(file) {
  // 清除选择并仅选择此文件
}

function toggleSelection(file) {
  // 将此文件添加到当前选择或从中移除
}

function selectRange(file) {
  // 从上一个选择到当前文件选择所有文件
}

function addRangeToSelection(file) {
  // 将范围添加到现有选择
}
</script>
```

## 使用 .exact 的键盘快捷键

```html
<template>
  <div
    tabindex="0"
    @keydown.ctrl.s.exact.prevent="save"
    @keydown.ctrl.shift.s.exact.prevent="saveAs"
    @keydown.ctrl.z.exact.prevent="undo"
    @keydown.ctrl.shift.z.exact.prevent="redo"
  >
    <!-- 每个快捷键都有精确定义 -->
  </div>
</template>
```

## 参考

- [Vue.js 事件处理 - .exact 修饰符](https://vuejs.org/guide/essentials/event-handling.html#exact-modifier)
