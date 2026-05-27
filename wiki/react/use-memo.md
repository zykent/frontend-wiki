# useMemo

## 本质
`useMemo` 是 React 核心提供的 Hook，用来在多次渲染之间缓存一次计算的结果。它缓存的是“值”，不是函数本身。

## 设计动机
组件重新渲染时，函数体会重新执行。如果某个派生值计算成本高，或者这个派生值需要作为稳定引用传给 [React.memo](./memo.md) 组件，重复创建会浪费性能预算，也可能让下游记忆化失效。`useMemo` 提供的是按依赖失效的计算缓存。

## 机制
- `useMemo(() => calculation, deps)` 接收一个无参数计算函数和一个依赖数组。
- 初次渲染时，React 执行计算函数，并把返回值作为 memoized value。
- 后续渲染时，React 用 `Object.is` 比较依赖数组中的每一项；依赖都没变就复用旧值，否则重新执行计算函数。
- 计算函数应该保持纯粹，只负责返回派生值；不要把副作用放进 `useMemo`。

## 工程场景
- 缓存昂贵的派生计算，例如过滤、排序、格式化大量数据。
- 稳定对象或数组引用，让传给 [React.memo](./memo.md) 子组件的 props 不会每次渲染都变成新引用。
- 和 [useCallback](./use-callback.md) 区分：`useMemo` 缓存函数调用结果；`useCallback` 缓存函数本身。

## 边界
- `useMemo` 是 React 核心性能优化 Hook，不是语义保证；代码不能依赖它来保证业务正确性。
- 如果计算很便宜，或依赖每次都会变化，手写 `useMemo` 往往只会增加阅读成本。
- 它不能修复不纯渲染逻辑，也不应该用来替代 [useEffect](./use-effect.md) 的外部系统同步职责。
- 启用 React Compiler 后，编译器会自动对值和函数做记忆化处理，从而减少手写 `useMemo` 的需求；这是编译器能力，不等同于传统手动优化。

## 相关
- [React.memo](./memo.md)
- [useEffect](./use-effect.md)
- [useCallback](./use-callback.md)

## Sources
- [raw/react/useMemo.md](../../raw/react/useMemo.md)
