---
name: vue-debug-guides
description: Vue 2.7 调试和错误处理，涵盖运行时错误、警告、异步失败。用于诊断或修复 Vue 问题。
---

Vue 2.7 调试和错误处理，涵盖运行时问题、警告、异步失败。
有关开发最佳实践和常见陷阱，请使用 `vue-best-practices`。

## ⚠️ Vue 2.7 特定问题

- **响应式数组索引：** `arr[0] = x` 不会触发更新，需使用 `Vue.set()` 或 `splice()`
- **响应式属性添加：** 直接添加属性不会触发更新，需使用 `Vue.set()`
- **v-for 与 v-if：** Vue 2 中 v-for 优先级高于 v-if
- **单根节点：** Vue 2 组件必须有单一根节点

### 响应式
- 追踪意外的重渲染和状态更新 → 参见 [reactivity-debugging-hooks](reference/reactivity-debugging-hooks.md)
- Ref 值因缺少 .value 访问而未更新 → 参见 [ref-value-access](reference/ref-value-access.md)
- 解构响应式对象后状态停止更新 → 参见 [reactive-destructuring](reference/reactive-destructuring.md)
- 数组、Map 或 Set 内部的 Ref 未展开 → 参见 [refs-in-collections-need-value](reference/refs-in-collections-need-value.md)
- 嵌套 Ref 在模板中渲染为 [object Object] → 参见 [template-ref-unwrapping-top-level](reference/template-ref-unwrapping-top-level.md)
- 响应式代理身份比较始终返回 false → 参见 [reactivity-proxy-identity-hazard](reference/reactivity-proxy-identity-hazard.md)
- 第三方实例在被代理后出现问题 → 参见 [reactivity-markraw-for-non-reactive](reference/reactivity-markraw-for-non-reactive.md)
- 侦听器意外地每个 tick 只触发一次 → 参见 [reactivity-same-tick-batching](reference/reactivity-same-tick-batching.md)

### 计算属性
- 计算属性 getter 意外触发变更或请求 → 参见 [computed-no-side-effects](reference/computed-no-side-effects.md)
- 变更计算属性值导致更改消失 → 参见 [computed-return-value-readonly](reference/computed-return-value-readonly.md)
- 条件逻辑后计算值从不更新 → 参见 [computed-conditional-dependencies](reference/computed-conditional-dependencies.md)
- 排序或反转数组破坏原始状态 → 参见 [computed-array-mutation](reference/computed-array-mutation.md)
- 向计算属性传递参数失败 → 参见 [computed-no-parameters](reference/computed-no-parameters.md)

### 侦听器
- 异步操作用过期数据覆盖 → 参见 [watch-async-cleanup](reference/watch-async-cleanup.md)
- 在异步回调中创建侦听器 → 参见 [watch-async-creation-memory-leak](reference/watch-async-creation-memory-leak.md)
- 侦听器从不触发响应式对象属性 → 参见 [watch-reactive-property-getter](reference/watch-reactive-property-getter.md)
- 异步 watchEffect 在 await 后错过依赖 → 参见 [watcheffect-async-dependency-tracking](reference/watcheffect-async-dependency-tracking.md)
- DOM 读取在侦听器回调中返回过期值 → 参见 [watch-flush-timing](reference/watch-flush-timing.md)
- 深度侦听器报告相同的旧/新值 → 参见 [watch-deep-same-object-reference](reference/watch-deep-same-object-reference.md)
- watchEffect 在模板 ref 更新前运行 → 参见 [watcheffect-flush-post-for-refs](reference/watcheffect-flush-post-for-refs.md)

### 组件
- 子组件抛出"组件未找到"错误 → 参见 [local-components-not-in-descendants](reference/local-components-not-in-descendants.md)
- 点击监听器在自定义组件上不触发 → 参见 [click-events-on-components](reference/click-events-on-components.md)
- 父组件无法访问 script setup 中的子组件 ref 数据 → 参见 [component-ref-requires-defineexpose](reference/component-ref-requires-defineexpose.md)
- HTML 模板解析破坏 Vue 组件语法 → 参见 [in-dom-template-parsing-caveats](reference/in-dom-template-parsing-caveats.md)
- 命名冲突导致错误的组件渲染 → 参见 [component-naming-conflicts](reference/component-naming-conflicts.md)
- 父样式不适用于多根组件 → 参见 [multi-root-component-class-attrs](reference/multi-root-component-class-attrs.md)

### Props 和 Emits
- defineProps 中引用的变量导致错误 → 参见 [prop-defineprops-scope-limitation](reference/prop-defineprops-scope-limitation.md)
- 组件发出未声明的事件导致警告 → 参见 [declare-emits-for-documentation](reference/declare-emits-for-documentation.md)
- 在函数或条件内使用 defineEmits → 参见 [defineEmits-must-be-top-level](reference/defineEmits-must-be-top-level.md)
- defineEmits 同时有类型和运行时参数 → 参见 [defineEmits-no-runtime-and-type-mixed](reference/defineEmits-no-runtime-and-type-mixed.md)
- 原生事件监听器不响应点击 → 参见 [native-event-collision-with-emits](reference/native-event-collision-with-emits.md)
- 组件事件在点击时触发两次 → 参见 [undeclared-emits-double-firing](reference/undeclared-emits-double-firing.md)

### 模板
- 使用语句时出现模板编译错误 → 参见 [template-expressions-restrictions](reference/template-expressions-restrictions.md)
- "无法读取未定义属性"运行时错误 → 参见 [v-if-null-check-order](reference/v-if-null-check-order.md)
- 动态指令参数不正确工作 → 参见 [dynamic-argument-constraints](reference/dynamic-argument-constraints.md)
- v-else 元素始终无条件渲染 → 参见 [v-else-must-follow-v-if](reference/v-else-must-follow-v-if.md)
- 混合 v-if 和 v-for 导致优先级 bug 和迁移破坏 → 参见 [no-v-if-with-v-for](reference/no-v-if-with-v-for.md)
- 模板函数调用变更状态导致不可预测的重渲染 bug → 参见 [template-functions-no-side-effects](reference/template-functions-no-side-effects.md)
- 循环中的子组件显示未定义数据 → 参见 [v-for-component-props](reference/v-for-component-props.md)
- 排序或反转后数组顺序改变 → 参见 [v-for-computed-reverse-sort](reference/v-for-computed-reverse-sort.md)
- 列表项消失或意外交换状态 → 参见 [v-for-key-attribute](reference/v-for-key-attribute.md)
- 范围迭代出现 off-by-one 错误 → 参见 [v-for-range-starts-at-one](reference/v-for-range-starts-at-one.md)
- v-show 或 v-else 在 template 元素上不工作 → 参见 [v-show-template-limitation](reference/v-show-template-limitation.md)

### 模板 Refs
- 元素被条件隐藏时 Ref 变为 null → 参见 [template-ref-null-with-v-if](reference/template-ref-null-with-v-if.md)
- 循环中 Ref 数组索引与数据数组不匹配 → 参见 [template-ref-v-for-order](reference/template-ref-v-for-order.md)
- 重构模板 ref 名称在代码中静默破坏 → 参见 [use-template-ref-vue35](reference/use-template-ref-vue35.md)

### 表单和 v-model
- 使用 v-model 时初始表单值不显示 → 参见 [v-model-ignores-html-attributes](reference/v-model-ignores-html-attributes.md)
- Textarea 内容更改未更新 ref → 参见 [textarea-no-interpolation](reference/textarea-no-interpolation.md)
- iOS 用户无法选择下拉框第一个选项 → 参见 [select-initial-value-ios-bug](reference/select-initial-value-ios-bug.md)
- 父组件和子组件值不同 → 参见 [define-model-default-value-sync](reference/define-model-default-value-sync.md)
- 对象属性更改未同步到父组件 → 参见 [definemodel-object-mutation-no-emit](reference/definemodel-object-mutation-no-emit.md)
- 中文/日文输入时实时搜索/验证失败 → 参见 [v-model-ime-composition](reference/v-model-ime-composition.md)
- 数字输入返回空字符串而不是零 → 参见 [v-model-number-modifier-behavior](reference/v-model-number-modifier-behavior.md)
- 自定义复选框值在表单中未提交 → 参见 [checkbox-true-false-value-form-submission](reference/checkbox-true-false-value-form-submission.md)

### 事件和修饰符
- 链接多个事件修饰符产生意外结果 → 参见 [event-modifier-order-matters](reference/event-modifier-order-matters.md)
- 键盘快捷键与系统修饰键不触发 → 参见 [keyup-modifier-timing](reference/keyup-modifier-timing.md)
- 键盘快捷键意外触发意外的修饰符组合 → 参见 [exact-modifier-for-precise-shortcuts](reference/exact-modifier-for-precise-shortcuts.md)
- 结合 passive 和 prevent 修饰符破坏事件行为 → 参见 [no-passive-with-prevent](reference/no-passive-with-prevent.md)

### 生命周期
- 未移除事件监听器导致内存泄漏 → 参见 [cleanup-side-effects](reference/cleanup-side-effects.md)
- 组件挂载前 DOM 访问失败 → 参见 [lifecycle-dom-access-timing](reference/lifecycle-dom-access-timing.md)
- 状态更改后 DOM 读取返回过期值 → 参见 [dom-update-timing-nexttick](reference/dom-update-timing-nexttick.md)
- SSR 渲染与客户端水合不同 → 参见 [lifecycle-ssr-awareness](reference/lifecycle-ssr-awareness.md)
- 异步注册的 lifecycle 钩子从不运行 → 参见 [lifecycle-hooks-synchronous-registration](reference/lifecycle-hooks-synchronous-registration.md)

### 插槽
- 在插槽内容中访问子组件数据返回未定义值 → 参见 [slot-render-scope-parent-only](reference/slot-render-scope-parent-only.md)
- 混合具名插槽和作用域插槽导致编译错误 → 参见 [slot-named-scoped-explicit-default](reference/slot-named-scoped-explicit-default.md)
- 在原生 HTML 元素上使用 v-slot 导致编译错误 → 参见 [slot-v-slot-on-components-or-templates-only](reference/slot-v-slot-on-components-or-templates-only.md)
- 隐式默认插槽行为导致意外的内容放置 → 参见 [slot-implicit-default-content](reference/slot-implicit-default-content.md)
- 作用域插槽 props 缺少预期的 name 属性 → 参见 [slot-name-reserved-prop](reference/slot-name-reserved-prop.md)
- 包装器组件破坏子插槽功能 → 参见 [slot-forwarding-to-child-components](reference/slot-forwarding-to-child-components.md)

### Provide/Inject
- 异步操作后调用 provide 静默失败 → 参见 [provide-inject-synchronous-setup](reference/provide-inject-synchronous-setup.md)
- 追踪 provide 的值来自哪里 → 参见 [provide-inject-debugging-challenges](reference/provide-inject-debugging-challenges.md)
- 注入的值在提供者更改时未更新 → 参见 [provide-inject-reactivity-not-automatic](reference/provide-inject-reactivity-not-automatic.md)
- 多个组件共享相同的默认对象 → 参见 [provide-inject-default-value-factory](reference/provide-inject-default-value-factory.md)

### Attrs
- 内部和透传事件处理器都执行 → 参见 [attrs-event-listener-merging](reference/attrs-event-listener-merging.md)
- 显式属性被透传值覆盖 → 参见 [fallthrough-attrs-overwrite-vue3](reference/fallthrough-attrs-overwrite-vue3.md)
- 属性应用到包装器中的错误元素 → 参见 [inheritattrs-false-for-wrapper-components](reference/inheritattrs-false-for-wrapper-components.md)

### 组合式函数
- 组合式函数在 setup 上下文外或异步调用 → 参见 [composable-call-location-restrictions](reference/composable-call-location-restrictions.md)
- 组合式函数的响应式依赖在输入更改时未更新 → 参见 [composable-tovalue-inside-watcheffect](reference/composable-tovalue-inside-watcheffect.md)
- 组合式函数意外变更外部状态 → 参见 [composable-avoid-hidden-side-effects](reference/composable-avoid-hidden-side-effects.md)
- 解构组合式函数返回意外破坏响应式 → 参见 [composable-naming-return-pattern](reference/composable-naming-return-pattern.md)

### 组合式 API
- 异步操作后 lifecycle 钩子静默失败 → 参见 [composition-api-script-setup-async-context](reference/composition-api-script-setup-async-context.md)
- 父组件 ref 无法访问暴露的属性 → 参见 [define-expose-before-await](reference/define-expose-before-await.md)
- 函数式编程模式破坏预期的 Vue 响应式行为 → 参见 [composition-api-not-functional-programming](reference/composition-api-not-functional-programming.md)
- React Hook 心智模型导致错误的组合式 API 使用 → 参见 [composition-api-vs-react-hooks-differences](reference/composition-api-vs-react-hooks-differences.md)

### 动画
- DOM 节点被重用时动画未能触发 → 参见 [animation-key-for-rerender](reference/animation-key-for-rerender.md)
- TransitionGroup 列表更新在负载下感觉卡顿 → 参见 [animation-transitiongroup-performance](reference/animation-transitiongroup-performance.md)

### TypeScript
- 可变 prop 默认值在组件实例间泄漏状态 → 参见 [ts-withdefaults-mutable-factory-function](reference/ts-withdefaults-mutable-factory-function.md)
- reactive() 泛型类型导致 ref 展开不匹配 → 参见 [ts-reactive-no-generic-argument](reference/ts-reactive-no-generic-argument.md)
- 模板 ref 在挂载前或 v-if 卸载后抛出 null 访问错误 → 参见 [ts-template-ref-null-handling](reference/ts-template-ref-null-handling.md)
- 可选布尔 prop 表现为 false 而不是 undefined → 参见 [ts-defineprops-boolean-default-false](reference/ts-defineprops-boolean-default-false.md)
- 导入的 defineProps 类型因无法解析或复杂的类型引用而失败 → 参见 [ts-defineprops-imported-types-limitations](reference/ts-defineprops-imported-types-limitations.md)
- 无类型 DOM 事件处理器在严格 TypeScript 设置下失败 → 参见 [ts-event-handler-explicit-typing](reference/ts-event-handler-explicit-typing.md)
- 动态组件 ref 触发响应式组件警告 → 参见 [ts-shallowref-for-dynamic-components](reference/ts-shallowref-for-dynamic-components.md)
- 联合类型模板表达式在不收窄时类型检查失败 → 参见 [ts-template-type-casting](reference/ts-template-type-casting.md)

### 异步组件
- 路由组件使用 defineAsyncComponent 懒加载配置错误 → 参见 [async-component-vue-router](reference/async-component-vue-router.md)
- 加载组件时网络失败或超时 → 参见 [async-component-error-handling](reference/async-component-error-handling.md)
- 组件重新激活后模板 ref 未定义 → 参见 [async-component-keepalive-ref-issue](reference/async-component-keepalive-ref-issue.md)

### 渲染函数
- 渲染函数输出在状态更改后保持静态 → 参见 [rendering-render-function-return-from-setup](reference/rendering-render-function-return-from-setup.md)
- 重用的 vnode 实例渲染不正确 → 参见 [render-function-vnodes-must-be-unique](reference/render-function-vnodes-must-be-unique.md)
- 字符串组件名渲染为 HTML 元素 → 参见 [rendering-resolve-component-for-string-names](reference/rendering-resolve-component-for-string-names.md)
- 访问 vnode 内部在 Vue 更新时破坏 → 参见 [render-function-avoid-internal-vnode-properties](reference/render-function-avoid-internal-vnode-properties.md)
- Vue 2 渲染函数模式在 Vue 3 中崩溃 → 参见 [rendering-render-function-h-import-vue3](reference/rendering-render-function-h-import-vue3.md)
- h() 中的插槽内容不渲染 → 参见 [rendering-render-function-slots-as-functions](reference/rendering-render-function-slots-as-functions.md)

### KeepAlive
- 嵌套 Vue Router 路由时子组件挂载两次 → 参见 [keepalive-router-nested-double-mount](reference/keepalive-router-nested-double-mount.md)
- 将 KeepAlive 与 Transition 动画结合时内存增长 → 参见 [keepalive-transition-memory-leak](reference/keepalive-transition-memory-leak.md)

### 过渡
- JavaScript 过渡钩子因缺少 done 回调而挂起 → 参见 [transition-js-hooks-done-callback](reference/transition-js-hooks-done-callback.md)
- 移动动画在内联列表元素上失败 → 参见 [transition-group-flip-inline-elements](reference/transition-group-flip-inline-elements.md)
- 列表项跳跃而不是平滑动画 → 参见 [transition-group-move-animation-position-absolute](reference/transition-group-move-animation-position-absolute.md)
- Vue 2 到 Vue 3 TransitionGroup 包装器更改破坏布局 → 参见 [transition-group-no-default-wrapper-vue3](reference/transition-group-no-default-wrapper-vue3.md)
- 嵌套过渡在完成前被切断 → 参见 [transition-nested-duration](reference/transition-nested-duration.md)
- 可复用过渡包装器中的 scoped 样式停止工作 → 参见 [transition-reusable-scoped-style](reference/transition-reusable-scoped-style.md)
- RouterView 过渡在首次渲染时意外动画 → 参见 [transition-router-view-appear](reference/transition-router-view-appear.md)
- 混合 CSS 过渡和动画导致时序问题 → 参见 [transition-type-when-mixed](reference/transition-type-when-mixed.md)
- 快速过渡切换期间错过清理钩子 → 参见 [transition-unmount-hook-timing](reference/transition-unmount-hook-timing.md)

### Teleport
- Teleport 目标元素在 DOM 中未找到 → 参见 [teleport-target-must-exist](reference/teleport-target-must-exist.md)
- 传送内容破坏 SSR 水合 → 参见 [teleport-ssr-hydration](reference/teleport-ssr-hydration.md)
- scoped 样式不适用于传送内容 → 参见 [teleport-scoped-styles-limitation](reference/teleport-scoped-styles-limitation.md)

### Suspense
- 需要处理来自 Suspense 组件的异步错误 → 参见 [suspense-no-builtin-error-handling](reference/suspense-no-builtin-error-handling.md)
- 在服务端渲染中使用 Suspense → 参见 [suspense-ssr-hydration-issues](reference/suspense-ssr-hydration-issues.md)
- 异步组件加载/错误 UI 在 Suspense 下被忽略 → 参见 [async-component-suspense-control](reference/async-component-suspense-control.md)

### SSR
- 服务器和客户端渲染的 HTML 不同 → 参见 [ssr-hydration-mismatch-causes](reference/ssr-hydration-mismatch-causes.md)
- 共享单例 store 导致请求间用户状态泄漏 → 参见 [state-ssr-cross-request-pollution](reference/state-ssr-cross-request-pollution.md)
- 仅浏览器 API 在通用代码路径中崩溃服务端渲染 → 参见 [ssr-platform-specific-apis](reference/ssr-platform-specific-apis.md)

### 性能
- 列表子项因父组件传递不稳定 props 而不必要地重渲染 → 参见 [perf-props-stability-update-optimization](reference/perf-props-stability-update-optimization.md)
- 计算对象尽管值相等仍重新触发效果 → 参见 [perf-computed-object-stability](reference/perf-computed-object-stability.md)

### SFC（单文件组件）
- 尝试从组件脚本块使用命名导出 → 参见 [sfc-named-exports-forbidden](reference/sfc-named-exports-forbidden.md)
- 更改后模板中的变量未更新 → 参见 [sfc-script-setup-reactivity](reference/sfc-script-setup-reactivity.md)
- scoped 样式不适用于子组件元素 → 参见 [sfc-scoped-css-child-component-styling](reference/sfc-scoped-css-child-component-styling.md)
- scoped 样式不适用于动态 v-html 内容 → 参见 [sfc-scoped-css-dynamic-content](reference/sfc-scoped-css-dynamic-content.md)
- scoped 样式不适用于插槽内容 → 参见 [sfc-scoped-css-slot-content](reference/sfc-scoped-css-slot-content.md)
- 动态构建时 Tailwind 类缺失 → 参见 [tailwind-dynamic-class-generation](reference/tailwind-dynamic-class-generation.md)
- 递归组件因名称冲突而不渲染 → 参见 [self-referencing-component-name](reference/self-referencing-component-name.md)

### 插件
- 调试全局属性导致命名冲突的原因 → 参见 [plugin-global-properties-sparingly](reference/plugin-global-properties-sparingly.md)
- 插件不工作或 inject 返回 undefined → 参见 [plugin-install-before-mount](reference/plugin-install-before-mount.md)
- 插件全局属性在基于 setup 的组件中不可用 → 参见 [plugin-prefer-provide-inject-over-global-properties](reference/plugin-prefer-provide-inject-over-global-properties.md)
- 插件类型增强错误破坏 ComponentCustomProperties 类型 → 参见 [plugin-typescript-type-augmentation](reference/plugin-typescript-type-augmentation.md)

### 应用配置
- 挂载调用后应用配置方法不工作 → 参见 [configure-app-before-mount](reference/configure-app-before-mount.md)
- 从 mount() 链接应用配置失败，因为 mount 返回组件实例 → 参见 [mount-return-value](reference/mount-return-value.md)
- 基于 require.context 的组件自动注册在 Vite 中失败 → 参见 [dynamic-component-registration-vite](reference/dynamic-component-registration-vite.md)
