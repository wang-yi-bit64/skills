---
title: Select 元素 iOS Bug - 始终包含禁用占位符选项
impact: HIGH
impactDescription: 在 iOS 上，如果 v-model 初始值与任何选项都不匹配，用户将无法选择第一个选项
type: capability
tags: [vue3, v-model, 表单, select, ios, 移动端, 无障碍]
---

# Select 元素 iOS Bug - 始终包含禁用占位符选项

**影响级别: HIGH** - 当 `<select>` 元素的 v-model 初始值与任何选项都不匹配时，iOS 会将其渲染为"未选中"状态，用户无法选择第一个选项。当选择一个已经视觉上选中的选项时，iOS 不会触发 change 事件，导致用户被卡住。

这是仅在 iOS Safari 上出现的平台特定 bug。桌面浏览器和 Android 会优雅地处理这种情况，使其在开发过程中容易被忽略。修复方法很简单：始终包含一个禁用的占位符选项。

## 任务清单

- [ ] 始终为 select 元素添加一个空值的禁用占位符选项
- [ ] 确保 v-model 初始值为空字符串以匹配占位符
- [ ] 在 iOS 设备或模拟器上测试 select 输入
- [ ] 对于任何面向用户的表单都要考虑这一点，特别是移动优先的应用

**问题 - iOS 用户无法选择第一个选项：**
```html
<script setup>
import { ref } from 'vue'

// 初始值为空字符串，与任何选项都不匹配
const selected = ref('')
</script>

<template>
  <!-- 问题：在 iOS 上，"Apple" 显示为已选中但用户实际上无法选择它 -->
  <!-- 点击 "Apple" 没有任何反应，因为 iOS 不会触发 change 事件 -->
  <select v-model="selected">
    <option value="apple">Apple</option>
    <option value="banana">Banana</option>
    <option value="orange">Orange</option>
  </select>

  <!-- selected 仍然是 ''，尽管 "Apple" 显示为高亮 -->
</template>
```

**解决方案 - 添加禁用占位符选项：**
```html
<script setup>
import { ref } from 'vue'

const selected = ref('')  // 与占位符选项的值匹配
</script>

<template>
  <!-- 正确：禁用占位符确保用户必须主动选择 -->
  <select v-model="selected">
    <option disabled value="">Please select a fruit</option>
    <option value="apple">Apple</option>
    <option value="banana">Banana</option>
    <option value="orange">Orange</option>
  </select>
</template>
```

```html
<!-- 结合 required 属性的变体，用于表单验证 -->
<select v-model="selected" required>
  <option disabled value="">-- Select an option --</option>
  <option value="a">Option A</option>
  <option value="b">Option B</option>
</select>
```

```html
<!-- 如果必须有预选的默认值，请设置初始值以匹配 -->
<script setup>
import { ref } from 'vue'

// 设置初始值以匹配实际选项
const country = ref('us')  // 预选 "United States"
</script>

<template>
  <select v-model="country">
    <option value="us">United States</option>
    <option value="uk">United Kingdom</option>
    <option value="ca">Canada</option>
  </select>
</template>
```

## 参考

- [Vue.js 表单输入绑定 - Select](https://vuejs.org/guide/essentials/forms.html#select)
