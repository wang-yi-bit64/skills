# Vue 2.7 Skills 开发指南

## 分支策略

| 分支 | 用途 | 说明 |
|--------|---------|----------------|
| `main` | 发布分支 | Vue 3 版本 |
| `vue2-skills` | Vue 2.7 版本 | 本分支 |

## Vue 2.7 技能范围

| 技能 | 范围 |
|-------|-------|
| **vue-best-practices** | Vue 2.7 组合式 API、`<script setup>`、TypeScript。包括渲染函数。 |
| **vue-options-api-best-practices** | Vue 2.7 选项式 API 风格（`data()`、`methods`、`this` 上下文）。每条规则仅展示选项式 API 的解决方案。 |
| **vue-jsx-best-practices** | Vue 2.7 中的 JSX 语法（例如 `class` 而非 `className`、JSX 插件配置）。 |
| **vue-debug-guides** | 调试和排查 Vue 2.7 问题：运行时错误、警告、异步错误处理。 |

## Vue 2.7 响应式限制

Vue 2.7 的响应式系统基于 `Object.defineProperty`，有以下限制：

### 无法检测的变化
1. **对象属性的添加/删除**
   ```ts
   // ❌ 不触发更新
   this.user.age = 30
   
   // ✅ 使用 Vue.set
   Vue.set(this.user, 'age', 30)
   this.$set(this.user, 'age', 30)
   ```

2. **数组索引直接赋值**
   ```ts
   // ❌ 不触发更新
   this.items[0] = newValue
   
   // ✅ 使用 splice 或 Vue.set
   this.items.splice(0, 1, newValue)
   Vue.set(this.items, 0, newValue)
   ```

3. **数组长度修改**
   ```ts
   // ❌ 不触发更新
   this.items.length = 0
   
   // ✅ 使用 splice 或重新赋值
   this.items.splice(0, this.items.length)
   this.items = []
   ```

### v-for 与 v-if 优先级

Vue 2 中 `v-for` 优先级高于 `v-if`（Vue 3 相反）：
```vue
<!-- Vue 2: v-for 先执行，然后 v-if 过滤 -->
<li v-for="item in items" v-if="item.active" :key="item.id">
  {{ item.name }}
</li>

<!-- 推荐: 使用 computed -->
<li v-for="item in activeItems" :key="item.id">
  {{ item.name }}
</li>
```

### 单根节点要求

Vue 2 组件必须有单一根节点：
```vue
<!-- ❌ 错误 -->
<template>
  <div>A</div>
  <div>B</div>
</template>

<!-- ✅ 正确 -->
<template>
  <div>
    <div>A</div>
    <div>B</div>
  </div>
</template>
```

## 常见陷阱与最佳实践

- **仅限 Vue 特有内容：** 参考文件必须涵盖 Vue 模式和陷阱，而非通用 Web/JS 知识。
- **避免边缘情况：** 避免小众场景、工具特定怪癖和显而易见/众所周知的实践。
- **必需结构：** 每个参考文件需要标题、影响级别、任务清单以及错误/正确代码示例。
- **Vue 2.7 兼容性：** 确保所有代码示例兼容 Vue 2.7。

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

### Vue 2.7 兼容性
- [ ] 所有代码示例兼容 Vue 2.7
- [ ] 不使用 Vue 3 专属特性（Teleport、Suspense、defineModel 等）
- [ ] 响应式限制已标注
- [ ] v-for/v-if 优先级差异已说明
- [ ] 单根节点要求已遵守
