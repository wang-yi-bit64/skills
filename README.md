# vue2-skills

Vue 2.7 开发的 AI 代理技能。

> 🚧 **早期实验 / 社区项目**
>
> 本仓库是一个早期实验项目，旨在为 AI 代理创建专业技能以增强 Vue 2.7 开发体验。技能源自真实问题，但由于幻觉问题可能不够完善——请提供反馈。

## 安装

```bash
npx skills add wang-yi-bit64/skills#vue2-skills
```

## 使用方法

为获得最可靠的结果，请在提示词前加上 `use vue skill`：

```
Use vue skill, <你的提示词>
```

这会显式触发技能，确保 AI 遵循文档中的模式。如果不加前缀，技能触发可能不一致，取决于你的提示词与技能描述关键词的匹配程度。

## Vue 2.7 兼容性

本仓库针对 Vue 2.7 进行了适配，包含以下限制和差异：

### Vue 2.7 支持的特性
- ✅ 组合式 API（Composition API）
- ✅ `<script setup>` 语法
- ✅ `ref`、`reactive`、`computed`、`watch`、`watchEffect`
- ✅ 生命周期钩子：`onMounted`、`onUnmounted` 等
- ✅ `provide`/`inject`
- ✅ `toRefs`、`toRef`
- ✅ `readonly`
- ✅ `defineProps`、`defineEmits`、`defineExpose`

### Vue 2.7 不支持的 Vue 3 特性
- ❌ `Teleport` → 使用 `portal-vue` 库
- ❌ `Suspense` → 使用异步组件 + loading 状态
- ❌ `defineModel()` → 使用 `modelValue` + `update:modelValue` 模式
- ❌ `useTemplateRef()` → 使用传统 `ref` 方式
- ❌ 多根节点组件 → Vue 2 必须有单一根节点
- ❌ `shallowRef`/`shallowReactive` 对深层嵌套的完全响应式追踪

### Vue 2 响应式限制
- 无法检测对象属性的添加/删除 → 使用 `Vue.set()` / `this.$set()`
- 无法检测数组索引直接赋值 → 使用 `splice()` 或 `Vue.set()`
- 无法检测数组长度修改 → 使用 `splice()` 或重新赋值
- v-for 与 v-if 在同一元素上时，v-for 优先级更高（Vue 3 相反）

## 可用技能

| 技能 | 适用场景 | 描述 |
|-------|-------------|-------------|
| **vue-best-practices** | Vue 2.7 + 组合式 API + TypeScript | 最佳实践、常见陷阱、性能优化 |
| **vue-options-api-best-practices** | 选项式 API（`data()`、`methods`） | `this` 上下文、生命周期、选项式 API 与 TypeScript |
| **vue-jsx-best-practices** | 在 Vue 中使用 JSX | 与 React JSX 的语法差异 |
| **vue-debug-guides** | 调试 Vue 2.7 问题 | 运行时错误、警告、异步错误处理 |

## 与原仓库的差异

本仓库从 [vuejs-ai/skills](https://github.com/vuejs-ai/skills) fork 并适配为 Vue 2.7 版本：

### 移除的技能
- `vue-router-best-practices` → Vue Router 3 有不同的 API，建议参考 [Vue Router 3 文档](https://v3.router.vuejs.org/)
- `vue-pinia-best-practices` → Pinia 支持 Vue 2，但建议使用 [Vuex 3](https://v3.vuex.vuejs.org/) 或 [Pinia Vue 2 版本](https://pinia.vuejs.org/)
- `vue-testing-best-practices` → Vue Test Utils v1 有不同的 API
- `create-adaptable-composable` → Vue 2.7 不完全支持 `toValue()` 等 API

### 移除的参考文件
- `component-suspense.md` - Vue 2.7 不支持 Suspense
- `component-teleport.md` - Vue 2.7 不支持 Teleport

## 许可证

MIT
