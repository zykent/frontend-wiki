# React useCallback 面试回答

## 40-60s 标准回答
`useCallback` 是 React 核心里的性能优化 Hook，用来在渲染之间缓存函数引用。组件重新渲染时，组件体内声明的函数默认会重新创建；如果这个函数被传给 `React.memo` 子组件，或者被放进 `useEffect`、`useMemo` 等 Hook 的依赖数组里，函数引用变化就可能导致额外渲染或副作用重复执行。

`useCallback(fn, deps)` 会用 `Object.is` 比较依赖。依赖不变时返回上一次的函数引用；依赖变化时返回本次的新函数。它和 `useMemo` 的关系可以理解为：`useMemo` 缓存计算结果，`useCallback` 缓存函数本身。

它不是默认必用的优化。只有当稳定函数引用真的影响 memoized 子组件、Hook 依赖，或自定义 Hook API 时才值得使用。依赖写错仍然会造成 stale closure，所以正确依赖比“包一层 useCallback”更重要。

## 常见追问
- `useCallback` 和 `useMemo` 有什么区别？
- 为什么 `React.memo` 子组件接收函数 prop 时仍然会重渲染？
- `useCallback` 能解决 stale closure 吗？
- 什么情况下不应该使用 `useCallback`？
- React Compiler 出现后还需要手写 `useCallback` 吗？

## 一句话总结
`useCallback` 缓存函数引用，主要服务于引用稳定性，而不是让函数执行更快。

## Sources
- [useCallback](../../react/use-callback.md)
- [raw/react/useCallback.md](../../../raw/react/useCallback.md)
