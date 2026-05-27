# useEffect

## 本质
`useEffect` 是 React 核心 Hook，用来让组件与 React 之外的外部系统同步。这里的外部系统包括网络连接、浏览器 API、第三方库等不受 React 渲染流程直接控制的对象。

## 设计动机
React 负责根据 state 和 props 计算 UI，但有些组件显示在页面上时，还需要建立外部连接或订阅。`useEffect` 把这类“渲染后同步”和组件生命周期绑定起来，并要求同时描述建立连接和清理连接。

## 机制
- `useEffect(setup, dependencies)` 接收一个 setup 函数和依赖数组。
- setup 在组件渲染提交后运行，用来连接外部系统；它可以返回 cleanup 函数。
- cleanup 用来断开连接，避免组件卸载或依赖变化后留下旧订阅、旧连接或旧资源。
- `[serverUrl, roomId]` 表示这些依赖变化后重新同步；`[]` 表示挂载时同步一次；不传依赖数组则每次渲染后都执行。

## 工程场景
- 聊天连接、WebSocket、DOM 事件订阅、浏览器 API、地图或图表等第三方库实例同步。
- 当组件需要根据 [useState](./use-state.md) 或 props 的值重新连接外部系统时，把这些值放入依赖数组。
- 需要把 React 状态和外部系统保持一致时，优先思考“同步目标是什么”，而不是把 effect 当作普通业务流程入口。

## 边界
- `useEffect` 是 React 核心能力，不是框架级数据获取方案；路由、服务端数据加载、缓存和预取通常属于框架或数据层能力。
- 如果逻辑只是在事件发生时计算下一个 UI 状态，通常应放在事件处理或 [状态更新模式](./state-update-patterns.md) 中，而不是绕进 effect。
- `[]` 不是“永远安全地只运行一次”的业务语义；它只是声明 effect 不依赖组件内会变化的值。
- 如果副作用必须在浏览器绘制前完成布局测量或修正，才考虑 [useLayoutEffect](./use-layout-effect.md)；大多数同步不需要阻塞绘制。

## 相关
- [useState](./use-state.md)
- [状态更新模式](./state-update-patterns.md)
- [useLayoutEffect](./use-layout-effect.md)
- [React.memo](./memo.md)

## Sources
- [raw/react/useEffect.md](../../raw/react/useEffect.md)
