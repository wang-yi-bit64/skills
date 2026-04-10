# 异步组件错误处理

## 规则

始终使用 `errorComponent` 和/或 `onError` 回调为异步组件配置错误处理。如果没有正确的错误处理，失败的组件加载可能会让 UI 处于未定义状态，并且没有用户反馈。

## 为什么这很重要

网络故障、超时和服务器错误在生产环境中很常见。如果没有错误处理，用户会看到空白区域或破碎的 UI，没有关于哪里出错或如何恢复的提示。

## 错误代码

```vue
<script setup>
import { defineAsyncComponent } from 'vue'

// 没有错误处理 - 静默失败
const AsyncWidget = defineAsyncComponent(() =>
  import('./Widget.vue')
)
</script>
```

```vue
<script setup>
import { defineAsyncComponent } from 'vue'

// isLoading 在错误时永远不会变为 false - 无限加载
const isLoading = ref(true)
const Widget = defineAsyncComponent({
  loader: () => import('./Widget.vue').finally(() => {
    isLoading.value = false  // 只在成功时运行
  })
})
</script>
```

## 正确代码

```vue
<script setup>
import { defineAsyncComponent } from 'vue'
import LoadingSpinner from './LoadingSpinner.vue'
import ErrorDisplay from './ErrorDisplay.vue'

const AsyncWidget = defineAsyncComponent({
  loader: () => import('./Widget.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200,    // 防止加载闪烁
  timeout: 10000 // 10 秒后显示错误
})
</script>
```

```vue
<script setup>
import { defineAsyncComponent } from 'vue'

// 使用 onError 的重试逻辑
const AsyncWidget = defineAsyncComponent({
  loader: () => import('./Widget.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  onError(error, retry, fail, attempts) {
    if (attempts <= 3) {
      // 最多重试 3 次
      retry()
    } else {
      // 放弃并显示错误组件
      fail()
    }
  }
})
</script>
```

```vue
<script setup>
import { defineAsyncComponent } from 'vue'

// Fallback 组件模式 - 在 loader 中捕获
const AsyncWidget = defineAsyncComponent(() =>
  import('./Widget.vue').catch(() => import('./WidgetFallback.vue'))
)
</script>
```

## onError 回调参数

`onError` 回调接收四个参数：

| 参数 | 类型 | 描述 |
|------|------|------|
| `error` | `Error` | 导致加载失败的错误 |
| `retry` | `Function` | 调用以重试加载组件 |
| `fail` | `Function` | 调用以放弃并显示 errorComponent |
| `attempts` | `number` | 到目前为止的加载尝试次数 |

## 关键点

1. 始终为生产应用程序提供 `errorComponent`
2. 使用 `timeout` 防止无限加载状态
3. 对于临时网络问题，考虑使用 `onError` 进行重试逻辑
4. `delay` 选项（默认 200ms）防止快速网络上的加载闪烁
5. 当你想要无缝降级时使用 fallback 模式（`.catch()` 在 loader 中）

## SSR 警告

在 SSR 中使用 `onError` 可能在某些配置中导致问题，可能导致无限加载。在 SSR 环境中彻底测试。

## 参考资料

- [Vue.js 异步组件文档](https://vuejs.org/guide/components/async)
- [处理异步组件加载错误](https://awad.dev/blog/handling-async-component-loading-errors/)
