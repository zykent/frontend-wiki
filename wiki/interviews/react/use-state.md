# useState 回答

## 40-60s 标准回答
`useState` 是 React 核心 Hook，用来让函数组件在多次渲染之间保存组件级局部状态。它返回当前 state 和 setter；setter 不是立刻修改当前闭包里的变量，而是安排下一次渲染使用新值，所以在同一个事件处理函数里，调用 setter 后马上读原变量，读到的仍然是本次渲染的快照。

工程上我会把 `useState` 用在表单输入、开关、计数、展开收起这类简单局部交互。更新时要看新值是否依赖旧值：覆盖式更新可以直接传值，比如 `setOpen(false)`；如果是累加、切换、追加这类基于旧 state 计算的更新，尤其同一事件里可能连续更新，就用函数式更新 `setState(prev => next)`。当多个状态强耦合、更新分支变多时，我会考虑合并状态或改用 `useReducer`，避免把业务规则散落在多个 setter 里。

## 常见追问
- `setState` 后为什么马上读不到新值？因为当前函数执行看到的是本次渲染的 state 快照，setter 影响的是下一次渲染。
- 什么时候一定要用函数式更新？当 next state 依赖 previous state，尤其同一事件中有多次连续更新时。
- 是不是所有更新都应该写成函数式？不是。目标值与旧 state 无关时，直接传值更清晰。
- `useState` 和 `useReducer` 怎么选？简单、独立、局部的状态优先 `useState`；多个状态耦合、事件分支复杂、需要集中审查更新规则时考虑 `useReducer`。
- `useState` 属于框架能力吗？不是，它是 React 核心 Hook；不包含框架级数据获取、服务端状态或外部状态库能力。

## 一句话总结
`useState` 是函数组件的最小局部状态单元，关键是理解 setter 更新下一次渲染，而不是改写当前渲染里的变量。

## Sources
- [wiki/react/use-state.md](../../react/use-state.md)
- [wiki/react/state-update-patterns.md](../../react/state-update-patterns.md)
- [wiki/react/use-reducer.md](../../react/use-reducer.md)
- [raw/react/useState.md](../../../raw/react/useState.md)
- [raw/react/useReducer.md](../../../raw/react/useReducer.md)
