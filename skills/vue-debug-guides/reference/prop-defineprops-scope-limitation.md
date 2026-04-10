---
title: defineProps 无法访问 script setup 中的变量
impact: MEDIUM
impactDescription: 在 script setup 中声明的变量在 defineProps 参数中不可访问
type: gotcha
tags: [vue3, props, script-setup, defineProps, compiler]
---

# defineProps 无法访问 script setup 中的变量

**影响等级：中等** - `defineProps()` 参数中的代码无法访问在 `<script setup>` 中声明的其他变量。编译时整个表达式被移到外部函数作用域，使局部变量不可访问。

这通常会让想要使用导入常量或计算验证逻辑的开发者感到惊讶。

## 任务清单

- [ ] 在 `<script setup>` 外部或单独的文件中定义验证常量
- [ ] 在使用它们之前导入常量
- [ ] 使用外部类型定义用于 TypeScript props
- [ ] 对于动态验证，使用 watcher 而不是 prop 验证器

**错误示例：**
```vue
<script setup>
import { ref } from 'vue'

// 这些在 <script setup> 作用域中
const VALID_SIZES = ['sm', 'md', 'lg']
const maxLength = ref(100)

defineProps({
  size: {
    type: String,
    // 错误：VALID_SIZES 在这里不可访问
    validator: (v) => VALID_SIZES.includes(v)  // ReferenceError！
  },
  name: {
    type: String,
    // 错误：无法访问 refs
    validator: (v) => v.length <= maxLength.value  // ReferenceError！
  }
})
</script>
```

**正确示例：**
```vue
<script>
// 在常规 <script> 块中定义常量（模块作用域）
export const VALID_SIZES = ['sm', 'md', 'lg']
export const MAX_LENGTH = 100
</script>

<script setup>
// 现在在 defineProps 中可访问
defineProps({
  size: {
    type: String,
    validator: (v) => VALID_SIZES.includes(v)  // 可以工作！
  },
  name: {
    type: String,
    validator: (v) => v.length <= MAX_LENGTH  // 可以工作！
  }
})
</script>
```

## 模式：从外部文件导入

```javascript
// validation.js
export const VALID_SIZES = ['sm', 'md', 'lg']
export const VALID_COLORS = ['red', 'blue', 'green']
export const sizeValidator = (v) => VALID_SIZES.includes(v)
```

```vue
<script setup>
import { VALID_SIZES, VALID_COLORS, sizeValidator } from './validation'

// 导入的值是可访问的
defineProps({
  size: {
    type: String,
    validator: sizeValidator
  },
  color: {
    type: String,
    validator: (v) => VALID_COLORS.includes(v)
  }
})
</script>
```

## 模式：双 Script 块

```vue
<script>
// 常规脚本用于模块级声明
const options = {
  themes: ['light', 'dark', 'system'],
  defaults: {
    theme: 'light',
    size: 'md'
  }
}
</script>

<script setup>
// options 在这里可访问
const props = defineProps({
  theme: {
    type: String,
    default: options.defaults.theme,
    validator: (v) => options.themes.includes(v)
  }
})
</script>
```

## TypeScript：外部类型定义

```typescript
// types.ts
export interface UserProps {
  name: string
  email: string
  age?: number
}
```

```vue
<script setup lang="ts">
import type { UserProps } from './types'

// 类型导入正常工作
const props = defineProps<UserProps>()
</script>
```

## 为什么这会发生

Vue 的编译器转换 `<script setup>` 代码。`defineProps()` 调用在编译时被提取并移到组件选项中，在 setup 函数运行之前：

```javascript
// 你的代码：
const MY_CONST = 'value'
defineProps({ prop: { default: MY_CONST } })

// 编译后（简化）：
export default {
  props: { prop: { default: MY_CONST } },  // MY_CONST 在这里不存在！
  setup() {
    const MY_CONST = 'value'  // 定义太晚了
  }
}
```

## 参考

- [Vue.js Script Setup - defineProps](https://vuejs.org/api/sfc-script-setup.html#defineprops-defineemits)
