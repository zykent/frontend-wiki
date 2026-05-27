# useState

## 本质
`useState` 是 React 核心提供的组件级状态能力。它让函数组件在多次渲染之间保存一个值，并通过对应的 setter 触发下一次渲染。

## 设计动机
函数组件本身不会记住上一次执行时的局部变量。`useState` 提供了最小状态单元，让组件能表达交互后的数据变化，而不需要类组件。

## 机制
- `const [state, setState] = useState(initialState)` 返回当前值和更新函数。
- `setState` 不会修改当前执行片段里的变量；它安排下一次渲染使用新值。
- 如果新值依赖上一个 state，优先使用函数式更新：`setState(prev => next)`。

## 工程场景
- 组件内的表单输入、开关、局部计数、展开收起。
- 状态简单、更新来源清晰，不需要引入 reducer。
- 需要表达“用户操作后重新渲染”时，优先从 `useState` 起步。

## 边界
- 同一事件里连续用旧闭包值计算，多次 `setState(value)` 可能得到同一个结果；见 [状态更新模式](./state-update-patterns.md)。
- 如果多个状态彼此耦合、更新规则复杂，`useState` 会开始分散逻辑；这时可考虑 [useReducer](./use-reducer.md)。
- 这里讨论的是 React 核心 Hook，不包含框架级数据获取或服务端状态能力。

## 相关
- [状态更新模式](./state-update-patterns.md)
- [useReducer](./use-reducer.md)
- [useEffect](./use-effect.md)

## Sources
- [raw/react/useState.md](../../raw/react/useState.md)
