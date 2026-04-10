---
title: script setup 中的顶层 await 保留组件上下文
impact: HIGH
impactDescription: 误解异步上下文会导致生命周期钩子和监视器静默失败
type: gotcha
tags: [vue3, composition-api, script-setup, async, await, suspense]
---

# script setup 中的顶层 await 保留组件上下文

**影响级别：高** - 在 `<script setup>` 中，顶层 `await` 语句保留组件上下文（允许 `await` 后的生命周期钩子和监视器），但这是一个特殊情况。嵌套异步函数或回调会丢失上下文，导致生命周期钩子静默失败。

Vue 的编译器自动在 `<script setup>` 中每个顶层 await 后注入上下文恢复。这不适用于 `setup()` 函数或嵌套异步上下文。

## 任务清单

- [ ] 理解 `<script setup>` 中的顶层 await 是特殊处理的
- [ ] 永远不要在嵌套异步函数中注册生命周期钩子
- [ ] 使用异步 `<script setup>` 组件时使用 `<Suspense>`
- [ ] 在常规 `setup()` 中，永远不要在生命周期钩子注册前使用 await
- [ ] 同步注册钩子，然后在其中执行异步工作

**顶层 await 工作（仅限 script setup）：**
```vue
<script setup>
import { ref, onMounted, watch } from 'vue'

// 这是顶层 await - Vue 编译器保留上下文
const config = await fetchConfig()  // OK！

// 这些钩子工作，因为 Vue 恢复了上下文
onMounted(() => {
  console.log('这会运行！')  // 工作
})

watch(someRef, () => {
  console.log('这会跟踪！')  // 工作
})

// 另一个顶层 await - 仍然 OK
const data = await fetchData(config.apiUrl)  // OK！

// 多次 await 后仍然工作
onMounted(() => {
  console.log('这也会运行！')  // 工作
})
</script>

<!-- 重要：父级必须使用 Suspense -->
<template>
  <Suspense>
    <AsyncComponent />
  </Suspense>
</template>
```

**嵌套 Async 破坏上下文：**
```vue
<script setup>
import { ref, onMounted, watch } from 'vue'

// 错误：嵌套的 async 函数 - await 后上下文丢失
async function initializeData() {
  const config = await fetchConfig()

  // BUG：这个钩子不会注册！
  // 我们不再处于同步设置上下文
  onMounted(() => {
    console.log('这永远不会运行！')  // 静默失败
  })

  // BUG：这个监视器不会在卸载时自动销毁
  watch(someRef, () => {
    console.log('内存泄漏 - 未清理！')
  })
}

// 调用异步函数
initializeData()  // 里面的钩子不会工作！

// 错误：回调也会丢失上下文
setTimeout(async () => {
  await delay(100)
  onMounted(() => {
    console.log('永远不会运行！')  // 静默失败
  })
}, 0)
</script>
```

**正确模式：**
```vue
<script setup>
import { ref, onMounted, watch } from 'vue'

const data = ref(null)
const config = ref(null)

// 正确：首先同步注册钩子
onMounted(async () => {
  // 然后在钩子内部执行异步工作
  config.value = await fetchConfig()
  data.value = await fetchData(config.value.apiUrl)
})

// 正确：同步注册监视器
watch(config, async (newConfig) => {
  if (newConfig) {
    data.value = await fetchData(newConfig.apiUrl)
  }
})

// 或者使用顶层 await 获取初始数据
const initialConfig = await fetchConfig()  // OK - 顶层
config.value = initialConfig

onMounted(() => {
  console.log('工作！')  // 上下文被编译器保留
})
</script>
```

**setup() 函数（非 script setup）：**
```javascript
// 在常规 setup() 中，await 总是破坏上下文
export default {
  async setup() {
    const data = ref(null)

    // 错误：await 后的钩子不会注册
    const config = await fetchConfig()

    onMounted(() => {
      console.log('永远不会运行！')  // 静默失败！
    })

    return { data }
  }
}

// 正确：在任何 await 前注册钩子
export default {
  async setup() {
    const data = ref(null)

    // 首先注册钩子（同步）
    onMounted(async () => {
      const config = await fetchConfig()
      data.value = await fetchData(config)
    })

    // 现在可以 await 了
    // 但钩子必须在此之前注册

    return { data }
  }
}
```

## 为什么这发生

```javascript
// Vue 在设置期间跟踪"当前组件实例"
// 这类似于一个被设置和清除的全局变量：

// 在同步设置期间：
function setup() {
  currentInstance = this  // Vue 设置这个

  onMounted(cb)  // 使用 currentInstance 注册

  // await 后，JavaScript 在微任务中恢复
  await something()

  // currentInstance 现在是 null 或不同！
  onMounted(cb)  // 找不到实例 - 静默失败
}

// <script setup> 编译器添加恢复：
// 每个 await 后，它注入：setCurrentInstance(savedInstance)
```

## Suspense 要求

```vue
<!-- 使用异步 script setup 时，父级需要 Suspense -->
<template>
  <Suspense>
    <!-- 带顶层 await 的异步组件 -->
    <AsyncChild />

    <!-- 可选：加载状态 -->
    <template #fallback>
      <LoadingSpinner />
    </template>
  </Suspense>
</template>
```

## 参考资料
- [组合式 API 常见问题 - 异步 Setup](https://vuejs.org/guide/extras/composition-api-faq.html)
- [组合式 API 的异步无 Await](https://antfu.me/posts/async-with-composition-api)
- [Suspense](https://vuejs.org/guide/built-ins/suspense.html)
