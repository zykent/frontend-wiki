# Frontend Wiki

## React
- [useState](./react/use-state.md): 组件级局部状态的最小能力；关注“保存值 + 触发下一次渲染”。
- [useReducer](./react/use-reducer.md): 把复杂状态更新逻辑收拢到 reducer；适合多状态耦合与事件分支复杂的场景。
- [状态更新模式](./react/state-update-patterns.md): 区分值更新与函数式更新，理解状态快照和多次更新。
- [useEffect](./react/use-effect.md): 让组件与外部系统同步；关注 setup、cleanup 与依赖数组。
- [useLayoutEffect](./react/use-layout-effect.md): 在浏览器绘制前完成 layout 相关副作用；谨慎用于测量和避免闪烁。
- [useMemo](./react/use-memo.md): 按依赖缓存计算结果；适合昂贵派生值与稳定传给 memo 组件的引用。
- [React.memo](./react/memo.md): 在 props 相同时跳过组件重渲染；适合经 Profiler 验证的定点性能优化。
- [useCallback](./react/use-callback.md): 在依赖不变时缓存函数引用，常用于稳定传给 `React.memo` 子组件或 Hook 依赖的回调。

## Interviews
- [React useState 面试回答](./interviews/react/use-state.md): 面向 40-60s 口述的 `useState` 核心回答与追问。
- [React useEffect 面试回答](./interviews/react/use-effect.md): 面向 40-60s 口述的 `useEffect` 同步模型、依赖数组与 cleanup。
- [React useLayoutEffect 面试回答](./interviews/react/use-layout-effect.md): 面向 40-60s 口述的绘制前布局同步、适用场景与性能边界。
- [React useMemo 面试回答](./interviews/react/use-memo.md): 面向 40-60s 口述的 `useMemo` 计算缓存、依赖比较与性能边界。
- [React.memo 面试回答](./interviews/react/memo.md): 面向 40-60s 口述的 `memo` 适用场景、失效原因与 Compiler 边界。
- [React useCallback 面试回答](./interviews/react/use-callback.md): 面向 40-60s 口述的 `useCallback` 引用稳定性、适用场景与边界。
