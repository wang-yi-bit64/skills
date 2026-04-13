---
name: vue-jsx-best-practices
description: Vue 2.7 中的 JSX 语法（例如 class 与 className、JSX 插件配置）。
version: 2.0.0
license: MIT
author: github.com/vuejs-ai
---

Vue 2.7 JSX 最佳实践以及与 React JSX 的差异。

## ⚠️ Vue 2.7 JSX 差异

- Vue 2 使用 `class` 而非 React 的 `className`
- 事件使用 `on-click` 或 `onClick` 格式
- 指令使用 `v-show`、`v-if` 等或 JSX 对象形式
- 插槽使用 `slot` 属性或 scopedSlots

### JSX
- 将 React JSX 代码迁移到 Vue 或遇到属性类型错误 → 参见 [render-function-jsx-vue-vs-react](reference/render-function-jsx-vue-vs-react.md)
