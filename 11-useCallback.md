# React `useCallback`

`useCallback` 用来**缓存一个函数**。只要依赖项没有变化，组件重新渲染时 React 就会继续返回同一个函数。

```js
const cachedFn = useCallback(fn, [依赖项]);
```

## 为什么要缓存函数？

组件每次渲染时，函数通常会重新创建：

```js
function App() {
  function handleClick() {
    console.log("点击了");
  }

  return <Child onClick={handleClick} />;
}
```

如果 `Child` 使用了 `React.memo`，每次渲染收到一个新函数，React 仍可能认为 props 变了，从而重新渲染它。

用 `useCallback` 可以在依赖项不变时复用函数：

```js
import { memo, useCallback, useState } from "react";

const Child = memo(function Child({ onClick }) {
  console.log("Child 渲染");
  return <button onClick={onClick}>点击</button>;
});

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("按钮被点击");
  }, []);

  return (
    <>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
      <Child onClick={handleClick} />
    </>
  );
}
```

`handleClick` 在组件重新渲染时保持相同，因此 `Child` 的 props 没变，`React.memo` 可以跳过不必要的渲染。

## 依赖项怎么写？

回调函数中使用了会变化的 props 或 state 时，要把它们放进依赖数组：

```js
const handleAdd = useCallback(() => {
  setCount(count + 1);
}, [count]);
```

每当 `count` 改变，React 就会创建并缓存一个使用最新 `count` 的函数。

也可以使用函数式更新，避免依赖当前状态：

```js
const handleAdd = useCallback(() => {
  setCount(current => current + 1);
}, []);
```

## 常见误区

- `useCallback` **不会阻止函数执行**，它缓存的是函数本身。
- 它通常用于配合 `React.memo`，或作为其他 Hook 的依赖项。
- 不需要给所有函数都加 `useCallback`。缓存也有成本，没必要的缓存会让代码更复杂。
- 如果回调依赖的数据变化了，函数也会更新；依赖数组不能为了“缓存更久”而漏写。

## 和 `useMemo` 的区别

- `useCallback(fn, deps)`：缓存函数。
- `useMemo(() => value, deps)`：缓存函数计算出来的值。

简单记：**`useCallback` 缓存函数引用；依赖项变化时更新缓存。**
