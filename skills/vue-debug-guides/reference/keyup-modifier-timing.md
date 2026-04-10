---
title: 系统修饰键必须在 keyup 事件期间按住
impact: MEDIUM
impactDescription: 修饰键（ctrl、alt、shift、meta）与 keyup 的行为不同 - 它们必须在按键释放时按住
type: gotcha
tags: [vue3, events, keyboard, modifiers, keyup, shortcuts]
---

# 系统修饰键必须在 keyup 事件期间按住

**影响等级：中等** - 当使用系统修饰键（`.ctrl`、`.alt`、`.shift`、`.meta`）与 `keyup` 事件一起时，在释放另一个键时必须仍然按着修饰键。先释放修饰键将不会触发事件，导致键盘快捷键看起来是坏的。

## 任务清单

- [ ] 理解 `@keyup.ctrl` 需要在释放另一个键时按住 Ctrl
- [ ] 对于修饰键组合，考虑使用 `keydown` 而不是 `keyup`
- [ ] 当需要精确的修饰键控制时使用 `.exact`
- [ ] 使用正确的按键释放顺序测试键盘快捷键

**错误示例：**
```html
<!-- 错误：期望在 Ctrl 释放时触发 -->
<template>
  <input @keyup.ctrl="onCtrlRelease" />
  <!-- 在你只是释放 Ctrl 时这不会触发！ -->
  <!-- 它在你按住 Ctrl 释放任何键时触发 -->
</template>
```

```html
<!-- 错误：误解 keyup.ctrl 行为 -->
<template>
  <div @keyup.ctrl="handleShortcut">
    <!-- 用户按下 Ctrl+S，先释放 Ctrl，再释放 S -->
    <!-- 事件不会触发，因为 S 释放时没有按住 Ctrl -->
  </div>
</template>
```

**正确示例：**
```html
<!-- 正确：用户必须在按住 Ctrl 的同时释放另一个键 -->
<template>
  <input @keyup.ctrl.s="saveDocument" />
  <!-- 用户按下 Ctrl+S，然后在按住 Ctrl 的同时释放 S -->
  <!-- 事件正确触发 -->
</template>

<script setup>
function saveDocument(event) {
  event.preventDefault()
  // 保存逻辑
}
</script>
```

```html
<!-- 正确：使用 keydown 以获得更直观的修饰键行为 -->
<template>
  <div @keydown.ctrl.s="saveDocument">
    <!-- keydown 在两个键都按下时立即触发 -->
    <!-- 对于键盘快捷键更直观 -->
  </div>
</template>
```

```html
<!-- 正确：使用 .exact 以获得精确的修饰键控制 -->
<template>
  <!-- 仅在仅按下 Ctrl 时触发（没有 Shift、Alt 等） -->
  <button @click.ctrl.exact="onCtrlClick">仅 Ctrl+点击</button>

  <!-- 在没有任何系统修饰键时触发 -->
  <button @click.exact="onPlainClick">仅普通点击</button>
</template>
```

## 系统修饰键与 keyup 如何工作

```javascript
// Ctrl+S keydown 的时间线：
// 1. 用户按下 Ctrl（keydown 触发）
// 2. 用户在按住 Ctrl 的同时按下 S（keydown 触发）

// Ctrl+S keyup 的时间线：
// 3. 用户在按住 Ctrl 的同时释放 S（keyup.ctrl.s 触发！）
// 4. 用户释放 Ctrl（keyup 触发，但不是 keyup.ctrl.s）

// 常见错误：
// 3. 用户先释放 Ctrl（我们的处理器不会有任何触发）
// 4. 用户释放 S（keyup.s 触发，但不是 keyup.ctrl.s）
```

## 系统修饰键

```html
<!-- 可用的系统修饰键 -->
<input @keyup.ctrl="..." />   <!-- Ctrl 键 -->
<input @keyup.alt="..." />    <!-- Alt 键（Mac 上为 Option） -->
<input @keyup.shift="..." />  <!-- Shift 键 -->
<input @keyup.meta="..." />   <!-- Mac 上为 Cmd，PC 上为 Windows 键 -->
```

## .exact 修饰符

```html
<!-- 不同的 .exact 行为 -->

<!-- 即使同时按下了 Shift/Alt 也会触发 -->
<button @click.ctrl="onClick">Ctrl + 任何其他修饰键</button>

<!-- 仅在仅按下 Ctrl 时触发 -->
<button @click.ctrl.exact="onClick">仅 Ctrl，没有其他修饰键</button>

<!-- 仅在没有任何系统修饰键按下时触发 -->
<button @click.exact="onClick">不允许修饰键</button>
```

## 最佳实践：快捷键优先使用 keydown

```html
<template>
  <div
    tabindex="0"
    @keydown.ctrl.s.prevent="save"
    @keydown.ctrl.z.prevent="undo"
    @keydown.ctrl.shift.z.prevent="redo"
  >
    <!-- keydown 对于键盘快捷键更可靠 -->
    <!-- 添加 .prevent 以阻止浏览器默认行为（例如保存对话框） -->
  </div>
</template>
```

## 参考

- [Vue.js 事件处理 - 键修饰符](https://vuejs.org/guide/essentials/event-handling.html#key-modifiers)
- [Vue.js 事件处理 - 系统修饰键](https://vuejs.org/guide/essentials/event-handling.html#system-modifier-keys)
