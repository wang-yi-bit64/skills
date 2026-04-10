---
title: 谨慎使用插件中的全局属性
impact: MEDIUM
impactDescription: 过度使用全局属性会导致命名冲突和调试困难
type: best-practice
tags: [vue3, plugins, globalProperties, architecture, patterns]
---

# 谨慎使用插件中的全局属性

## 规则

在 Vue 插件中使用 `app.config.globalProperties` 时，要谨慎使用并遵循清晰的命名约定。过度使用全局属性会导致混淆、命名冲突和调试困难。

## 为什么这很重要

1. **隐式依赖**：全局属性使组件依赖不可见，使代码更难理解和维护。

2. **命名冲突**：多个插件可能尝试使用相同的属性名（例如 `$http`、`$api`），导致静默覆盖。

3. **调试困难**：出现问题时，追溯哪个插件提供了全局属性是困难的。

4. **IDE 限制**：全局属性如果没有仔细配置，可能没有正确的自动完成或类型检查。

5. **测试复杂性**：全局状态在单元测试中更难模拟和隔离。

## 错误示例

```typescript
// 来自各种插件的太多全局属性
app.config.globalProperties.$http = axios
app.config.globalProperties.$api = apiClient
app.config.globalProperties.$auth = authService
app.config.globalProperties.$translate = i18n.translate
app.config.globalProperties.$format = formatters
app.config.globalProperties.$utils = utilities
app.config.globalProperties.$config = appConfig
app.config.globalProperties.$logger = logger

// 在组件中 - 这些都从哪里来的？
export default {
  mounted() {
    this.$logger.info('已挂载')
    const data = await this.$http.get(this.$config.apiUrl)
    this.$api.process(this.$utils.transform(data))
  }
}
```

## 正确示例

```typescript
// 使用 provide/inject 来提供大部分功能
export default {
  install(app, options) {
    // 通过注入提供服务
    app.provide('api', apiClient)
    app.provide('auth', authService)
    app.provide('i18n', i18n)

    // 只为真正全局的模板辅助函数保留 globalProperties
    // 这些在应用中广泛使用
    app.config.globalProperties.$t = i18n.translate  // 常见约定
  }
}

// 在组件中 - 显式依赖
<script setup>
import { inject } from 'vue'

const api = inject('api')
const auth = inject('auth')
</script>

<template>
  <!-- $t 对于常见的仅模板用法是可以接受的 -->
  <h1>{{ $t('welcome') }}</h1>
</template>
```

## 命名约定

如果你确实使用 globalProperties：

1. **使用 `$` 前缀**：这是 Vue 约定，可以避免与组件 data/methods 冲突
2. **为你的库使用唯一前缀**：例如，第三方插件使用 `$myLib_translate`
3. **记录所有全局属性**：保留每个插件提供的中央注册表

```typescript
// 良好：有命名空间以避免冲突
app.config.globalProperties.$myPlugin = {
  translate: (key) => /* ... */,
  format: (value) => /* ... */
}

// 用法
{{ $myPlugin.translate('key') }}
```

## 审计全局属性

你可以检查所有全局属性以进行调试：

```typescript
console.log(app.config.globalProperties)
```

## 何时可以使用全局属性

1. **非常频繁使用的仅模板工具**（如翻译用的 `$t`）
2. **从 Vue 2 迁移时的遗留代码**
3. **需要 Options API 兼容性的库**（但也最好提供 inject）

## 参考

- [Vue.js 插件文档](https://vuejs.org/guide/reusability/plugins.html)
- [Vue.js 全局属性](https://vuejs.org/api/application.html#app-config-globalproperties)
