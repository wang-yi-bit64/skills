---
title: Vue JSX 使用 HTML 属性而非 React 约定
impact: MEDIUM
impactDescription: 在 Vue JSX 中使用 className 或 htmlFor 会导致 TypeScript 错误和代码风格不一致
type: gotcha
tags: [vue3, jsx, tsx, render-function]
---

# Vue JSX 使用 HTML 属性而非 React 约定

**影响级别：中等** - Vue 的 JSX 转换器使用标准 HTML 属性名（`class`、`for`），而不是 React 的 JavaScript 友好名称（`className`、`htmlFor`）。通过适当的 TypeScript 配置，使用 React 约定（如 `className` 或 `htmlFor`）会产生 TypeScript 错误，这有助于尽早发现这些不一致。需要注意 Vue 的运行时比较宽松，实际上会正确转换这些属性，但使用 HTML 属性是与 Vue 模板保持一致并确保类型安全的推荐做法。

在 Vue 中编写 JSX 时，应使用与普通 HTML 模板相同的属性名。这是与 React JSX 的根本区别，因为在 React JSX 中 `class` 和 `for` 是保留的 JavaScript 关键字。

## 任务清单

- [ ] 在 Vue JSX 中使用 `class` 而非 `className`
- [ ] 在 Vue JSX 中使用 `for` 而非 `htmlFor`
- [ ] 使用带 `on` 前缀的标准 HTML 事件名（onClick、onInput）
- [ ] 将 React 组件迁移到 Vue 时，更新所有属性名
- [ ] 为 Vue JSX 类型推断正确配置 TypeScript

**错误示例（React 风格）：**
```jsx
// 避免：React 约定在 Vue JSX 中会导致 TypeScript 错误
//（Vue 运行时很宽松并会转换这些，但类型不允许）
export default {
  setup() {
    return () => (
      <div className="container">
        <label htmlFor="email">Email:</label>
        <input id="email" className="input-field" />
      </div>
    )
  }
}
```

```tsx
// 避免：TypeScript 会拒绝 Vue JSX 类型中的 className/htmlFor
const Button = () => (
  <button
    className="btn btn-primary"  // TS 错误：属性 'className' 不存在
    htmlFor="form"               // TS 错误：属性 'htmlFor' 不存在
  >
    Submit
  </button>
)
```

**正确示例（Vue 风格）：**
```jsx
// 正确：使用标准 HTML 属性
export default {
  setup() {
    return () => (
      <div class="container">
        <label for="email">Email:</label>
        <input id="email" class="input-field" />
      </div>
    )
  }
}
```

```tsx
// 正确：Vue TSX 使用 HTML 属性
const Button = () => (
  <button
    class="btn btn-primary"
  >
    Submit
  </button>
)
```

## Vue JSX 的 TypeScript 配置

要为 Vue JSX/TSX 启用正确的类型推断和 IntelliSense，请在 `tsconfig.json` 中进行配置：

```json
{
  "compilerOptions": {
    "jsx": "preserve",
    "jsxImportSource": "vue"
  }
}
```

从 Vue 3.4 开始，Vue 不再隐式注册全局 JSX 命名空间，因此 `jsxImportSource` 是必需的，用于 TypeScript 使用 Vue 的 JSX 类型定义。

## Vite 配置

对于 Vite 项目，请确保在 `vite.config.ts` 中配置了 JSX 插件：

```typescript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import vueJsx from '@vitejs/plugin-vue-jsx'

export default defineConfig({
  plugins: [vue(), vueJsx()]
})
```

## 其他属性差异

| React JSX | Vue JSX | HTML |
|-----------|---------|------|
| className | class | class |
| htmlFor | for | for |
| onChange | onInput（用于实时更新） | oninput |
| tabIndex | tabindex | tabindex |
| readOnly | readonly | readonly |

## Vue JSX 中的事件处理

```jsx
// Vue JSX 事件处理
export default {
  setup() {
    const handleClick = () => console.log('clicked')
    const handleInput = (e) => console.log(e.target.value)

    return () => (
      <div>
        <button onClick={handleClick}>Click</button>
        <input onInput={handleInput} />

        {/* 通过辅助函数使用事件修饰符 */}
        <div onClick={withModifiers(handleClick, ['self'])}>
          Only triggers on self
        </div>
      </div>
    )
  }
}
```

## 参考资料
- [Vue.js JSX 和 TSX](https://vuejs.org/guide/extras/render-function.html#jsx-tsx)
