## useState
### 作用
- 在组件的顶层调用 useState 来声明一个 状态变量。
### 用法
```
const [age, setAge] = useState(42);
const [name, setName] = useState('Taylor');
```
useState 返回一个只包含两个项的数组
1. 该状态变量 当前的 state，最初设置为你提供的 初始化 state
2. set 函数，它允许你在响应交互时将 state 更改为任何其他值。

### 注意
调用 set 函数 不会 改变已经执行的代码中当前的 state,它只影响 下一次 渲染中 useState 返回的内容
```
function handleClick() {
  setName('Robin');
  console.log(name); // Still "Taylor"!
}
```

### 值更新和函数式更新
1. 值
```
function handleClick() {
  setAge(age + 1); // setAge(42 + 1)
  setAge(age + 1); // setAge(42 + 1)
  setAge(age + 1); // setAge(42 + 1)
}
```
2. 函数式
```
function handleClick() {
  setAge(a => a + 1); // setAge(42 => 43)
  setAge(a => a + 1); // setAge(43 => 44)
  setAge(a => a + 1); // setAge(44 => 45)
}
```

### deep
是否总是优先使用更新函数？
你可能会听到这样的建议，如果要设置的状态是根据先前的状态计算得出的，则应始终编写类似于 setAge(a => a + 1) 的代码。这样做没有害处，但也不总是必要的。

在大多数情况下，这两种方法没有区别。React 始终确保对于有意的用户操作，如单击，age 状态变量将在下一次单击之前被更新。这意味着单击事件处理函数在事件处理开始没有得到“过时” age 的风险。

但是，如果在同一事件中进行多个更新，则更新函数可能会有帮助。如果访问状态变量本身不方便（在优化重新渲染时可能会遇到这种情况），它们也很有用。

如果比起轻微的冗余你更喜欢语法的一致性，你正设置的状态又是根据先前的状态计算出来的，那么总是编写一个更新函数是合理的。如果它是从某个其他状态变量的先前状态计算出的，则你可能希望将它们结合成一个对象然后 使用 reducer。

