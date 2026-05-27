# useLayoutEffect 回答

## 40-60s 标准回答
`useLayoutEffect` 是 React 核心 Hook，可以理解为 `useEffect` 的布局时机版本。它的 API 和 `useEffect` 类似，都接收 setup 函数和依赖数组，也可以返回 cleanup；关键区别是执行时机：`useLayoutEffect` 在 React 提交 DOM 更新之后、浏览器重新绘制屏幕之前运行。

工程上我只会在布局相关副作用里使用它，比如需要读取 DOM 尺寸、位置或滚动信息，然后必须在用户看到画面前修正 tooltip、popover 或虚拟列表位置。因为它运行在绘制前，会阻塞浏览器把页面展示出来，所以可能影响性能。大多数外部系统同步、数据请求、订阅和普通业务逻辑仍然应该用 `useEffect` 或放回事件处理、状态更新逻辑中。

## 常见追问
- 它和 `useEffect` 最大区别是什么？API 类似，核心区别是执行时机：`useLayoutEffect` 在浏览器绘制前运行，`useEffect` 通常在绘制后运行。
- 什么时候该用？当副作用依赖 layout 计算，并且绘制后再修正会导致可见闪烁时使用。
- 为什么不能默认用它？它会占用绘制前的关键路径，内部同步计算或状态更新可能延迟页面显示。
- 常见场景有哪些？DOM 尺寸测量、tooltip 或 popover 定位、虚拟列表测量、避免首帧布局闪烁。
- 它是框架能力吗？不是。它是 React 核心 Hook；框架级数据加载、缓存和路由能力不属于它的职责。

## 一句话总结
`useLayoutEffect` 解决的是“必须在浏览器绘制前完成的布局同步”，不是 `useEffect` 的默认替代品。

## Sources
- [useLayoutEffect](../../react/use-layout-effect.md)
- [raw/react/useLayoutEffect.md](../../../raw/react/useLayoutEffect.md)
