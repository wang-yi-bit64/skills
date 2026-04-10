---
title: 模板 Ref 解包仅适用于顶层属性
impact: MEDIUM
impactDescription: 嵌套在对象中的 ref 在模板表达式中渲染为 [object Object] 而不是其值
type: capability
tags: [vue3, reactivity, ref, template, unwrapping]
---

# 模板 Ref 解包仅适用于顶层属性

**影响级别: MEDIUM** - Vue 只会在模板渲染上下文中自动解包作为顶层属性的 ref。嵌套在对象中的 ref（对象内部的 ref）不会在表达式中被解包，导致 `[object Object]` 渲染或计算错误。

当开发者将 ref 存储在 reactive 对象或普通对象中，然后尝试在模板表达式（如 `{{ object.count + 1 }}`）中使用它们时，会遇到这个陷阱。

## 任务清单

- [ ] 将 ref 保持在 setup 返回值或 script setup 的顶层
- [ ] 在表达式中使用之前，将嵌套的 ref 解构为顶层变量
- [ ] 注意文本插值 `{{ object.ref }}` 会解包，但表达式 `{{ object.ref + 1 }}` 不会
- [ ] 考虑重构数据结构以避免模板中的嵌套 ref

**错误示例：**
```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const object = { id: ref(1) }
</script>

<template>
  <!-- 错误: 表达式中的嵌套 ref - 不会解包 -->
  <p>ID + 1 = {{ object.id + 1 }}</p>
  <!-- 渲染为: "ID + 1 = [object Object]1" -->

  <!-- 奇怪的是，普通插值确实可以工作 -->
  <p>ID = {{ object.id }}</p>
  <!-- 渲染为: "ID = 1" (因为是最终表达式所以被解包了) -->
</template>
```

**正确示例：**
```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const object = { id: ref(1) }

// 解决方案 1: 解构为顶层
const { id } = object
</script>

<template>
  <!-- 正确: 顶层 ref 在所有表达式中都会解包 -->
  <p>Count + 1 = {{ count + 1 }}</p>
  <!-- 渲染为: "Count + 1 = 1" -->

  <!-- 正确: 解构后的 ref 现在是顶层 -->
  <p>ID + 1 = {{ id + 1 }}</p>
  <!-- 渲染为: "ID + 1 = 2" -->
</template>
```

```vue
<script setup>
import { ref, computed } from 'vue'

const object = { id: ref(1) }

// 解决方案 2: 使用 computed 处理派生值
const idPlusOne = computed(() => object.id.value + 1)
</script>

<template>
  <!-- 正确: computed 处理 .value 访问 -->
  <p>ID + 1 = {{ idPlusOne }}</p>
</template>
```

```vue
<script setup>
import { reactive } from 'vue'

// 解决方案 3: 使用 reactive 对象（reactive 中的 ref 会自动解包）
const object = reactive({ id: 1 })
</script>

<template>
  <!-- 正确: 普通 reactive 属性在表达式中正常工作 -->
  <p>ID + 1 = {{ object.id + 1 }}</p>
</template>
```

```javascript
// 为什么会出现这种情况：
// - 模板编译只对顶层标识符添加 .value
// - {{ count + 1 }} 编译为: count.value + 1
// - {{ object.id + 1 }} 编译为: object.id + 1 (没有添加 .value!)
// - 普通 {{ object.id }} 对显示目的有特殊处理
```

## 参考资料
- [Vue.js 响应式基础 - 模板中解包的注意事项](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#caveat-when-unwrapping-in-templates)
