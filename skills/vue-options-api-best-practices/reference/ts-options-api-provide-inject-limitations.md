---
title: Provide/Inject 在选项式 API 中的类型推断受限
impact: MEDIUM
impactDescription: 选项式 API 中注入的属性不会自动类型化，需要手动类型断言或类型增强
type: gotcha
tags: [vue3, typescript, options-api, provide-inject, type-safety]
---

# Provide/Inject 在选项式 API 中的类型推断受限

**影响级别：中等** - 当使用选项式 API 和 TypeScript 的 `provide/inject` 时，注入的属性不会被自动类型化。TypeScript 会显示属性在组件上不存在的错误，即使它在运行时工作。

## 任务清单

- [ ] 注意选项式 API 注入的类型支持有限
- [ ] 使用类型增强为注入的值添加类型
- [ ] 考虑为注入的值使用类型化计算属性包装器

## 问题说明

```typescript
// Provider 组件（父组件）
import { defineComponent } from 'vue'

export default defineComponent({
  provide() {
    return {
      theme: 'dark',
      user: { id: 1, name: 'John' }
    }
  }
})
```

```typescript
// Consumer 组件（子组件）- 选项式 API
import { defineComponent } from 'vue'

export default defineComponent({
  inject: ['theme', 'user'],

  mounted() {
    // TypeScript 错误：属性 'theme' 在此类型上不存在...
    console.log(this.theme)

    // TypeScript 错误：属性 'user' 在此类型上不存在...
    console.log(this.user.name)
  }
})
```

## 解决方案 1：类型增强

增强组件类型以包含注入的属性：

```typescript
// types/injections.d.ts
import 'vue'

declare module 'vue' {
  interface ComponentCustomProperties {
    theme: 'light' | 'dark'
    user: { id: number; name: string }
  }
}

export {}
```

```typescript
// Consumer 组件 - 现在有类型
import { defineComponent } from 'vue'

export default defineComponent({
  inject: ['theme', 'user'],

  mounted() {
    // 现在可以工作 - 从 ComponentCustomProperties 类型化
    console.log(this.theme)  // 'light' | 'dark'
    console.log(this.user.name)  // string
  }
})
```

**注意**：这会全局为**所有**组件添加类型，而不仅仅是注入这些值的组件。

## 解决方案 2：类型化计算属性包装器

使用对象语法和计算属性包装器来保证类型安全：

```typescript
import { defineComponent } from 'vue'

interface User {
  id: number
  name: string
}

export default defineComponent({
  inject: {
    theme: {
      from: 'theme',
      default: 'light'
    },
    user: {
      from: 'user',
      default: () => ({ id: 0, name: 'Guest' })
    }
  },

  computed: {
    // 通过计算包装器类型化
    typedTheme(): 'light' | 'dark' {
      return this.theme as 'light' | 'dark'
    },
    typedUser(): User {
      return this.user as User
    }
  },

  mounted() {
    console.log(this.typedTheme)
    console.log(this.typedUser.name)
  }
})
```

## 为什么会出现这种情况

选项式 API `inject` 数组语法 `inject: ['theme']` 不为 TypeScript 提供类型信息。Vue 在运行时知道注入，但 TypeScript 的静态分析无法跨组件追踪 provide/inject 关系。

## 参考资料

- [Vue.js Provide/Inject](https://vuejs.org/guide/components/provide-inject.html)
- [GitHub Issue: 为选项式 API provide/inject 添加类型推断](https://github.com/vuejs/core/issues/3031)
