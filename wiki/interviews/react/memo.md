# React.memo 回答

## 40-60s 标准回答
`React.memo` 是 React 核心里的组件记忆化 API。默认情况下，父组件重新渲染时子组件也会重新渲染；用 `memo(Component)` 包一层后，如果子组件的新旧 props 相同，React 可以跳过这次子组件渲染。

我不会把它当成默认写法。它主要适合渲染成本高、又经常收到相同 props 的组件，比如细粒度交互很多的编辑器、画布或复杂列表。它也有明显边界：如果 props 里每次都传新的对象、数组或函数，`memo` 很容易失效，这时可能要配合 `useMemo` 或 `useCallback`。工程上应该先保证渲染纯粹、减少不必要的状态提升和 effect 更新链，再用 Profiler 定位真正需要优化的组件。

## 常见追问
- `memo` 解决什么问题？在 props 没变时跳过子组件由父组件重渲染带来的重复渲染。
- 应该到处加 `memo` 吗？不应该。只有组件渲染昂贵、props 经常相同、且性能确实受影响时才有明显价值。
- 为什么传对象或函数会让 `memo` 失效？因为它比较的是 props 是否变化；渲染期间新建的对象或函数通常是新引用。
- `memo` 能修复渲染 bug 吗？不能。重新渲染出错通常说明渲染逻辑不纯，应修 bug，而不是加记忆化。
- React Compiler 下还需要手写 `React.memo` 吗？启用 React Compiler 后通常不需要，因为编译器会自动做类似的重渲染优化。

## 一句话总结
`React.memo` 是定点跳过相同 props 重渲染的性能优化，不是组件设计的默认护身符。

## Sources
- [React.memo](../../react/memo.md)
- [raw/react/memo.md](../../../raw/react/memo.md)
