---
title: 使用调试钩子追踪响应性问题
impact: MEDIUM
impactDescription: 调试钩子帮助识别哪些依赖触发重新渲染和 watcher 执行
type: efficiency
tags: [vue3, reactivity, debugging, computed, watch, development]
---

# 使用调试钩子追踪响应性问题

**影响等级：中等** - Vue 提供了调试钩子（`onTrack`、`onTrigger`、`renderTracked`、`renderTriggered`），帮助你准确识别哪些响应式依赖正在被追踪，以及哪些变更触发重新执行。这些对于调试性能问题和意外重新渲染非常宝贵。

调试钩子只在开发模式下工作，在生产构建中会被剥离。使用它们来理解为什么计算属性、watcher 或组件会重新执行。

## 任务清单

- [ ] 使用 `onTrack` 和 `onTrigger` 选项在 computed/watch 上进行细粒度调试
- [ ] 使用 `onRenderTracked` 和 `onRenderTriggered` 生命周期钩子进行组件渲染调试
- [ ] 在钩子内添加 `debugger` 语句以暂停执行并检查状态
- [ ] 在生产前移除或注释掉调试钩子（它们是无操作的，但会增加混乱）

> **注意：** `onTrack` 和 `onTrigger` 是仅开发钩子。它们从生产构建中剥离，在测试环境（例如 Vitest、Jest）中可能不会触发，取决于 Vue 如何打包。如果需要在测试中验证响应性行为，使用对响应式状态变化的直接断言，而不是依赖这些调试回调。

**调试计算属性：**
```javascript
import { ref, computed } from 'vue'

const count = ref(0)
const doubled = computed(() => count.value * 2, {
  onTrack(event) {
    // 当追踪依赖时调用
    // event.target = 响应式对象
    // event.key = 被访问的属性
    debugger
    console.log('追踪中：', event)
  },
  onTrigger(event) {
    // 当依赖变更触发重新计算时调用
    debugger
    console.log('被触发：', event)
  }
})
```

**调试 watchers：**
```javascript
import { ref, watch, watchEffect } from 'vue'

const source = ref(0)

// 使用 watch()
watch(source, (newVal, oldVal) => {
  console.log('已变更：', oldVal, '->', newVal)
}, {
  onTrack(e) {
    debugger // 暂停以查看正在追踪什么
  },
  onTrigger(e) {
    debugger // 暂停以查看什么触发了 watcher
  }
})

// 使用 watchEffect()
watchEffect(() => {
  console.log('Source is:', source.value)
}, {
  onTrack(e) {
    console.log('追踪依赖：', e.key)
  },
  onTrigger(e) {
    console.log('被触发：', e.key, '变更')
  }
})
```

**调试组件渲染：**
```vue
<script setup>
import { onRenderTracked, onRenderTriggered, ref } from 'vue'

const count = ref(0)

// 在渲染期间访问的每个响应式依赖时调用
onRenderTracked((event) => {
  console.log('渲染追踪：', event.key, '来自', event.target)
  debugger // 暂停以检查追踪了哪些依赖
})

// 当响应式依赖触发重新渲染时调用
onRenderTriggered((event) => {
  console.log('渲染被触发：', event.key)
  console.log('旧值：', event.oldValue)
  console.log('新值：', event.newValue)
  debugger // 暂停以准确查看是什么导致了重新渲染
})
</script>
```

**Options API 等价：**
```javascript
export default {
  data() {
    return { count: 0 }
  },
  renderTracked(event) {
    console.log('渲染期间追踪的依赖：', event)
    debugger
  },
  renderTriggered(event) {
    console.log('重新渲染被触发：', event)
    debugger
  }
}
```

**调试事件属性：**
```javascript
// 事件对象包含：
{
  effect: ReactiveEffect,  // 被调试的效果
  target: object,          // 响应式对象
  type: 'get' | 'set' | 'add' | 'delete' | 'clear',
  key: string | symbol,    // 被访问/变更的属性
  oldValue: any,           // 先前的值（用于 onTrigger）
  newValue: any            // 新值（用于 onTrigger）
}
```

## 参考

- [Vue.js 深度响应式 - 调试](https://vuejs.org/guide/extras/reactivity-in-depth.html#reactivity-debugging)
- [Vue.js computed() API](https://vuejs.org/api/reactivity-core.html#computed)
- [Vue.js onRenderTracked()](https://vuejs.org/api/composition-api-lifecycle.html#onrendertracked)
