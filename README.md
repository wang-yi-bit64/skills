# vue-skills

Vue 3 开发的 AI 代理技能。

> 🚧 **早期实验 / 社区项目**
>
> 本仓库是一个早期实验项目，旨在为 AI 代理创建专业技能以增强 Vue 3 开发体验。技能源自真实问题，但由于幻觉问题可能不够完善——请提供反馈。如果有价值，我计划提议将此项目移交给 Vue 组织，以造福更广泛的社区。

## 安装

```bash
npx skills add vuejs-ai/skills
```

### Claude Code 市场

Claude Code 用户的替代安装方式：

```bash
# 添加市场
/plugin marketplace add vuejs-ai/skills

# 一次性安装所有技能
/plugin install vue-skills-bundle@vue-skills

# 安装单个技能
/plugin install vue-best-practices@vue-skills

# 安装多个技能
/plugin install vue-best-practices@vue-skills vue-router-best-practices@vue-skills
```

## 使用方法

为获得最可靠的结果，请在提示词前加上 `use vue skill`：

```
Use vue skill, <你的提示词>
```

这会显式触发技能，确保 AI 遵循文档中的模式。如果不加前缀，技能触发可能不一致，取决于你的提示词与技能描述关键词的匹配程度。

## 可用技能

| 技能 | 适用场景 | 描述 |
|-------|-------------|-------------|
| **vue-best-practices** | Vue 3 + 组合式 API + TypeScript | 最佳实践、常见陷阱、SSR 指南、性能优化 |
| **vue-options-api-best-practices** | 选项式 API（`data()`、`methods`） | `this` 上下文、生命周期、选项式 API 与 TypeScript |
| **vue-router-best-practices** | Vue Router 4 | 导航守卫、路由参数、路由-组件生命周期 |
| **vue-pinia-best-practices** | 使用 Pinia 进行状态管理 | Store 设置、响应式、状态模式 |
| **vue-testing-best-practices** | 编写组件或 E2E 测试 | Vitest、Vue Test Utils、Playwright |
| **vue-jsx-best-practices** | 在 Vue 中使用 JSX | 与 React JSX 的语法差异 |
| **vue-debug-guides** | 调试 Vue 3 问题 | 运行时错误、警告、异步错误处理、水合问题 |
| **create-adaptable-composable** | 创建可复用的组合式函数 | `MaybeRef`/`MaybeRefOrGetter` 输入模式 |

## 示例

### vue-best-practices

#### 演示 - Todo 应用

提示词

```
create a todo app
```

🔎 查看演示[完整输出](https://github.com/vuejs-ai/skills/tree/dev/demo/todo-app)。

#### 使用技能后的变化

- 更具可读性的[代码](https://github.com/vuejs-ai/skills/tree/dev/demo/todo-app/with-skills/App.vue)
- [组件](https://github.com/vuejs-ai/skills/tree/dev/demo/todo-app/with-skills/components)拆分
- 状态移入组合式函数（[useTodos.ts](https://github.com/vuejs-ai/skills/tree/dev/demo/todo-app/with-skills/composables/useTodos.ts)）
- 对原始类型的响应式数据使用 `shallowRef`（参见[响应式](skills/vue-best-practices/references/reactivity.md)参考）

### create-adaptable-composable

源自 [`serkodev/vue-skills`](https://github.com/serkodev/vue-skills/tree/main) 的 `create-agnostic-composable`

#### 演示 - useHidden

提示词

```
create a reusable composable for controlling hidden for a element
```

🔎 查看演示[完整输出](https://github.com/vuejs-ai/skills/tree/dev/demo/hidden-composable)。

#### 使用技能后的变化

- 使用 `MaybeRef` 和 `MaybeRefOrGetter` 作为输入参数，提供响应式灵活性。

```ts
export interface UseHiddenOptions {
  hidden?: MaybeRef<boolean>
  initialHidden?: MaybeRefOrGetter<boolean>
  syncAria?: boolean
}

export function useHidden(
  target?: MaybeRefOrGetter<HTMLElement | null | undefined>,
  options: UseHiddenOptions = {},
)
```

## 方法论

### 技能类型

技能分为两类：

- **能力型**：没有该技能 AI *无法*解决问题。这些技能针对版本特定问题、未记录的行为、最新功能或 AI 训练数据之外的边缘情况。

- **效率型**：没有该技能 AI *可以*解决问题但不够好。这些技能提供最优模式、最佳实践和一致的方法，提升解决方案质量。

### 验证流程

每条技能规则通过自动化评估进行验证：

1. **基线**：未安装技能时运行
2. **带技能**：安装技能后运行

只有当规则使模型能够解决没有它就无法解决的问题时，才会保留该规则。

| 基线 | 带技能 | 操作 |
|----------|------------|--------|
| 失败 | 通过 | 保留 |
| 通过 | 通过 | 考虑移除 |

## 贡献

开发在 `dev` 分支上进行。`main` 分支仅用于已发布的技能。

1. 从 `dev` 创建功能分支
2. 向 `dev` 提交 PR
3. 审批后，更改合并到 `dev`
4. 维护者准备好发布时，通过 GitHub Action 将 `dev` 同步到 `main`

## 相关项目

- [antfu/skills](https://github.com/antfu/skills) - Anthony Fu 策划的 Vue/Vite/Nuxt 代理技能合集
- [vueuse/vueuse-skills](https://github.com/vueuse/vueuse-skills) - VueUse 开发的代理技能
- [onmax/nuxt-skills](https://github.com/onmax/nuxt-skills) - Nuxt 开发的代理技能

## 许可证

MIT
