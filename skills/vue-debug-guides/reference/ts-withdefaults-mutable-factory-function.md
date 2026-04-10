---
title: 将可变默认值包装在工厂函数中
impact: HIGH
impactDescription: 没有工厂函数，所有组件实例共享相同的可变引用，导致交叉污染 bug
type: gotcha
tags: [vue3, typescript, props, withDefaults, mutable-types]
---

# 将可变默认值包装在工厂函数中

**影响级别: HIGH** - 当使用基于类型的 props 声明的 `withDefaults()` 时，可变类型（数组和对象）的默认值必须包装在工厂函数中。否则，所有组件实例共享相同的引用，导致在一个实例中修改 prop 会影响所有其他实例的 bug。

## 任务清单

- [ ] 始终将数组默认值包装在工厂函数中：`() => []`
- [ ] 始终将对象默认值包装在工厂函数中：`() => ({})`
- [ ] 原始类型（string、number、boolean）不需要工厂函数
- [ ] 检查现有组件是否有此模式

## 问题：共享可变引用

**错误 - 实例间共享引用：**
```vue
<script setup lang="ts">
interface Props {
  items?: string[]
  config?: { theme: string }
}

const props = withDefaults(defineProps<Props>(), {
  items: ['default'],           // 错误！所有实例共享此数组
  config: { theme: 'light' }   // 错误！所有实例共享此对象
})
</script>
```

当你有多个此组件的实例时：
```vue
<template>
  <!-- 两个实例共享同一个 items 数组！ -->
  <MyComponent ref="comp1" />
  <MyComponent ref="comp2" />
</template>

<script setup>
// 如果 comp1 修改其 items，comp2 的 items 也会改变！
comp1.value.items.push('new item')  // comp2 现在也有 'new item'
</script>
```

## 解决方案：工厂函数

**正确 - 每个组件实例唯一：**
```vue
<script setup lang="ts">
interface Props {
  items?: string[]
  config?: { theme: string }
  nested?: { data: { values: number[] } }
}

const props = withDefaults(defineProps<Props>(), {
  items: () => ['default'],                      // 工厂函数！
  config: () => ({ theme: 'light' }),           // 工厂函数！
  nested: () => ({ data: { values: [] } })      // 工厂函数！
})
</script>
```

## 何时需要工厂函数

| 类型 | 需要工厂函数 | 示例默认值 |
|------|-------------|------------|
| `string` | 否 | `'hello'` |
| `number` | 否 | `42` |
| `boolean` | 否 | `false` |
| `string[]` | **是** | `() => []` |
| `number[]` | **是** | `() => [1, 2, 3]` |
| `object` | **是** | `() => ({})` |
| `Map` | **是** | `() => new Map()` |
| `Set` | **是** | `() => new Set()` |
| `Date` | **是** | `() => new Date()` |

## 完整示例

```vue
<script setup lang="ts">
interface User {
  id: string
  name: string
}

interface Props {
  // 原始类型 - 不需要工厂函数
  title?: string
  count?: number
  disabled?: boolean

  // 可变类型 - 需要工厂函数
  items?: string[]
  users?: User[]
  metadata?: Record<string, unknown>
  selectedIds?: Set<string>
}

const props = withDefaults(defineProps<Props>(), {
  // 原始类型
  title: 'Default Title',
  count: 0,
  disabled: false,

  // 可变类型使用工厂函数
  items: () => [],
  users: () => [],
  metadata: () => ({}),
  selectedIds: () => new Set()
})
</script>
```

## Vue 3.5+ 响应式 Props 解构

Vue 3.5 引入了响应式 props 解构，它会自动处理这个问题：

```vue
<script setup lang="ts">
interface Props {
  items?: string[]
  config?: { theme: string }
}

// Vue 3.5+ - 默认值无需显式工厂函数即可正确工作
const {
  items = ['default'],        // 每个实例获得自己的数组
  config = { theme: 'light' } // 每个实例获得自己的对象
} = defineProps<Props>()
</script>
```

注意：在底层，Vue 3.5 为你处理了实例隔离。

## 常见 Bug 模式

此 bug 经常出现在列表/表格组件中：

```vue
<!-- ListItem.vue - 有 Bug -->
<script setup lang="ts">
interface Props {
  selectedRows?: number[]
}

// 所有 ListItem 共享相同的 selectedRows 数组！
const props = withDefaults(defineProps<Props>(), {
  selectedRows: []  // Bug: 缺少工厂函数
})
</script>
```

用户报告："在一个表格中选择一行会在所有表格中选择它！"

**修复：**
```typescript
const props = withDefaults(defineProps<Props>(), {
  selectedRows: () => []  // 现在每个实例都有自己的数组
})
```

## 参考资料
- [Vue.js TypeScript 与组合式 API - 默认 Props](https://vuejs.org/guide/typescript/composition-api.html#props-default-values)
- [Vue RFC - 响应式 Props 解构](https://github.com/vuejs/rfcs/discussions/502)
