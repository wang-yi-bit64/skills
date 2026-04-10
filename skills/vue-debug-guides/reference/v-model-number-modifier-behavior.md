---
title: v-model.number 使用 parseFloat 而非 valueAsNumber
impact: MEDIUM
impactDescription: .number 修饰符对空输入返回空字符串且使用 parseFloat，而不是原生的 valueAsNumber
type: capability
tags: [vue3, v-model, forms, input, number, type-coercion, modifiers]
---

# v-model.number 使用 parseFloat 而非 valueAsNumber

**影响程度：中等** - `.number` 修饰符的行为与原生的 `valueAsNumber` 属性不同。它对空输入返回空字符串（不是 NaN），并使用 `parseFloat()`，后者有不同的解析规则。这可能在计算和验证中导致意外的类型问题。

理解这些差异对于处理数字表单至关重要，特别是在计算、最小/最大验证或与期望严格数字类型的 API 交互时。

## 任务清单

- [ ] 使用 `.number` 修饰符时，期望空输入返回空字符串（而不是 0 或 NaN）
- [ ] 在验证和计算中处理空字符串情况
- [ ] 记住 `.number` 使用 parseFloat - "123abc" 变成 123，而不是 NaN
- [ ] 对于严格的数字解析，添加自定义验证

**关键差异：**

| 场景 | `.number` 修饰符 | 原生 `valueAsNumber` |
|------|------------------|---------------------|
| 空输入 | `''`（空字符串） | `NaN` |
| `"123"` | `123` | `123` |
| `"123.45"` | `123.45` | `123.45` |
| `"123abc"` | `123` | `NaN` |
| `"abc"` | `'abc'`（原始字符串） | `NaN` |

**问题 - 意外的类型：**
```html
<script setup>
import { ref, computed } from 'vue'

const price = ref(0)
const quantity = ref(1)

const total = computed(() => {
  // 问题：输入清除时 price 可能是 ''（空字符串）
  return price.value * quantity.value  // '' * 1 = 0，但 typeof 仍是 number
})

function validatePrice() {
  // 问题：当输入为空时，此检查失败
  if (typeof price.value !== 'number') {
    // 永远不会进入这里！'' 仍被视为"已处理"
  }

  // 问题：parseFloat("$100") 返回 NaN，但 "100abc" 返回 100
}
</script>

<template>
  <input v-model.number="price" type="number">
  <!-- 当用户清除输入时，price.value 变成 '' 而不是 0 或 NaN -->
</template>
```

**解决方案 - 显式处理空字符串：**
```html
<script setup>
import { ref, computed } from 'vue'

const price = ref(0)
const quantity = ref(1)

const total = computed(() => {
  // 正确：处理空字符串情况
  const priceNum = price.value === '' ? 0 : price.value
  return priceNum * quantity.value
})

// 或使用包装计算属性以更安全地访问
const safePrice = computed(() => {
  if (price.value === '' || price.value === null) return 0
  return Number(price.value) || 0
})
</script>

<template>
  <input v-model.number="price" type="number" min="0">
  <p>总计：${{ total.toFixed(2) }}</p>
</template>
```

**解决方案 - 自定义输入处理以实现严格解析：**
```html
<script setup>
import { ref } from 'vue'

const price = ref(0)

function handlePriceInput(event) {
  const value = event.target.value

  // 严格解析 - 只接受有效数字
  const parsed = parseFloat(value)

  if (value === '') {
    price.value = 0  // 或 null，取决于你的需求
  } else if (!isNaN(parsed) && isFinite(parsed)) {
    // 额外检查：确保整个字符串是数字
    if (/^-?\d*\.?\d+$/.test(value.trim())) {
      price.value = parsed
    }
  }
  // 无效输入 - 保持之前的值
}
</script>

<template>
  <!-- 手动绑定以实现严格的数字控制 -->
  <input
    :value="price"
    @input="handlePriceInput"
    type="number"
  >
</template>
```

## 参考资料
- [Vue.js 表单输入绑定 - .number](https://vuejs.org/guide/essentials/forms.html#number)
