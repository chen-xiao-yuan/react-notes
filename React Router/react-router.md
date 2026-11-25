# React Router（React 路由）

1. 什么是 React Router？

2. 为什么需要路由？

3. 安装 React Router

4. `BrowserRouter`

5. `Routes` 和 `Route`

6. `Link` 和 `NavLink`

7. `useNavigate` 编程式导航

8. `useParams` 动态路由参数

9. `useSearchParams` 查询参数

10. 嵌套路由和 `Outlet`

11. `Navigate` 路由重定向

12. 完整项目示例

## 一、什么是 React Router？

首先理解什么是路由。

假设我们正在开发一个网站，网站有三个页面：

- 首页：Home

- 关于我们：About

- 用户中心：User

传统上，我们可能需要为每个页面创建不同的 HTML 文件。

但是 React 是单页面应用（SPA），通常只有一个 HTML 页面，通过切换不同的 React 组件来展示不同内容。

这时候就需要路由。

路由（Router）：根据不同的 URL 地址，展示不同的组件。

例如：

| URL 地址   | 展示的组件 |
| -------- | ----- |
| `/`      | Home  |
| `/about` | About |
| `/user`  | User  |

路由工作原理

用户访问 `/about`

React Router 匹配路由规则

展示 About 组件

## 二、安装 React Router

现在 React Router 常用的是 `react-router` 包。

在项目终端中执行：

```js
npm install react-router
```

如果你使用的是较早版本的 React Router v6，通常会看到：

```js
npm install react-router-dom
```

下面主要使用新版 React Router 的写法。注意不要把不同版本的导入方式混在一起。

## 三、最重要的三个组件

React Router 最基础的三个组件：

- `BrowserRouter`：路由总容器。

- `Routes`：路由规则的集合。

- `Route`：定义具体的路由规则。

### 1. BrowserRouter

它负责监听浏览器地址变化，让 React Router 能够根据 URL 切换页面。

一般在 `main.jsx` 中使用。

```js
import React from 'react'
import ReactDOM from 'react-dom/client'
import { BrowserRouter } from 'react-router'

import App from './App'

ReactDOM.createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
)
```

为什么要把 App 放在 BrowserRouter 里面？

因为 App 以及它内部的组件需要使用路由功能。

可以把它理解为：先开启路由环境，再让整个应用使用路由。

### 2. Routes

`Routes` 用来包裹多个 `Route`，根据当前 URL 找到匹配的路由。

```js
import { Routes, Route } from 'react-router'
```

### 3. Route

`Route` 用来定义 URL 和组件之间的对应关系。

基本语法：

```js
<Route path="/路径" element={<组件 />} />
```

例如：

```js
function Home() {
  return <h1>首页</h1>
}

function About() {
  return <h1>关于我们</h1>
}

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
    </Routes>
  )
}
```

这里有两个路由：

| path     | element     |
| -------- | ----------- |
| `/`      | `<Home />`  |
| `/about` | `<About />` |

当浏览器地址是 `/about` 时，就展示 About 组件。

注意： `element` 接收的是 JSX 组件元素，所以要写 `<Home />`，而不是 `Home`。

## 四、Link 和 NavLink

现在我们已经可以根据 URL 展示页面了。

但还有一个问题：

用户如何从首页跳转到关于页面？

这就需要 `Link` 和 `NavLink`。

### 1. Link

`Link` 用来实现页面之间的跳转。

```js
import { Link } from 'react-router'

function Home() {
  return (
    <div>
      <h1>首页</h1>

      <Link to="/about">
        跳转到关于页面
      </Link>
    </div>
  )
}
```

点击链接后，浏览器地址会变成 `/about`，React Router 展示对应组件。

`Link` 和 HTML 中的 `a` 标签有什么区别？

```js
<a href="/about">关于我们</a>
```

- `a` 标签通常会触发浏览器重新加载页面。

- `Link` 使用客户端路由导航，通常不会重新加载整个页面。

### 2. NavLink

`NavLink` 和 `Link` 类似，但是它可以判断当前链接是否处于激活状态。

例如：

```js
import { NavLink } from 'react-router'

function Navbar() {
  return (
    <nav>
      <NavLink to="/">首页</NavLink>
      <NavLink to="/about">关于我们</NavLink>
    </nav>
  )
}
```

如果当前 URL 是 `/about`，那么对应的 NavLink 会自动带有 `active` 类名。

可以通过 CSS 设置样式：

```js
.active {
  color: red;
  font-weight: bold;
}
```

这样当前页面对应的导航链接就会显示红色。

记忆：

| 组件      | 作用                |
| ------- | ----------------- |
| Link    | 页面跳转              |
| NavLink | 页面跳转 + 自动识别当前激活状态 |

## 五、useNavigate 编程式导航

前面的 `Link` 是通过点击链接跳转。

那么，如果我想在用户登录成功后，自动跳转到首页，应该怎么办？

这时候就需要 `useNavigate`。

`useNavigate` 是一个 React Hook，可以在 JavaScript 代码中控制页面跳转。

### 基本用法

```js
import { useNavigate } from 'react-router'

function Login() {
  const navigate = useNavigate()

  function handleLogin() {
    // 模拟登录成功
    navigate('/home')
  }

  return (
    <button onClick={handleLogin}>
      登录
    </button>
  )
}
```

理解一下：

```js
const navigate = useNavigate()
```

获取一个导航函数。

```js
navigate('/home')
```

调用导航函数，跳转到 `/home`。

### 常见用法

```js
navigate('/home') 
```

跳转到首页。

```js
navigate(-1)
```

返回上一个页面。

```js
navigate(1)
```

前进一个页面。

```js
navigate('/home', { replace: true })
```

替换当前历史记录，而不是新增一条历史记录。

例如登录成功后，不希望用户点击浏览器返回按钮又回到登录页，就可以考虑使用 `replace: true`。

## 六、useParams 动态路由参数

假设我们正在开发一个用户管理系统。

每个用户都有一个独立的详情页面：

```js
/user/1
/user/2
/user/3
```

如果每个用户都单独写一个 Route，显然很麻烦。

这时候可以使用动态路由参数。

### 1. 定义动态路由

在 `path` 中使用 `:` 定义动态参数：

```js
<Route path="/user/:id" element={<User />} />
```

这里的 `:id` 就是动态参数。

它可以匹配：

- `/user/1`

- `/user/2`

- `/user/100`

### 2. 获取动态参数

使用 `useParams()`：

***param n.参数***

```js
import { useParams } from 'react-router'

function User() {
  const { id } = useParams()

  return (
    <h1>当前用户ID：{id}</h1>
  )
}
```

例如访问：

```js
http://localhost:5173/user/100
```

页面显示：

```js
当前用户ID：100
```

这里要注意：

`useParams()` 返回的是一个对象，动态参数默认是字符串。

### 3. 完整示例

```js
import { BrowserRouter, Routes, Route } from 'react-router'
import { useParams } from 'react-router'

function User() {
  const { id } = useParams()

  return <h1>用户编号：{id}</h1>
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/user/:id" element={<User />} />
      </Routes>
    </BrowserRouter>
  )
}
```

实际项目中，`BrowserRouter` 通常放在 `main.jsx`，这里为了展示完整结构才放在一起。

## 七、useSearchParams 查询参数

除了动态路由参数，还有一种常见参数：查询参数。

例如：

```js
/product?id=100&name=手机
```

其中：

- `?` 表示查询参数开始。

- `id=100` 是一个查询参数。

- `&` 用来连接多个查询参数。

- `name=手机` 是另一个查询参数。

### 1. 获取查询参数

使用 `useSearchParams()`：

```js
import { useSearchParams } from 'react-router'

function Product() {
  const [searchParams] = useSearchParams()

  const id = searchParams.get('id')
  const name = searchParams.get('name')

  return (
    <div>
      <p>商品ID：{id}</p>
      <p>商品名称：{name}</p>
    </div>
  )
}
```

访问：

```js
/product?id=100&name=手机
```

显示：

```js
商品ID：100
商品名称：手机
```

### 2. 修改查询参数

`useSearchParams()` 返回一个数组：

```js
const [searchParams, setSearchParams] = useSearchParams()
```

- `searchParams`：获取查询参数。

- `setSearchParams`：修改查询参数。

例如：

```js
function Product() {
  const [searchParams, setSearchParams] = useSearchParams()

  function changeId() {
    setSearchParams({
      id: '200'
    })
  }

  return (
    <button onClick={changeId}>
      修改商品ID
    </button>
  )
}
```

点击按钮后，URL 会变成：

```js
/product?id=200
```

区分 useParams 和 useSearchParams：

| 对比     | useParams    | useSearchParams          |
| ------ | ------------ | ------------------------ |
| 获取内容   | 动态路由参数       | 查询参数                     |
| URL 示例 | `/user/100`  | `/user?id=100`           |
| 获取方式   | `params.id`  | `searchParams.get('id')` |
| 修改方式   | 通常通过导航改变 URL | `setSearchParams()`      |

## 八、嵌套路由和 Outlet

这是 React Router 中非常重要的知识点。

先看一个实际场景：

我们正在开发一个后台管理系统。

页面包含：

- 首页

- 用户管理

- 商品管理

这三个页面都有相同的侧边栏。

如果每个页面都重复写侧边栏代码，就会产生大量重复代码。

那么有没有办法让多个页面共享一个布局？

答案就是：嵌套路由（Nested Routes）。

### 1. 什么是嵌套路由？

嵌套路由就是一个路由里面再包含其他路由。

例如：

```js
<Routes>
  <Route path="/admin" element={<Admin />}>
    <Route path="user" element={<User />} />
    <Route path="product" element={<Product />} />
  </Route>
</Routes>
```

这里：

- `/admin` 是父路由。

- `/admin/user` 是子路由。

- `/admin/product` 是子路由。

注意：子路由的 `path` 不需要再写 `/admin`。

### 2. 什么是 Outlet？

父组件需要使用 `Outlet` 来指定子路由的显示位置。

```js
import { Outlet, Link } from 'react-router'

function Admin() {
  return (
    <div>
      <h1>后台管理系统</h1>

      <Link to="/admin/user">用户管理</Link>
      <Link to="/admin/product">商品管理</Link>

      <hr />

      <Outlet />
    </div>
  )
}
```

这里的：

```js
<Outlet />
```

就是子路由组件显示的位置。

例如：

访问 `/admin/user`：



Admin 父组件

后台管理系统

用户管理 | 商品管理



Outlet 子路由位置

User 组件

用户管理页面



访问 `/admin/product` 时，父组件不变，Outlet 位置显示 Product 组件。

这就是嵌套路由的核心思想：父组件负责公共布局，Outlet 负责展示子页面。

## 九、Navigate 路由重定向

有时候我们需要自动跳转。

例如：

用户访问 `/`，自动跳转到 `/home`。

这时候可以使用 `Navigate` 组件。

```js
import { Navigate } from 'react-router'

function App() {
  return (
    <Routes>
      <Route path="/" element={<Navigate to="/home" replace />} />
      <Route path="/home" element={<Home />} />
    </Routes>
  )
}
```

当访问 `/` 时，就会自动跳转到 `/home`。

`Navigate` 和 `useNavigate` 有什么区别？

| 对比   | Navigate  | useNavigate |
| ---- | --------- | ----------- |
| 类型   | 组件        | Hook        |
| 使用方式 | JSX 中使用   | 函数中使用       |
| 主要用途 | 根据渲染条件重定向 | 事件或逻辑触发跳转   |

例如登录判断：

```js
function ProtectedRoute() {
  const isLogin = false

  if (!isLogin) {
    return <Navigate to="/login" replace />
  }

  return <Home />
}
```

这里模拟了未登录时跳转登录页。

注意：这只是前端页面访问控制，真正的用户权限还必须由后端验证。

## 十、完整项目实战

现在把前面学到的知识组合起来，做一个简单的网站。

功能：

1. 首页

2. 关于页面

3. 用户详情页面

4. 页面导航

5. 用户动态参数

### 项目结构

```
src/
├── main.jsx
├── App.jsx
└── pages/
    ├── Home.jsx
    ├── About.jsx
    └── User.jsx
```

### 1. main.jsx

```
import React from 'react'
import ReactDOM from 'react-dom/client'
import { BrowserRouter } from 'react-router'
import App from './App'

ReactDOM.createRoot(
  document.getElementById('root')
).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
)
```

### 2. App.jsx

```
import { Routes, Route, Link } from 'react-router'

import Home from './pages/Home'
import About from './pages/About'
import User from './pages/User'

function App() {
  return (
    <div>
      <nav>
        <Link to="/">首页</Link>
        {' | '}
        <Link to="/about">关于</Link>
        {' | '}
        <Link to="/user/100">用户详情</Link>
      </nav>

      <hr />

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/user/:id" element={<User />} />
        <Route path="*" element={<h1>404 页面不存在</h1>} />
      </Routes>
    </div>
  )
}

export default App
```

### 3. Home.jsx

```
function Home() {
  return <h1>这是首页</h1>
}

export default Home
```

### 4. About.jsx

```
function About() {
  return <h1>这是关于页面</h1>
}

export default About
```

### 5. User.jsx

```
import { useParams } from 'react-router'

function User() {
  const { id } = useParams()

  return (
    <h1>当前用户ID：{id}</h1>
  )
}

export default User
```

### 运行效果

## React Router 演示

首页关于用户详情

当前 URL

## /

# 这是首页

这是路由原理的交互演示，不会实际修改浏览器地址栏。

## 十一、React Router 核心知识点总结

建议把下面这张表记下来，后面开发项目时会经常用到。

| 名称                | 类型   | 作用        |
| ----------------- | ---- | --------- |
| `BrowserRouter`   | 组件   | 创建路由环境    |
| `Routes`          | 组件   | 管理路由规则    |
| `Route`           | 组件   | 定义路由规则    |
| `Link`            | 组件   | 页面跳转      |
| `NavLink`         | 组件   | 跳转并识别激活状态 |
| `Outlet`          | 组件   | 展示子路由     |
| `Navigate`        | 组件   | 路由重定向     |
| `useNavigate`     | Hook | 编程式导航     |
| `useParams`       | Hook | 获取动态路由参数  |
| `useSearchParams` | Hook | 获取和修改查询参数 |

官方文档：[React Router 路由教程](https://reactrouter.com/start/declarative/routing?utm_source=chatgpt.com)。

## 十二、课后练习

学完之后，不要只停留在看懂代码，建议自己动手完成下面的练习。

React Router 学习清单

0/6 已完成

1. 安装 react-router，并在 main.jsx 中配置 BrowserRouter。

考察：安装和基础配置

2. 创建 Home、About、Contact 三个组件，实现三个页面之间的跳转。

考察：Routes、Route、Link

3. 使用 NavLink 实现当前页面导航栏高亮。

考察：NavLink

4. 创建 /user/:id 路由，显示不同用户的 ID。

考察：useParams

5. 创建登录页面，点击登录按钮后自动跳转到首页。

考察：useNavigate

6. 创建 /admin/user 和 /admin/product 两个子路由，共用一个后台布局。

考察：嵌套路由、Outlet

我的学习建议：

你现在正在学习 React，建议先把下面四个知识点掌握牢固：

1. `Routes` 和 `Route`：理解路由如何匹配页面。

2. `Link` 和 `NavLink`：理解页面如何跳转。

3. `useNavigate`：理解如何通过函数控制跳转。

4. `useParams`：理解如何从 URL 获取数据。

这四个掌握之后，再学习 `Outlet` 和嵌套路由。

下一步建议： 可以拿你之前做的 TodoList 项目练习 React Router，例如增加首页、任务列表页和任务详情页，把路由真正用到项目中。
