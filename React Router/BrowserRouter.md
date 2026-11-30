如果你不写 `BrowserRouter`，要看你使用的是哪种路由配置方式。

## **一、使用组件式路由**

例如：

```
import { Routes, Route } from 'react-router'

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
    </Routes>
  )
}
```

如果外面没有 `BrowserRouter`，通常会报错：

```
useRoutes() may be used only in the context of a Router component
```

原因是：

`Routes` 和 `Route` 需要路由环境才能正常工作。

所以一般要在 `main.jsx` 中配置：

```
import { BrowserRouter } from 'react-router'

ReactDOM.createRoot(
  document.getElementById('root')
).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
)
```

## **二、使用 createBrowserRouter**

如果你使用的是之前截图中的写法：

```
const router = createBrowserRouter([
  {
    path: '/',
    element: <Home />
  },
  {
    path: '/about',
    element: <About />
  }
])
```

那么就不需要再写 `BrowserRouter`！

但是需要使用 `RouterProvider`：

```
import { RouterProvider } from 'react-router'

ReactDOM.createRoot(
  document.getElementById('root')
).render(
  <RouterProvider router={router} />
)
```

因为 `RouterProvider` 会提供路由环境。

## **三、总结**

| 路由写法                                   | 是否需要 BrowserRouter |
| -------------------------------------- | ------------------ |
| `BrowserRouter + Routes + Route`       | 需要                 |
| `createBrowserRouter + RouterProvider` | 不需要                |

**记住一个核心知识点：**

`BrowserRouter` 和 `RouterProvider` 都能为 React 应用提供路由环境，但它们对应不同的路由配置方式。

你现在学习的 `createBrowserRouter` 方式，记住这一套就行：

```
createBrowserRouter
        ↓
创建路由配置
        ↓
RouterProvider
        ↓
启动路由
```
