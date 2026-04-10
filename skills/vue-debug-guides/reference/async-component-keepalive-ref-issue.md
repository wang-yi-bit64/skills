# 异步组件与 keep-alive 的 Ref 问题

## 规则

当一起使用 `<keep-alive>`、`<component>` 和 `defineAsyncComponent` 时，要注意模板 ref 在组件停用后重新激活时可能会变为 undefined。

## 为什么这很重要

这是一个已知的 Vue 问题，其中 ref 绑定在首次激活时正常工作，但在后续激活时变为 undefined。当尝试通过 ref 访问组件方法或属性时，这可能导致运行时错误。

## 问题场景

```vue
<script setup>
import { ref, defineAsyncComponent } from 'vue'

const AsyncWidget = defineAsyncComponent(() =>
  import('./Widget.vue')
)

const currentComponent = ref(AsyncWidget)
const widgetRef = ref(null)

function callWidgetMethod() {
  // 在组件重新激活后可能是 undefined！
  widgetRef.value?.doSomething()
}
</script>

<template>
  <keep-alive>
    <component :is="currentComponent" ref="widgetRef" />
  </keep-alive>
</template>
```

## 解决方案

### 选项 1：使用 onActivated 重新建立 ref 访问

```vue
<script setup>
import { ref, defineAsyncComponent, onActivated, nextTick } from 'vue'

const AsyncWidget = defineAsyncComponent(() =>
  import('./Widget.vue')
)

const currentComponent = ref(AsyncWidget)
const widgetRef = ref(null)

// 使用等待 ref 可用的计算属性或方法
async function callWidgetMethod() {
  await nextTick()
  if (widgetRef.value) {
    widgetRef.value.doSomething()
  }
}
</script>
```

### 选项 2：避免混合所有三种模式

如果可能，使用以下替代方案之一：

```vue
<!-- 选项 A：不要将 keep-alive 与异步组件一起使用 -->
<template>
  <component :is="currentComponent" ref="widgetRef" />
</template>

<!-- 选项 B：使用静态组件与 keep-alive -->
<script setup>
import Widget from './Widget.vue'  // 普通导入
</script>
<template>
  <keep-alive>
    <component :is="Widget" ref="widgetRef" />
  </keep-alive>
</template>
```

### 选项 3：使用 provide/inject 而不是 refs

```vue
<!-- Parent.vue -->
<script setup>
import { provide, ref } from 'vue'

const sharedState = ref({ /* shared data */ })
provide('widgetState', sharedState)
</script>

<!-- Widget.vue (异步组件) -->
<script setup>
import { inject } from 'vue'
const widgetState = inject('widgetState')
</script>
```

## 关键点

1. 这是结合 `<keep-alive>`、`<component :is>` 和 `defineAsyncComponent` 时的已知问题
2. Refs 可能在组件停用/重新激活后变为 undefined
3. 访问 refs 时使用 `nextTick` 和空检查
4. 考虑使用 provide/inject 等替代模式进行跨组件通信
5. 使用此组合时彻底测试

## 参考资料

- [Vue.js GitHub 讨论 #11334](https://github.com/orgs/vuejs/discussions/11334)
- [Vue.js 异步组件文档](https://vuejs.org/guide/components/async)
