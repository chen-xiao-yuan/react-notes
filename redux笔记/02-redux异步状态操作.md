# **Redux 异步状态操作（createAsyncThunk）**

前面我们学习了 Redux 的同步状态操作，例如：

```js
increment(state) {
    state.count++;
}
```

点击按钮，数据立即增加 1。

但是，在实际开发中，我们经常需要执行一些**需要等待结果的操作**，例如：

- 从服务器获取用户信息。

- 获取商品列表。

- 用户登录，向后端发送账号和密码。

- 获取文章数据。

- 提交表单。

这些操作通常需要发送网络请求，而网络请求不是立即完成的。

这就是 Redux 异步状态操作要解决的问题。

我们主要学习 Redux Toolkit 提供的 `createAsyncThunk`。

# **一、为什么需要异步操作？**

先看一个实际场景：我们想从服务器获取用户信息。

```js
fetch("https://example.com/user")
    .then(res => res.json())
    .then(data => {
        console.log(data);
    });
```

这里的 `fetch()` 是一个异步请求。

发送请求之后，我们不能立即得到服务器的数据，需要等待一段时间。

在等待过程中，页面应该显示什么？

通常有三种情况：

pending

**正在请求**

请求还没有完成，可以显示加载中……

fulfilled

**请求成功**

服务器返回数据，页面展示用户信息。

rejected

**请求失败**

网络异常或服务器报错，页面显示错误信息。

这三个状态是 Redux 异步操作的核心。

# **二、什么是 createAsyncThunk？**

***thunk   n./v.延迟***

`createAsyncThunk` 是 Redux Toolkit 提供的一个函数。

它可以帮助我们创建异步 Action。

先看基本语法：

```js
import { createAsyncThunk } from "@reduxjs/toolkit";

const getData = createAsyncThunk(
    "模块名称/操作名称",

    async (参数, thunkAPI) => {
        // 执行异步操作
        const res = await fetch("请求地址");

        const data = await res.json();

        return data;
    }
);
```

我们拆开理解。

### **1. 第一个参数**

```js
"模块名称/操作名称"
```

例如：

```js
"user/getUser"
```

表示用户模块中的获取用户操作。

这个字符串会参与生成 Action 的 type。

### **2. 第二个参数**

```js
async (参数, thunkAPI) => {
    // 异步操作
}
```

这是一个异步函数。

- `参数`：调用异步 Action 时传入的数据。

- `thunkAPI`：Redux Toolkit 提供的辅助对象，可以访问 dispatch、getState 等方法。

### **3. return**

```js
return data;
```

异步操作成功后，返回的数据会放到：

```js
action.payload
```

中。

这点非常重要，后面会用到。

# **三、createAsyncThunk 自动生成三个状态**

这是最重要的知识点。

当我们使用 `createAsyncThunk` 创建异步操作时，它会自动生成三个 Action：

| Action      | 含义    | 什么时候触发 |
| ----------- | ----- | ------ |
| `pending`   | 请求进行中 | 请求刚开始  |
| `fulfilled` | 请求成功  | 请求成功完成 |
| `rejected`  | 请求失败  | 请求发生错误 |

例如：

```js
const getUser = createAsyncThunk(
    "user/getUser",
    async () => {
        const res = await fetch(
            "https://jsonplaceholder.typicode.com/users/1"
        );

        if (!res.ok) {
            throw new Error("请求失败");
        }

        return await res.json();
    }
);
```

当我们执行：

```js
dispatch(getUser());
```

Redux 会自动按照请求结果触发对应的 Action。

**dispatch(getUser())**

发起异步请求

**pending**

请求开始

**fulfilled**

请求成功

**rejected**

请求失败

注意：

这三个 Action 不需要我们手动创建，`createAsyncThunk` 会自动生成。

但是，**我们还需要使用** `extraReducers` **来处理这三个 Action 对应的状态变化。**

# **四、extraReducers：处理异步状态**

还记得之前学的 `createSlice` 吗？

同步操作使用：

```js
reducers: {
    increment(state) {
        state.count++;
    }
}
```

那么异步操作应该怎么处理？

答案是：使用 `extraReducers`。

先看完整代码。

## **1. 创建 userSlice.js**

项目结构：

```js
src/
│
├── redux/
│   ├── store.js
│   └── userSlice.js
│
├── App.jsx
└── main.jsx
```

`userSlice.js`：

```js
import {
    createSlice,
    createAsyncThunk
} from "@reduxjs/toolkit";

// 1. 创建异步 Action
export const getUser = createAsyncThunk(
    "user/getUser",

    async () => {
        const res = await fetch(
            "https://jsonplaceholder.typicode.com/users/1"
        );

        if (!res.ok) {
            throw new Error("获取用户失败");
        }

        const data = await res.json();

        return data;
    }
);

// 2. 创建 Slice
const userSlice = createSlice({
    name: "user",

    initialState: {
        userInfo: {},
        loading: false,
        error: null
    },

    reducers: {},

    // 3. 处理异步 Action
    extraReducers: (builder) => {
        builder
            .addCase(getUser.pending, (state) => {
                state.loading = true;
                state.error = null;
            })

            .addCase(getUser.fulfilled, (state, action) => {
                state.loading = false;
                state.userInfo = action.payload;
            })

            .addCase(getUser.rejected, (state, action) => {
                state.loading = false;
                state.error = action.error.message;
            });
    }
});

export default userSlice.reducer;
```

这段代码比较长，我们分成几个部分理解。

### **① initialState：初始化状态**

```js
initialState: {
    userInfo: {},
    loading: false,
    error: null
}
```

我们定义了三个数据：

| 数据       | 作用         |
| -------- | ---------- |
| userInfo | 保存获取到的用户信息 |
| loading  | 判断是否正在请求   |
| error    | 保存错误信息     |

为什么需要这三个数据？

因为页面需要根据请求状态显示不同的内容。

### **② extraReducers**

```js
extraReducers: (builder) => {
    builder
        .addCase(...)
}
```

`extraReducers` 专门用来处理其他地方创建的 Action。

这里主要就是处理 `createAsyncThunk` 自动生成的三个 Action。

### **③ 处理 pending**

```js
.addCase(getUser.pending, (state) => {
    state.loading = true;
    state.error = null;
})
```

当请求开始时：

```js
loading = true
```

表示正在加载。

同时清空之前的错误信息。

### **④ 处理 fulfilled**

```js
.addCase(getUser.fulfilled, (state, action) => {
    state.loading = false;
    state.userInfo = action.payload;
})
```

当请求成功时：

```js
state.loading = false;
```

表示请求结束。

```js
state.userInfo = action.payload;
```

把服务器返回的数据保存到 userInfo 中。

这里的 `action.payload` 就是前面异步函数 `return data` 返回的数据。

### **⑤ 处理 rejected**

```
.addCase(getUser.rejected, (state, action) => {
    state.loading = false;
    state.error = action.error.message;
})
```

当请求失败时：

```
state.loading = false;
```

表示请求已经结束。

```
state.error = action.error.message;
```

保存错误信息。

# **五、配置 Store**

前面创建了 `userSlice`，现在需要把它注册到 Store 中。

`store.js`：

```
import { configureStore } from "@reduxjs/toolkit";

import userReducer from "./userSlice";

const store = configureStore({
    reducer: {
        user: userReducer
    }
});

export default store;
```

这里和之前的同步操作没有区别。

注意：

```
user: userReducer
```

因此以后获取用户状态时，要使用：

```
state.user.userInfo
state.user.loading
state.user.error
```

# **六、在 React 组件中使用异步操作**

接下来打开 `App.jsx`：

```
import { useSelector, useDispatch } from "react-redux";

import { getUser } from "./redux/userSlice";

function App() {

    // 获取 Redux 数据
    const { userInfo, loading, error } = useSelector(
        state => state.user
    );

    // 获取 dispatch
    const dispatch = useDispatch();

    // 点击按钮获取用户
    const handleGetUser = () => {
        dispatch(getUser());
    };

    return (
        <div>
            <button onClick={handleGetUser}>
                获取用户信息
            </button>

            {loading && <p>正在加载...</p>}

            {error && <p>{error}</p>}

            {userInfo.name && (
                <div>
                    <p>姓名：{userInfo.name}</p>
                    <p>邮箱：{userInfo.email}</p>
                </div>
            )}
        </div>
    );
}

export default App;
```

我们重点看三个地方。

**1. 获取状态**

```
const { userInfo, loading, error } = useSelector(
    state => state.user
);
```

这里使用了对象解构。

相当于：

```
const userInfo = useSelector(
    state => state.user.userInfo
);

const loading = useSelector(
    state => state.user.loading
);

const error = useSelector(
    state => state.user.error
);
```

**2. 发送异步 Action**

```
dispatch(getUser());
```

这里和之前的同步操作很像：

```
dispatch(increment());
```

区别在于：

- `increment()` 是同步 Action。

- `getUser()` 是异步 Action。

**3. 根据状态显示内容**

```
{loading && <p>正在加载...</p>}

{error && <p>{error}</p>}

{userInfo.name && (
    <p>{userInfo.name}</p>
)}
```

因为 Redux 状态发生变化时，`useSelector` 会让组件在需要时重新渲染，所以页面会自动显示最新的数据。

# **七、同步操作和异步操作的区别**

这部分一定要区分清楚。

| 对比     | 同步操作      | 异步操作                       |
| ------ | --------- | -------------------------- |
| 创建方式   | reducers  | createAsyncThunk           |
| 处理方式   | reducers  | extraReducers              |
| 是否等待结果 | 不需要       | 通常需要                       |
| 状态变化   | 通常一次完成    | pending、fulfilled、rejected |
| 典型场景   | 加减数字、修改名称 | 网络请求、登录、获取数据               |

看一下代码对比：

**同步操作**

```
reducers: {
    increment(state) {
        state.count++;
    }
}
```

直接修改状态

**异步操作**

```
extraReducers: (builder) => {
    builder
        .addCase(getUser.pending, ...)
        .addCase(getUser.fulfilled, ...)
        .addCase(getUser.rejected, ...)
}
```

根据请求结果修改状态

# **八、如果异步操作需要传递参数怎么办？**

例如，我们不想固定获取 ID 为 1 的用户，而是希望根据用户输入的 ID 获取用户信息。

只需要修改 `createAsyncThunk`。

```
export const getUser = createAsyncThunk(
    "user/getUser",

    async (id) => {
        const res = await fetch(
            `https://jsonplaceholder.typicode.com/users/${id}`
        );

        if (!res.ok) {
            throw new Error("获取用户失败");
        }

        return await res.json();
    }
);
```

这里：

```
async (id) => {}
```

`id` 就是接收的参数。

组件中：

```
dispatch(getUser(3));
```

就会把 `3` 传给异步函数中的 `id`。

最终请求：

```
https://jsonplaceholder.typicode.com/users/3
```

这个和之前同步操作中的 `payload` 有相似之处：

```
dispatch(add(5));
```

只不过异步操作中，传递的参数会作为 `createAsyncThunk` 第二个参数中异步函数的第一个参数。

# **九、完整工作流程总结**

把整个过程串起来：

1. **createAsyncThunk 创建异步 Action**
   
   ```
   export const getUser = createAsyncThunk(
      "user/getUser",
      async () => {
          const res = await fetch(url);
          return await res.json();
      }
   );
   ```

2. **组件 dispatch 发送请求**
   
   ```
   dispatch(getUser());
   ```

3. **pending 处理请求中状态**
   
   ```
   state.loading = true;
   ```

4. **请求成功或失败**
   
   成功：`fulfilled`
   
   失败：`rejected`

5. **extraReducers 修改 Redux 状态**
   
   ```
   state.userInfo = action.payload;
   ```

6. **useSelector 获取新数据**
   
   ```
   const userInfo = useSelector(
      state => state.user.userInfo
   );
   ```
   
   React 组件根据新状态重新渲染。

# **十、知识点自测**

这几道题可以检查你是否真正理解了异步 Redux。

**Redux 异步操作测试**

0/4

**1****.** **createAsyncThunk 自动生成几个状态 Action？**

1个

2个

3个

4个

**2****.** **请求成功后，服务器返回的数据通常从哪里获取？**

state.payload

action.payload

action.data

state.data

**3****.** **异步 Action 的状态应该在哪里处理？**

reducers

extraReducers

configureStore

useSelector

**4****.** **dispatch(getUser(3)) 中的 3 会传到哪里？**

createSlice 的 name

initialState

异步函数的第一个参数

Store 的 reducer

提交答案

**最后记住这四个核心知识点：**

1. `createAsyncThunk`：创建异步 Action。

2. `pending`：请求进行中。

3. `fulfilled`：请求成功。

4. `rejected`：请求失败。

5. `extraReducers`：处理这三个状态。

建议你接下来学习 **Redux 异步登录案例**：输入用户名和密码，发送登录请求，根据请求结果保存用户信息和登录状态。这能把 Redux、React 表单、异步请求三个知识点串起来。
