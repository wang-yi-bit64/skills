---
name: vue-best-practices
description: 必须用于 Vue.js 任务。支持 Vue 2.7 组合式 API 配合 `@vue/composition-api` 插件或原生 Vue 2.7 Composition API。涵盖 Vue 2.7、SSR、Vetur。在任何 Vue 2.x、.vue 文件工作中加载。除非项目明确要求选项式 API，否则优先使用组合式 API。
license: MIT
metadata:
  author: github.com/vuejs-ai
  version: "2.0.0"
compatibility: Vue 2.7+（需要 @vue/composition-api 插件或 Vue 2.7 原生支持）
---

# Vue 2.7 最佳实践工作流

将此技能用作指令集。按顺序遵循工作流，除非用户明确要求不同的顺序。

## ⚠️ Vue 2.7 兼容性说明

Vue 2.7 是 Vue 2.x 的最后一个次要版本，包含从 Vue 3 移植的组合式 API。使用时请注意：

- **Composition API：** Vue 2.7 原生支持组合式 API，无需额外插件
- **`<script setup>`：** Vue 2.7 支持 `<script setup>` 语法
- **限制：** Vue 2.7 不支持某些 Vue 3 特性：
  - `Teleport` → 使用 `portal-vue` 库
  - `Suspense` → 不可用，使用异步组件 + loading 状态
  - `defineModel()` → 使用 `modelValue` + `update:modelValue` 模式
  - `useTemplateRef()` → 使用传统 `ref` 方式
  - 多根节点组件 → Vue 2 必须有单一根节点

## 核心原则
- **保持状态可预测：** 一个数据源，其他一切由此派生。
- **使数据流明确：** 大多数情况下 Props 向下，Events 向上。
- **偏好小型、聚焦的组件：** 更易于测试、复用和维护。
- **避免不必要的重渲染：** 明智地使用计算属性和侦听器。
- **可读性很重要：** 编写清晰、自文档化的代码。

## 1) 编码前确认架构（必需）

- 默认技术栈：Vue 2.7 + 组合式 API + `<script setup>`（或 `setup()` 选项）。
- 如果项目明确使用选项式 API，加载 `vue-options-api-best-practices` 技能（如果可用）。
- 如果项目明确使用 JSX，加载 `vue-jsx-best-practices` 技能（如果可用）。

### 1.1 必读核心参考（必需）

- 在实现任何 Vue 任务之前，确保阅读并应用这些核心参考：
  - `references/reactivity.md`
  - `references/sfc.md`
  - `references/component-data-flow.md`
  - `references/composables.md`
- 在整个任务期间将这些参考保持在活跃工作上下文中，而不仅仅在出现特定问题时。

### 1.2 编码前规划组件边界（必需）

在实现任何非简单功能之前，创建简要的组件映射。

- 用一句话定义每个组件的单一职责。
- 默认将入口/根组件和路由级视图组件保持为组合层面。
- 将功能 UI 和功能逻辑移出入口/根/视图组件，除非任务有意为之是一个小型单文件演示。
- 在映射中为每个子组件定义 props/emits 契约。
- 当添加多个组件时，偏好功能文件夹布局（`components/<feature>/...`、`composables/use<Feature>.ts`）。

## 2) 应用 Vue 基础要点（必需）

这些是必备的基础知识。使用已在 `1.1` 节加载的核心参考，在每个 Vue 任务中应用所有要点。

### 响应式

- 来自 `1.1` 的必读参考：[reactivity](references/reactivity.md)
- 保持源状态最小化（`ref`/`reactive`），尽可能用 `computed` 派生一切。
- 如需副作用，使用侦听器。
- 避免在模板中重复计算昂贵逻辑。

### SFC 结构和模板安全

- 来自 `1.1` 的必读参考：[sfc](references/sfc.md)
- SFC 各部分保持此顺序：`<script>` → `<template>` → `<style>`。
- 保持 SFC 职责聚焦；拆分大型组件。
- 保持模板声明式；将分支/派生移到 script 中。
- 应用 Vue 模板安全规则（`v-html`、列表渲染、条件渲染选择）。

### 保持组件聚焦

当组件有**多个明确职责**时（例如数据编排 + UI，或多个独立 UI 部分），拆分组件。

- 偏好**更小的组件 + 组合式函数**，而非一个"巨型组件"
- 将 **UI 部分**移入子组件（props 进，events 出）。
- 将 **状态/副作用**移入组合式函数（`useXxx()`）。

应用客观拆分触发条件。如果满足**任一**条件，拆分组件：

- 它同时拥有编排/状态和多个部分的大量展示性标记。
- 它有 3 个以上不同的 UI 部分（例如：表单、过滤器、列表、页脚/状态）。
- 模板块被重复或可以复用（项目行、卡片、列表条目）。

入口/根和路由视图规则：

- 保持入口/根和路由视图组件精简：应用外壳/布局、提供者连接和功能组合。
- 当功能包含独立部分时，不要在入口/根/视图组件中放置完整的功能实现。
- 对于 CRUD/列表功能（待办、表格、目录、收件箱），至少拆分为：
  - 功能容器组件
  - 输入/表单组件
  - 列表（和/或条目）组件
  - 页脚/操作或过滤器/状态组件
- 仅在非常小的一次性演示中允许单文件实现；如果选择此方式，明确说明为何无需拆分。

### 组件数据流

- 来自 `1.1` 的必读参考：[component-data-flow](references/component-data-flow.md)
- 使用 props 向下、events 向上作为主要模型。
- 仅在真正的双向组件契约时使用 `v-model`。
- 仅在深层树依赖或共享上下文时使用 provide/inject。
- 使用 `defineProps`、`defineEmits` 和 `InjectionKey` 保持契约明确和类型化。

### 组合式函数

- 来自 `1.1` 的必读参考：[composables](references/composables.md)
- 当逻辑被复用、有状态或副作用较重时，提取到组合式函数中。
- 保持组合式函数 API 小巧、类型化和可预测。
- 将功能逻辑与展示组件分离。

## 3) 仅在需求需要时考虑可选功能

### 3.1 标准可选功能

不要默认添加。仅在需求存在时加载匹配的参考。

- 插槽：父组件需要控制子组件内容/布局 -> [component-slots](references/component-slots.md)
- 透传属性：包装器/基础组件必须安全转发属性/事件 -> [component-fallthrough-attrs](references/component-fallthrough-attrs.md)
- 内置组件 `<KeepAlive>` 用于有状态视图缓存 -> [component-keep-alive](references/component-keep-alive.md)
- ~~内置组件 `<Teleport>` 用于覆盖层/传送~~ -> Vue 2.7 不支持，使用 `portal-vue` 库
- ~~内置组件 `<Suspense>` 用于异步子树回退边界~~ -> Vue 2.7 不支持，使用异步组件 + loading 状态
- 动画相关功能：选择与所需运动行为匹配的最简方案。
  - 内置组件 `<Transition>` 用于进入/离开效果 -> [transition](references/component-transition.md)
  - 内置组件 `<TransitionGroup>` 用于动画列表变更 -> [transition-group](references/component-transition-group.md)
  - 基于类的动画用于非进入/离开效果 -> [animation-class-based-technique](references/animation-class-based-technique.md)
  - 状态驱动动画用于用户输入驱动的动画 -> [animation-state-driven-technique](references/animation-state-driven-technique.md)

### 3.2 较少使用的可选功能

仅在有明显的产品或技术需求时使用。

- 指令：行为是 DOM 特定的且不适合作为组合式函数/组件 -> [directives](references/directives.md)
- 异步组件：重型/很少使用的 UI 应懒加载 -> [component-async](references/component-async.md)
- 渲染函数仅在模板无法表达需求时 -> [render-functions](references/render-functions.md)
- 插件当行为必须全局安装时 -> [plugins](references/plugins.md)
- 状态管理模式：跨功能边界的应用全局共享状态 -> [state-management](references/state-management.md)

## 4) 行为正确后进行性能优化

性能优化是功能完成后的步骤。在核心行为实现和验证之前不要优化。

- 大列表渲染瓶颈 -> [perf-virtualize-large-lists](references/perf-virtualize-large-lists.md)
- 静态子树不必要的重渲染 -> [perf-v-once-v-memo-directives](references/perf-v-once-v-memo-directives.md)
- 热列表路径中的过度抽象 -> [perf-avoid-component-abstraction-in-lists](references/perf-avoid-component-abstraction-in-lists.md)
- 昂贵的更新触发过于频繁 -> [updated-hook-performance](references/updated-hook-performance.md)

## 5) Vue 2.7 特定限制

- **单根节点要求：** Vue 2.x 组件必须有单一根节点
  - **错误：** `<template><div>A</div><div>B</div></template>`
  - **正确：** `<template><div><div>A</div><div>B</div></div></template>`
- **v-for 与 v-if 优先级：** Vue 2 中 v-for 优先级高于 v-if（Vue 3 相反）
- **响应式数组索引：** Vue 2 不能通过索引直接设置数组元素，需使用 `Vue.set()` 或 `splice()`
- **响应式属性添加：** Vue 2 不能动态添加根级响应式属性，需使用 `Vue.set()`

## 6) 完成前最终自检

- 核心行为正常且符合需求。
- 所有必读参考已阅读并应用。
- 响应式模型最小且可预测。
- SFC 结构和模板规则已遵循。
- 组件聚焦且结构良好，需要时进行了拆分。
- 入口/根和路由视图组件保持为组合层面，除非有明确的小演示例外。
- 组件拆分决策明确且有理有据（职责边界清晰）。
- 数据流契约明确且类型化。
- 组合式函数在复用/复杂性需要时使用。
- 如适用，状态/副作用已移入组合式函数。
- 可选功能仅在需求需要时使用。
- 性能变更仅在功能完成后应用。
