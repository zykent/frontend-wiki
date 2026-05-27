# 状态更新模式

## 本质
React 的状态更新不是“立刻改变量”，而是进入下一次渲染。因此，更新语法是否依赖前一个 state，会直接影响结果是否正确。

## 设计动机
React 需要把状态变更和渲染调度解耦，才能统一处理交互后的界面刷新。这个设计带来的核心工程问题是：你写的是“直接给值”，还是“基于上一个 state 计算”。

## 机制
- `setState(nextValue)` 适合目标值与旧 state 无关的情况。
- `setState(prev => compute(prev))` 适合目标值依赖旧 state 的情况。
- 在同一事件中连续执行多次依赖旧值的更新时，函数式更新能串联前一次结果；直接写值通常不能。

## 工程场景
- `setOpen(false)` 这类覆盖式赋值，用值更新更直接。
- `setCount(c => c + 1)` 这类累加、切换、队列追加，用函数式更新更稳妥。
- 团队想统一规则时，可以约定：凡是“基于旧 state 计算”就使用 updater function。

## 边界
- 不是所有更新都必须写成函数式。单次点击后做一次简单赋值，直接传值通常足够。
- 如果新状态来自另一个状态的组合推导，继续堆 `useState` 可能会让关系分散；可考虑合并状态或改用 [useReducer](./use-reducer.md)。

## 相关
- [useState](./use-state.md)
- [useReducer](./use-reducer.md)
- [useEffect](./use-effect.md)

## Sources
- [raw/react/useState.md](../../raw/react/useState.md)
