---
title: textarea 插值是单向的 - 使用 v-model 实现双向绑定
impact: HIGH
impactDescription: 在 textarea 内使用 {{ text }} 只显示初始值，用户输入不会更新 ref
type: capability
tags: [vue3, v-model, forms, textarea, interpolation, template]
---

# textarea 插值是单向的 - 使用 v-model 实现双向绑定

**影响级别: HIGH** - textarea 中的插值（`{{ text }}`）只提供单向绑定——它显示初始值，但用户输入不会更新 ref。这会造成一种令人困惑的断开连接：textarea 显示内容，但编辑被静默丢失。

与提供双向绑定的 v-model 不同，插值只将初始 ref 值渲染到 textarea。当用户输入时，ref 保持不变，导致表单提交返回陈旧数据。在 textarea 中始终使用 v-model 实现双向绑定。

## 任务清单

- [ ] 永远不要在 textarea 标签内使用插值
- [ ] 始终使用 v-model 实现 textarea 双向绑定
- [ ] 搜索代码库中可能静默损坏的 `<textarea>{{` 模式
- [ ] 如果可能，添加 linting 规则来捕获此模式

**错误示例：**
```html
<script setup>
import { ref } from 'vue'

const message = ref('Hello World')
</script>

<template>
  <!-- 错误: 单向绑定！显示初始值但编辑不会更新 ref -->
  <textarea>{{ message }}</textarea>

  <!-- 也是错误的: 用户可以输入但更改会丢失 -->
  <textarea>{{ userBio }}</textarea>

  <!-- textarea 显示内容但 ref 永远不会更新 -->
</template>
```

**正确示例：**
```html
<script setup>
import { ref } from 'vue'

const message = ref('Hello World')
</script>

<template>
  <!-- 正确: 对 textarea 使用 v-model -->
  <textarea v-model="message"></textarea>

  <!-- 对于只读显示，仍使用 v-model 或 :value -->
  <textarea v-model="message" readonly></textarea>

  <!-- 或者使用单向绑定 -->
  <textarea :value="message" readonly></textarea>
</template>
```

```html
<!-- 带 placeholder 和其他属性 -->
<textarea
  v-model="message"
  placeholder="输入您的消息..."
  rows="5"
  maxlength="500"
></textarea>
```

## 参考资料
- [Vue.js 表单输入绑定 - 多行文本](https://vuejs.org/guide/essentials/forms.html#multiline-text)
