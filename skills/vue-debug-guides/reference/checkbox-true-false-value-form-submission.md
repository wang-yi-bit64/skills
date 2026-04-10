---
title: 复选框的 true-value/false-value 在表单提交中不会被发送
impact: MEDIUM
impactDescription: true-value 和 false-value 属性不影响表单提交 - 未选中的框不发送任何内容
type: capability
tags: [vue3, v-model, forms, checkbox, form-submission]
---

# 复选框的 true-value/false-value 在表单提交中不会被发送

**影响级别：中等** - Vue 的 `true-value` 和 `false-value` 属性只影响 JavaScript 绑定，不影响实际表单提交。无论 `false-value` 是什么，未选中的复选框永远不会包含在表单提交中。

这是浏览器限制，不是 Vue 问题。如果你需要提交两个值之一（如 "yes"/"no" 或 "active"/"inactive"），改用单选按钮而不是复选框。

## 任务清单

- [ ] 不要依赖 `false-value` 进行表单提交 - 它不会被发送
- [ ] 当你需要提交恰好两个值之一时使用单选按钮
- [ ] 记住 `true-value`/`false-value` 仅用于 JavaScript 状态
- [ ] 对于带有自定义值的表单提交，在服务端或提交处理程序中处理转换

**问题 - false-value 不会被提交：**
```html
<script setup>
import { ref } from 'vue'

const status = ref('no')  // JavaScript 值正确工作
</script>

<template>
  <form action="/api/update" method="POST">
    <!-- 问题：未选中时，此字段什么都不提交 -->
    <!-- 服务器根本不接收 "status" 字段，而不是 "no" -->
    <input
      type="checkbox"
      v-model="status"
      true-value="yes"
      false-value="no"
      name="status"
    >
    <label>Active</label>

    <!-- status.value 在 Vue 中正确显示 "yes" 或 "no" -->
    <!-- 但表单提交只在选中时发送 "status=yes" -->
    <!-- 未选中时，"status" 字段完全缺失 -->
  </form>
</template>
```

**解决方案 1 - 使用单选按钮进行双值提交：**
```html
<script setup>
import { ref } from 'vue'

const status = ref('no')
</script>

<template>
  <form action="/api/update" method="POST">
    <!-- 正确：单选按钮总是提交一个值 -->
    <label>
      <input type="radio" v-model="status" value="yes" name="status">
      Active
    </label>
    <label>
      <input type="radio" v-model="status" value="no" name="status">
      Inactive
    </label>

    <!-- 表单总是提交 "status=yes" 或 "status=no" -->
  </form>
</template>
```

**解决方案 2 - 在提交处理程序中处理（SPA/AJAX）：**
```html
<script setup>
import { ref } from 'vue'

const isActive = ref(false)

async function submitForm() {
  // 在发送前将复选框状态转换为期望的值
  const payload = {
    status: isActive.value ? 'yes' : 'no'
  }

  await fetch('/api/update', {
    method: 'POST',
    body: JSON.stringify(payload)
  })
}
</script>

<template>
  <!-- 对于 AJAX 提交，复选框没问题 - 在处理程序中转换 -->
  <input type="checkbox" v-model="isActive">
  <label>Active</label>

  <button @click="submitForm">Save</button>
</template>
```

**解决方案 3 - 隐藏输入后备：**
```html
<template>
  <form action="/api/update" method="POST">
    <!-- 隐藏输入提供后备值 -->
    <input type="hidden" name="status" value="no">
    <!-- 选中时复选框用 "yes" 覆盖 -->
    <input type="checkbox" name="status" value="yes" v-model="isActive">
    <label>Active</label>
  </form>
</template>
```

## 参考资料
- [Vue.js 表单输入绑定 - 复选框](https://vuejs.org/guide/essentials/forms.html#checkbox)
