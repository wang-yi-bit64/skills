---
title: 在插件中优先使用 provide/inject 而不是全局属性
impact: MEDIUM
impactDescription: 全局属性在 setup() 中不可用，且与 TypeScript 集成较差
type: best-practice
tags: [vue3, plugins, provide-inject, composition-api, typescript]
---

# 在插件中优先使用 provide/inject 而不是全局属性

## 规则

创建 Vue 插件时，优先使用 `app.provide()` 来使插件功能对组件可用，而不是将属性附加到 `app.config.globalProperties`。

## 为什么这很重要

1. **globalProperties 在 setup() 中不工作**：附加到 `globalProperties` 的属性只能通过 Options API 中的 `this` 访问。它们在组合式 API 的 `setup()` 函数中**不可用**。

2. **类型安全**：`provide/inject` 与 TypeScript 集成更好，需要更少的类型增强模板。

3. **可测试性**：与全局属性相比，注入的依赖在测试中更容易模拟。

4. **代码清晰度**：显式的 `inject()` 调用使依赖可见，而全局属性可能看起来是"魔术"。

5. **作用域**：`provide/inject` 遵循 Vue 的组件层次结构，使为应用的不同部分提供不同值更容易。

## 错误示例

```typescript
// plugins/i18n.ts
export default {
  install(app, options) {
    // 附加到 globalProperties - 只适用于 Options API
    app.config.globalProperties.$translate = (key: string) => {
      return key.split('.').reduce((o, i) => o?.[i], options)
    }
  }
}

// 在组件中 - 需要类型增强以支持 TypeScript
// 而且在 <script setup> 中不工作
export default {
  mounted() {
    console.log(this.$translate('greeting.hello'))
  }
}
```

## 正确示例

```typescript
// plugins/i18n.ts
import type { InjectionKey, App } from 'vue'

export interface I18nOptions {
  [key: string]: string | I18nOptions
}

export interface I18n {
  translate: (key: string) => string
  options: I18nOptions
}

export const i18nKey: InjectionKey<I18n> = Symbol('i18n')

export default {
  install(app: App, options: I18nOptions) {
    const translate = (key: string): string => {
      return key.split('.').reduce((o, i) => o?.[i], options) as string ?? key
    }

    // 使用 provide 以兼容组合式 API
    app.provide(i18nKey, { translate, options })
  }
}

// 在组件中 - 在 setup() 中工作且具有完整的类型安全
<script setup lang="ts">
import { inject } from 'vue'
import { i18nKey } from '@/plugins/i18n'

const i18n = inject(i18nKey)
console.log(i18n?.translate('greeting.hello'))
</script>
```

## 混合方法

如果你必须同时支持两个 API（例如为了向后兼容），同时提供两者：

```typescript
export default {
  install(app: App, options: I18nOptions) {
    const i18n = {
      translate: (key: string) => /* ... */
    }

    // 用于组合式 API
    app.provide(i18nKey, i18n)

    // 用于 Options API（谨慎使用）
    app.config.globalProperties.$i18n = i18n
  }
}
```

## TypeScript 类型增强（如果使用 globalProperties）

如果你必须使用 globalProperties，你需要适当的类型增强：

```typescript
// types/vue.d.ts
export {}

declare module 'vue' {
  interface ComponentCustomProperties {
    $translate: (key: string) => string
  }
}
```

**重要**：文件必须包含 `export {}` 或其他顶级 export/import。否则，增强将覆盖类型而不是扩充它们。

## 参考

- [Vue.js 插件文档](https://vuejs.org/guide/reusability/plugins.html)
- [Vue.js Provide/Inject](https://vuejs.org/guide/components/provide-inject.html)
- [TypeScript 与 Options API](https://vuejs.org/guide/typescript/options-api.html)
