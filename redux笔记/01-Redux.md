# **Redux （React 状态管理）**

Redux 是 React 学习中非常重要的一个知识点。

在学习 Redux 之前，你需要先理解一个问题：

**如果一个 React 项目中有很多组件，而这些组件都需要使用同一份数据，应该怎么办？**

这就是 Redux 主要解决的问题。

# **一、什么是 Redux？**

**Redux 是一个 JavaScript 状态管理工具。**

它可以帮助我们集中管理应用中的数据（State）。

先看一个例子：

假设我们正在开发一个购物网站。

[Figma Ecommerce Website Template](https://images.openai.com/static-rsc-4/UrlT08hLWIxLhNbTgJT6TzKSdJ5S6w0XPzFvrEnm5T7smpX3i4AFeWtLxA1rlKfjK9F237bSYLLUAr7OvtTjXDlwnbJHdnf6XOfpyR9ycDa6b0zqn4Zl2_XYL35QlwmRlxq6Mp5Tk-iBMk4wX4JYLgeWvaBb6t409u6v4l2VlSg?purpose=inline)

[templates.rjuuc.edu.np](https://templates.rjuuc.edu.np/en/figma-ecommerce-website-template.html?utm_source=chatgpt.com)

页面中有三个组件：

- Header：显示购物车商品数量。

- Product：显示商品信息。

- Cart：显示购物车中的商品。

现在用户点击商品的加入购物车按钮。

我们希望：

1. Product 组件将商品加入购物车。

2. Header 组件的购物车数量自动增加。

3. Cart 组件同步显示新增的商品。

问题来了：

这三个组件可能处于不同的位置，甚至没有直接的父子关系。

如果只使用 React 的 `useState`，我们可能需要：

- 把状态提升到共同的父组件。

- 通过 props 一层一层传递数据。

- 通过回调函数通知父组件修改数据。

当项目越来越复杂时，这种方式会变得非常麻烦。

Redux 就是为了解决这个问题而出现的。

**不使用 Redux**

父组件管理数据

**Header**

**Product**

**Cart**

组件之间可能需要多层 props 传递。

**使用 Redux**

**Redux Store**

统一存储应用状态

**Header**

**Product**

**Cart**

组件可以直接读取 Store 中的数据，并通过 dispatch 发起修改。

简单理解：

- React 的 useState：管理组件自己的状态。

- Redux：集中管理多个组件可能共同使用的状态。

# **二、Redux 的核心思想**

Redux 最重要的是三个概念：

1. Store

2. Action

3. Reducer

我们一个一个学习。

## **1. Store：仓库**

Store 就是 Redux 的数据仓库。

可以把它理解成一个存放数据的地方。

例如：

```js
const state = {
    count: 0,
    username: "Tom",
    age: 18
};
```

这些数据可以统一存放在 Redux Store 中。

在 Redux 中，我们通常通过 `configureStore` 创建 Store（现代 Redux Toolkit 写法）。

***configure v.安装，装配***

## **2. Action：动作**

Action 表示我们想要做什么。

例如：

- 增加数字。

- 减少数字。

- 修改用户名。

- 添加购物车商品。

Action 可以理解为一条操作指令。

例如：

```js
{
    type: "ADD"
}
```

它表示：

我要执行增加操作。

再看一个：

```js
{
    type: "SUB"
}
```

它表示：

我要执行减少操作。

如果需要携带数据，可以这样：

```js
{
    type: "ADD",
    payload: 5
}
```

其中：

- `type`：表示要执行什么操作。

- `payload`：表示操作需要携带的数据。

- ***payload v.负载***

## **3. Reducer：处理数据**

Reducer 是一个函数。

它接收：

- 原来的 state。

- Action 操作指令。

然后根据 Action 的不同，计算出新的 state。

例如：

```js
function reducer(state = { count: 0 }, action) {
    switch (action.type) {
        case "ADD":
            return {
                ...state,
                count: state.count + 1
            };

        case "SUB":
            return {
                ...state,
                count: state.count - 1
            };

        default:
            return state;
    }
}
```

注意：传统 Redux 的 Reducer 必须是纯函数，不能直接修改原来的 state，要覆盖。

# **三、Redux 的工作流程**

流程：

**React 组件**

用户点击按钮

**dispatch(Action)**

发送操作指令

**Reducer**

根据 Action 计算新状态

**Store**

保存新的 State

**React 组件更新**

读取新数据，重新渲染页面

我们用一句话记忆：

**组件 dispatch Action，Reducer 处理 Action，Store 保存新状态，组件重新获取数据。**

下面详细解释每一步。

假设当前：

```js
count = 0
```

用户点击增加按钮。

第一步：组件发送 Action。

```js
dispatch({ type: "ADD" });
```

第二步：Reducer 接收到 Action。

```js
case "ADD":
    return {
        ...state,
        count: state.count + 1
    };
```

第三步：Store 更新数据。

```js
count = 1
```

第四步：React 组件读取到新数据，页面显示：

```js
1
```

# **四、Redux Toolkit（现代 Redux）**

上面讲的是 Redux 的基本原理。

但是现在开发 React 项目时，通常推荐使用 **Redux Toolkit（RTK）**。

它是 Redux 官方推荐的工具集，可以简化 Redux 的写法。

我们接下来学习实际开发中的写法。

## **1. 安装 Redux**

在 React 项目终端中执行：

```js
npm install @reduxjs/toolkit react-redux
```

这两个包分别是：

| 包名               | 作用                 |
| ---------------- | ------------------ |
| @reduxjs/toolkit | 创建和管理 Redux 状态     |
| react-redux      | 让 React 组件连接 Redux |

## **2. 创建 Redux Store**

首先创建一个文件：

```js
src/
 ├── redux/
 │    └── store.js
 ├── App.jsx
 └── main.jsx
```

在 `store.js` 中：

```js
import { configureStore } from "@reduxjs/toolkit";

const store = configureStore({
    reducer: {}
});

export default store;
```

解释：

***configure v.安装，配置***

`configureStore()` 用来创建 Redux Store。

`reducer` 用来配置需要管理的状态处理逻辑。

目前我们还没有创建具体的状态，所以先写一个空对象。

## **3. 创建 Slice**

这是 Redux Toolkit 中非常重要的一个概念。

Slice 可以理解为：

**某一类状态及其对应修改方法的集合。**

例如，我们现在需要管理计数器：

***slice n.薄片***

创建：

```js
src/
 ├── redux/
 │    ├── store.js
 │    └── countSlice.js
```

`countSlice.js`：

```js
import { createSlice } from "@reduxjs/toolkit";

const countSlice = createSlice({
    name: "count",

    initialState: {
        value: 0
    },

    reducers: {
        add(state) {
            state.value++;
        },

        sub(state) {
            state.value--;
        }
    }
});

export const { add, sub } = countSlice.actions;

export default countSlice.reducer;
```

我们逐个解释。

**① name**

```js
name: "count"
```

表示这个 Slice 的名称。

**② initialState**

```js
initialState: {
    value: 0
}
```

表示初始化状态。

也就是一开始：

```js
value = 0
```

**③ reducers**

```js
reducers: {
    add(state) {
        state.value++;
    },

    sub(state) {
        state.value--;
    }
}
```

这里定义了修改状态的方法。

`add`：增加 1。

`sub`：减少 1。

你可能会发现：

这里直接写了：

```js
state.value++;
```

不是说 Redux 不允许直接修改 state 吗？

这是 Redux Toolkit 的一个特殊机制。

它内部使用了 Immer，能够把这种看起来直接修改数据的写法转换为不可变更新。

所以在 Redux Toolkit 的 Reducer 中可以这样写。

**④ 导出 Action**

```js
export const { add, sub } = countSlice.actions;
```

这里导出两个 Action Creator。

以后组件就可以直接使用：

```js
dispatch(add());
dispatch(sub());
```

**⑤ 导出 Reducer**

```js
export default countSlice.reducer;
```

将这个 Slice 对应的 Reducer 导出，交给 Store 管理。

## **4. 将 Slice 注册到 Store**

回到 `store.js`：

```js
import { configureStore } from "@reduxjs/toolkit";
import countReducer from "./countSlice";

const store = configureStore({
    reducer: {
        count: countReducer
    }
});

export default store;
```

这里非常重要：

```js
reducer: {
    count: countReducer
}
```

意思是将 countSlice 管理的数据注册到 Store 中。

以后访问数据时：

```js
state.count.value
```

为什么是这个结构？

因为：

- `state`：整个 Redux 状态。

- `count`：Store 中注册的状态模块名称。

- `value`：countSlice 中定义的数据。

## **5. 使用 Provider 连接 React**

现在 Redux 已经创建好了。

但是 React 组件还不能直接使用它。

我们需要在入口文件 `main.jsx` 中使用 `Provider`。

```js
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

import { Provider } from "react-redux";
import store from "./redux/store";

ReactDOM.createRoot(
    document.getElementById("root")
).render(
    <Provider store={store}>
        <App />
    </Provider>
);
```

重点看：

```js
<Provider store={store}>
    <App />
</Provider>
```

Provider 的作用：

**让它内部的 React 组件都可以访问 Redux Store。**

如果没有 Provider，组件使用 React Redux 的 `useSelector` 和 `useDispatch` 时，就无法找到对应的 Store。

## **6. 在组件中读取数据**

现在打开 `App.jsx`：

```js
import { useSelector, useDispatch } from "react-redux";

import { add, sub } from "./redux/countSlice";

function App() {

    const count = useSelector(
        state => state.count.value
    );

    const dispatch = useDispatch();

    return (
        <div>
            <h1>{count}</h1>

            <button onClick={() => dispatch(add())}>
                增加
            </button>

            <button onClick={() => dispatch(sub())}>
                减少
            </button>
        </div>
    );
}

export default App;
```

这里出现两个非常重要的 Hook。

### **useSelector**

作用：从 Redux Store 中读取数据。

```js
const count = useSelector(
    state => state.count.value
);
```

这里：

```js
state => state.count.value
```

是一个箭头函数。

它表示：

从 Redux 的整体状态中，取出 `count.value`。

可以理解成：

```js
const count = store.getState().count.value;
```

不过在 React 组件中，应该使用 `useSelector`，它会订阅对应的状态变化并在需要时触发重新渲染。

### **useDispatch**

作用：获取 dispatch 方法，用来发送 Action。

```js
const dispatch = useDispatch();
```

然后：

```js
dispatch(add());
```

表示发送增加操作。

```js
dispatch(sub());
```

表示发送减少操作。

注意：

`add()` 和 `sub()` 是从 Slice 导出的 Action Creator，它们会生成 Action。

`dispatch()` 才是真正发送 Action 的方法。

# **五、完整项目结构**

到目前为止，我们已经写完了一个简单的 Redux 计数器。

完整结构如下：

```js
src/
│
├── redux/
│   ├── store.js
│   └── countSlice.js
│
├── App.jsx
└── main.jsx
```

完整运行效果：

**Redux 计数器演示**

# **0**

当前计数

增加 +1减少 -1重置

这是一个交互演示，模拟上面 Redux 计数器的效果。

# **六、Action 如何传递参数？**

实际开发中，我们不只是增加 1，还可能需要增加指定数量。

例如：

用户点击按钮，希望一次增加 5。

这时就需要使用 `payload`。

修改 `countSlice.js`：

```js
import { createSlice } from "@reduxjs/toolkit";

const countSlice = createSlice({
    name: "count",

    initialState: {
        value: 0
    },

    reducers: {
        add(state, action) {
            state.value += action.payload;
        }
    }
});

export const { add } = countSlice.actions;

export default countSlice.reducer;
```

重点：

```js
add(state, action) {
    state.value += action.payload;
}
```

这里的 `action.payload` 就是传递过来的参数。

组件中：

```js
<button onClick={() => dispatch(add(5))}>
    增加5
</button>
```

执行：

```js
dispatch(add(5));
```

相当于向 Reducer 传递了：

```js
{
    type: "count/add",
    payload: 5
}
```

于是：

```js
state.value += 5;
```

就可以一次增加 5。

# **七、Redux 和 useState 有什么区别？**

这个问题很重要。

| 对比     | useState         | Redux         |
| ------ | ---------------- | ------------- |
| 管理范围   | 组件内部状态           | 集中管理的应用状态     |
| 数据共享   | 需要通过 props 等方式传递 | 多个组件可以直接读取    |
| 使用难度   | 简单               | 相对复杂          |
| 适用场景   | 表单输入、弹窗开关        | 购物车、用户信息、全局数据 |
| 数据存储位置 | 组件中              | Redux Store   |

举个例子：

如果只是控制一个按钮是否展开：

```js
const [show, setShow] = useState(false);
```

使用 useState 就足够了。

如果购物车数量需要被 Header、商品列表、购物车页面共同使用，那么可以考虑 Redux。

**不是所有数据都需要放进 Redux。**

不要为了使用 Redux 而使用 Redux。

# **八、Redux 常见知识点总结**

建议把下面这些内容记下来。

| 名称             | 作用                   |
| -------------- | -------------------- |
| Store          | 存储应用状态               |
| State          | 当前保存的数据              |
| Action         | 描述要执行的操作             |
| Reducer        | 根据 Action 计算新状态      |
| dispatch       | 发送 Action            |
| createSlice    | 创建状态模块               |
| configureStore | 创建 Store             |
| Provider       | 将 Store 提供给 React 组件 |
| useSelector    | 读取 Redux 数据          |
| useDispatch    | 获取 dispatch 方法       |
| payload        | Action 携带的数据         |

# **九、练习题：检查是否理解 Redux**

**Redux 基础测试**



**1****.** **Redux 中，Store 的主要作用是什么？**

存储应用状态

**2****.** **React 组件中，哪个 Hook 用来读取 Redux 数据？**

useSelector

**3****.** **dispatch(add()) 的作用是什么？**

发送 Action

**4****.** **如果执行 dispatch(add(5))，Reducer 中应该通过什么获取 5？**

action.payload

# **十、建议 Redux 学习顺序**

1. Redux 基本原理：Store、Action、Reducer。

2. Redux Toolkit：createSlice、configureStore。

3. React Redux：Provider、useSelector、useDispatch。

4. Action 参数传递：payload。

5. 多个 Slice 如何管理不同数据。

6. Redux 异步操作：createAsyncThunk。

7. Redux 在实际项目中的应用。

**我建议你下一步重点学习：多个 Slice 的使用，以及 Redux 如何实现登录状态管理。** 这两个知识点在实际 React 项目中非常常见。
