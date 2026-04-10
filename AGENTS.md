# Vue Skills 开发指南

## 分支策略

> **重要：切勿在 `main` 分支上开发！**
>
> - `main` 是**发布分支** — 仅包含已发布的技能
> - `dev` 是**开发分支** — 所有工作在此进行
> - 使用 "Sync to Main" GitHub Action 将 `dev` 的变更发布到 `main`

| 分支 | 用途 | 直接提交 |
|--------|---------|----------------|
| `main` | 发布（`npx skills add vuejs-ai/skills`） | 禁止 |
| `dev` | 开发、测试、实验 | 仅通过 PR |

## 开发工作流

完成任何任务后，运行：

```bash
pnpm typecheck
```

确保提交前 TypeScript 类型正确。

## 技能范围

| 技能 | 范围 |
|-------|-------|
| **vue-best-practices** | Vue 3 组合式 API、`<script setup lang="ts">`、TypeScript、SSR。包括模板无法满足需求时使用的渲染函数。 |
| **vue-options-api-best-practices** | Vue 3 选项式 API 风格（`data()`、`methods`、`this` 上下文）。每条规则仅展示选项式 API 的解决方案。 |
| **vue-jsx-best-practices** | Vue 中的 JSX 语法（例如 `class` 与 `className`、JSX 插件配置）。 |
| **vue-testing-best-practices** | 使用 Vitest、Vue Test Utils 和 Playwright 进行 E2E 测试。 |
| **vue-router-best-practices** | Vue Router 4 模式、导航守卫、路由参数和路由-组件生命周期交互。 |
| **vue-pinia-best-practices** | Pinia Store、状态管理模式、Store 设置和 Store 响应式。 |
| **vue-debug-guides** | 调试和排查 Vue 3 问题：运行时错误、警告、异步错误处理、SSR 水合问题。 |
| **create-adaptable-composable** | 使用 `MaybeRef`/`MaybeRefOrGetter` 输入模式创建可复用的组合式函数。 |

## 常见陷阱与最佳实践

- **仅限 Vue 特有内容：** 参考文件必须涵盖 Vue 模式和陷阱，而非通用 Web/JS 知识。
- **避免边缘情况：** 避免小众场景、工具特定怪癖和显而易见/众所周知的实践。
- **必需结构：** 每个参考文件需要标题、影响级别、任务清单以及错误/正确代码示例。
- **SKILL.md 面向编码代理：** 遵循[官方最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)：简洁（上下文窗口是公共资源），假设编码代理足够聪明（只添加它不知道的内容），不硬编码计数或历史背景。使用渐进式披露 — SKILL.md 是概览，指向参考文件。

## 高效技能检查清单

分享技能前，请验证：

### 核心质量
- [ ] 描述具体且包含关键术语
- [ ] 描述同时包含技能的功能和使用场景
- [ ] SKILL.md 正文不超过 500 行
- [ ] 额外细节放在单独的文件中（如需要）
- [ ] 不含时间敏感信息（或放在"旧模式"部分）
- [ ] 术语全文一致
- [ ] 示例具体，非抽象
- [ ] 文件引用仅一层深度
- [ ] 适当使用渐进式披露
- [ ] 工作流有清晰步骤

### 代码和脚本
- [ ] 脚本解决问题而非推给 Claude
- [ ] 错误处理明确且有帮助
- [ ] 无"魔法常量"（所有值有依据）
- [ ] 必需的包已在说明中列出并验证可用
- [ ] 脚本有清晰文档
- [ ] 无 Windows 风格路径（全部使用正斜杠）
- [ ] 关键操作有验证/确认步骤
- [ ] 质量关键任务包含反馈循环

## 技能评估

### 评估驱动开发

遵循 [Anthropic 最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices#evaluation-and-iteration)：

1. **先创建评估** - 在编写大量文档之前
2. **建立基线** - 无技能运行，记录失败
3. **带技能测试** - 加载技能后运行，比较改进
4. **迭代** - 根据评估结果优化技能

### 评估结构

每个参考文件需要 3 个评估，按场景组织：

```
evals/suites/skills/vue-best-practices/
├── computed-vs-methods/           # 参考名称
│   ├── scenario-1/                # 评估 1/3
│   │   ├── eval.json
│   │   ├── eval.ts
│   │   ├── results.json           # 跟踪运行结果
│   │   └── src/...
│   ├── scenario-2/                # 评估 2/3
│   └── scenario-3/                # 评估 3/3
```

每个场景是一个自包含的 Vue 项目：

```
evals/suites/skills/vue-best-practices/computed-vs-methods/scenario-1/
├── eval.json           # 评估配置，包含查询和预期行为
├── eval.ts             # Vitest 断言（对代理隐藏）
├── results.json        # 跟踪每个模型的运行结果
├── package.json        # 自包含 Vue 项目
├── vite.config.ts
├── tsconfig.json
├── index.html
├── eslint.config.js
└── src/
    ├── main.ts
    ├── App.vue
    ├── vite-env.d.ts
    └── components/
        └── ProductList.vue   # 空的桩组件
```

**关键文件：**
- `eval.json` - 评估配置，包含查询、技能和 expected_behavior（预期行为）
- `eval.ts` - 验证生成代码的 Vitest 测试（生成期间对代理隐藏）
- `results.json` - 跟踪每个模型的运行结果（自动生成）
- `package.json` - 每个套件自包含，含所有依赖

**eval.json 格式：**
```json
{
  "skills": ["vue-best-practices"],
  "query": "Create a Vue component that displays a filtered list...",
  "files": ["src/components/ProductList.vue"],
  "expected_behavior": [
    "Uses computed property for filtered list, not a method",
    "Does not call filtering function in template"
  ]
}
```

### 评估层级

每个评估通过 4 个层级运行以衡量技能效果：

| 层级 | 提示词 | 设置 |
|------|--------|-------|
| `baseline` | `[原始提示词]` | 无技能 |
| `with-skill` | `[原始提示词]` | 已安装技能 |
| `with-skill-prompt` | `use vue-best-practices skill, [原始提示词]` | 已安装技能 |
| `with-agents-md` | `[原始提示词]` | 技能内容嵌入项目 AGENTS.md |

### 结果跟踪

结果存储在每个评估目录的 `results.json` 中。仅保留每个模型的最新结果。特定层级的独立运行不记录。

**results.json 格式：**
```json
{
  "haiku": {
    "timestamp": "2025-01-29T14:32:05Z",
    "tiers": {
      "baseline": { "passed": true, "duration": 45000 },
      "with-skill": { "passed": true, "duration": 52000 },
      "with-skill-prompt": { "passed": true, "duration": 48000 },
      "with-agents-md": { "passed": true, "duration": 41000 }
    }
  },
  "sonnet": {
    "timestamp": "2025-01-29T15:10:22Z",
    "tiers": {
      "baseline": { "passed": false, "duration": 38000 },
      "with-skill": { "passed": true, "duration": 55000 },
      "with-skill-prompt": { "passed": true, "duration": 51000 },
      "with-agents-md": { "passed": true, "duration": 47000 }
    }
  }
}
```

**字段定义：**
- 模型键：`haiku`、`sonnet`、`opus`（缺失 = 尚未运行）
- `timestamp`：ISO 8601 格式，精确到秒
- `duration`：两次运行的总毫秒数
- `passed`：true = 两次运行均通过，false = 第 1 或第 2 次运行失败（快速失败）

**运行逻辑（2 次运行，快速失败）：**
1. 运行 1：如果失败 → 停止，记录 `passed: false`
2. 运行 1：如果通过 → 继续运行 2
3. 运行 2：如果失败 → 记录 `passed: false`
4. 运行 2：如果通过 → 记录 `passed: true`

新运行会覆盖该模型的先前结果。

### 编写 eval.ts

测试使用**文件内容模式匹配**验证生成代码：

```typescript
import { expect, test } from "vitest";
import { readFileSync } from "fs";
import { join } from "path";

test("Uses computed property for filtering", () => {
  const content = readFileSync(
    join(process.cwd(), "src/components/Example.vue"),
    "utf-8"
  );

  // 断言模式应该存在
  expect(content).toMatch(/const\s+\w+\s*=\s*computed\s*\(/);

  // 断言模式不应存在
  expect(content).not.toMatch(/v-for="[^"]*\s+in\s+\w+\(\)"/);
});
```

### 评估指南

1. **自包含项目** - 每个套件包含构建所需的所有文件
2. **输入桩必须干净** - 无注释、提示、TODO 或任何暗示如何解决问题的信息。仅查询本身定义工作内容。
3. **测试读取文件内容** - 使用 `readFileSync()` 获取生成代码
4. **使用正则表达式保持灵活性** - 匹配模式，而非精确字符串
5. **测试重要内容** - 专注于被测试的特定模式
6. **二进制评分** - 构建 + eval.ts 测试 = 通过/失败
7. **多模型测试** - 使用 Haiku、Sonnet 和 Opus 进行测试

### 运行评估

```bash
# 完整运行 - 所有 4 个层级（如果 results.json 中已有该模型结果则跳过）
pnpm eval computed-vs-methods

# 强制重新运行，即使结果已存在
pnpm eval computed-vs-methods --force

# 运行所有缺失的评估
pnpm eval --all

# 重新运行所有
pnpm eval --all --force

# 选择模型（haiku、sonnet、opus）
pnpm eval computed-vs-methods --model haiku

# 单层级运行（用于调试，不记录到 results.json）
pnpm eval computed-vs-methods --tier baseline
pnpm eval computed-vs-methods --tier with-skill
pnpm eval computed-vs-methods --tier with-skill-prompt
pnpm eval computed-vs-methods --tier with-agents-md

# 试运行（仅验证测试夹具，不调用 LLM）
pnpm eval computed-vs-methods --dry

# 详细输出（保留临时目录，显示详情）
pnpm eval computed-vs-methods --verbose

# 类型检查评估库
pnpm --filter @vue-skills/evals typecheck
```

**跳过逻辑：**
- 如果 `results.json` 中已有选定模型的条目 → 跳过（除非使用 `--force`）
- 仅完整运行（所有 4 个层级）被记录
- 使用 `--tier` 标志的单层级运行仅用于调试，不跟踪

### 运行器工作原理

1. 将评估套件复制到临时目录（排除 eval.ts 和 eval.json）
2. 通过 `npx skills add` 安装技能（除非使用 `--baseline`）
3. 从 eval.json 读取查询，使用安全工具权限运行 Claude Code
4. 将 eval.ts 复制回临时目录
5. 运行 `pnpm install` 和 `pnpm run build`
6. 运行 `vitest run eval.ts`
7. 基于构建 + 测试结果报告通过/失败

### 可用评估

| 评估 | 技能 | 测试内容 |
|------|-------|-------|
| `computed-vs-methods` | vue-best-practices | 使用 computed() 处理派生数据 |
| `no-v-if-with-v-for` | vue-best-practices | 分离 v-if 和 v-for |
| `v-for-key-attribute` | vue-best-practices | 使用 :key 配合唯一 id |
| `testing-vitest` | vue-testing-best-practices | 使用 Vitest + Vue Test Utils |
| `testing-async-flushpromises` | vue-testing-best-practices | 使用 flushPromises 处理异步 |
| `router-param-change` | vue-router-best-practices | 监听路由参数变化 |
| `pinia-store-destructuring` | vue-pinia-best-practices | 使用 storeToRefs |
| `no-arrow-functions-methods` | vue-options-api-best-practices | 使用常规函数语法 |
| `jsx-vue-vs-react` | vue-jsx-best-practices | 使用 class 而非 className |
| `create-composable` | vue-best-practices | 创建可复用的组合式函数 |

### 完整评估矩阵

每个参考文件需要：

3 个评估 × 4 个层级 × 3 个模型 × 2 次运行 = 72 次运行（快速失败）

一个参考的示例：
- 3 个评估（scenario-1、scenario-2、scenario-3）
- × 4 个层级（baseline、with-skill、with-skill-prompt、with-agents-md）
- × 3 个模型（haiku、sonnet、opus）
- × 2 次运行（均须通过，首次失败即停止）

仅保留每个模型的最新结果。使用 `--force` 重新运行以更新。

### 验证检查清单

在认为技能已验证之前：

- [ ] 每个参考文件 3 个评估
- [ ] 每个评估包含所有 3 个模型（haiku、sonnet、opus）的结果
- [ ] 每个模型运行覆盖所有 4 个层级（baseline、with-skill、with-skill-prompt、with-agents-md）
- [ ] 结果显示相比基线有所改进
