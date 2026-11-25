# React 获取 DOM 元素笔记

在 React 中，通常用 **`useRef`** （钩子函数）获取 DOM 元素。适合读取或操作输入框、容器等 DOM 节点，比如聚焦、滚动或测量尺寸。

## 函数组件：`useRef`

```js
import { useRef } from "react";

function SearchBox() {
  //第一步
  const inputRef = useRef(null);

  function focusInput() {
    //第三步
    inputRef.current?.focus();
  }

  return (
    <>
      //第二步：绑定ref
      <input ref={inputRef} />
      <button onClick={focusInput}>聚焦输入框</button>
    </>
  );
}
```

- 创建引用：`const inputRef = useRef(null)`
- 绑定元素：`<input ref={inputRef} />`
- 获取 DOM：`inputRef.current`
- 元素挂载前，`current` 通常是 `null`；挂载后，它指向对应的 DOM 节点。

 

## 注意事项

- `ref` 的变化不会触发组件重新渲染。
- 不要在渲染期间读写 `ref.current`；在事件、Effect 或回调 ref 中处理。
- 能通过 React 状态和属性完成的界面更新，优先用 React；直接操作 DOM 适合聚焦、滚动、测量等场景。
- `ref` 绑定到普通函数组件时，不能直接拿到其内部 DOM；可让组件接收并转发 ref（React 18 常用 `forwardRef`；React 19 支持将 `ref` 作为 prop）。
