---
title: 理解响应式更新按事件循环 Tick 批次处理
impact: MEDIUM
impactDescription: 多个同步响应式变化被批次处理 - watcher 只看到最终值，而不是中间状态
type: gotcha
tags: [vue3, reactivity, batching, event-loop, watchers, nextTick]
---

# 理解响应式更新按事件循环 Tick 批次处理

**影响等级：中等** - Vue 批次处理在同一事件循环 tick 内同步发生的多个响应式状态变化。Watchers 和计算属性只看到最终状态，而不是中间值。这是一个优化，但如果你期望 watchers 为每个单独的变化触发，可能会令人惊讶。

理解这个行为对于调试你期望观察每个状态转换的场景至关重要。

## 任务清单

- [ ] 理解 watchers 每个 tick 只触发一次，使用最终值，而不是每个变更
- [ ] 如果你需要在状态变化之间确保 DOM 更新，使用 `nextTick()`
- [ ] 只有在绝对需要立即执行时，才在 watchers 上使用 `flush: 'sync'`
- [ ] 对于中间值追踪，考虑日志或显式状态快照

**批次行为示例：**
```javascript
import { ref, watch } from 'vue'

const count = ref(0)

watch(count, (newValue) => {
  console.log('Count changed to:', newValue)
})

// 同一 tick 中的多个同步变化
function multipleUpdates() {
  count.value = 1
  count.value = 2
  count.value = 3
  count.value = 4
}

multipleUpdates()
// 控制台输出："Count changed to: 4"
// 不是：1, 2, 3, 4 - 只观察到最终值！
```

**你不会看到的控制台日志：**
```javascript
const items = reactive([])

watch(items, (newItems) => {
  console.log('Items count:', newItems.length)
})

// 变化批次
items.push('a')  // length: 1
items.push('b')  // length: 2
items.push('c')  // length: 3

// 输出："Items count: 3"
// 你不会看到 1, 2, 3 单独记录
```

**使用 flush: 'sync' 进行即时监听（谨慎使用）：**
```javascript
import { ref, watch } from 'vue'

const count = ref(0)

// Sync watcher 在每次变化时立即触发
watch(count, (newValue) => {
  console.log('Immediate:', newValue)
}, { flush: 'sync' })

count.value = 1  // 日志："Immediate: 1"
count.value = 2  // 日志："Immediate: 2"
count.value = 3  // 日志："Immediate: 3"

// 警告：flush: 'sync' 可能导致性能问题
// 并创建不太可预测的行为。如果可能，避免使用。
```

**使用 nextTick 分隔批次：**
```javascript
import { ref, watch, nextTick } from 'vue'

const count = ref(0)

watch(count, (newValue) => {
  console.log('Count:', newValue)
})

async function separatedUpdates() {
  count.value = 1
  await nextTick()  // 强制刷新
  // 输出："Count: 1"

  count.value = 2
  await nextTick()
  // 输出："Count: 2"

  count.value = 3
  // 输出："Count: 3"
}
```

**实际示例 - 表单验证：**
```javascript
const formData = reactive({
  email: '',
  password: ''
})

const validationErrors = ref([])

// 这个 watcher 只触发一次，使用最终表单状态
watch(formData, (data) => {
  // 在所有字段更新后运行一次
  validateForm(data)
}, { deep: true })

// 当用户提交时，你可能更新多个字段
function populateFromSavedData(saved) {
  formData.email = saved.email
  formData.password = saved.password
  // 验证使用两个字段运行一次
}
```

**批次有助于性能：**
```javascript
// 没有批次，这会触发 1000 次 watcher/渲染周期
const list = reactive([])

function addManyItems() {
  for (let i = 0; i < 1000; i++) {
    list.push(i)
  }
}
// 有批次：用所有 1000 项渲染一次
// 没有批次：会渲染 1000 次！
```

**调试中间状态：**
```javascript
// 如果你需要观察每个变化用于调试：
import { ref, watch } from 'vue'

const count = ref(0)

// 方法 1：Sync watcher（不推荐用于生产）
watch(count, (val) => console.log('DEBUG:', val), { flush: 'sync' })

// 方法 2：手动追踪历史
const history = []
const originalSet = count.value
Object.defineProperty(count, 'value', {
  set(val) {
    history.push(val)
    originalSet.call(this, val)
  }
})
```

## 参考

- [Vue.js 深度响应式](https://vuejs.org/guide/extras/reactivity-in-depth.html)
- [Vue.js Watchers - 回调刷新时机](https://vuejs.org/guide/essentials/watchers.html#callback-flush-timing)
- [Vue.js nextTick()](https://vuejs.org/api/general.html#nexttick)
