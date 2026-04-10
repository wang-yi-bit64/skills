---
title: DOM 内模板解析注意事项
impact: HIGH
impactDescription: 浏览器在 Vue 编译之前进行 HTML 解析，导致大小写敏感性、自闭合标签和元素嵌套问题
type: gotcha
tags: [vue3, templates, in-dom, html-parsing, kebab-case, self-closing-tags]
---

# DOM 内模板解析注意事项

**影响等级：高** - 当直接在 DOM 中编写 Vue 模板（非 `.vue` 文件）时，浏览器的原生 HTML 解析器在 Vue 看到模板之前就处理了模板。这会导致三个关键问题：大小写敏感性、自闭合标签失败和元素放置限制。

这些问题不适用于单文件组件（SFC）或字符串模板，因为 Vue 的编译器直接处理解析。

## 任务清单

- [ ] 在 DOM 内模板中使用 kebab-case 作为组件名
- [ ] 在 DOM 内模板中使用 kebab-case 作为 prop 名
- [ ] 在 DOM 内模板中使用显式闭合标签（非自闭合）
- [ ] 在受限元素内使用 `is="vue:component-name"` 作为组件
- [ ] 优先使用 SFC 以避免所有 DOM 解析问题

## 问题 1：大小写不敏感

HTML 不区分大小写。浏览器在 Vue 看到之前会将所有内容转换为小写。

**错误示例（DOM 内模板）：**
```html
<!-- 浏览器转换为：<blogpost posttitle="hello"> -->
<BlogPost postTitle="hello" @updatePost="onUpdate"></BlogPost>
```

**正确示例（DOM 内模板）：**
```html
<!-- 所有内容都使用 kebab-case -->
<blog-post post-title="hello" @update-post="onUpdate"></blog-post>
```

**在 SFC 中，PascalCase 可以正常工作：**
```vue
<!-- BlogPost.vue - 推荐使用 PascalCase -->
<template>
  <BlogPost postTitle="hello" @updatePost="onUpdate" />
</template>
```

## 问题 2：自闭合标签失败

HTML 只允许 void 元素（`<input>`、`<img>` 等）使用自闭合语法。对于所有其他元素，浏览器期望有闭合标签。

**错误示例（DOM 内模板）：**
```html
<!-- 浏览器认为标签从未闭合，破坏嵌套 -->
<my-component />
<another-component />
```

**正确示例（DOM 内模板）：**
```html
<!-- 需要显式闭合标签 -->
<my-component></my-component>
<another-component></another-component>
```

**在 SFC 中，自闭合可以正常工作：**
```vue
<template>
  <MyComponent />
  <AnotherComponent />
</template>
```

## 问题 3：元素放置限制

某些 HTML 元素对有效子元素有严格规则。无效元素在浏览器看到模板之前就被提升出去了。

**受限的父元素：**
- `<ul>`、`<ol>` - 只允许 `<li>`
- `<table>` - 只允许 `<thead>`、`<tbody>`、`<tfoot>`、`<tr>`、`<caption>`、`<colgroup>`
- `<tr>` - 只允许 `<td>`、`<th>`
- `<select>` - 只允许 `<option>`、`<optgroup>`

**错误示例（DOM 内模板）：**
```html
<!-- 浏览器将 blog-post-row 提升到 table 外部 -->
<table>
  <blog-post-row v-for="post in posts" :post="post"></blog-post-row>
</table>

<!-- 渲染为： -->
<blog-post-row></blog-post-row>
<blog-post-row></blog-post-row>
<table></table>
```

**正确示例（DOM 内模板）：**
```html
<!-- 在有效的原生元素上使用 is="vue:component-name" -->
<table>
  <tr is="vue:blog-post-row" v-for="post in posts" :key="post.id" :post="post"></tr>
</table>
```

```html
<ul>
  <li is="vue:todo-item" v-for="todo in todos" :key="todo.id" :todo="todo"></li>
</ul>
```

**重要提示：** 必须使用 `vue:` 前缀！没有它，`is` 会被视为原生自定义内置元素属性。

```html
<!-- 错误：缺少 vue: 前缀 -->
<tr is="blog-post-row"></tr>

<!-- 正确：带有 vue: 前缀 -->
<tr is="vue:blog-post-row"></tr>
```

## 何时适用？

| 模板类型 | 受影响？ | 示例 |
:|-----------|-----------|---------|
| 单文件组件 (`.vue`) | 否 | `<template>` 部分 |
| 字符串模板 | 否 | `template: '<div>...</div>'` |
| DOM 内模板 | **是** | `<div id="app">...</div>` |
| `<script type="text/x-template">` | **是** | 浏览器解析脚本内容 |

## 最佳实践：使用 SFC

最简单的解决方案是使用单文件组件（`.vue` 文件），它完全避免了 DOM 解析问题：

```vue
<!-- MyComponent.vue - 避免所有问题 -->
<script setup>
import BlogPost from './BlogPost.vue'
</script>

<template>
  <BlogPost postTitle="hello" @updatePost="onUpdate" />

  <table>
    <BlogPostRow v-for="post in posts" :key="post.id" :post="post" />
  </table>
</template>
```

## 参考

- [Vue.js - DOM 内模板解析注意事项](https://vuejs.org/guide/essentials/component-basics.html#in-dom-template-parsing-caveats)
