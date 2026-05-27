### 作用
它允许你 [将组件与外部系统同步](https://zh-hans.react.dev/learn/synchronizing-with-effects) - 有些组件需要与网络、某些浏览器 API 或第三方库保持连接，当它们显示在页面上时。这些系统不受 React 控制，所以称为外部系统
### 用法
```
useEffect(() => {  

const connection = createConnection(serverUrl, roomId);  

connection.connect();  

return () => {  

connection.disconnect();  

};  

}, [serverUrl, roomId]);
```
你需要向 `useEffect` 传递两个参数：
1. 一个 **setup 函数** ，其 setup 代码 用来连接到该系统。
    - 它应该返回一个 **清理函数**（cleanup），其 cleanup 代码 用来与该系统断开连接。
2. 一个 依赖项列表，包括这些函数使用的每个组件内的值。

#### 依赖列表的几种情况
1. [serverUrl, roomId] - 依赖状态变化时执行
2. [] - 组件挂载的时候执行
3. 没有依赖数组 - 每次render都执行