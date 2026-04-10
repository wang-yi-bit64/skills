---
title: 避免仅使用快照测试 - 它们不能证明正确性
impact: MEDIUM
impactDescription: 快照测试只验证结构而不验证功能，导致虚假信心和脆弱的测试
type: best-practice
tags: [vue3, testing, snapshot, vitest, vue-test-utils, anti-pattern]
---

# 避免仅使用快照测试 - 它们不能证明正确性

**影响级别：中等** - 快照测试只验证 HTML 结构没有改变，不能验证组件是否正常工作。完全依赖快照会导致虚假信心，以及在任何重构时测试都会失败，即使功能保持不变。

谨慎使用快照进行回归检测。优先使用测试组件行为的断言。

## 任务清单

- [ ] 不要将快照作为组件行为的唯一断言
- [ ] 将快照用于稳定 UI 组件的回归检测
- [ ] 始终将快照与行为断言配对使用
- [ ] 保持快照小而聚焦（避免整个组件快照）
- [ ] 仔细审查快照差异 - 不要盲目更新
- [ ] 考虑对小而关键的结构使用内联快照

**错误示例：**
```javascript
import { mount } from '@vue/test-utils'
import UserCard from './UserCard.vue'

// 错误：仅快照测试无法证明任何功能
test('UserCard 正确渲染', () => {
  const wrapper = mount(UserCard, {
    props: { user: { name: 'John', email: 'john@example.com' } }
  })

  expect(wrapper.html()).toMatchSnapshot()
})

// 即使以下情况此测试也会通过：
// - 邮箱不可点击
// - 头像无法加载
// - 用户操作完全损坏
// - 可访问性被破坏
```

**正确示例：**
```javascript
import { mount } from '@vue/test-utils'
import UserCard from './UserCard.vue'

// 正确：测试实际行为
test('UserCard 显示用户信息', () => {
  const wrapper = mount(UserCard, {
    props: { user: { name: 'John', email: 'john@example.com' } }
  })

  expect(wrapper.find('[data-testid="user-name"]').text()).toBe('John')
  expect(wrapper.find('[data-testid="user-email"]').text()).toBe('john@example.com')
})

test('UserCard 邮箱链接可点击', async () => {
  const wrapper = mount(UserCard, {
    props: { user: { name: 'John', email: 'john@example.com' } }
  })

  const emailLink = wrapper.find('a[href^="mailto:"]')
  expect(emailLink.exists()).toBe(true)
  expect(emailLink.attributes('href')).toBe('mailto:john@example.com')
})

test('UserCard 点击时发出 select 事件', async () => {
  const wrapper = mount(UserCard, {
    props: { user: { id: 1, name: 'John' } }
  })

  await wrapper.trigger('click')

  expect(wrapper.emitted('select')).toBeTruthy()
  expect(wrapper.emitted('select')[0]).toEqual([{ id: 1, name: 'John' }])
})
```

## 快照何时有用

### 稳定组件的回归检测
```javascript
// 可接受：快照作为额外检查，而非唯一检查
test('ErrorBoundary 渲染错误消息', () => {
  const wrapper = mount(ErrorBoundary, {
    props: { error: new Error('Something went wrong') }
  })

  // 主要断言 - 验证行为
  expect(wrapper.find('.error-title').text()).toBe('Error')
  expect(wrapper.find('.error-message').text()).toContain('Something went wrong')

  // 次要快照 - 捕获意外的結構变化
  expect(wrapper.find('.error-container').html()).toMatchSnapshot()
})
```

### 小结构使用内联快照
```javascript
// 可接受：小而关键结构的内联快照
test('生成正确的列表标记', () => {
  const wrapper = mount(ListItem, { props: { item: 'Test' } })

  expect(wrapper.html()).toMatchInlineSnapshot(`
    "<li class="list-item">Test</li>"
  `)
})
```

### 复杂 SVG 或图标输出
```javascript
// 可接受：复杂生成内容的快照
test('渲染正确的图表 SVG', () => {
  const wrapper = mount(PieChart, {
    props: { data: [30, 40, 30] }
  })

  // 验证关键行为
  expect(wrapper.findAll('path').length).toBe(3)

  // 完整 SVG 结构快照
  expect(wrapper.find('svg').html()).toMatchSnapshot()
})
```

## 快照的更好替代方案

### 测试特定元素
```javascript
// 不要对整个组件进行快照
test('渲染包含所有必需字段的产品', () => {
  const wrapper = mount(ProductCard, {
    props: { product: { name: 'Widget', price: 9.99, inStock: true } }
  })

  expect(wrapper.find('.product-name').text()).toBe('Widget')
  expect(wrapper.find('.product-price').text()).toContain('9.99')
  expect(wrapper.find('.in-stock-badge').exists()).toBe(true)
})
```

### 测试 CSS 类以验证样式
```javascript
test('错误时应用危险样式', () => {
  const wrapper = mount(Alert, {
    props: { type: 'error', message: 'Failed!' }
  })

  expect(wrapper.classes()).toContain('alert-danger')
  expect(wrapper.find('.alert-icon').classes()).toContain('icon-error')
})
```

### 使用 Testing Library 查询
```javascript
import { render, screen } from '@testing-library/vue'

test('表单有可访问的标签', () => {
  render(LoginForm)

  // Testing Library 查询验证可访问性
  expect(screen.getByLabelText('Email')).toBeInTheDocument()
  expect(screen.getByLabelText('Password')).toBeInTheDocument()
  expect(screen.getByRole('button', { name: 'Sign In' })).toBeInTheDocument()
})
```

## 快照反模式

```javascript
// 反模式：整个组件快照
test('页面渲染', () => {
  const wrapper = mount(EntirePageComponent)
  expect(wrapper.html()).toMatchSnapshot()  // 500+ 行 HTML
})

// 反模式：动态内容的快照
test('显示当前日期', () => {
  const wrapper = mount(DateDisplay)
  expect(wrapper.html()).toMatchSnapshot()  // 每天都会失败！
})

// 反模式：每次测试后快照
test('按钮工作正常', async () => {
  const wrapper = mount(Counter)
  await wrapper.find('button').trigger('click')
  expect(wrapper.html()).toMatchSnapshot()  // 冗余
})
```

## 参考资料
- [Vue.js 测试指南 - 不需要测试什么](https://vuejs.org/guide/scaling-up/testing)
- [有效的快照测试](https://kentcdodds.com/blog/effective-snapshot-testing)
- [Vitest 快照测试](https://vitest.dev/guide/snapshot.html)
