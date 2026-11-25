# React `memo` 是什么？

`memo` 是 React 提供的一个优化工具。它可以让组件在 **props 没有变化时跳过重新渲染**。

```js
import { memo } from "react";

const Greeting = memo(function Greeting({ name }) {
  console.log("Greeting 渲染");
  return <p>你好，{name}</p>;
});
```

父组件更新时，React 会比较 `Greeting` 新旧两次收到的 props。如果 props 没变，通常就跳过 `Greeting` 的重新渲染；如果 props 变了，组件照常重新渲染。

## 和 `useCallback` 一起用

函数每次渲染时通常会重新创建。即使函数内容相同，它也会被视为新的 prop，可能让 `memo` 包裹的子组件重新渲染：

```js
// 每次 App 渲染都会创建新的 handleClick
<Child onClick={() => console.log("点击")} />
```

可以用 `useCallback` 缓存这个函数：

```js
const handleClick = useCallback(() => {
  console.log("点击");
}, []);

return <Child onClick={handleClick} />;
```

这样当其他 props 也没变化时，`memo` 才有机会跳过子组件渲染。

## 注意

- `memo` 是性能优化工具，不是保证组件永不重新渲染的开关。
- 子组件自己的 state 或所读取的 Context 变化时，仍然可能重新渲染。
- 一般先发现确实有不必要的重复渲染，再考虑使用 `memo`、`useCallback`。
- 默认比较 props 中的值；对象、数组和函数按引用比较。新建的对象或函数即使内容相同，也可能被认为发生了变化。

**简记：**`memo` 缓存组件的渲染结果；props 没变时，尝试跳过这次重新渲染。
