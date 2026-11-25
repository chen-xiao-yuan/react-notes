# Redux

先把 Redux 想成一个**全应用都能访问的公共数据仓库**。

例如，一个电商页面里：

- 商品详情页可以把商品加入购物车。
- 导航栏要显示购物车数量。
- 购物车页面要显示商品列表和总价。

如果每个组件各自保存一份购物车数据，它们很容易不同步。Redux 把这类需要共享的数据放在一个 Store 里，让组件通过统一的方式读取和更新。

> Redux 本身可以用于不同的 JavaScript 应用；在 React 项目中，通常通过 **React Redux** 连接组件，并使用 **Redux Toolkit（RTK）**编写 Redux 逻辑。现在学习 Redux，优先学 Redux Toolkit。

## 一、先分清几个词

假设购物车里有商品数量：

```js
{
  cart: {
    count: 2
  }
}
```

这些概念分别是：

| 名称                | 意思                     | 例子                      |
| ----------------- | ---------------------- | ----------------------- |
| **State**         | 应用当前保存的数据              | `count: 2`              |
| **Store**         | 存放共享 State 的仓库         | 整个 Redux 数据仓库           |
| **Action**        | 描述发生了什么                | “购物车数量增加”               |
| **Reducer**       | 根据 Action 计算怎样更新 State | 把 `count` 加一            |
| **Dispatch(派遣)**  | 把 Action 发送给 Store     | `dispatch(increment())` |
| **Selector(选择器)** | 从 State 中选出需要的数据       | 读取 `state.cart.count`   |

## 二、Redux 的数据流

```js
组件读取 State
    ↓
用户点击按钮
    ↓
组件 dispatch 一个 Action
    ↓
Reducer 根据 Action 更新 State
    ↓
Store 保存新 State
    ↓
使用这份数据的组件重新渲染
```

组件一般不直接修改 Redux 中的数据，而是通过 `dispatch` 表达“发生了什么”，再由 reducer 更新状态。

## 三、从零搭建一个计数器

以下示例使用 Redux Toolkit。安装依赖：

```js
npm install @reduxjs/toolkit react-redux
```

### 第一步：创建状态和更新规则

创建 `counterSlice.js`：

***slice n.一部分，一片***

```js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",

  // 初始 State
  initialState: {
    value: 0,
  },

  // Action 对应的更新规则
  reducers: {
    increment(state) {
      state.value += 1;
    },

    decrement(state) {
      state.value -= 1;
    },

    addBy(state, action) {
      state.value += action.payload;
    },
  },
});

export const { increment, decrement, addBy } = counterSlice.actions;
export default counterSlice.reducer;
```

`createSlice` 帮你生成了 Action 和 reducer：

- `increment` 是一个 Action 创建函数。
- `increment()` 会生成一个 Action。
- `reducers.increment` 定义收到这个 Action 后怎样更新状态。
- `action.payload` 是 Action 携带的数据。

例如：

```js
addBy(5)
```

会生成一个类似这样的 Action：

```js
{
  type: "counter/addBy",
  payload: 5
}
```

这里的 `5` 就是 `payload`，也就是 Action 携带的数据。

> 示例中的 `state.value += 1` 看起来是在直接修改状态，但 Redux Toolkit 内部使用 Immer 处理更新，实际会生成新的状态。使用传统 Redux 写法时，不能直接修改原状态。

### 第二步：创建 Store

创建 `store.js`：

```js
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "./counterSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

这里：

```js
reducer: {
  counter: counterReducer,
}
```

表示 Store 中有一个名为 `counter` 的状态区域，因此读取计数值的路径是：

```js
state.counter.value
```

### 第三步：让 React 应用能访问 Store

在应用入口处用 `Provider` 包住应用：

```js
import { createRoot } from "react-dom/client";
import { Provider } from "react-redux";
import { store } from "./store";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

`Provider` 把 Store 提供给它包裹的 React 组件。没有它，组件通常无法通过 React Redux 的 Hook 访问 Store。

### 第四步：组件读取和更新状态

```js
import { useDispatch, useSelector } from "react-redux";
import { increment, decrement, addBy } from "./counterSlice";

function Counter() {
  // 从 Redux State 读取数据
  const count = useSelector((state) => state.counter.value);

  // 获取 dispatch 函数
  const dispatch = useDispatch();

  return (
    <div>
      <p>当前计数：{count}</p>

      <button onClick={() => dispatch(increment())}>
        加一
      </button>

      <button onClick={() => dispatch(decrement())}>
        减一
      </button>

      <button onClick={() => dispatch(addBy(5))}>
        加五
      </button>
    </div>
  );
}
```

这段代码里：

- `useSelector` 用来读取 Store 中的数据。
- `useDispatch` 用来取得 `dispatch` 函数。
- `dispatch(increment())` 表示派发“加一”这个 Action。
- `dispatch(addBy(5))` 把数字 `5` 一起派发。
- State 更新后，使用该数据的组件会拿到最新值并重新渲染。

## 四、Redux Toolkit 为什么叫 Toolkit？

传统 Redux 需要写不少重复代码。Redux Toolkit 提供了常用工具，帮你减少样板代码：

- `configureStore`：创建和配置 Store。
- `createSlice`：定义一组状态更新规则，并自动生成对应 Action。
- `createAsyncThunk`：处理常见的异步请求流程。

初学时，掌握 `configureStore`、`createSlice`、`Provider`、`useSelector` 和 `useDispatch`，就能写出基本的 Redux 功能。

## 五、Redux 状态该放在哪里？

不是所有数据都应该放进 Redux。

**适合放 Redux 的状态：**

- 多个页面或多个组件都要使用的数据。
- 登录用户、购物车、全局设置等共享数据。
- 更新规则较多、需要集中管理的数据。

**通常留在组件内部的数据：**

- 单个输入框是否展开。
- 某个弹窗是否显示。
- 只被一个小组件使用的临时状态。

这些简单状态用 `useState` 通常更直接。

## 六、Redux 与父子组件通信有什么区别？

父子组件之间传递少量数据，通常用 props 和回调函数：

```js
父组件 --props--> 子组件
父组件 <--回调函数-- 子组件
```

很多组件需要共享同一份数据时，可以考虑 Redux：

```js
多个组件 <--读取/派发--> Redux Store
```

Redux 可以减少通过很多层组件逐级传递数据的需要，但会增加一些结构和概念。简单情况不必为了使用 Redux 而使用 Redux。

## 七、几个常见误解

- **Redux 不是 React 专属的。**它是 JavaScript 状态管理工具；React 项目常用 React Redux 来连接它。
- **Redux 不会自动让页面变快。**它主要解决共享状态的组织和更新问题。
- **组件不应该直接改 Redux State。**通常通过 `dispatch` Action，由 reducer 更新。
- **`useSelector` 不是改数据的方法。**它负责读取；更新通常通过 `useDispatch`。
- **Redux 不是所有状态的存放处。**局部、简单的状态仍可放在组件里。
- **Redux 数据通常保存在内存中。**刷新页面后是否保留，需要额外的持久化处理。

## 学习顺序

建议按这个顺序练习：

1. 理解 State、Action、Reducer、Store、Dispatch。
2. 学会用 `createSlice` 定义状态和更新规则。
3. 学会用 `configureStore` 创建 Store。
4. 学会用 `Provider` 把 Store 接入 React。
5. 在组件里练习 `useSelector` 和 `useDispatch`。
6. 最后再学异步请求、错误状态和数据持久化。

先把计数器完整跑通，再把同样的结构用于购物车或待办列表，就能看出 Redux 的实际用法。
