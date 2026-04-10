---
title: v-model 在 IME 组合期间不更新
impact: MEDIUM
impactDescription: v-model 不会捕获中文、日文、韩文等 IME 语言的中介输入
type: capability
tags: [vue3, v-model, forms, input, ime, internationalization, i18n, cjk]
---

# v-model 在 IME 组合期间不更新

**影响程度：中等** - 当用户输入需要输入法编辑器（IME）的语言（中文、日文、韩文等）时，v-model 在组合完成前不会更新。这会破坏实时验证、字符计数器和国际用户的实时搜索功能。

IME（输入法编辑器）允许用户通过多次按键来组合复杂字符。在此组合阶段，v-model 故意等待用户确认选择后才更新。这通常是期望的行为，但可能会破坏需要每次按键的功能。

## 任务清单

- [ ] 如果应用服务 CJK（中文、日文、韩文）用户，使用 IME 输入测试表单
- [ ] 对于实时功能（实时搜索、字符计数器），使用手动事件绑定而不是 v-model
- [ ] 设计时考虑两种行为 - 有时等待组合完成确实是正确的
- [ ] 为国际用户记录预期行为

**问题 - v-model 等待组合完成：**
```html
<script setup>
import { ref } from 'vue'

const searchQuery = ref('')
const charCount = ref(0)
</script>

<template>
  <!-- 问题：在 IME 组合期间，searchQuery 不会更新 -->
  <!-- 中文用户输入"你好" -> 在按空格/回车前看不到搜索结果 -->
  <input v-model="searchQuery" placeholder="实时搜索...">
  <p>{{ searchQuery.length }} 个字符</p>

  <!-- 字符计数器在 IME 输入期间保持为 0 -->
</template>
```

**解决方案 - 实时更新使用手动事件绑定：**
```html
<script setup>
import { ref } from 'vue'

const searchQuery = ref('')

// 这会捕获每个 input 事件，包括 IME 组合期间
function handleInput(event) {
  searchQuery.value = event.target.value
}
</script>

<template>
  <!-- 正确：手动绑定捕获所有输入，包括 IME 组合 -->
  <input
    :value="searchQuery"
    @input="handleInput"
    placeholder="实时搜索..."
  >
  <p>{{ searchQuery.length }} 个字符</p>
</template>
```

```html
<!-- 更简洁的内联版本 -->
<input
  :value="searchQuery"
  @input="event => searchQuery = event.target.value"
>
```

**v-model 行为正确的情况：**
```html
<!-- 对于表单提交，等待组合完成通常更好 -->
<!-- 用户期望在"正式"之前确认他们的字符选择 -->
<input v-model="formName" placeholder="输入你的名字">

<!-- 将提交最终组合的字符，而不是中间状态 -->
```

## 参考资料
- [Vue.js 表单输入绑定](https://vuejs.org/guide/essentials/forms.html)
