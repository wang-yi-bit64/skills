---
title: 快速替换时过渡内部的卸载钩子可能不会触发
impact: MEDIUM
impactDescription: 在竞态条件下，过渡内部的组件可能在没有触发卸载钩子的情况下被销毁
type: gotcha
tags: [vue3, lifecycle, transition, onUnmounted, unmounted, cleanup, race-condition]
---

# 快速替换时过渡内部的卸载钩子可能不会触发

**影响程度：中等** - 当过渡加载阶段期间，过渡内部的组件被另一个组件替换时，卸载钩子（`onBeforeUnmount`、`onUnmounted`）可能不会被调用，即使组件已从 DOM 中移除。这可能导致内存泄漏和未清理副作用导致的资源泄漏。

这是一个已知的边缘情况，发生时机比较特殊——如果带有过渡内部子组件的父组件在子组件仍在挂载时被替换，子组件的挂载钩子会触发，但卸载钩子永远不会执行。

## 任务清单

- [ ] 注意卸载钩子在过渡内部不是 100% 可靠的
- [ ] 对于关键清理操作，考虑替代清理策略
- [ ] 使用 `mode="out-in"` 确保旧组件在新组件挂载前完全卸载
- [ ] 对于关键资源，考虑在父组件级别进行清理
- [ ] 在开发过程中测试组件替换场景

**问题场景：**
```vue
<!-- 带有过渡中懒加载子组件的父组件 -->
<template>
  <transition>
    <Suspense>
      <component :is="currentComponent" />
    </Suspense>
  </transition>
</template>
```

```javascript
// 子组件 - 如果父组件快速变化，卸载钩子可能不会触发
export default {
  setup() {
    const socket = new WebSocket('wss://example.com')

    onMounted(() => {
      console.log('已挂载 - 这会执行')
      socket.connect()
    })

    onUnmounted(() => {
      // 警告：如果组件在过渡内部，且父组件在挂载阶段导航离开，这可能不会执行！
      console.log('已卸载 - 可能不会执行')
      socket.close()
    })
  }
}
```

**更安全的模式：**
```vue
<!-- 更安全：使用 out-in 模式确保正确的执行顺序 -->
<template>
  <transition mode="out-in">
    <component :is="currentComponent" :key="currentKey" />
  </transition>
</template>
```

```javascript
// 更安全：关键资源在父组件级别进行清理
// 父组件
export default {
  setup() {
    const childSocket = ref(null)

    // 父组件控制资源生命周期
    provide('registerSocket', (socket) => {
      childSocket.value = socket
    })

    onUnmounted(() => {
      // 即使子组件卸载钩子未触发，父组件也确保清理
      childSocket.value?.close()
    })
  }
}

// 子组件
export default {
  setup() {
    const registerSocket = inject('registerSocket')
    const socket = new WebSocket('wss://example.com')

    // 向父组件注册以便备份清理
    registerSocket(socket)

    onMounted(() => {
      socket.connect()
    })

    onUnmounted(() => {
      socket.close() // 仍然尝试在此处清理
    })
  }
}
```

```javascript
// 更安全：使用 AbortController 模式处理可取消的操作
export default {
  setup() {
    const abortController = new AbortController()

    onMounted(() => {
      fetch('/api/data', { signal: abortController.signal })
        .then(handleData)
        .catch(err => {
          if (err.name !== 'AbortError') {
            handleError(err)
          }
        })
    })

    onUnmounted(() => {
      // 如果这没有触发，请求会继续但响应会被忽略
      // 不是内存泄漏 - 只是可能浪费了网络请求
      abortController.abort()
    })
  }
}
```

## 测试此问题

```javascript
// 在异步加载期间快速切换组件来测试
async function testUnmountHooks() {
  // 挂载组件 A（具有异步 setup）
  await mountComponent('A')

  // 在 A 完成挂载前立即切换到 B
  await mountComponent('B')

  // 检查 A 的卸载钩子是否触发
  // 它们可能没有！
}
```

## 参考资料
- [Vue.js GitHub Issue #6260](https://github.com/vuejs/core/issues/6260)
- [Vue.js 过渡](https://vuejs.org/guide/built-ins/transition.html)
- [Vue.js 生命周期钩子](https://vuejs.org/guide/essentials/lifecycle.html)
