### 作用
`memo` 允许你的组件在 props 没有改变的情况下跳过重新渲染
### 用法
```
const Greeting = memo(function Greeting({ name }) {  

return <h1>Hello, {name}!</h1>;  

});  

  

export default Greeting;
```
React 通常在其父组件重新渲染时重新渲染一个组件。你可以使用 `memo` 创建一个组件，当它的父组件重新渲染时，只要它的新 props 与旧 props 相同时，React 就不会重新渲染它。这样的组件被称为 **记忆化的**（memoized）组件。

### deep
#### 在每个地方都应该添加 memo 吗？
如果你的应用像此站点一样，大多数交互是粗略的（例如直接替换页面或整个部分），那么通常不需要记忆化。另一方面，如果你的应用更像是绘图编辑器，大多数交互是细粒度的（例如移动图形），那么你可能会发现记忆化非常有用。

只有当你的组件经常使用完全相同的 props 重新渲染时，并且其重新渲染逻辑是非常昂贵的，使用 `memo` 优化才有价值。如果你的组件重新渲染时没有明显的延迟，那么 `memo` 就不必要了。请记住，如果传递给组件的 props **始终不同**，例如在渲染期间传递对象或普通函数，则 `memo` 是完全无用的。这就是为什么你通常需要在 `memo` 中同时使用 [`useMemo`](https://zh-hans.react.dev/reference/react/useMemo#skipping-re-rendering-of-components) 和 [`useCallback`](https://zh-hans.react.dev/reference/react/useCallback#skipping-re-rendering-of-components)。

在其他情况下将组件包装在 `memo` 中是没有任何好处的。这种做法也没有什么明显的危害，因此一些团队会选择不考虑个别情况，并尽可能使用 `memo`。这种方法的缺点是代码变得不易读。此外，并不是所有的记忆化都是有效的：一个“总是新的”值足以破坏整个组件的记忆化。

**实践中，你可以通过遵循一些原则来使许多 memoization 变得不必要**：

1. 当一个组件在视觉上包裹其他组件时，让它 [接受 JSX 作为子组件](https://zh-hans.react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)。这样，当包装组件更新其自身状态时，React 知道其子组件不需要重新渲染。
2. 优先使用局部状态，并且不要将 [状态提升](https://zh-hans.react.dev/learn/sharing-state-between-components) 到不必要的层级。例如，不要将短暂状态（如表单数据和项元素是否 hover 状态）保留在树的顶部或全局状态库中。
3. 保持你的 [渲染逻辑纯粹](https://zh-hans.react.dev/learn/keeping-components-pure)。如果重新渲染组件会导致问题或产生一些明显的视觉瑕疵，则这是你组件中的 bug！修复 bug 而不是添加 memoization。
4. 避免 [不必要的 Effect 来更新状态](https://zh-hans.react.dev/learn/you-might-not-need-an-effect)。React 应用中的大多数性能问题都是由于 Effect 引起的更新链，这些 Effect 会使你的组件一次又一次地重新渲染。
5. 尝试 [从你的 Effect 中删除不必要的依赖项](https://zh-hans.react.dev/learn/removing-effect-dependencies)。例如，与其使用 memoization，不如将某些对象或函数移动到 Effect 内部或组件外部，这通常更简单。

如果特定交互仍然感觉不流畅，请 [使用 React 开发者工具 profiler](https://legacy.reactjs.org/blog/2018/09/10/introducing-the-react-profiler.html) 来查看哪些组件最需要 memoization，并在需要时添加 memoization。这些原则使你的组件更易于调试和理解，因此建议在任何情况下都遵循它们。从长远来看，我们正在研究 [自动进行细粒度 memoization](https://www.youtube.com/watch?v=lGEMwh32soc)，以解决这个问题。

### 注意
### 使用 React 编译器时我还需要 React.memo 吗？
当你启用 [React 编译器](https://zh-hans.react.dev/learn/react-compiler) 后，通常不再需要 `React.memo` 了。编译器会为你自动优化组件的重新渲染。
这意味着 **在使用 React 编译器时，你可以放心移除 `React.memo`**. 编译器会自动提供相同的优化，让代码更简洁更易维护。