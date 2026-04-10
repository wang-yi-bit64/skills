---
title: defineModel 对象属性必须替换而不是修改
impact: HIGH
impactDescription: 通过 defineModel 修改对象属性不会发出 update 事件，破坏父级同步
type: gotcha
tags: [vue3, v-model, defineModel, objects, reactivity, two-way-binding]
---

# defineModel 对象属性必须替换而不是修改

**影响级别：高** - 当使用 `defineModel()` 处理对象或数组时，直接修改嵌套属性如 `model.value.prop = x` 不会发出 `update:modelValue` 事件。父组件永远不会收到更改通知，导致静默同步失败。

这发生是因为 Vue 只检测 `model.value` 引用本身何时变化，而不是对象内部属性何时就地修改。

## 任务清单

- [ ] 永远不要直接修改对象属性：`model.value.prop = x`
- [ ] 更新时始终创建新对象引用：`model.value = {...model.value, prop: x}`
- [ ] 对于数组，使用展开或 slice：`model.value = [...model.value, newItem]`
- [ ] 考虑使用 structuredClone 处理深度嵌套对象

**错误 - 修改但不发出事件：**
```vue
<script setup>
// 带对象 v-model 的子组件
const model = defineModel<{ name: string; age: number }>()

function updateName(newName: string) {
  // 错误：这在原地修改对象
  // 父级收到 NO update:modelValue 事件！
  model.value.name = newName
}

function addToList() {
  // 错误：Push 修改数组
  model.value.items.push('new item')  // 父级未收到通知
}
</script>
```

**正确 - 替换对象引用以触发事件：**
```vue
<script setup>
const model = defineModel<{ name: string; age: number }>()

function updateName(newName: string) {
  // 正确：创建新对象引用
  // 这触发 update:modelValue 事件到父级
  model.value = {
    ...model.value,
    name: newName
  }
}

function addToList() {
  // 正确：创建新数组引用
  model.value = {
    ...model.value,
    items: [...model.value.items, 'new item']
  }
}
</script>
```

## 深度嵌套需要完整路径替换

```vue
<script setup>
const model = defineModel<{
  user: {
    address: {
      city: string
    }
  }
}>()

// 错误：深度修改
model.value.user.address.city = 'New York'

// 正确：替换整个链
model.value = {
  ...model.value,
  user: {
    ...model.value.user,
    address: {
      ...model.value.user.address,
      city: 'New York'
    }
  }
}

// 替代方案：使用 structuredClone 处理复杂更新
function updateCity(city: string) {
  const updated = structuredClone(model.value)
  updated.user.address.city = city
  model.value = updated  // 新引用触发事件
}
</script>
```

## 展开运算符的竞态条件警告

当快速发生多次更新时，早期的更改可能丢失：

```vue
<script setup>
const model = defineModel<{ a: string; b: string }>()

// 注意：如果在同一 tick 调用可能存在竞态条件
function updateBothWrong() {
  model.value = { ...model.value, a: 'new-a' }  // 第一次更新
  model.value = { ...model.value, b: 'new-b' }  // 可能使用过时的 model.value！
}

// 正确：将更新批量为单个赋值
function updateBothCorrect() {
  model.value = {
    ...model.value,
    a: 'new-a',
    b: 'new-b'
  }
}
</script>
```

## 替代方案：VueUse 的 useVModel 与 Deep 选项

对于复杂对象，考虑 VueUse：

```vue
<script setup>
import { useVModel } from '@vueuse/core'

const props = defineProps<{ modelValue: { name: string } }>()
const emit = defineEmits(['update:modelValue'])

// 深度跟踪与被动更新
const model = useVModel(props, 'modelValue', emit, { deep: true, passive: true })

// 现在直接修改有效
model.value.name = 'New Name'  // 正确与父级同步
</script>
```

## 参考资料
- [Vue.js 组件 v-model](https://vuejs.org/guide/components/v-model.html)
- [GitHub 讨论：defineModel 与对象](https://github.com/orgs/vuejs/discussions/10538)
- [SIMPL Engineering: Vue defineModel 陷阱](https://engineering.simpl.de/post/vue_definemodel/)
