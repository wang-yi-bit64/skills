---
title: 正确将插槽转发到子组件
impact: MEDIUM
impactDescription: 不转发插槽的包装组件会破坏消费者的插槽功能
type: best-practice
tags: [vue3, 插槽, 组件组合, 包装组件, 插槽转发]
---

# 正确将插槽转发到子组件

**影响级别: MEDIUM** - 当创建增强或扩展其他组件的包装组件时，你需要将插槽从父组件转发到被包装的子组件。没有正确的插槽转发，你的包装组件的消费者将无法自定义内部组件的插槽。

## 任务清单

- [ ] 使用 `v-for` 配合 `$slots` 遍历所有提供的插槽
- [ ] 使用 `v-slot:[slotName]` 动态插槽名称
- [ ] 使用 `v-bind="slotProps"` 传递插槽属性
- [ ] 处理 slotProps 可能为 undefined 的情况

**基本插槽转发模式：**
```vue
<!-- EnhancedButton.vue - 包装组件 -->
<script setup>
import BaseButton from './BaseButton.vue'
</script>

<template>
  <div class="button-wrapper">
    <BaseButton v-bind="$attrs">
      <!-- 将所有插槽转发给 BaseButton -->
      <template v-for="(_, slotName) in $slots" v-slot:[slotName]="slotProps">
        <slot :name="slotName" v-bind="slotProps ?? {}" />
      </template>
    </BaseButton>
  </div>
</template>
```

**使用方式：**
```vue
<script setup>
import EnhancedButton from './EnhancedButton.vue'
</script>

<template>
  <!-- 插槽会传递到 BaseButton -->
  <EnhancedButton>
    <template #icon>
      <IconCheck />
    </template>
    <template #default>
      Click me
    </template>
  </EnhancedButton>
</template>
```

## 处理作用域插槽

当子组件提供插槽属性时，你必须转发它们：

```vue
<!-- DataTableWrapper.vue -->
<script setup>
import DataTable from './DataTable.vue'

const props = defineProps(['data'])
</script>

<template>
  <div class="table-container">
    <DataTable :items="data">
      <!-- 转发插槽，包括作用域插槽属性 -->
      <template v-for="(_, slotName) in $slots" v-slot:[slotName]="slotProps">
        <slot :name="slotName" v-bind="slotProps ?? {}" />
      </template>
    </DataTable>
  </div>
</template>
```

```vue
<!-- 消费者可以使用作用域插槽属性 -->
<DataTableWrapper :data="users">
  <template #row="{ item, index }">
    <tr>
      <td>{{ index + 1 }}</td>
      <td>{{ item.name }}</td>
    </tr>
  </template>
</DataTableWrapper>
```

## 替代方案：处理未定义的 slotProps

某些场景需要检查 slotProps 是否存在：

```vue
<template>
  <ChildComponent>
    <template v-for="(_, name) in $slots" v-slot:[name]="slotProps">
      <!-- 同时处理作用域和非作用域插槽 -->
      <slot v-if="slotProps" :name="name" v-bind="slotProps" />
      <slot v-else :name="name" />
    </template>
  </ChildComponent>
</template>
```

## 只转发特定插槽

如果你只想转发某些插槽：

```vue
<template>
  <ChildComponent>
    <!-- 只转发 header 和 footer 插槽 -->
    <template v-if="$slots.header" #header="slotProps">
      <slot name="header" v-bind="slotProps ?? {}" />
    </template>

    <template v-if="$slots.footer" #footer="slotProps">
      <slot name="footer" v-bind="slotProps ?? {}" />
    </template>

    <!-- 默认插槽处理方式不同 -->
    <slot />
  </ChildComponent>
</template>
```

## 常见错误

| 错误 | 问题 | 解决方案 |
|------|------|----------|
| 不使用 `v-bind="slotProps"` | 作用域插槽数据丢失 | 始终绑定 slotProps |
| 忘记 `?? {}` 或空检查 | 当 slotProps 未定义时出错 | 添加空值合并 |
| 循环中使用静态插槽名称 | 只转发一个插槽 | 使用 `v-slot:[slotName]` 动态语法 |
| 缺少 `v-for` key 警告 | Vue 警告（非关键） | 插槽函数不需要 key |

## 参考

- [Vue Land FAQ - 转发插槽](https://vue-land.github.io/faq/forwarding-slots)
- [Vue.js 插槽 - 作用域插槽](https://vuejs.org/guide/components/slots.html#scoped-slots)
