---
title: 为非原始类型的 Inject 默认值使用工厂函数
impact: MEDIUM
impactDescription: 使用对象字面量作为默认值会在所有消费组件中创建共享引用
type: gotcha
tags: [vue3, provide-inject, composition-api, memory, shared-state]
---

# 为非原始类型的 Inject 默认值使用工厂函数

**影响等级：中等** - 当为 `inject()` 提供默认值时，使用对象字面量会创建单个共享引用。所有使用该默认值的组件将共享同一个对象，导致意外的状态共享和 bug。

## 任务清单

- [ ] 在 inject 中始终为对象/数组默认值使用工厂函数
- [ ] 传递 `true` 作为第三个参数以启用组合式 API 中的工厂模式
- [ ] 在 Options API 中使用带有工厂函数的对象语法
- [ ] 只对原始值（字符串、数字、布尔值）使用字面默认值

## 问题：共享默认引用

**错误 - 对象字面量创建共享引用：**
```vue
<script setup>
import { inject } from 'vue'

// 错误：所有没有提供者的组件共享这个相同的对象
const config = inject('config', { debug: false, apiUrl: '' })

// 如果一个组件这样做：
config.debug = true

// 所有其他使用这个默认值的组件现在都有 debug: true！
</script>
```

**正确 - 工厂函数创建唯一实例：**
```vue
<script setup>
import { inject } from 'vue'

// 正确：每个组件获得自己的对象
// 第三个参数 `true` 表示第二个参数是工厂函数
const config = inject('config', () => ({ debug: false, apiUrl: '' }), true)
</script>
```

## API 解释

`inject()` 函数有多种签名：

```ts
// 简单默认值（对原始值可以）
inject(key, defaultValue)

// 对象的工厂函数（非原始类型需要）
inject(key, factoryFunction, true)
```

第三个参数 `true` 告诉 Vue 第二个参数是一个工厂函数，而不是默认值本身。

## 示例

### 原始值默认值（不需要工厂）

```vue
<script setup>
import { inject } from 'vue'

// 原始值没有工厂是安全的
const count = inject('count', 0)
const name = inject('name', '访客')
const enabled = inject('enabled', false)
</script>
```

### 对象默认值（需要工厂）

```vue
<script setup>
import { inject } from 'vue'

// 对象必须使用工厂
const user = inject('user', () => ({
  id: null,
  name: '匿名',
  preferences: {}
}), true)

const settings = inject('settings', () => ({
  theme: 'light',
  language: 'en',
  notifications: true
}), true)
</script>
```

### 数组默认值（需要工厂）

```vue
<script setup>
import { inject } from 'vue'

// 数组必须使用工厂
const items = inject('items', () => [], true)
const permissions = inject('permissions', () => ['read'], true)
</script>
```

### 类实例默认值（需要工厂）

```vue
<script setup>
import { inject } from 'vue'
import { Logger } from '@/utils/logger'

// 类实例必须使用工厂
const logger = inject('logger', () => new Logger({ level: 'warn' }), true)
</script>
```

## Options API 语法

在 Options API 中，使用带有 `default` 工厂函数的对象语法：

```js
export default {
  inject: {
    // 原始值 - 可以使用字面量
    theme: {
      from: 'theme',
      default: 'light'
    },

    // 对象 - 必须使用工厂
    config: {
      from: 'config',
      default: () => ({ debug: false })
    },

    // 数组 - 必须使用工厂
    permissions: {
      from: 'permissions',
      default: () => []
    }
  }
}
```

## 现实示例：表单上下文

```vue
<!-- FormProvider.vue -->
<script setup>
import { provide, reactive } from 'vue'

const formContext = reactive({
  values: {},
  errors: {},
  touched: {},
  isSubmitting: false
})

provide('formContext', formContext)
</script>

<!-- FormField.vue（可能在 FormProvider 外部使用） -->
<script setup>
import { inject } from 'vue'

// 安全的默认值，不会被共享
const formContext = inject('formContext', () => ({
  values: {},
  errors: {},
  touched: {},
  isSubmitting: false,
  // 标记为独立模式
  isStandalone: true
}), true)

// 组件在 FormProvider 内部和外部都能工作
</script>
```

## TypeScript：类型化工厂默认值

```ts
import { inject } from 'vue'
import type { InjectionKey } from 'vue'

interface Config {
  apiUrl: string
  debug: boolean
  features: string[]
}

const ConfigKey: InjectionKey<Config> = Symbol('config')

// TypeScript 理解工厂返回类型
const config = inject(ConfigKey, () => ({
  apiUrl: 'https://api.example.com',
  debug: false,
  features: []
}), true)
```

## 测试中的常见错误

这个坑经常出现在在没有提供者的组件测试中：

```ts
// test.spec.ts
import { mount } from '@vue/test-utils'
import MyComponent from './MyComponent.vue'

// 没有提供者，所有测试实例共享错误的默认值
it('test 1', () => {
  const wrapper = mount(MyComponent)
  wrapper.vm.config.debug = true // 污染其他测试！
})

it('test 2', () => {
  const wrapper = mount(MyComponent)
  // 可能失败，因为 debug 仍然是 test 1 中的 true
})
```

**修复：在组件中使用工厂函数，或在测试中提供：**

```ts
it('test with provider', () => {
  const wrapper = mount(MyComponent, {
    global: {
      provide: {
        config: { debug: false, apiUrl: '' }
      }
    }
  })
})
```

## 参考

- [Vue.js inject() API 参考](https://vuejs.org/api/composition-api-dependency-injection.html#inject)
- [Vue.js Provide/Inject 指南](https://vuejs.org/guide/components/provide-inject.html)
