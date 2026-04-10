---
title: 在调用 mount() 之前配置 Vue 应用
impact: HIGH
impactDescription: mount() 之后的应用配置被静默忽略，导致缺失的插件和处理器
type: capability
tags: [vue3, createApp, mount, configuration, setup]
---

# 在调用 mount() 之前配置 Vue 应用

**影响级别：高** - 在调用 `.mount()` 之后应用的任何应用配置都会被静默忽略。这包括错误处理器、全局组件、指令和插件，导致神秘的缺失功能。

`.mount()` 方法应该始终在所有应用配置和资产注册完成后调用。这是一个关键的排序要求，违反时不会产生错误，但会导致功能静默失败。

## 任务清单

- [ ] 在 mount() 之前注册所有插件（router、store 等）
- [ ] 在 mount() 之前配置错误处理器
- [ ] 在 mount() 之前注册全局组件和指令
- [ ] 在 mount() 之前设置所有 `app.config` 属性
- [ ] 在应用初始化中作为最后一步调用 `.mount()`

**错误代码：**
```javascript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

const app = createApp(App)

// 错误：先挂载，然后配置
app.mount('#app')

// 这些被静默忽略 - 应用已经挂载了！
app.use(router)
app.config.errorHandler = (err) => {
  console.error('Global error:', err)
}
app.component('GlobalButton', GlobalButton)
```

**正确代码：**
```javascript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import { createPinia } from 'pinia'
import GlobalButton from './components/GlobalButton.vue'

const app = createApp(App)

// 首先配置一切
app.use(router)
app.use(createPinia())

// 设置错误处理
app.config.errorHandler = (err, instance, info) => {
  console.error('Global error:', err)
  console.log('Component:', instance)
  console.log('Error info:', info)
}

// 注册全局组件
app.component('GlobalButton', GlobalButton)

// 最后挂载 - 在所有配置完成后
app.mount('#app')
```

## 常见错误：与 Mount 链接

```javascript
// 错误：在配置中间链接 mount
createApp(App)
  .use(router)
  .mount('#app')  // 这行之后的所有内容都有问题
  .use(pinia)     // 这甚至不工作 - mount 返回组件实例！

// 正确：要么在 mount 前完成链接，要么使用中间变量
createApp(App)
  .use(router)
  .use(pinia)
  .component('GlobalButton', GlobalButton)
  .mount('#app')  // 最后挂载
```

## 参考资料
- [Vue.js - 创建 Vue 应用](https://vuejs.org/guide/essentials/application.html)
- [Vue.js 应用 API](https://vuejs.org/api/application.html)
