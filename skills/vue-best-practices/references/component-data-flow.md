---
title: 组件数据流最佳实践
impact: HIGH
impactDescription: 组件之间清晰的数据流防止状态 bug、陈旧的 UI 和脆弱的耦合
type: best-practice
tags: [vue2, vue2.7, props, emits, v-model, provide-inject, data-flow]
---

# 组件数据流最佳实践

**影响级别：高** - Vue 组件在数据流明确时保持可靠：props 向下、events 向上、`v-model` 处理双向绑定，provide/inject 支持跨树依赖。模糊这些边界会导致陈旧状态、隐藏耦合和难以调试的 UI。

Vue.js 中数据流的主要原则是**Props 向下 / Events 向上**。这是最可维护的默认值，单向流具有良好的可扩展性。

## ⚠️ Vue 2.7 数据流差异

- **v-model：** Vue 2 默认使用 `value` prop 和 `input` 事件，Vue 2.7 可配置
- **defineModel：** 不支持，需手动实现 `modelValue` + `update:modelValue` 模式
- **defineExpose：** Vue 2.7 支持，但模板引用行为略有不同
- **多根节点：** Vue 2 不支持，组件必须有单一根节点

## 任务清单

- 将 props 视为只读输入
- 使用 props/emit 进行组件通信；将 refs 保留用于命令式操作
- 当需要用于命令式 API 的 refs 时，使用模板 refs
- 发出事件而不是直接变更父组件状态
- 在 Vue 2.7 中使用 `modelValue` + `update:modelValue` 实现 v-model
- 在子组件中谨慎处理 v-model 修饰符
- 使用 symbols 作为 provide/inject 键以避免 props 钻取（超过约 3 层）
- 将变更保留在 provider 中或暴露显式操作

## Props：单向数据向下

Props 是输入。不要在子组件中变更它们。

**错误：**
```vue
<script setup>
const props = defineProps({ count: Number })

function increment() {
  props.count++
}
</script>
```

**正确：**

如果状态需要更改，发出事件、使用 `v-model` 或创建本地副本。

## 优先使用 props/emit 而不是组件 refs

**错误：**
```vue
<script setup>
import { ref } from 'vue'
import UserForm from './UserForm.vue'

const formRef = ref(null)

function submitForm() {
  if (formRef.value.isValid) {
    formRef.value.submit()
  }
}
</script>

<template>
  <UserForm ref="formRef" />
  <button @click="submitForm">Submit</button>
</template>
```

**正确：**
```vue
<script setup>
import UserForm from './UserForm.vue'

function handleSubmit(formData) {
  api.submit(formData)
}
</script>

<template>
  <UserForm @submit="handleSubmit" />
</template>
```

## Vue 2.7 模板引用

```vue
<!-- Child.vue -->
<script setup>
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}

defineExpose({ increment })
</script>

<template>
  <div>{{ count }}</div>
</template>
```

```vue
<!-- Parent.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import Child from './Child.vue'

const childRef = ref(null)

onMounted(() => {
  childRef.value?.increment()
})
</script>

<template>
  <Child ref="childRef" />
</template>
```

## Emits：显式事件向上

组件事件不冒泡。如果父组件需要知道事件，必须显式重新发出它。

**错误：**
```vue
<!-- 父组件期望从孙组件接收 "saved"，但它不会冒泡 -->
<Child @saved="onSaved" />
```

**正确：**
```vue
<!-- Child.vue -->
<script setup>
const emit = defineEmits(['saved'])

function onGrandchildSaved(payload) {
  emit('saved', payload)
}
</script>

<template>
  <Grandchild @saved="onGrandchildSaved" />
</template>
```

**事件命名：** 在模板中使用 kebab-case，在脚本中使用 camelCase：
```vue
<script setup>
const emit = defineEmits(['updateUser'])
</script>

<template>
  <ProfileForm @update-user="emit('updateUser', $event)" />
</template>
```

## `v-model`：Vue 2.7 实现

Vue 2.7 不支持 `defineModel()`，需手动实现双向绑定。

**错误：**
```vue
<script setup>
const props = defineProps({ value: String })
</script>

<template>
  <input :value="props.value" @input="$emit('input', $event.target.value)" />
</template>
```

**正确（Vue 2.7 自定义 v-model）：**
```vue
<script setup>
const props = defineProps({ modelValue: String })
const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <input
    :value="props.modelValue"
    @input="emit('update:modelValue', $event.target.value)"
  />
</template>
```

**父组件使用：**
```vue
<template>
  <CustomInput v-model="text" />
</template>
```

## Vue 2 默认 v-model（向后兼容）

Vue 2 默认使用 `value` prop 和 `input` 事件：

```vue
<script setup>
const props = defineProps({ value: String })
const emit = defineEmits(['input'])
</script>

<template>
  <input
    :value="props.value"
    @input="emit('input', $event.target.value)"
  />
</template>
```

## Provide/Inject：共享上下文而不需要 Props 钻取

使用 provide/inject 进行跨树状态，但将变更集中到 provider 中并暴露显式操作。

**错误：**
```vue
// Provider.vue
provide('theme', reactive({ dark: false }))

// Consumer.vue
const theme = inject('theme')
// 从任何深度变更共享状态变得难以追踪
theme.dark = true
```

**正确：**
```vue
// Provider.vue
const theme = reactive({ dark: false })
const toggleTheme = () => { theme.dark = !theme.dark }

provide(themeKey, readonly(theme))
provide(themeActionsKey, { toggleTheme })

// Consumer.vue
const theme = inject(themeKey)
const { toggleTheme } = inject(themeActionsKey)
```

使用 symbols 作为键以避免大型应用中的冲突：
```ts
export const themeKey = Symbol('theme')
export const themeActionsKey = Symbol('theme-actions')
```

## Vue 2.7 的 TypeScript 支持

```vue
<script setup lang="ts">
import { inject, provide } from 'vue'
import type { InjectionKey } from 'vue'

interface Props {
  userId: string
}

interface Emits {
  save: [payload: { id: string; draft: boolean }]
}

interface Settings {
  theme: 'light' | 'dark'
}

const settingsKey: InjectionKey<Settings> = Symbol('settings')

const props = defineProps<Props>()
const emit = defineEmits<Emits>()

provide(settingsKey, { theme: 'light' })

const settings = inject(settingsKey)
if (settings) {
  emit('save', { id: props.userId, draft: false })
}
</script>
```
