---
title: Teleported 内容需要特殊测试方法
impact: MEDIUM
impactDescription: Vue Test Utils 无法使用标准 wrapper.find() 方法找到 teleported 内容
type: gotcha
tags: [vue3, teleport, testing, vue-test-utils]
---

# Teleported 内容需要特殊测试方法

**影响级别：中等** - Vue Test Utils 将查询作用域限定在挂载的组件。Teleported 内容在组件 DOM 树外渲染，所以 `wrapper.find()` 无法定位它。这导致测试失败和困惑。

## 任务清单

- [ ] 在单元测试中存根 Teleport 以将内容保留在组件树中
- [ ] 对于使用真实 Teleport 的集成测试，使用 `document.body` 查询
- [ ] 考虑使用 `getComponent()` 而不是 DOM 查询来查找 teleported 组件

**问题 - 标准测试失败：**
```vue
<!-- Modal.vue -->
<template>
  <button @click="open = true">Open</button>
  <Teleport to="body">
    <div v-if="open" class="modal" data-testid="modal">
      <input type="text" data-testid="modal-input" />
    </div>
  </Teleport>
</template>
```

```ts
// Modal.spec.ts - 问题
import { mount } from '@vue/test-utils'
import Modal from './Modal.vue'

test('modal input exists', async () => {
  const wrapper = mount(Modal)
  await wrapper.find('button').trigger('click')

  // 失败：Teleported 内容不在 wrapper 的 DOM 树中
  expect(wrapper.find('[data-testid="modal-input"]').exists()).toBe(true)
})
```

**解决方案 1 - 存根 Teleport：**
```ts
import { mount } from '@vue/test-utils'
import Modal from './Modal.vue'

test('modal input exists', async () => {
  const wrapper = mount(Modal, {
    global: {
      stubs: {
        // 存根 teleport 以内联渲染内容
        Teleport: true
      }
    }
  })

  await wrapper.find('button').trigger('click')

  // 有效：内容在 wrapper 内渲染
  expect(wrapper.find('[data-testid="modal-input"]').exists()).toBe(true)
})
```

**解决方案 2 - 查询 Document Body：**
```ts
import { mount } from '@vue/test-utils'
import Modal from './Modal.vue'

test('modal renders to body', async () => {
  const wrapper = mount(Modal, {
    attachTo: document.body  // Teleport 工作需要
  })

  await wrapper.find('button').trigger('click')

  // 查询实际 DOM
  const modal = document.querySelector('[data-testid="modal"]')
  expect(modal).toBeTruthy()

  const input = document.querySelector('[data-testid="modal-input"]')
  expect(input).toBeTruthy()

  // 清理
  wrapper.unmount()
})
```

**解决方案 3 - 带内容访问的自定义 Teleport 存根：**
```ts
import { mount, config } from '@vue/test-utils'
import { h, Teleport } from 'vue'
import Modal from './Modal.vue'

// 自定义存根以可测试的方式渲染内容
const TeleportStub = {
  setup(props, { slots }) {
    return () => h('div', { class: 'teleport-stub' }, slots.default?.())
  }
}

test('modal with custom stub', async () => {
  const wrapper = mount(Modal, {
    global: {
      stubs: {
        Teleport: TeleportStub
      }
    }
  })

  await wrapper.find('button').trigger('click')

  // 内容在 .teleport-stub 内
  expect(wrapper.find('.teleport-stub [data-testid="modal-input"]').exists()).toBe(true)
})
```

## 测试 Vue Final Modal 和 UI 库

Vue Final Modal 等库在内部使用 Teleport，导致测试失败：

```ts
// 问题：Vue Final Modal teleports 到 body
import { VueFinalModal } from 'vue-final-modal'

test('modal content', async () => {
  const wrapper = mount(MyComponent, {
    global: {
      stubs: {
        // 存根 modal 组件以避免 teleport 问题
        VueFinalModal: true
      }
    }
  })
})
```

## E2E 测试（Cypress、Playwright）

E2E 测试查询实际 DOM，所以 Teleport 自然工作：

```ts
// Cypress
it('opens modal', () => {
  cy.visit('/page-with-modal')
  cy.get('button').click()

  // 有效：Cypress 查询实际 DOM
  cy.get('[data-testid="modal"]').should('be.visible')
})
```

## 参考资料
- [Vue Test Utils - Teleport](https://test-utils.vuejs.org/guide/advanced/teleport)
- [Vue Test Utils - Stubs](https://test-utils.vuejs.org/guide/advanced/stubs-shallow-mount)
