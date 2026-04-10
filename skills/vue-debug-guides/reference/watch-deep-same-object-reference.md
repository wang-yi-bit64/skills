---
title: 深度监听器回调接收相同对象引用的旧值和新值
impact: MEDIUM
impactDescription: 在深度监听器中比较 oldValue 和 newValue 具有误导性，因为它们引用相同的对象
type: capability
tags: [vue3, watch, 监听器, 深度, oldValue, newValue, 对象引用]
---

# 深度监听器回调接收相同对象引用的旧值和新值

**影响级别: MEDIUM** - 当在响应式对象上使用深度监听器时，回调中的 `newValue` 和 `oldValue` 都指向相同的对象引用。对于嵌套变更，它们将始终相等，因为 Vue 在变更前不会克隆对象。

不要依赖深度监听器中比较 `newValue` 和 `oldValue` 来检测更改。改为跟踪特定值或实现自己的 diffing。

## 任务清单

- [ ] 不要在深度监听器中使用 newValue === oldValue 比较来检测更改
- [ ] 要检测更改，改为监听特定属性
- [ ] 如果需要旧值，在更改前手动快照
- [ ] 考虑使用序列化方法进行复杂的 diffing 需求
- [ ] 值仅在整个对象被替换时才不同

**错误：**
```javascript
import { reactive, watch } from 'vue'

const state = reactive({
  user: {
    name: 'John',
    preferences: { theme: 'dark' }
  }
})

// 错误：尝试比较旧值和新值
watch(
  () => state.user,
  (newUser, oldUser) => {
    // 对于嵌套变更，此比较始终为 true！
    if (newUser === oldUser) {
      console.log('Same reference!')  // 嵌套变更始终记录
    }

    // 这也不会起作用 - 它们是同一个对象
    if (newUser.name !== oldUser.name) {
      console.log('Name changed')  // 对于嵌套变更永远不会记录
    }
  },
  { deep: true }
)

// 当发生以下情况时：
state.user.name = 'Jane'
// newUser 和 oldUser 都是 { name: 'Jane', preferences: { theme: 'dark' } }
```

**正确：**
```javascript
import { reactive, watch, ref } from 'vue'

const state = reactive({
  user: {
    name: 'John',
    preferences: { theme: 'dark' }
  }
})

// 正确：监听你关心的特定属性
watch(
  () => state.user.name,
  (newName, oldName) => {
    console.log(`Name changed from "${oldName}" to "${newName}"`)
    // oldName 和 newName 是原始值，正确工作
  }
)

// 正确：监听多个特定属性
watch(
  [() => state.user.name, () => state.user.preferences.theme],
  ([newName, newTheme], [oldName, oldTheme]) => {
    if (newName !== oldName) {
      console.log(`Name: ${oldName} -> ${newName}`)
    }
    if (newTheme !== oldTheme) {
      console.log(`Theme: ${oldTheme} -> ${newTheme}`)
    }
  }
)
```

## 手动快照模式

```javascript
import { reactive, watch, ref } from 'vue'

const state = reactive({ count: 0, items: [] })

// 保持手动快照用于比较
const previousSnapshot = ref(JSON.stringify(state))

watch(
  state,
  (newState) => {
    const currentSnapshot = JSON.stringify(newState)

    if (currentSnapshot !== previousSnapshot.value) {
      const oldData = JSON.parse(previousSnapshot.value)
      console.log('Old:', oldData)
      console.log('New:', newState)

      // 为下次比较更新快照
      previousSnapshot.value = currentSnapshot
    }
  },
  { deep: true }
)
```

## 何时旧值和新值不同

```javascript
import { reactive, watch } from 'vue'

const state = reactive({
  currentUser: { name: 'John' }
})

watch(
  () => state.currentUser,
  (newUser, oldUser) => {
    // 当对象本身被替换时这些不同
    console.log('Old:', oldUser)  // { name: 'John' }
    console.log('New:', newUser)  // { name: 'Jane' }
  },
  { deep: true }
)

// 对象替换 - 旧值和新值不同
state.currentUser = { name: 'Jane' }

// vs. 变更 - 旧值和新值是相同引用
// state.currentUser.name = 'Jane'
```

## 使用返回新对象的 Getter

```javascript
import { reactive, watch } from 'vue'

const state = reactive({
  user: { firstName: 'John', lastName: 'Doe' }
})

// 正确：Getter 返回新对象，所以旧/新比较有效
watch(
  () => ({ ...state.user }),  // 浅克隆
  (newUser, oldUser) => {
    // 现在这些是不同的对象
    console.log('Changed from', oldUser, 'to', newUser)
  },
  { deep: true }
)
```

## 参考

- [Vue.js 监听器 - 深度监听器](https://vuejs.org/guide/essentials/watchers.html#deep-watchers)
