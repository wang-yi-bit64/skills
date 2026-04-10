---
title: 启用严格模式以获得正确的选项式 API TypeScript 支持
impact: HIGH
impactDescription: 没有严格模式，选项式 API 组件中的 'this' 被类型化为 'any'，失去所有类型安全
type: gotcha
tags: [typescript, options-api, tsconfig, this-typing, configuration]
---

# 启用严格模式以获得正确的选项式 API TypeScript 支持

**影响级别：高** - 如果在 tsconfig.json 中没有 `strict: true`（或至少 `noImplicitThis: true`），选项式 API 组件中 `this` 上下文被类型化为 `any`。这会静默禁用组件实例上所有属性访问的类型检查。

## 任务清单

- [ ] 在 tsconfig.json 中启用 `strict: true`（推荐）
- [ ] 或至少启用 `noImplicitThis: true`
- [ ] 用 `defineComponent()` 包装组件以获得正确推断
- [ ] 验证访问不存在的属性时出现类型错误

## 问题说明

TypeScript 默认行为没有严格模式允许隐式 `any` 类型，这违背了将 TypeScript 与 Vue 选项式 API 结合使用的目的。

**没有严格模式的 tsconfig.json：**
```json
{
  "compilerOptions": {
    "target": "ES2020"
    // 没有严格模式 - 这是危险的
  }
}
```

**隐藏类型错误的组件：**
```typescript
import { defineComponent } from 'vue'

export default defineComponent({
  data() {
    return {
      count: 0,
      message: 'Hello'
    }
  },
  methods: {
    increment() {
      // 没有严格模式，这些错误是无声的：
      this.cont++          // 拼写错误：应该是 'count'
      this.nonExistent     // 属性不存在
      this.message.toFixed() // 字符串调用了错误的方法
    }
  }
})
```

所有上述错误在没有严格模式的情况下都能成功编译，因为 `this` 隐式为 `any`。

## 正确配置

**推荐的 tsconfig.json：**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "preserve",
    "isolatedModules": true
  }
}
```

**选项式 API 类型安全的最低要求：**
```json
{
  "compilerOptions": {
    "noImplicitThis": true
  }
}
```

## 严格模式启用的功能

`strict` 标志是启用多个类型检查选项的简写：

| 选项 | 效果 |
|--------|--------|
| `noImplicitThis` | 对隐式 `any` 类型的 `this` 报错 |
| `noImplicitAny` | 对隐式 `any` 类型的表达式报错 |
| `strictNullChecks` | null 和 undefined 是不同的类型 |
| `strictFunctionTypes` | 更严格的函数参数检查 |
| `strictPropertyInitialization` | 类属性必须初始化 |
| `strictBindCallApply` | 更严格的 bind、call、apply 类型 |
| `alwaysStrict` | 在输出中发出 "use strict" |

## 正确类型化的组件

```typescript
import { defineComponent } from 'vue'

export default defineComponent({
  data() {
    return {
      count: 0,
      message: 'Hello'
    }
  },
  computed: {
    doubleCount(): number {
      return this.count * 2  // 'this.count' 类型化为 number
    }
  },
  methods: {
    increment() {
      this.count++           // 类型安全：count 是 number
      // this.cont++         // 错误：属性 'cont' 不存在
    },
    greet(name: string) {
      return `${this.message}, ${name}!`  // 类型安全
    }
  }
})
```

## 启用严格模式后的常见错误

### 错误：属性 'xxx' 不存在

```typescript
// 之前：无声工作
this.unknownProp

// 之后：TypeScript 错误
// Property 'unknownProp' does not exist on type 'ComponentPublicInstance<...>'
```

通过将属性添加到 `data()` 或正确声明来修复。

### 错误：对象可能是 'undefined'

```typescript
methods: {
  getFirst() {
    const items = this.items
    // 错误：对象可能是 'undefined'
    return items[0].name
  }
}
```

使用正确的空检查修复：
```typescript
methods: {
  getFirst() {
    return this.items?.[0]?.name
  }
}
```

## 重要：需要 defineComponent

即使有严格模式，你也必须使用 `defineComponent()` 来启用正确的类型推断：

```typescript
// 错误 - 'this' 没有类型推断
export default {
  data() {
    return { count: 0 }
  },
  methods: {
    increment() {
      this.count++  // 'this' 即使有严格模式也是 any！
    }
  }
}

// 正确 - 完整类型推断
import { defineComponent } from 'vue'

export default defineComponent({
  data() {
    return { count: 0 }
  },
  methods: {
    increment() {
      this.count++  // 'this.count' 正确类型化为 number
    }
  }
})
```

## 参考资料

- [Vue.js TypeScript 概述 - tsconfig.json](https://vuejs.org/guide/typescript/overview.html#configuring-tsconfig-json)
- [Vue.js TypeScript 与选项式 API](https://vuejs.org/guide/typescript/options-api.html)
- [TypeScript 严格模式](https://www.typescriptlang.org/tsconfig#strict)
