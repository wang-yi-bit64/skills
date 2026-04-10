---
title: 使用黑盒方法测试组件 - 关注行为而非实现
impact: HIGH
impactDescription: 了解实现细节的测试在重构期间变得脆弱，导致高维护负担
type: best-practice
tags: [vue3, testing, component-testing, vitest, vue-test-utils, blackbox]
---

# 使用黑盒方法测试组件 - 关注行为而非实现

**影响级别：高** - 依赖实现细节（内部状态、私有方法、组件结构）的测试在重构期间会中断，即使功能保持正确。这导致假阴性和高测试维护负担。

遵循 Kent C. Dodds 的测试理念："你的测试越像你的软件的使用方式，它们给你的信心就越多。"

## 任务清单

- [ ] 测试组件做什么，而不是它怎么做
- [ ] 通过用户可见的属性（文本、role、testid）查询元素
- [ ] 模拟用户交互（click、type）而不是直接调用方法
- [ ] 对渲染输出、发出事件和可见状态更改进行断言
- [ ] 避免访问组件内部状态或私有方法
- [ ] 为没有语义含义的元素使用 data-testid 属性

**错误示例：**
```javascript
import { mount } from '@vue/test-utils'
import Counter from './Counter.vue'

// 错误：测试实现细节
test('counter increments', async () => {
  const wrapper = mount(Counter)

  // 直接访问内部状态
  expect(wrapper.vm.count).toBe(0)

  // 调用内部方法而不是模拟用户操作
  wrapper.vm.increment()

  // 检查内部状态而不是可见输出
  expect(wrapper.vm.count).toBe(1)
})

// 错误：测试组件结构
test('has increment button', () => {
  const wrapper = mount(Counter)

  // 测试实现细节 - 如果按钮变成锚点怎么办？
  expect(wrapper.find('button').exists()).toBe(true)
})
```

**正确示例：**
```javascript
import { mount } from '@vue/test-utils'
import Counter from './Counter.vue'

// 正确：像用户一样测试行为
test('counter displays updated value after clicking increment', async () => {
  const wrapper = mount(Counter, {
    props: { max: 10 }
  })

  // 断言初始可见状态
  expect(wrapper.find('[data-testid="counter-value"]').text()).toContain('0')

  // 模拟用户操作
  await wrapper.find('[data-testid="increment-button"]').trigger('click')

  // 断言可见结果
  expect(wrapper.find('[data-testid="counter-value"]').text()).toContain('1')
})

// 正确：测试发出的事件（公共 API）
test('emits change event with new value when incremented', async () => {
  const wrapper = mount(Counter)

  await wrapper.find('[data-testid="increment-button"]').trigger('click')

  expect(wrapper.emitted('change')).toHaveLength(1)
  expect(wrapper.emitted('change')[0]).toEqual([1])
})
```

## 使用 @testing-library/vue 进行更好的黑盒测试

```javascript
import { render, screen, fireEvent } from '@testing-library/vue'
import Counter from './Counter.vue'

// Testing Library 鼓励可访问的、以用户为中心的查询
test('increments counter on button click', async () => {
  render(Counter)

  // 通过 role 查询 - 屏幕阅读器看到的方式
  const button = screen.getByRole('button', { name: /increment/i })
  const display = screen.getByText('0')

  await fireEvent.click(button)

  expect(screen.getByText('1')).toBeInTheDocument()
})
```

## 测试什么 vs 不测试什么

### 应该测试（公共接口）
```javascript
// Props 影响渲染输出
test('shows title from props', () => {
  const wrapper = mount(Card, {
    props: { title: 'Hello World' }
  })
  expect(wrapper.text()).toContain('Hello World')
})

// Slots 正确渲染
test('renders slot content', () => {
  const wrapper = mount(Card, {
    slots: { default: '<p>Slot content</p>' }
  })
  expect(wrapper.text()).toContain('Slot content')
})

// 发出的事件
test('emits close event when X clicked', async () => {
  const wrapper = mount(Modal)
  await wrapper.find('[data-testid="close-button"]').trigger('click')
  expect(wrapper.emitted('close')).toBeTruthy()
})
```

### 不应该测试（实现细节）
```javascript
// 不要测试内部 computed 属性
// 不要测试内部方法
// 不要测试组件选项/setup 内部
// 不要测试是否渲染了特定的子组件（除非关键）
// 不要完全依赖快照测试来验证正确性
```

## 参考资料
- [Vue.js 测试指南](https://vuejs.org/guide/scaling-up/testing)
- [Vue Test Utils - 测试理念](https://test-utils.vuejs.org/guide/)
- [Testing Library 指导原则](https://testing-library.com/docs/guiding-principles)
