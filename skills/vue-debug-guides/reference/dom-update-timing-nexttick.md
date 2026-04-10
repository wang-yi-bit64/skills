---
title: 使用 nextTick() 等待 DOM 更新
impact: MEDIUM
impactDescription: DOM 更新被批处理且是异步的 - 状态变化后直接访问 DOM 看到的是过时值
type: capability
tags: [vue3, dom, nextTick, reactivity, async]
---

# 使用 nextTick() 等待 DOM 更新

**影响级别：中等** - Vue 为了性能将 DOM 更新异步批处理。如果你修改响应式状态后立即访问 DOM，你会看到旧值。使用 `nextTick()` 等待 DOM 更新。

当你修改响应式状态时，Vue 不同步更新 DOM。相反，它缓冲更改并在事件循环的下一次"tick"中应用它们。这是一个性能优化，但当你需要在状态变化后读取或操作 DOM 时可能导致错误。

## 任务清单

- [ ] 在状态变化后需要访问更新的 DOM 元素时使用 `await nextTick()`
- [ ] 在数据变化后测量 DOM 元素（高度、宽度）时使用 `nextTick()`
- [ ] 在内容更新后聚焦输入或滚动时使用 `nextTick()`
- [ ] 考虑是否真的需要 DOM 访问 - 通常你可以使用响应式数据代替

**错误代码：**
```javascript
import { ref } from 'vue'

const message = ref('Hello')
const messageEl = ref(null)

function updateMessage() {
  message.value = 'Updated!'

  // 错误：DOM 此时仍显示 "Hello"
  console.log(messageEl.value.textContent) // "Hello" - 过时！

  // 错误：滚动/聚焦可能无法正确工作
  scrollContainer.value.scrollTop = scrollContainer.value.scrollHeight
}
```

**正确代码：**
```javascript
import { ref, nextTick } from 'vue'

const message = ref('Hello')
const messageEl = ref(null)

async function updateMessage() {
  message.value = 'Updated!'

  // 正确：等待 DOM 更新
  await nextTick()

  // 现在 DOM 已更新
  console.log(messageEl.value.textContent) // "Updated!"

  // 滚动和聚焦现在正确工作
  scrollContainer.value.scrollTop = scrollContainer.value.scrollHeight
}

// 替代方案：回调语法
function updateWithCallback() {
  message.value = 'Updated!'

  nextTick(() => {
    console.log(messageEl.value.textContent) // "Updated!"
  })
}
```

```vue
<script setup>
import { ref, nextTick } from 'vue'

const items = ref([])
const listRef = ref(null)

async function addItem() {
  items.value.push({ id: Date.now(), text: 'New item' })

  await nextTick()

  // 现在可以安全滚动到新项目
  listRef.value.lastElementChild?.scrollIntoView({ behavior: 'smooth' })
}
</script>
```

## 参考资料
- [Vue.js 响应式基础 - DOM 更新时序](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#dom-update-timing)
- [Vue.js nextTick API](https://vuejs.org/api/general.html#nexttick)
