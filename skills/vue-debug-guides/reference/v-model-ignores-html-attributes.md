---
title: v-model 忽略初始 HTML 属性
impact: HIGH
impactDescription: v-model 忽略 value、checked 和 selected HTML 属性 - 初始状态必须在 JavaScript 中设置
type: capability
tags: [vue3, v-model, forms, input, checkbox, select, initialization]
---

# v-model 忽略初始 HTML 属性

**影响程度：高** - 通过 HTML `value`、`checked` 或 `selected` 属性设置初始值在使用 v-model 时无效。表单将显示为空或处于意外状态，这会让用户困惑，并可能导致数据丢失。

Vue 的 v-model 始终将绑定的 JavaScript 状态作为唯一数据源。HTML 中的任何初始属性都会被完全忽略。这是从普通 HTML 表单迁移或复制 HTML 模板时的常见错误。

## 任务清单

- [ ] 使用 v-model 时不要依赖 HTML `value`、`checked` 或 `selected` 属性
- [ ] 始终使用 `ref()` 或 `reactive()` 在 JavaScript 中声明初始值
- [ ] 将普通 HTML 表单迁移到 Vue 时，将所有默认值移到 JavaScript 状态
- [ ] 审查现有表单中可能被静默忽略的硬编码 HTML 默认值

**错误：**
```html
<script setup>
import { ref } from 'vue'

const username = ref('')  // 空！
const isSubscribed = ref(false)  // 未选中！
const country = ref('')  // 没有默认选择！
</script>

<template>
  <!-- 错误：这些 HTML 属性被完全忽略 -->
  <input v-model="username" value="default_user">

  <input type="checkbox" v-model="isSubscribed" checked>

  <select v-model="country">
    <option value="us" selected>美国</option>
    <option value="uk">英国</option>
  </select>
</template>
```

**正确：**
```html
<script setup>
import { ref } from 'vue'

// 正确：在 JavaScript 中设置初始值
const username = ref('default_user')
const isSubscribed = ref(true)
const country = ref('us')
</script>

<template>
  <!-- 不需要 HTML 属性 - JavaScript 状态控制一切 -->
  <input v-model="username">

  <input type="checkbox" v-model="isSubscribed">

  <select v-model="country">
    <option value="us">美国</option>
    <option value="uk">英国</option>
  </select>
</template>
```

```javascript
// 选项式 API 等效写法
export default {
  data() {
    return {
      username: 'default_user',
      isSubscribed: true,
      country: 'us'
    }
  }
}
```

## 参考资料
- [Vue.js 表单输入绑定](https://vuejs.org/guide/essentials/forms.html)
