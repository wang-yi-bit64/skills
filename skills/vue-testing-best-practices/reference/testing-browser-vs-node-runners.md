---
title: 选择基于浏览器的运行器进行样式和 DOM 事件测试
impact: MEDIUM
impactDescription: 基于 Node 的运行器无法测试真实 CSS 行为、原生 DOM 事件、cookie 或计算样式
type: capability
tags: [vue3, testing, component-testing, vitest, browser, jsdom]
---

# 选择基于浏览器的运行器进行样式和 DOM 事件测试

**影响级别：中等** - 基于 Node 的测试运行器（Vitest + jsdom/happy-dom）模拟 DOM，但无法测试真实 CSS 渲染、原生浏览器事件、cookie、计算样式或跨浏览器行为。当这些重要时使用基于浏览器的运行器。

对大多数组件测试使用 Vitest（快速），但在测试视觉/DOM 依赖功能时使用 Vitest 浏览器模式。

## 任务清单

- [ ] 对逻辑重点的组件测试使用 Vitest（node）
- [ ] 对样式依赖的测试使用 Vitest 浏览器模式
- [ ] 对原生事件（focus、drag、resize）使用 Vitest 浏览器模式
- [ ] 对 cookie 和计算 CSS 样式使用 Vitest 浏览器模式
- [ ] 接受浏览器准确性换取更慢的速度

## 何时使用每种方法

### 基于 Node 的运行器（Vitest + happy-dom/jsdom）
适用于：
- 纯逻辑测试
- 状态管理
- 事件发射
- Props/slots 行为
- 大多数组件交互
- 快速的 CI/CD 流水线

```javascript
// vitest.config.js
export default defineConfig({
  test: {
    environment: 'happy-dom',  // or 'jsdom'
  }
})
```

```javascript
// 快速但有限 - 对大多数测试足够
test('button emits click event', async () => {
  const wrapper = mount(Button)
  await wrapper.trigger('click')
  expect(wrapper.emitted('click')).toBeTruthy()
})
```

### Vitest 浏览器模式
需要用于：
- CSS 计算样式验证
- CSS 过渡/动画
- 真实的 focus/blur 行为
- 拖放
- Cookie 操作
- 视口相关行为
- 跨浏览器验证

## Vitest 浏览器模式设置

```bash
npm install -D @vitest/browser playwright
```

```javascript
// vitest.config.js
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    browser: {
      enabled: true,
      name: 'chromium',
      provider: 'playwright',
    },
  },
})
```

```javascript
// Button.browser.test.js
import { render } from 'vitest-browser-vue'
import Button from './Button.vue'

test('has correct hover styling', async () => {
  const { getByRole } = render(Button, { props: { label: 'Click me' } })

  const button = getByRole('button')

  // 检查初始样式
  await expect.element(button).toHaveStyle({
    backgroundColor: 'rgb(59, 130, 246)'  // blue
  })
})

test('maintains focus after click', async () => {
  const { getByRole } = render(Button)

  const button = getByRole('button')
  await button.click()

  await expect.element(button).toHaveFocus()
})
```

## 示例：每种运行器能/不能测试什么

### 样式 - 需要浏览器
```javascript
// Node 运行器：无法验证实际 CSS
test('danger button has red background', () => {
  const wrapper = mount(Button, { props: { variant: 'danger' } })
  // 这只检查类存在，不检查实际颜色
  expect(wrapper.classes()).toContain('bg-red-500')
})

// Vitest 浏览器模式：可以验证计算样式
test('danger button renders red', async () => {
  const { getByRole } = render(Button, { props: { variant: 'danger' } })
  await expect.element(getByRole('button')).toHaveStyle({
    backgroundColor: 'rgb(239, 68, 68)'
  })
})
```

### 计算 CSS 样式 - 需要浏览器
```javascript
// Node 运行器：无法获取真实计算样式
test('button has correct padding', () => {
  const wrapper = mount(Button)
  // getComputedStyle 在 jsdom 中返回空/默认值
  const style = window.getComputedStyle(wrapper.element)
  // style.padding 将是空字符串，不是实际计算值
})

// Vitest 浏览器模式：真实计算样式
test('button has correct padding', async () => {
  const { getByRole } = render(Button)
  const button = getByRole('button')

  await expect.element(button).toHaveStyle({
    padding: '12px 24px'
  })
})
```

### 原生事件 - 需要浏览器
```javascript
// Node 运行器：仅合成事件
test('handles drag and drop', async () => {
  const wrapper = mount(DraggableList)
  // trigger('dragstart') 是合成的 - 可能不如预期工作
  await wrapper.find('.item').trigger('dragstart')
})

// Vitest 浏览器模式：通过 userEvent 的真实原生事件
import { userEvent } from '@vitest/browser/context'

test('reorders items on drag', async () => {
  const { getByTestId } = render(DraggableList)

  const item = getByTestId('item-1')
  const target = getByTestId('item-3')

  await userEvent.dragAndDrop(item, target)

  // 断言重新排序
})
```

## 推荐的测试策略

```javascript
// vitest.config.js - 分离测试配置

export default defineConfig({
  test: {
    // 默认：Node 环境以提高速度
    environment: 'happy-dom',

    // 浏览器测试在单独目录
    include: ['src/**/*.test.{js,ts}'],
  },
})

// 单独运行浏览器测试
// npx vitest --browser.enabled
```

### 目录结构
```
tests/
├── unit/              # 快速的基于 Node 的测试
│   ├── Button.test.js
│   └── useCounter.test.js
├── component/         # 较慢的基于浏览器的测试
│   ├── Button.browser.test.js
│   └── DragDrop.browser.test.js
└── e2e/               # 完整 E2E 测试（Playwright）
    └── user-flow.spec.ts
```

## 参考资料
- [Vue.js 测试 - 组件测试](https://vuejs.org/guide/scaling-up/testing#component-testing)
- [Vitest 浏览器模式](https://vitest.dev/guide/browser.html)
