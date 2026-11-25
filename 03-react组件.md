# React 组件（Component）

在 React 中，组件就是可以重复使用的 UI（用户界面）模块。



## 一、什么是组件？

先看一个普通 HTML 页面：

```js
<div>
    <h1>我的网站</h1>
    <button>登录</button>
</div>
```

在 React 中，可以把它封装成一个组件：

```js
function App() {
    return (
        <div>
            <h1>我的网站</h1>
            <button>登录</button>
        </div>
    );
}
```

这里的 `App` 就是一个组件。

使用组件：

```js
function App() {
    return <h1>我的网站</h1>;
}

function Home() {
    return (
        <div>
            <App />
            <App />
        </div>
    );
}
```

注意：

- 组件名称首字母必须大写，例如 `App`、`Home`。

- 使用组件时写成 `<App />`。

- 组件可以重复使用。

## 二、React 组件的两种形式

React 早期有类组件和函数组件两种形式。

现在主要使用函数组件。

### 1. 函数组件（重点）

```js
function Welcome() {
    return <h1>欢迎学习 React</h1>;
}
```

也可以使用箭头函数：

```js
const Welcome = () => {
    return <h1>欢迎学习 React</h1>;
};
```

```js
const Welcome = () => <h1>欢迎学习 React</h1>;
```

使用方法：

```js
function Button() {
    return <button></button>
}
/*自闭和*/
</Button>
/*成对出现*/
<Button></Button>
```

### 2. 类组件（了解）

```js
import React from 'react';

class Welcome extends React.Component {
    render() {
        return <h1>欢迎学习 React</h1>;
    }
}
```

目前新项目一般优先使用函数组件和 Hooks。 

## 三、组件之间如何嵌套？

```js
function Header() {
    return <h1>网站头部</h1>;
}

function Main() {
    return <h2>网页内容</h2>;
}

function Footer() {
    return <h3>网站底部</h3>;
}

function App() {
    return (
        <div>
            <Header />
            <Main />
            <Footer />
        </div>
    );
}
```

可以理解为：

```js
App
 ├── Header
 ├── Main
 └── Footer
```

这种方式叫做组件组合。

## 四、组件与普通函数有什么区别？

两者看起来很像，但用途不同。

| 普通函数          | React 组件         |
| ------------- | ---------------- |
| 用来执行普通逻辑      | 用来描述 UI          |
| 可以返回数字、字符串等   | 通常返回 JSX         |
| 函数名一般小写开头     | 组件名必须大写开头        |
| 普通函数调用 `fn()` | 组件通常使用 `<App />` |

例如：

```js
// 普通函数
function add(a, b) {
    return a + b;
}

// React 组件
function Welcome() {
    return <h1>Hello React</h1>;
}
```

# 
