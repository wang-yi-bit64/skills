---
name: vue-options-api-best-practices
description: "Vue 2.7 选项式 API 风格（data()、methods、this 上下文）。每个参考仅展示选项式 API 的解决方案。"
version: 2.0.0
license: MIT
author: github.com/vuejs-ai
---

Vue 2.7 选项式 API 最佳实践、TypeScript 集成和常见陷阱。

## ⚠️ Vue 2.7 注意事项

- Vue 2.7 同时支持选项式 API 和组合式 API
- `this` 上下文在箭头函数中会丢失
- 使用 `Vue.set()` / `this.$set()` 处理响应式限制

### TypeScript
- 需要为组件属性启用 TypeScript 类型推断 → 参见 [ts-options-api-use-definecomponent](reference/ts-options-api-use-definecomponent.md)
- 为选项式 API this 上下文启用类型安全 → 参见 [ts-strict-mode-options-api](reference/ts-strict-mode-options-api.md)
- 在旧版 TypeScript 中使用 prop 验证器 → 参见 [ts-options-api-arrow-functions-validators](reference/ts-options-api-arrow-functions-validators.md)
- 事件处理参数需要适当的类型安全 → 参见 [ts-options-api-type-event-handlers](reference/ts-options-api-type-event-handlers.md)
- 需要使用接口为对象或数组 props 定义类型 → 参见 [ts-options-api-proptype-complex-types](reference/ts-options-api-proptype-complex-types.md)
- 注入的属性完全缺少 TypeScript 类型 → 参见 [ts-options-api-provide-inject-limitations](reference/ts-options-api-provide-inject-limitations.md)
- 复杂计算属性缺少清晰的类型文档 → 参见 [ts-options-api-computed-return-types](reference/ts-options-api-computed-return-types.md)

### 方法与生命周期
- 方法未绑定到组件实例上下文 → 参见 [no-arrow-functions-in-methods](reference/no-arrow-functions-in-methods.md)
- 生命周期钩子失去对组件数据的访问 → 参见 [no-arrow-functions-in-lifecycle-hooks](reference/no-arrow-functions-in-lifecycle-hooks.md)
- 防抖函数在组件实例间共享状态 → 参见 [stateful-methods-lifecycle](reference/stateful-methods-lifecycle.md)
