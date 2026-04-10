---
title: v-show 不能用于 template 或 v-else
impact: MEDIUM
impactDescription: 在 template 上使用 v-show 会静默失效，元素始终被渲染
type: capability
tags: [vue3, conditional-rendering, v-show, template, limitations]
---

# v-show 不能用于 template 或 v-else

**影响程度：中等** - `v-show` 不能用于 `<template>` 元素，因为模板不会渲染到 DOM（所以没有东西可以应用 `display: none`）。此外，`v-show` 不支持 `v-else`。不正确使用这些会导致元素始终可见或 else 分支永远不会工作。

## 任务清单

- [ ] 永远不要在 `<template>` 元素上使用 v-show - 使用 v-if 代替
- [ ] 永远不要将 v-else 与 v-show 一起使用 - 使用取反条件的独立 v-show
- [ ] 记住 v-show 仅适用于实际 DOM 元素
- [ ] 如果需要频繁切换多个元素，包装在一个真实元素中（div、span）

**错误：**
```html
<!-- 错误：v-show 在 <template> 上 - 静默什么都不做 -->
<template>
  <template v-show="isVisible">
    <h1>标题</h1>
    <p>内容</p>
  </template>
  <!-- 这些元素将始终可见 -->
</template>
```

```html
<!-- 错误：v-show 配合 v-else - v-else 不被支持 -->
<template>
  <div v-show="isLoggedIn">欢迎！</div>
  <div v-else>请登录</div>  <!-- 这个 v-else 不起作用 -->
</template>
```

```html
<!-- 错误：混用 v-show 和 v-else 期望 -->
<template>
  <span v-show="status === 'success'">成功！</span>
  <span v-else-if="status === 'error'">错误</span>  <!-- 不支持 -->
</template>
```

**正确：**
```html
<!-- 正确：对多个元素在 <template> 上使用 v-if -->
<template>
  <template v-if="isVisible">
    <h1>标题</h1>
    <p>内容</p>
  </template>
</template>
```

```html
<!-- 正确：使用取反的 v-show 实现"else"行为 -->
<template>
  <div v-show="isLoggedIn">欢迎！</div>
  <div v-show="!isLoggedIn">请登录</div>
</template>
```

```html
<!-- 正确：如果需要 v-show 作用于多个元素，包装在真实元素中 -->
<template>
  <div v-show="isVisible">
    <h1>标题</h1>
    <p>内容</p>
  </div>
</template>
```

```html
<!-- 正确：当需要 else 分支时使用 v-if/v-else -->
<template>
  <div v-if="status === 'success'">成功！</div>
  <div v-else-if="status === 'error'">错误</div>
  <div v-else>加载中...</div>
</template>
```

```html
<!-- 正确：多个 v-show 条件 -->
<template>
  <span v-show="status === 'success'">成功！</span>
  <span v-show="status === 'error'">错误</span>
  <span v-show="status === 'loading'">加载中...</span>
</template>
```

## 为什么存在此限制

```javascript
// v-show 通过切换 CSS display 属性工作
// 这需要一个实际的 DOM 元素

// <template> 是一个虚拟元素 - 它不渲染到 DOM
// 它只是 Vue 渲染逻辑的包装器

// 编译后：
// <template v-if="show"><p>你好</p></template>
// 渲染为：<p>你好</p>（当 show 为 true 时）
// 模板本身消失

// v-show 需要一个真实元素来设置 display: none
// 由于 <template> 在 DOM 中不存在，v-show 没有东西可以操作
```

## 何时选择哪种

| 需求 | 使用 | 说明 |
|------|------|------|
| 用 CSS 切换多个元素 | 包装在真实元素中 + `v-show` | 需要额外 DOM 节点 |
| 无包装切换多个元素 | `<template v-if>` | 模板不产生 DOM 节点 |
| 需要 v-else 分支 | `v-if`/`v-else` | 支持条件链 |
| 频繁切换，单个元素 | `v-show` | 保留 DOM，仅切换样式 |
| 频繁切换，需要"else" | 两个取反条件的 `v-show` | 实现 else 效果 |

## 参考资料
- [Vue.js 条件渲染 - v-show](https://vuejs.org/guide/essentials/conditional.html#v-show)
