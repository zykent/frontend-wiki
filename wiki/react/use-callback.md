# useCallback

## 本质
`useCallback` 是 React 核心提供的性能优化 Hook，用来在多次渲染之间缓存一个函数引用。它缓存的是函数本身，而不是函数执行结果。

## 设计动机
React 组件每次渲染都会重新执行组件函数，组件内部声明的函数也会重新创建。多数时候这不是问题；但当这个函数被传给经过 [React.memo](./memo.md) 包裹的子组件，或作为其他 Hook 的依赖时，新的函数引用会让“引用是否稳定”变成影响渲染和副作用的因素。

`useCallback` 的目标不是让函数执行更快，而是在依赖没有变化时保留同一个函数引用，减少不必要的子组件重渲染或依赖变化。

## 机制
- `useCallback(fn, deps)` 在首次渲染时返回传入的函数。
- 后续渲染时，React 使用 `Object.is` 比较依赖数组中的每一项。
- 如果依赖都没有变化，React 返回上一次缓存的函数引用。
- 如果任一依赖变化，React 返回本次渲染传入的新函数，并把它缓存起来。
- 依赖数组必须包含函数内部读取的响应式值，例如 props、state、组件内变量和函数。

可以把 `useCallback(fn, deps)` 理解为 `useMemo(() => fn, deps)` 的专用形式：前者缓存函数引用，后者缓存计算结果。

## 工程场景
- 把回调传给 [React.memo](./memo.md) 包裹的子组件，并且该子组件确实因为函数 prop 变化而重渲染。
- 回调会作为 [useEffect](./use-effect.md)、[useMemo](./use-memo.md) 或其他 Hook 的依赖，需要避免因为函数引用每次变化而反复触发。
- 自定义 Hook 暴露回调时，希望调用方拿到稳定引用，便于组合 memoization。

使用前应先确认性能问题或依赖稳定性问题真实存在；否则普通内联函数通常更简单。

## 边界
- `useCallback` 不会阻止函数内部读取到旧值；依赖写错仍然会造成 stale closure。
- 它不减少函数创建本身的语义成本，只是让 React 在依赖不变时复用旧引用。
- 如果接收方没有做引用比较，例如子组件没有使用 `React.memo`，单独使用 `useCallback` 通常没有收益。
- React Compiler 可以自动处理一部分值和函数的记忆化，但这不等同于所有场景都不需要理解 `useCallback` 的依赖边界。

## 相关
- [useMemo](./use-memo.md)
- [React.memo](./memo.md)
- [useEffect](./use-effect.md)

## Sources
- [raw/react/useCallback.md](../../raw/react/useCallback.md)
