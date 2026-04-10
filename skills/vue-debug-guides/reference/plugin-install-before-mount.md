---
title: 在挂载应用之前安装插件
impact: MEDIUM
impactDescription: 在应用挂载后安装插件可能导致响应性问题和缺失依赖
type: gotcha
tags: [vue3, plugins, createApp, lifecycle, install]
---

# 在挂载应用之前安装插件

## 规则

所有插件必须在使用 `app.use()` 调用 `app.mount()` **之前**安装。在应用挂载后安装插件可能导致响应性问题、缺失依赖和意外行为。

## 为什么这很重要

1. **隐藏依赖**：组件可能在它们依赖的插件可用之前渲染，导致运行时错误。

2. **响应性问题**：后期插件安装可能导致微妙的问题，即提供的值没有正确响应。

3. **初始化顺序**：许多插件（如 vue-router、pinia）需要在任何组件渲染之前设置状态。

4. **生态系统复杂性**：在挂载后添加插件可能导致 Vue 内部生态系统和 SSR 场景中的水合问题。

## 错误示例

```typescript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import i18nPlugin from './plugins/i18n'

const app = createApp(App)

// 先挂载 - 插件还没准备好！
app.mount('#app')

// 在挂载后安装 - 太晚了！
app.use(router)
app.use(i18nPlugin, { locale: 'en' })
```

## 正确示例

```typescript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import { createPinia } from 'pinia'
import i18nPlugin from './plugins/i18n'

const app = createApp(App)

// 在挂载之前安装所有插件
app.use(createPinia())
app.use(router)
app.use(i18nPlugin, { locale: 'en' })

// 最后挂载
app.mount('#app')
```

## 插件安装顺序

当插件相互依赖时，`app.use()` 的顺序可能很重要：

```typescript
const app = createApp(App)

// 1. 状态管理优先（其他插件可能需要它）
app.use(createPinia())

// 2. 路由（可能依赖状态）
app.use(router)

// 3. 其他插件（可能依赖路由或状态）
app.use(authPlugin)
app.use(i18nPlugin, { locale: 'en' })

// 4. 最后挂载
app.mount('#app')
```

## 异步插件安装

如果你需要在挂载前执行异步操作：

```typescript
import { createApp } from 'vue'
import App from './App.vue'
import { loadPlugins } from './plugins'

async function bootstrap() {
  const app = createApp(App)

  // 等待异步插件设置
  const i18nPlugin = await loadI18nMessages()

  // 安装所有插件
  app.use(i18nPlugin)

  // 在一切就绪后挂载
  app.mount('#app')
}

bootstrap()
```

## 重复安装保护

Vue 的 `app.use()` 自动阻止重复插件安装：

```typescript
app.use(myPlugin)
app.use(myPlugin) // 第二次调用被忽略 - 不会双重安装

// 这在 Vue 内部处理，提供了安全网
```

## 后期插件安装的常见症状

- `inject()` 意外返回 `undefined`
- 路由导航守卫不触发
- Store 状态不是响应式的
- 关于未定义全局属性的模板错误
- SSR 中的水合不匹配

## 参考

- [Vue.js 插件文档](https://vuejs.org/guide/reusability/plugins.html)
- [Vue.js 应用 API](https://vuejs.org/api/application.html)
- [Vue 3 迁移指南 - 全局 API](https://v3-migration.vuejs.org/breaking-changes/global-api.html)
