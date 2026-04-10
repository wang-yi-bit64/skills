---
title: 插件的正确 TypeScript 类型增强
impact: MEDIUM
impactDescription: 类型增强文件必须包含至少一个顶级的 import 或 export 语句才能被当作模块处理
type: best-practice
tags: [vue3, typescript, plugins, type-augmentation, globalProperties]
---

# 插件的正确 TypeScript 类型增强

## 规则

创建添加全局属性的 Vue 插件时，你必须正确增强 TypeScript 类型。增强文件必须包含至少一个顶级的 `import` 或 `export` 语句才能被当作模块。

## 为什么这很重要

1. **没有模块语法，类型会被覆盖**：如果你的增强文件不是模块，它将覆盖 Vue 的类型而不是扩充它们，破坏整个应用的类型检查。

2. **类型安全**：正确的增强为插件提供的属性启用自动完成和类型检查。

3. **IDE 支持**：开发者为 `this.$translate` 等全局属性获得正确的 IntelliSense。

4. **错误预防**：在编译时捕获拼写错误和错误用法，而不是运行时。

## 关键规则：需要模块语法

```typescript
// 错误 - 这会覆盖 Vue 类型而不是扩充！
// types/vue.d.ts
declare module 'vue' {
  interface ComponentCustomProperties {
    $translate: (key: string) => string
  }
}

// 正确 - export {} 使这成为模块，所以它扩充类型
// types/vue.d.ts
export {}  // 这行是关键的！

declare module 'vue' {
  interface ComponentCustomProperties {
    $translate: (key: string) => string
  }
}
```

## 完整的插件类型增强示例

```typescript
// plugins/i18n.ts
import type { App, InjectionKey } from 'vue'

export interface I18nOptions {
  locale: string
  messages: Record<string, Record<string, string>>
}

export interface I18nInstance {
  translate: (key: string) => string
  locale: string
}

export const i18nInjectionKey: InjectionKey<I18nInstance> = Symbol('i18n')

export function createI18n(options: I18nOptions) {
  const i18n: I18nInstance = {
    translate(key: string) {
      return options.messages[options.locale]?.[key] ?? key
    },
    locale: options.locale
  }

  return {
    install(app: App) {
      // 用于组合式 API
      app.provide(i18nInjectionKey, i18n)

      // 用于 Options API / 模板
      app.config.globalProperties.$t = i18n.translate
      app.config.globalProperties.$i18n = i18n
    }
  }
}

// types/i18n.d.ts（或在同一文件中，在 export 之后）
export {}

declare module 'vue' {
  interface ComponentCustomProperties {
    $t: (key: string) => string
    $i18n: I18nInstance
  }
}
```

## 替代方案：扩充 @vue/runtime-core

有些插件扩充 `@vue/runtime-core` 而不是 `vue`：

```typescript
// types/global.d.ts
export {}

declare module '@vue/runtime-core' {
  interface ComponentCustomProperties {
    $myPlugin: MyPluginInstance
  }
}
```

两种方法都可行，但在应用代码中 `'vue'` 更常见。

## 确保 tsconfig.json 包含声明文件

```json
{
  "compilerOptions": {
    // ...
  },
  "include": [
    "src/**/*.ts",
    "src/**/*.vue",
    "types/**/*.d.ts"  // 包含你的声明文件
  ]
}
```

## 对于库作者：package.json 的 Types 字段

如果将插件作为包发布：

```json
{
  "name": "my-vue-plugin",
  "types": "./dist/types/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/types/index.d.ts",
      "import": "./dist/index.mjs"
    }
  }
}
```

## 常见错误和解决方案

### 错误：属性 '$xyz' 在类型上不存在

1. 检查你的 `.d.ts` 文件是否有 `export {}` 或 import 语句
2. 验证文件被包含在 `tsconfig.json` 中
3. 重启 TypeScript 语言服务器（VS Code：Cmd+Shift+P > "Restart TS Server"）

### 错误：在某些组件中类型工作但在其他组件中不工作

这通常发生在使用 Vetur 而不是 Volar 时。如果你在用 Vue 3，切换到 Volar（Vue - Official 扩展）。

### 错误：在 Options API 中但在组合式 API 中不工作

`this` 上的全局属性需要正确扩充 `ComponentCustomProperties`。组合式 API 使用 `inject()`，后者类型单独定义。

## 参考

- [Vue.js TypeScript 与 Options API](https://vuejs.org/guide/typescript/options-api.html)
- [TypeScript 模块扩充](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#module-augmentation)
- [Vue.js 插件文档](https://vuejs.org/guide/reusability/plugins.html)
