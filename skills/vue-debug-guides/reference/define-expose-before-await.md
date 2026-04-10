---
title: defineExpose 必须在任何 await 之前调用
impact: HIGH
impactDescription: await 之后暴露的属性对父组件 ref 不可访问
type: gotcha
tags: [vue3, script-setup, defineExpose, async, component-refs]
---

# defineExpose 必须在任何 await 之前调用

**影响级别：高** - 在 `<script setup>` 中，如果你在 `await` 语句后调用 `defineExpose()`，暴露的属性将无法被使用模板 ref 的父组件访问。这是一个导致静默失败的微妙异步时序问题。

编译器转换顶层 await，await 后的代码在不同的执行上下文中运行，defineExpose 无法正确注册到组件实例。

## 任务清单

- [ ] 始终在脚本 setup 顶部，在任何 await 之前调用 defineExpose()
- [ ] 如果暴露的方法中需要异步数据，单独获取
- [ ] 优先声明 expose
- [ ] 使用异步 setup 时测试父级 ref 访问

**错误代码：**
```vue
<!-- ChildComponent.vue -->
<script setup>
import { ref } from 'vue'

const data = ref(null)
const count = ref(0)

function increment() {
  count.value++
}

// 错误：await 在 defineExpose 之前
const response = await fetch('/api/data')
data.value = await response.json()

// 损坏：这不会工作 - 在 await 后调用！
defineExpose({
  count,
  increment,
  data
})
</script>

<template>
  <div>{{ data }}</div>
</template>
```

```vue
<!-- ParentComponent.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import ChildComponent from './ChildComponent.vue'

const childRef = ref(null)

onMounted(() => {
  // 失败：所有暴露的属性都是 undefined！
  console.log(childRef.value.count) // undefined
  childRef.value.increment() // TypeError
})
</script>

<template>
  <Suspense>
    <ChildComponent ref="childRef" />
  </Suspense>
</template>
```

**正确代码：**
```vue
<!-- ChildComponent.vue -->
<script setup>
import { ref } from 'vue'

const data = ref(null)
const count = ref(0)

function increment() {
  count.value++
}

// 正确：defineExpose 在任何 await 之前
defineExpose({
  count,
  increment,
  data
})

// 现在可以安全使用 await
const response = await fetch('/api/data')
data.value = await response.json()
</script>

<template>
  <div>{{ data }}</div>
</template>
```

```vue
<!-- 替代方案：将异步逻辑与 expose 分离 -->
<script setup>
import { ref, onMounted } from 'vue'

const data = ref(null)
const loading = ref(true)

function getData() {
  return data.value
}

async function refreshData() {
  loading.value = true
  const response = await fetch('/api/data')
  data.value = await response.json()
  loading.value = false
}

// 正确：没有顶层 await - defineExpose 总是工作
defineExpose({
  data,
  getData,
  refreshData,
  loading
})

// 在生命周期钩子中触发异步加载而不是
onMounted(() => {
  refreshData()
})
</script>

<template>
  <div v-if="loading">Loading...</div>
  <div v-else>{{ data }}</div>
</template>
```

```vue
<!-- 如果必须使用顶层 await，先定义 expose -->
<script setup>
import { ref } from 'vue'

const user = ref(null)
const posts = ref([])

// 正确：所有 expose 调用首先进行
defineExpose({
  user,
  posts,
  refresh: () => loadData()
})

async function loadData() {
  const [userRes, postsRes] = await Promise.all([
    fetch('/api/user'),
    fetch('/api/posts')
  ])
  user.value = await userRes.json()
  posts.value = await postsRes.json()
}

// defineExpose 之后顶层 await 是安全的
await loadData()
</script>
```

## 为什么这发生

Vue 的编译器将带顶层 await 的 `<script setup>` 转换为异步 setup 函数。组件实例上下文仅在第一个 await 之前同步可用。await 后，执行在那个上下文之外恢复，使 defineExpose 无效。

```javascript
// 编译器大致生成的内容：
async setup() {
  const count = ref(0)

  // 上下文在这里可用
  await fetch(...)  // 暂停执行

  // 恢复后上下文丢失
  defineExpose({ count }) // 太晚了！
}
```

## 参考资料
- [Vue.js Script Setup - defineExpose](https://vuejs.org/api/sfc-script-setup.html#defineexpose)
- [Vue.js 异步组件](https://vuejs.org/guide/components/async.html)
