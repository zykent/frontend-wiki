# useLayoutEffect

## 本质
`useLayoutEffect` 是 React 核心 Hook，是 `useEffect` 的布局时机版本：它在 React 提交 DOM 更新之后、浏览器重新绘制屏幕之前运行。

## 设计动机
普通 [useEffect](./use-effect.md) 适合大多数外部系统同步，因为它不阻塞浏览器绘制。但有些逻辑必须先读取或修正布局，再让用户看到最终画面，例如测量元素尺寸后定位浮层。`useLayoutEffect` 提供的是“绘制前完成布局相关副作用”的能力。

## 机制
- API 形态与 [useEffect](./use-effect.md) 相同，接收 setup 函数和依赖数组，也可以返回 cleanup。
- 区别主要在执行时机：`useEffect` 通常发生在绘制之后；`useLayoutEffect` 发生在浏览器绘制之前。
- 因为它会占用绘制前的关键路径，setup 内的同步计算、读写布局和状态更新都可能延迟用户看到页面。

## 工程场景
- 读取 DOM 尺寸、位置或滚动信息后，必须在首帧绘制前修正 UI。
- Tooltip、popover、虚拟列表测量、避免布局闪烁的少量 DOM 测量。
- 只有当副作用依赖画面 layout 计算，并且绘制后再修正会产生可见闪烁时，才考虑使用。

## 边界
- `useLayoutEffect` 是 React 核心能力，不是框架能力，也不是性能优化的默认选择。
- 大多数外部系统同步仍应使用 [useEffect](./use-effect.md)，因为 `useLayoutEffect` 可能影响性能。
- 不应用它承载普通业务流程、数据请求或事件后的状态计算；这些场景通常属于事件处理、数据层或普通 effect。

## 相关
- [useEffect](./use-effect.md)
- [状态更新模式](./state-update-patterns.md)

## Sources
- [raw/react/useLayoutEffect.md](../../raw/react/useLayoutEffect.md)
