---
title: 为永远不应是响应式的对象使用 markRaw()
impact: MEDIUM
impactDescription: 库实例、DOM 节点和复杂对象在包装到 Vue proxy 时会导致开销和 bug
type: efficiency
tags: [vue3, reactivity, markRaw, performance, external-libraries, dom]
---

# 为永远不应是响应式的对象使用 markRaw()

**影响等级：中等** - Vue 的 `markRaw()` 告诉响应式系统永远不要将对象包装在 Proxy 中。为库实例、DOM 节点、具有内部状态的类实例以及 Vue 不应该追踪的复杂对象使用它。这防止了不必要的 proxy 开销，并避免了因双重代理导致的微妙 bug。

没有 `markRaw()`，将这些对象放入响应式状态会导致 Vue 将它们包装在 Proxy 中，这可能破坏库内部、导致身份问题，并浪费内存在不需要变更追踪的对象上。

## 任务清单

- [ ] 为第三方库实例（地图、图表、编辑器）使用 `markRaw()`
- [ ] 为存储在响应式状态中的 DOM 元素使用 `markRaw()`
- [ ] 为自行管理状态的类实例使用 `markRaw()`
- [ ] 为永远不会改变的大型静态数据使用 `markRaw()`
- [ ] 记住：markRaw 只影响根级别 - 嵌套对象可能仍然被代理

**错误示例：**
```javascript
import { reactive, ref } from 'vue'
import mapboxgl from 'mapbox-gl'
import * as monaco from 'monaco-editor'

// 错误：库实例被包装在 Proxy 中
const state = reactive({
  map: new mapboxgl.Map({ container: 'map' }),  // 被代理了！
  editor: monaco.editor.create(element, {}),    // 被代理了！
})

// 问题：
// 1. 库的内部 this 引用可能损坏
// 2. 不必要的内存开销
// 3. 方法通过 proxy 可能无法正常工作
// 4. 性能下降

// 错误：响应式状态中的 DOM 元素
const elements = reactive({
  container: document.getElementById('app'),  // DOM 节点被代理了！
})
```

**正确示例：**
```javascript
import { reactive, markRaw, shallowRef } from 'vue'
import mapboxgl from 'mapbox-gl'
import * as monaco from 'monaco-editor'

// 正确：将库实例标记为 raw
const state = reactive({
  map: markRaw(new mapboxgl.Map({ container: 'map' })),
  editor: markRaw(monaco.editor.create(element, {})),
})

// 正确：或者为可变引用使用 shallowRef
const map = shallowRef(null)
onMounted(() => {
  map.value = markRaw(new mapboxgl.Map({ container: 'map' }))
})

// 正确：大型静态数据
const geoJsonData = markRaw(await fetch('/huge-geojson.json').then(r => r.json()))
const state = reactive({
  mapData: geoJsonData  // 不会被代理
})
```

**具有内部状态的类实例：**
```javascript
import { markRaw, reactive } from 'vue'

class WebSocketManager {
  constructor(url) {
    this.socket = new WebSocket(url)
    this.listeners = new Map()
  }

  on(event, callback) {
    this.listeners.set(event, callback)
  }
}

// 正确：标记类实例
const wsManager = markRaw(new WebSocketManager('ws://example.com'))

const state = reactive({
  connection: wsManager  // 不会被代理
})

// 仍然可以正常用法
state.connection.on('message', handleMessage)
```

**陷阱：markRaw 只影响根级别：**
```javascript
import { markRaw, reactive } from 'vue'

const rawObject = markRaw({
  nested: { value: 1 }  // 这个嵌套对象没有被标记为 raw
})

const state = reactive({
  data: rawObject
})

// rawObject 本身不会被代理
// 但如果你通过响应式父级访问嵌套对象：
const container = reactive({ raw: rawObject })
// container.raw.nested 在某些情况下可能仍然被代理

// 更安全：为容器使用 shallowRef
import { shallowRef } from 'vue'
const safeContainer = shallowRef(rawObject)
```

**结合 shallowRef 以获得最佳效果：**
```javascript
import { shallowRef, markRaw, onMounted, onUnmounted } from 'vue'

// 模式：shallowRef + markRaw 用于外部库实例
export function useMapbox(containerId) {
  const map = shallowRef(null)

  onMounted(() => {
    const instance = new mapboxgl.Map({
      container: containerId,
      style: 'mapbox://styles/mapbox/streets-v11'
    })

    // 标记为 raw 以防止任何 proxy 包装
    map.value = markRaw(instance)
  })

  onUnmounted(() => {
    map.value?.remove()
  })

  return { map }
}
```

## 参考

- [Vue.js markRaw() API](https://vuejs.org/api/reactivity-advanced.html#markraw)
- [Vue.js 减少大型不可变结构的响应性开销](https://vuejs.org/guide/best-practices/performance.html#reduce-reactivity-overhead-for-large-immutable-structures)
- [Vue.js 深度响应式](https://vuejs.org/guide/extras/reactivity-in-depth.html)
