---
title: 组件数据流最佳实践
impact: HIGH
impactDescription: 组件之间清晰的数据流防止状态 bug、陈旧的 UI 和脆弱的耦合
type: best-practice
tags: [vue3, props, emits, v-model, provide-inject, data-flow, typescript]
---

# 组件数据流最佳实践

**影响级别：高** - Vue 组件在数据流明确时保持可靠：props 向下、events 向上、`v-model` 处理双向绑定，provide/inject 支持跨树依赖。模糊这些边界会导致陈旧状态、隐藏耦合和难以调试的 UI。

Vue.js 中数据流的主要原则是**Props 向下 / Events 向上**。这是最可维护的默认值，单向流具有良好的可扩展性。

## 任务清单

- 将 props 视为只读输入
- 使用 props/emit 进行组件通信；将 refs 保留用于命令式操作
- 当需要用于命令式 API 的 refs 时，使用模板 refs 类型化它们
- 发出事件而不是直接变更父组件状态
- 在现代 Vue（3.4+）中使用 `defineModel` 实现 v-model
- 在子组件中谨慎处理 v-model 修饰符
- 使用 symbols 作为 provide/inject 键以避免 props 钻取（超过约 3 层）
- 将变更保留在 provider 中或暴露显式操作
- 在 TypeScript 项目中，优先使用基于类型的 `defineProps`、`defineEmits` 和 `InjectionKey`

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

## 需要命令式访问时类型化组件 refs

默认优先使用 props/emits。当父组件必须调用暴露的子方法时，显式类型化 ref，并使用 `defineExpose` 从子组件仅暴露预期的 API。

**错误：**
```vue
<script setup lang="ts">
import { ref, onMounted } from 'vue'
import DialogPanel from './DialogPanel.vue'

const panelRef = ref(null)

onMounted(() => {
  panelRef.value.open()
})
</script>

<template>
  <DialogPanel ref="panelRef" />
</template>
```

**正确：**
```vue
<!-- DialogPanel.vue -->
<script setup lang="ts">
function open() {}

defineExpose({ open })
</script>
```

```vue
<!-- Parent.vue -->
<script setup lang="ts">
import { onMounted, useTemplateRef } from 'vue'
import DialogPanel from './DialogPanel.vue'

// Vue 3.5+ 使用 useTemplateRef
const panelRef = useTemplateRef('panelRef')

// Vue 3.5 之前使用手动类型化和 ref
// const panelRef = ref<InstanceType<typeof DialogPanel> | null>(null)

onMounted(() => {
  panelRef.value?.open()
})
</script>

<template>
  <DialogPanel ref="panelRef" />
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

## `v-model`：可预测的双向绑定

默认使用 `defineModel` 进行组件绑定，并在 input 上发出更新。仅在 Vue < 3.4 时使用 `modelValue` + `update:modelValue` 模式。

**错误：**
```vue
<script setup>
const props = defineProps({ value: String })
</script>

<template>
  <input :value="props.value" @input="$emit('input', $event.target.value)" />
</template>
```

**正确（Vue 3.4+）：**
```vue
<script setup>
const model = defineModel({ type: String })
</script>

<template>
  <input v-model="model" />
</template>
```

**正确（Vue < 3.4）：**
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

如果需要在更改后立即获取更新后的值，在父组件中使用 input 事件值或 `nextTick`。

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

## 为公共组件 API 使用 TypeScript 契约

在 TypeScript 项目中，直接使用 `defineProps`、`defineEmits` 和 `InjectionKey` 类型化组件边界，使无效负载和不匹配的注入在编译时失败。

**错误：**
```vue
<script setup lang="ts">
import { inject } from 'vue'

const props = defineProps({
  userId: String
})

const emit = defineEmits(['save'])
const settings = inject('settings')

// 负载形状此处不检查
emit('save', 123)

// 键基于字符串且非类型安全
settings?.theme = 'dark'
</script>
```

**正确：**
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
