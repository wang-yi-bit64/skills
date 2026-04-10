---
title: 本地注册的组件在后代组件中不可用
impact: HIGH
impactDescription: "组件未找到" 错误的常见来源
type: gotcha
tags: [vue3, component-registration, local-registration, scope, nested-components]
---

# 本地注册的组件在后代组件中不可用

**影响等级：高** - 本地注册的组件仅在注册它的组件中可用，**不**在其子组件或后代组件中可用。当开发者期望在父组件中注册的组件在子组件中也可用时，这是 "Unknown component" 或 "Failed to resolve component" 错误的常见来源。

## 任务清单

- [ ] 在使用的每个文件中导入和注册组件
- [ ] 不要期望父组件的本地组件在子组件中可用
- [ ] 如果一个组件在很多地方都需要，只将全局注册作为最后手段
- [ ] 使用 IDE 自动导入功能简化重复导入

**错误示例：**
```vue
<!-- ParentComponent.vue -->
<script setup>
import Card from './Card.vue'
import ChildComponent from './ChildComponent.vue'
</script>

<template>
  <Card>父内容</Card>
  <ChildComponent />
</template>
```

```vue
<!-- ChildComponent.vue -->
<script setup>
// 错误：期望 Card 可用，因为父组件导入了它
// 这会导致 "Failed to resolve component: Card" 错误
</script>

<template>
  <!-- 错误：Card 在这里不可用！ -->
  <Card>
    子内容
  </Card>
</template>
```

**正确示例：**
```vue
<!-- ParentComponent.vue -->
<script setup>
import Card from './Card.vue'
import ChildComponent from './ChildComponent.vue'
</script>

<template>
  <Card>父内容</Card>
  <ChildComponent />
</template>
```

```vue
<!-- ChildComponent.vue -->
<script setup>
// 正确：每个组件必须导入它使用的东西
import Card from './Card.vue'
</script>

<template>
  <Card>
    子内容
  </Card>
</template>
```

## 常见场景

### 场景 1：深层嵌套组件
```vue
<!-- GrandchildComponent.vue -->
<script setup>
// 即使父组件和祖父组件都使用了 Card，
// 孙组件也必须单独导入
import Card from '@/components/Card.vue'
import Button from '@/components/Button.vue'
</script>

<template>
  <Card>
    <Button>点击我</Button>
  </Card>
</template>
```

### 场景 2：插槽内容中的组件
```vue
<!-- Parent.vue -->
<script setup>
import Modal from './Modal.vue'
import Form from './Form.vue'
</script>

<template>
  <!-- Form 在 Parent 中注册，所以在插槽内容中可用 -->
  <Modal>
    <Form /> <!-- 这可以工作，因为插槽内容在 Parent 的作用域中编译 -->
  </Modal>
</template>
```

```vue
<!-- Modal.vue -->
<script setup>
// Modal 不需要导入 Form，因为插槽内容
// 是在父组件的作用域中编译的，而不是 Modal 的作用域
</script>

<template>
  <div class="modal">
    <slot /> <!-- Form 组件在这里可以工作，因为它是父组件的插槽内容 -->
  </div>
</template>
```

### 场景 3：动态组件
```vue
<!-- Container.vue -->
<script setup>
import TabA from './TabA.vue'
import TabB from './TabB.vue'
import { ref, shallowRef } from 'vue'

// 使用动态组件时，所有可能的组件都必须导入
const currentTab = shallowRef(TabA)
</script>

<template>
  <component :is="currentTab" />
</template>
```

## 为什么要这样设计？

本地注册提供：
1. **显式依赖** - 你可以看到每个组件确切使用了什么
2. **Tree-shaking** - 未使用的组件会从包中移除
3. **清晰的作用域** - 没有魔法或隐式行为

## 参考

- [Vue.js 组件注册 - 本地注册](https://vuejs.org/guide/components/registration.html#local-registration)
