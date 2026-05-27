### 作用
它允许你向组件里面添加一个 [reducer](https://zh-hans.react.dev/learn/extracting-state-logic-into-a-reducer)
### 用法
`useReducer` 返回一个由两个值组成的数组：
1. 当前的 state，首次渲染时为你提供的 初始值。
2. `dispatch` 函数，让你可以根据交互修改 state。
```
function reducer(state, action) {
  if (action.type === 'incremented_age') {
    return {
      age: state.age + 1
    };
  }
  throw Error('Unknown action.');
}

const [state, dispatch] = useReducer(reducer, { age: 42 });

<button onClick={() => {
	dispatch({ type: 'incremented_age' })
}}>
	Increment age
</button>
```

### useState VS useReducer
`useReducer` 和 [`useState`](https://zh-hans.react.dev/reference/react/useState) 非常相似，但是它可以让你把状态更新逻辑从事件处理函数中移动到组件外部。详情可以参阅 [对比 `useState` 和 `useReducer`](https://zh-hans.react.dev/learn/extracting-state-logic-into-a-reducer#comparing-usestate-and-usereducer)。

### 注意
state 是只读的。即使是对象或数组也不要尝试修改它。
正确的做法是返回新的对象