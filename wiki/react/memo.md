# React.memo

## 本质
`memo` 是 React 核心提供的组件记忆化 API。它让组件在父组件重新渲染时，如果新旧 props 相同，可以跳过这次重新渲染。

## 设计动机
React 默认会在父组件重新渲染时继续渲染子组件。多数情况下这很简单也足够快；但当子组件渲染很昂贵、且经常接收完全相同的 props 时，重复渲染会浪费交互预算。`memo` 提供的是一层有条件的渲染跳过机制。

## 机制
- `memo(Component)` 返回一个 memoized 组件。
- 当父组件重新渲染时，React 会比较该组件的新旧 props；如果 props 没变，就可以复用上一次渲染结果。
- 如果传入的对象、数组或函数每次渲染都是新引用，`memo` 很容易失效；这类值通常需要配合 `useMemo` 或 `useCallback` 稳定引用。
- `memo` 不改变组件语义，也不能修复不纯的渲染逻辑；组件仍然必须保持渲染纯粹。

## 工程场景
- 子组件渲染成本高，并且在交互中经常收到相同 props。
- 细粒度交互较多的界面，例如画布、编辑器、复杂列表中的局部移动或选择。
- 已经用 Profiler 看到某些组件反复渲染且确实影响体验，再定点添加 `memo`。

## 边界
- `memo` 是 React 核心性能优化 API，不是框架能力，也不是默认架构策略。
- 如果 props 总是新引用，`memo` 基本无效；一个“总是新的”值就足以破坏整层记忆化。
- 如果重新渲染导致视觉错误或逻辑错误，应先修复渲染纯度，而不是用 `memo` 掩盖问题。
- 许多性能问题来自不必要的 [useEffect](./use-effect.md) 状态更新链；先减少无意义更新，通常比到处包 `memo` 更重要。
- 启用 React Compiler 后，通常不再需要手写 `React.memo`；这是编译器自动优化能力，不应和传统手写优化混为一谈。

## 相关
- [useMemo](./use-memo.md)
- [useCallback](./use-callback.md)
- [useEffect](./use-effect.md)

## Sources
- [raw/react/memo.md](../../raw/react/memo.md)
