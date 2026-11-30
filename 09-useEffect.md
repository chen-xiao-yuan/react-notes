# useEffect





`useEffect` 是 React Hook，用来在组件渲染后处理**副作用**。常见用途包括请求数据、订阅事件、设置定时器，以及同步浏览器页面标题。

```js
import { useEffect } from "react";

useEffect(() => {
  // 副作用逻辑
}, [依赖项]);
```

## 依赖数组决定执行时机

### 1. 不写依赖数组：每次渲染后执行

```js
useEffect(() => {
  console.log("每次渲染后都会执行");
});
```

### 2. 空数组 `[]`：挂载后执行

**挂载（mount）**指组件第一次被创建并显示到页面上。

```js
useEffect(() => {
  console.log("组件挂载后执行");
}, []);
```

通常用来做只需初始化一次的工作，比如启动订阅或请求初始数据。

### 3. 写入依赖项：依赖变化后执行

```js
useEffect(() => {
  console.log("count 变化了：", count);
}, [count]);
```

组件挂载后会执行一次。之后，当 `count` 变化时，会再次执行。

---

- `useEffect(fn)`：每次渲染后执行 `fn`；卸载时执行清理函数。
- `useEffect(fn, [])`：挂载后执行 `fn`；卸载时执行清理函数。
- `useEffect(fn, [value])`：挂载后执行；`value` 变化时先清理，再重新执行；卸载时再清理。

---

## 清理副作用

如果副作用创建了定时器、订阅或事件监听器，组件卸载时应该清理。依赖变化时，React 也会先清理上一次的副作用，再运行新一轮。

```js
import { useEffect } from "react";

function Timer() {
  useEffect(() => {
  //实现副作用操作逻辑
    const timerId = setInterval(() => {
      console.log("定时执行");
    }, 1000);

    //清除副作用逻辑
    return () => {
      clearInterval(timerId);
    };
  }, []);

  return <p>定时器示例</p>;
}
```

清理函数通过 `return` 返回。

## 重要规则

- `useEffect` 必须在组件或自定义 Hook 的顶层调用，不能放进 `if`、循环或普通函数里。
- 依赖数组应包含 Effect 中使用到的、会变化的 props 和 state。
- 如果只需要根据数据计算渲染结果，通常直接在组件中计算，不必放进 Effect。
- 开发环境下启用 `StrictMode` 时，React 可能额外运行一次 Effect 的设置和清理，以帮助发现副作用问题；设置和清理应能正确配对。

**记忆：**`useEffect` 用来处理渲染后的副作用；依赖数组控制重新运行的时机；清理函数负责撤销副作用。
