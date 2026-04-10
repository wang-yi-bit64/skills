---
title: 确保计算属性中访问所有依赖
impact: HIGH
impactDescription: 条件逻辑可以阻止依赖跟踪导致计算值过时
type: capability
tags: [vue3, computed, reactivity, dependency-tracking, gotcha]
---

# 确保计算属性中访问所有依赖

**影响级别：高** - Vue 通过监视执行期间访问了哪些响应式属性来跟踪计算属性依赖。如果条件逻辑阻止属性在第一次运行时被访问，Vue 不会将其跟踪为依赖，导致该属性变化时计算属性不更新。

这是一个微妙但常见的错误来源，特别是使用短路求值（`&&`、`||`）和提前返回时。

## 任务清单

- [ ] 在任何条件逻辑之前访问所有响应式依赖
- [ ] 谨慎使用可能跳过属性访问的短路运算符（`&&`、`||`）
- [ ] 在计算 getter 开头将所有依赖存储在变量中
- [ ] 用不同的初始状态测试计算属性

**错误代码：**
```vue
<script setup>
import { ref, computed } from 'vue'

const isEnabled = ref(false)
const data = ref('important data')

// 错误：如果 isEnabled 初始为 false，data.value 从未被访问
// Vue 不会跟踪 'data' 作为依赖！
const result = computed(() => {
  if (!isEnabled.value) {
    return 'disabled'
  }
  return data.value  // 此依赖可能未被跟踪
})

// 错误：短路阻止第二次访问
const password = ref('')
const confirmPassword = ref('')

const isValid = computed(() => {
  // 如果 password 为空，confirmPassword 从未被访问
  return password.value && password.value === confirmPassword.value
})

// 错误：提前返回阻止依赖访问
const user = ref(null)
const permissions = ref(['read', 'write'])

const canEdit = computed(() => {
  if (!user.value) {
    return false  // user 为 null 时 permissions.value 从未被访问
  }
  return permissions.value.includes('write')
})
</script>
```

**正确代码：**
```vue
<script setup>
import { ref, computed } from 'vue'

const isEnabled = ref(false)
const data = ref('important data')

// 正确：首先访问所有依赖
const result = computed(() => {
  const enabled = isEnabled.value
  const currentData = data.value  // 总是被访问

  if (!enabled) {
    return 'disabled'
  }
  return currentData
})

// 正确：在比较前访问两个值
const password = ref('')
const confirmPassword = ref('')

const isValid = computed(() => {
  const pwd = password.value
  const confirm = confirmPassword.value  // 总是被访问

  return pwd && pwd === confirm
})

// 正确：首先访问所有响应式源
const user = ref(null)
const permissions = ref(['read', 'write'])

const canEdit = computed(() => {
  const currentUser = user.value
  const currentPermissions = permissions.value  // 总是被访问

  if (!currentUser) {
    return false
  }
  return currentPermissions.includes('write')
})
</script>
```

## 依赖跟踪机制

Vue 的响应式系统通过跟踪计算属性运行时访问了哪些响应式属性来工作：

```javascript
// Vue 如何跟踪依赖（简化）：
// 1. 开始跟踪
// 2. 运行 getter 函数
// 3. 记录每个 .value 或响应式属性访问
// 4. 停止跟踪

const computed = computed(() => {
  // Vue 在这里开始跟踪
  if (conditionA.value) {      // conditionA 被跟踪
    return valueB.value        // valueB 仅在 conditionA 为 true 时被跟踪
  }
  return 'default'             // 如果 conditionA 为 false，valueB 未被跟踪！
})
```

## 模式：首先解构所有依赖

```javascript
// 好模式：在顶部访问/解构所有内容
const result = computed(() => {
  // 访问所有潜在依赖
  const { user, settings, items } = toRefs(store)
  const userVal = user.value
  const settingsVal = settings.value
  const itemsVal = items.value

  // 现在安全地使用条件逻辑
  if (!userVal) return []
  if (!settingsVal.enabled) return []
  return itemsVal.filter(i => i.active)
})
```

## 参考资料
- [Vue.js 深度响应式](https://vuejs.org/guide/extras/reactivity-in-depth.html)
- [GitHub 讨论：条件依赖收集注意事项](https://github.com/vuejs/Discussion/issues/15)
