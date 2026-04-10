---
title: 异步创建的监听器必须手动停止
impact: HIGH
impactDescription: 异步创建的监听器未绑定到组件生命周期，会导致内存泄漏
type: capability
tags: [vue3, watch, 监听器, 异步, 内存泄漏, 生命周期, 清理]
---

# 异步创建的监听器必须手动停止

**影响级别: HIGH** - 在异步回调（setTimeout、Promise.then、async/await）内创建的监听器不会自动绑定到组件实例。它们在组件卸载后继续运行，导致内存泄漏和错误。

始终手动停止异步创建的监听器，或重构代码以使用条件逻辑同步创建监听器。

## 任务清单

- [ ] 尽可能在 setup() 或生命周期钩子中同步创建监听器
- [ ] 如果不可避免异步创建，存储并调用 unwatch 函数
- [ ] 使用 `onUnmounted` 清理异步创建的监听器
- [ ] 考虑在同步监听器内部使用条件逻辑
- [ ] 注意 setTimeout、Promise 回调和 await 之后的此模式

**错误：**
```vue
<script setup>
import { ref, watch, watchEffect, onMounted } from 'vue'

const data = ref(null)

// 错误：在 setTimeout 中创建的监听器不会自动停止
onMounted(() => {
  setTimeout(() => {
    watchEffect(() => {
      console.log(data.value)  // 卸载后继续运行！
    })
  }, 1000)
})

// 错误：await 后创建的监听器不会自动停止
onMounted(async () => {
  await loadInitialData()

  // 这个监听器未绑定到组件生命周期
  watch(data, (newVal) => {
    processData(newVal)  // 内存泄漏！
  })
})

// 错误：Promise 回调中的监听器
fetch('/api/config').then(() => {
  watch(data, () => {
    // 泄漏内存！
  })
})
</script>
```

**正确：**
```vue
<script setup>
import { ref, watch, watchEffect, onMounted, onUnmounted } from 'vue'

const data = ref(null)
const isDataLoaded = ref(false)
let asyncWatcherCleanup = null

// 正确：带条件逻辑的同步监听器
watch(
  data,
  (newVal) => {
    if (isDataLoaded.value && newVal) {
      processData(newVal)
    }
  }
)

onMounted(async () => {
  await loadInitialData()
  isDataLoaded.value = true
})

// 正确：异步创建的监听器手动清理
onMounted(() => {
  setTimeout(() => {
    const unwatch = watchEffect(() => {
      console.log(data.value)
    })

    // 存储以供清理
    asyncWatcherCleanup = unwatch
  }, 1000)
})

onUnmounted(() => {
  // 清理异步监听器
  if (asyncWatcherCleanup) {
    asyncWatcherCleanup()
  }
})
</script>
```

## 首选模式：条件监听逻辑

```vue
<script setup>
import { ref, watch, onMounted } from 'vue'

const config = ref(null)
const userData = ref(null)

// 最佳：在内部处理异步条件的同步监听器
watch(
  userData,
  (newData) => {
    // 仅在配置加载时处理
    if (config.value && newData) {
      applyUserSettings(config.value, newData)
    }
  }
)

onMounted(async () => {
  config.value = await fetchConfig()
  // 配置加载后监听器开始处理
})
</script>
```

## 使用带条件逻辑的 watchEffect

```vue
<script setup>
import { ref, watchEffect, onMounted } from 'vue'

const apiData = ref(null)
const isReady = ref(false)

// 正确：带条件的同步 watchEffect
watchEffect(() => {
  if (isReady.value && apiData.value) {
    // 这种模式避免异步监听器创建
    doSomethingWithData(apiData.value)
  }
})

onMounted(async () => {
  apiData.value = await fetchData()
  isReady.value = true
})
</script>
```

## 跟踪多个异步监听器

```vue
<script setup>
import { ref, watch, onUnmounted } from 'vue'

const unwatchers = []

function createDynamicWatcher(source, callback) {
  const unwatch = watch(source, callback)
  unwatchers.push(unwatch)
  return unwatch
}

// 清理所有动态监听器
onUnmounted(() => {
  unwatchers.forEach(unwatch => unwatch())
})
</script>
```

## 参考

- [Vue.js 监听器 - 停止监听器](https://vuejs.org/guide/essentials/watchers.html#stopping-a-watcher)
