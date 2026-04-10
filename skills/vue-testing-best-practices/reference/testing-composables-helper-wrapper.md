---
title: 使用宿主组件包装器测试复杂组合式函数
impact: MEDIUM
impactDescription: 使用生命周期钩子或 provide/inject 的组合式函数在没有组件上下文的情况下直接测试会失败
type: capability
tags: [vue3, testing, composables, vitest, lifecycle-hooks, provide-inject]
---

# 使用宿主组件包装器测试复杂组合式函数

**影响级别：中等** - 使用 Vue 生命周期钩子（`onMounted`、`onUnmounted`）或依赖注入（`inject`）的组合式函数需要组件上下文才能正常工作。直接测试它们会导致错误或行为不正确。

仅使用响应式 API 的简单组合式函数可以直接测试。复杂组合式函数需要一个创建宿主组件上下文的辅助函数。

## 任务清单

- [ ] 识别组合式函数是否使用生命周期钩子或 inject
- [ ] 简单组合式函数（仅使用 refs、computed）：直接测试
- [ ] 复杂组合式函数：使用 `withSetup` 辅助函数模式
- [ ] 每个测试后通过卸载测试应用进行清理
- [ ] 使用 `app.provide()` 模拟注入的依赖

**简单组合式函数 - 直接测试：**
```javascript
// composables/useCounter.js
import { ref, computed } from 'vue'

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  const doubled = computed(() => count.value * 2)
  const increment = () => count.value++

  return { count, doubled, increment }
}
```

```javascript
// useCounter.test.js
import { describe, it, expect } from 'vitest'
import { useCounter } from './useCounter'

// 正确：简单组合式函数可以直接测试
describe('useCounter', () => {
  it('使用默认值初始化', () => {
    const { count } = useCounter()
    expect(count.value).toBe(0)
  })

  it('递增计数', () => {
    const { count, increment } = useCounter()
    increment()
    expect(count.value).toBe(1)
  })

  it('计算双倍值', () => {
    const { count, doubled, increment } = useCounter(5)
    expect(doubled.value).toBe(10)
    increment()
    expect(doubled.value).toBe(12)
  })
})
```

**复杂组合式函数 - 使用宿主包装器：**
```javascript
// composables/useFetch.js
import { ref, onMounted, onUnmounted, inject } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const error = ref(null)
  const loading = ref(true)
  let controller = null

  // 使用 inject - 需要组件上下文
  const apiClient = inject('apiClient')

  // 使用生命周期钩子 - 需要组件上下文
  onMounted(async () => {
    controller = new AbortController()
    try {
      const response = await apiClient.get(url, { signal: controller.signal })
      data.value = response.data
    } catch (e) {
      if (e.name !== 'AbortError') error.value = e
    } finally {
      loading.value = false
    }
  })

  onUnmounted(() => {
    controller?.abort()
  })

  return { data, error, loading }
}
```

```javascript
// test-utils.js
import { createApp } from 'vue'

/**
 * 用于测试需要组件上下文的组合式函数的辅助函数
 */
export function withSetup(composable) {
  let result

  const app = createApp({
    setup() {
      result = composable()
      // 返回渲染函数以抑制警告
      return () => {}
    }
  })

  app.mount(document.createElement('div'))

  return [result, app]
}
```

```javascript
// useFetch.test.js
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest'
import { flushPromises } from '@vue/test-utils'
import { withSetup } from './test-utils'
import { useFetch } from './useFetch'

describe('useFetch', () => {
  let app
  const mockApiClient = {
    get: vi.fn()
  }

  afterEach(() => {
    // 重要：清理以触发 onUnmounted
    app?.unmount()
  })

  it('挂载时获取数据', async () => {
    mockApiClient.get.mockResolvedValue({ data: { id: 1, name: 'Test' } })

    const [result, testApp] = withSetup(() => useFetch('/api/test'))
    app = testApp

    // 提供模拟的依赖
    app.provide('apiClient', mockApiClient)

    // 等待异步操作完成
    await flushPromises()

    expect(result.data.value).toEqual({ id: 1, name: 'Test' })
    expect(result.loading.value).toBe(false)
    expect(result.error.value).toBeNull()
  })

  it('处理错误', async () => {
    const testError = new Error('Network error')
    mockApiClient.get.mockRejectedValue(testError)

    const [result, testApp] = withSetup(() => useFetch('/api/test'))
    app = testApp
    app.provide('apiClient', mockApiClient)

    await flushPromises()

    expect(result.error.value).toBe(testError)
    expect(result.data.value).toBeNull()
  })
})
```

## 支持 Provide 的增强版 withSetup 辅助函数
```javascript
// test-utils.js
export function withSetup(composable, options = {}) {
  let result

  const app = createApp({
    setup() {
      result = composable()
      return () => {}
    }
  })

  // 挂载前应用全局 provides
  if (options.provide) {
    Object.entries(options.provide).forEach(([key, value]) => {
      app.provide(key, value)
    })
  }

  app.mount(document.createElement('div'))

  return [result, app]
}

// 使用方法
const [result, app] = withSetup(() => useMyComposable(), {
  provide: {
    apiClient: mockApiClient,
    currentUser: { id: 1, name: 'Test User' }
  }
})
```

## 使用 @vue/test-utils mount 测试
```javascript
import { mount } from '@vue/test-utils'
import { defineComponent } from 'vue'
import { useFetch } from './useFetch'

test('在组件上下文中使用 useFetch', async () => {
  const TestComponent = defineComponent({
    setup() {
      const { data, loading } = useFetch('/api/users')
      return { data, loading }
    },
    template: '<div>{{ loading ? "Loading..." : data }}</div>'
  })

  const wrapper = mount(TestComponent, {
    global: {
      provide: {
        apiClient: mockApiClient
      }
    }
  })

  await flushPromises()
  expect(wrapper.text()).toContain('Test data')
})
```

## 参考资料
- [Vue.js 测试指南 - 测试组合式函数](https://vuejs.org/guide/scaling-up/testing#testing-composables)
- [Vue Test Utils - 挂载组件](https://test-utils.vuejs.org/guide/)
