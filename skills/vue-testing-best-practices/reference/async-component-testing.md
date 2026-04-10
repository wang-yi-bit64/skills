---
title: 使用 flushPromises 测试异步组件
impact: HIGH
impactDescription: 不等待异步操作会导致在组件渲染之前进行断言，产生假阴性
type: gotcha
tags: [vue3, testing, async, defineAsyncComponent, flushPromises, vitest]
---

# 使用 flushPromises 测试异步组件

**影响级别：高** - 测试使用 `defineAsyncComponent` 创建的异步组件时，必须使用 `await flushPromises()` 确保组件加载后再进行断言。Vue 异步更新 DOM，所以不等待这些更新的测试会在组件渲染之前进行断言。

## 任务清单

- [ ] 在测试异步组件的函数中使用 `async/await`
- [ ] 在挂载异步组件后调用 `await flushPromises()`
- [ ] 在 `flushPromises()` 之前进行断言来测试加载状态
- [ ] 使用 `defineAsyncComponent` 中被拒绝的 Promise 测试错误状态
- [ ] 使用 `await` 调用 `trigger()`，因为它返回 Promise

**错误示例：**

```javascript
import { mount } from '@vue/test-utils'
import { defineAsyncComponent } from 'vue'

const AsyncWidget = defineAsyncComponent(() =>
  import('./Widget.vue')
)

test('renders async component', () => {
  const wrapper = mount(AsyncWidget)

  // 失败：组件尚未加载
  expect(wrapper.text()).toContain('Widget Content')
})
```

**正确示例：**

```javascript
import { mount, flushPromises } from '@vue/test-utils'
import { defineAsyncComponent, nextTick } from 'vue'

const AsyncWidget = defineAsyncComponent(() =>
  import('./Widget.vue')
)

test('renders async component', async () => {
  const wrapper = mount(AsyncWidget)

  // 等待异步组件加载
  await flushPromises()

  expect(wrapper.text()).toContain('Widget Content')
})

test('shows loading state initially', async () => {
  const AsyncWithLoading = defineAsyncComponent({
    loader: () => import('./Widget.vue'),
    loadingComponent: { template: '<div>Loading...</div>' },
    delay: 0
  })

  const wrapper = mount(AsyncWithLoading)

  // 立即检查加载状态
  expect(wrapper.text()).toContain('Loading...')

  // 等待组件加载
  await flushPromises()

  // 检查最终状态
  expect(wrapper.text()).toContain('Widget Content')
})
```

## 使用 Suspense 测试

```javascript
import { mount, flushPromises } from '@vue/test-utils'
import { Suspense, defineAsyncComponent, h } from 'vue'

const AsyncWidget = defineAsyncComponent(() =>
  import('./Widget.vue')
)

test('renders async component with Suspense', async () => {
  const wrapper = mount({
    components: { AsyncWidget },
    template: `
      <Suspense>
        <AsyncWidget />
        <template #fallback>
          <div>Loading...</div>
        </template>
      </Suspense>
    `
  })

  // 初始显示 fallback
  expect(wrapper.text()).toContain('Loading...')

  // 等待异步解析
  await flushPromises()

  // 现在显示实际内容
  expect(wrapper.text()).toContain('Widget Content')
})
```

## 测试错误状态

```javascript
import { mount, flushPromises } from '@vue/test-utils'
import { defineAsyncComponent } from 'vue'

test('shows error component on load failure', async () => {
  const AsyncWithError = defineAsyncComponent({
    loader: () => Promise.reject(new Error('Failed to load')),
    errorComponent: { template: '<div>Error loading component</div>' }
  })

  const wrapper = mount(AsyncWithError)

  await flushPromises()

  expect(wrapper.text()).toContain('Error loading component')
})
```

## 工具函数参考

| 工具函数 | 用途 |
|---------|---------|
| `await flushPromises()` | 解析所有待处理的 Promise |
| `await nextTick()` | 等待 Vue 的下一个 DOM 更新周期 |
| `await wrapper.trigger('click')` | 触发事件并等待更新 |

## 动态导入处理

**注意：** 动态导入（`import('./File.vue')`）可能需要在测试环境中除了 `flushPromises()` 之外进行额外处理。Vitest 等测试运行器处理模块解析的方式与运行时打包器不同，这可能导致动态导入的时序问题。如果单独的 `flushPromises()` 不能解析组件，考虑：

- 模拟动态导入以同步返回组件
- 连续使用多个 `await flushPromises()` 调用
- 在 `waitFor()` 或重试工具中包装断言
- 配置测试运行器的模块解析设置

```javascript
// 如果 flushPromises() 不够，模拟导入
vi.mock('./Widget.vue', () => ({
  default: { template: '<div>Widget Content</div>' }
}))

// 或者为嵌套异步操作使用多个 flush 调用
await flushPromises()
await flushPromises()
```

## 参考资料

- [Vue Test Utils - 异步行为](https://test-utils.vuejs.org/guide/advanced/async-suspense)
- [Vue.js 异步组件文档](https://vuejs.org/guide/components/async)
