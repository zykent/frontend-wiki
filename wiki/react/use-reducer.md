# useReducer

## 本质
`useReducer` 是 React 核心提供的状态管理 Hook。它把“当前 state”和“如何响应 action 生成下一个 state”放到同一个 reducer 协议里。

## 设计动机
当组件里的多个状态一起变化，或者事件分支越来越多时，把更新逻辑散落在多个 `setState` 调用里会变得难读。`useReducer` 的目标是把这些规则收拢成一处，降低事件处理函数的噪音。

## 机制
- `const [state, dispatch] = useReducer(reducer, initialState)` 返回当前 state 和 `dispatch`。
- 交互发生时，组件发出 `action`；`reducer(state, action)` 决定下一个 state。
- state 仍然是只读的。即使是对象或数组，也应该返回新值而不是原地修改。

## 工程场景
- 多个字段需要一起变化，例如表单流程、列表编辑器、带状态机味道的交互。
- 团队想把“发生了什么”与“状态怎么变”分开，便于测试和审查更新规则。
- 当你已经频繁写出“基于旧 state 计算的新 state”时，`useReducer` 往往比堆叠多个 `useState` 更清晰。

## 边界
- `useReducer` 不会自动降低复杂度；如果 action 设计混乱，只会把复杂度搬到 reducer 里。
- 简单的局部值，如开关、输入框、单个计数，通常从 [useState](./use-state.md) 起步更直接。
- 这里讨论的是 React 核心 Hook，不包含外部状态库，也不包含框架级数据获取能力。

## 相关
- [useState](./use-state.md)
- [状态更新模式](./state-update-patterns.md)

## Sources
- [raw/react/useReducer.md](../../raw/react/useReducer.md)
- [raw/react/useState.md](../../raw/react/useState.md)
