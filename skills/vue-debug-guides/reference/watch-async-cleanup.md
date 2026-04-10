---
title: 清理监听器中的异步操作以防止竞态条件
impact: HIGH
impactDescription: 过时的异步请求会覆盖新数据，导致不正确的 UI 状态和难以调试的问题
type: capability
tags: [vue3, watch, 监听器, 异步, 清理, 竞态条件, abort]
---

# 清理监听器中的异步操作以防止竞态条件

**影响级别: HIGH** - 当监视的值快速变化时，多个异步操作会并发运行。如果没有清理，较早的慢请求可能会在较快的较晚请求之后完成，用过时的结果覆盖当前数据。

始终使用 `onWatcherCleanup` 或 `onCleanup` 回调参数在监听器重新运行或组件卸载时取消待处理的异步操作。

## 任务清单

- [ ] 在异步监听器中使用 `onWatcherCleanup()` 或 `onCleanup` 参数
- [ ] 使用 `AbortController` 取消待处理的 fetch 请求
- [ ] 在清理中取消任何 setTimeout/setInterval 调用
- [ ] 使用标志使先前的异步操作结果失效
- [ ] 考虑在获取前对快速变化进行防抖

**错误：**
```javascript
import { ref, watch } from 'vue'

const searchQuery = ref('')
const results = ref([])

// 错误：竞态条件 - "a" 的慢请求可能比 "ab" 的快请求完成得晚
watch(searchQuery, async (query) => {
  if (query) {
    const response = await fetch(`/api/search?q=${query}`)
    results.value = await response.json()  // 可能覆盖更新的结果！
  }
})

// 错误：超时没有清理
watch(searchQuery, (query) => {
  // 即使查询改变，之前的超时继续运行
  setTimeout(() => {
    performExpensiveSearch(query)
  }, 500)
})
```

**正确：**
```javascript
import { ref, watch, onWatcherCleanup } from 'vue'

const searchQuery = ref('')
const results = ref([])
const loading = ref(false)

// 正确：使用 onWatcherCleanup（Vue 3.5+）
watch(searchQuery, async (query) => {
  if (!query) {
    results.value = []
    return
  }

  const controller = new AbortController()

  // 注册清理以在重新运行或卸载时中止
  onWatcherCleanup(() => {
    controller.abort()
  })

  loading.value = true
  try {
    const response = await fetch(`/api/search?q=${query}`, {
      signal: controller.signal
    })
    results.value = await response.json()
  } catch (err) {
    if (err.name !== 'AbortError') {
      console.error('Search failed:', err)
    }
  } finally {
    loading.value = false
  }
})
```

## 使用 onCleanup 参数

```javascript
import { ref, watch } from 'vue'

const userId = ref(1)
const userData = ref(null)

// 正确：使用 onCleanup 回调参数
watch(userId, (newId, oldId, onCleanup) => {
  const controller = new AbortController()

  fetch(`/api/users/${newId}`, { signal: controller.signal })
    .then(res => res.json())
    .then(data => {
      userData.value = data
    })
    .catch(err => {
      if (err.name !== 'AbortError') {
        console.error(err)
      }
    })

  onCleanup(() => {
    controller.abort()
  })
})
```

## 超时清理

```javascript
import { ref, watch, onWatcherCleanup } from 'vue'

const input = ref('')

// 正确：在新输入时取消之前的超时
watch(input, (value) => {
  const timeoutId = setTimeout(() => {
    performExpensiveOperation(value)
  }, 300)

  onWatcherCleanup(() => {
    clearTimeout(timeoutId)
  })
})
```

## 失效标志模式

```javascript
import { ref, watch } from 'vue'

const id = ref(1)
const data = ref(null)

// 正确：用于不可中止操作的失效标志
watch(id, async (newId, oldId, onCleanup) => {
  let cancelled = false

  onCleanup(() => {
    cancelled = true
  })

  const result = await someNonAbortableAsyncOperation(newId)

  // 检查这个监听器运行是否仍然有效
  if (!cancelled) {
    data.value = result
  }
})
```

## watchEffect 清理

```javascript
import { ref, watchEffect, onWatcherCleanup } from 'vue'

const resourceId = ref('abc')

watchEffect(async () => {
  const id = resourceId.value
  const controller = new AbortController()

  onWatcherCleanup(() => {
    controller.abort()
  })

  const data = await fetchResource(id, { signal: controller.signal })
  processData(data)
})
```

## 参考

- [Vue.js 监听器 - 回调刷新时机](https://vuejs.org/guide/essentials/watchers.html#callback-flush-timing)
- [Vue.js 监听器 - 副作用清理](https://vuejs.org/api/reactivity-core.html#watcheffect)
