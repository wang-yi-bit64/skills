---
title: defineModel 默认值可能导致父子组件数据不同步
impact: HIGH
impactDescription: defineModel 中的默认值不会同步回父组件，导致状态不一致
type: capability
tags: [vue3, v-model, defineModel, components, props, two-way-binding]
---

# defineModel 默认值可能导致父子组件数据不同步

**影响级别: HIGH** - 当使用带有默认值的 `defineModel()` 且父组件没有提供值时，父组件和子组件将具有不同的值。父组件的 ref 保持为 `undefined`，而子组件使用默认值，这会破坏双向绑定的契约。

这个微妙的 bug 可能导致令人困惑的行为：父组件显示一个值，而子组件显示另一个值，并且更新可能无法正确传播。

## 任务清单

- [ ] 使用 v-model 时，始终从父组件提供初始值
- [ ] 不要依赖 defineModel 默认值作为主要的事实来源
- [ ] 如果需要默认值，也要在父组件中设置
- [ ] 测试组件在有/无 v-model prop 提供时的行为

**问题 - 父子组件不同步：**
```html
<!-- ChildComponent.vue -->
<script setup>
// 如果父组件没有提供值，则默认值为 1
const model = defineModel({ default: 1 })
</script>

<template>
  <input v-model="model" type="number">
  <!-- 显示: 1 (来自默认值) -->
</template>
```

```html
<!-- ParentComponent.vue -->
<script setup>
import { ref } from 'vue'
import ChildComponent from './ChildComponent.vue'

// 问题: 父组件的 ref 是 undefined，没有与子组件的默认值同步
const myValue = ref()  // undefined
</script>

<template>
  <ChildComponent v-model="myValue" />

  <!-- 不同步: 子组件显示 1，但父组件显示 undefined -->
  <p>父组件值: {{ myValue }}</p>  <!-- 显示: undefined -->

  <!-- 即使子组件更改了值，父组件也可能无法正确更新 -->
</template>
```

**解决方案 1 - 始终从父组件提供初始值：**
```html
<!-- ParentComponent.vue -->
<script setup>
import { ref } from 'vue'
import ChildComponent from './ChildComponent.vue'

// 正确: 父组件提供初始值
const myValue = ref(1)  // 匹配预期的默认值
</script>

<template>
  <ChildComponent v-model="myValue" />
  <p>父组件值: {{ myValue }}</p>  <!-- 显示: 1，保持同步 -->
</template>
```

**解决方案 2 - 子组件在挂载时发送默认值（如果无法控制父组件）：**
```html
<!-- ChildComponent.vue -->
<script setup>
import { onMounted } from 'vue'

const model = defineModel({ default: 1 })

// 在挂载时将默认值同步回父组件
onMounted(() => {
  if (model.value === 1) {  // 是否使用默认值
    // 强制发送以同步父组件
    model.value = 1
  }
})
</script>

<template>
  <input v-model="model" type="number">
</template>
```

**解决方案 3 - 使用必需的 prop 或显式处理 undefined：**
```html
<!-- ChildComponent.vue -->
<script setup>
import { computed } from 'vue'

// 标记为必需 - TypeScript 会在未提供时发出警告
const model = defineModel({ required: true })

// 或者显式处理 undefined
const safeModel = computed({
  get: () => model.value ?? 1,  // 提供后备值
  set: (val) => { model.value = val }
})
</script>

<template>
  <input v-model="safeModel" type="number">
</template>
```

**最佳实践 - 记录预期的初始值：**
```html
<!-- ChildComponent.vue -->
<script setup>
/**
 * @prop modelValue - 数值（父组件应初始化为 1 或所需的默认值）
 */
const model = defineModel({
  type: Number,
  default: 1,
  // 添加验证器有助于在开发时发现问题
  validator: (value) => {
    if (value === undefined) {
      console.warn('ChildComponent: v-model 值为 undefined。请从父组件提供初始值。')
    }
    return true
  }
})
</script>
```

## 参考资料
- [Vue.js 组件 v-model](https://vuejs.org/guide/components/v-model.html)
- [Vue School - defineModel 指南](https://vueschool.io/articles/vuejs-tutorials/v-model-and-definemodel-a-comprehensive-guide-to-two-way-binding-in-vue-js-3/)
