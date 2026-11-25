#### JSX 基础知识（React）

JSX 是 React 开发中非常重要的基础知识。它允许我们在 JavaScript 代码中编写类似 HTML 的结构，让页面组件的编写更加直观。

JSX $=$ JavaScript + XML 风格的语法，是一种 JavaScript 的语法扩展。

注意：JSX 不是 HTML，也不是 JavaScript 原生语法，它需要经过 Babel、编译器等工具转换后才能运行。

## 一、什么是 JSX？

### 1. JSX 的基本概念

传统 JavaScript 创建 HTML 元素：

```js
const title = document.createElement("h1");

title.innerText = "Hello React";

document.body.appendChild(title);
```

使用 JSX：

```js
const title = <h1>Hello React</h1>;
```

### 2. JSX 的基本语法

```js
const element = (
    <div>
        <h1>欢迎学习 React</h1>
        <p>这是我的第一个 JSX 页面</p>
    </div>
);
```

注意：

- JSX 标签需要正确闭合。

- JSX 中只能有一个根元素。

- 可以使用圆括号包裹多行 JSX，便于阅读。

- JSX 标签区分大小写。

## 二、JSX 中嵌入 JavaScript 表达式

### 1. 使用 `{}` 插入变量

在 JSX 中，可以使用花括号 `{}` 插入 JavaScript 表达式。

```js
const name = "小明";
const age = 18;

const element = (
    <div>
        <h1>我的名字是：{name}</h1>
        <p>我的年龄是：{age}</p>
    </div>
);
```

页面显示：

```js
我的名字是：小明
我的年龄是：18
```

### 2. 插入计算表达式

```js
const a = 10;
const b = 20;

const element = (
    <h1>{a + b}</h1>
);
```

显示：

```js
30
```

### 3. 插入函数调用/方法调用

```js
function getName() {
    return "小明";
}

const element = (
    <h1>{getName()}</h1>
);
```

### 4. 注意：花括号中必须是表达式

可以：

```js
<h1>{1 + 2}</h1>
<h1>{name}</h1>
<h1>{getName()}</h1>
```

不可以直接写语句：

```js
{/* 错误示例：不能直接在 JSX 花括号中写 if */}
```

例如，`if`、`for` 是语句，不能直接放进 JSX 的 `{}` 中。

需要条件判断时，可以使用三元表达式或逻辑与运算符。

### 5. 使用js对象

```js
<div style={{color: 'red'}}>this</div>
```

## 三、JSX 中的条件渲染

条件渲染就是根据不同条件显示不同内容。

### 1. 使用三元运算符

语法：

```js
条件 ? 条件成立时的内容 : 条件不成立时的内容
```

示例：

```js
const isLogin = true;

const element = (
    <div>
        {isLogin ? <h1>欢迎回来</h1> : <h1>请先登录</h1>}
    </div>
);
```

如果 `isLogin` 为 `true`，显示欢迎回来；否则显示请先登录。

### 2. 使用逻辑与 `&&`

```js
const isLogin = true;

const element = (
    <div>
        {isLogin && <h1>欢迎回来</h1>}
    </div>
);
```

只有条件为真时，才显示后面的 JSX。

注意：如果条件左边是数字 `0`，例如 `{count && <p>...</p>}`，当 `count` 为 `0` 时，页面可能会显示数字 `0`。可以改成 `{count > 0 && <p>...</p>}`。

### 3. 使用 if 判断

如果判断逻辑比较复杂，可以提前使用 `if`：

```js
function Welcome({ isLogin }) {
    if (isLogin) {
        return <h1>欢迎回来</h1>;
    }

    return <h1>请先登录</h1>;
}
```

## 四、JSX 中的列表渲染

列表渲染就是把数组中的数据转换为页面元素。

React 中最常用的是 `map()`。

### 1. 基本用法

```js
const fruits = ["苹果", "香蕉", "橘子"];

const element = (
    <ul>
        {fruits.map((fruit, index) => (
            <li key={index}>{fruit}</li>
        ))}
    </ul>
);
```

显示：

- 苹果

- 香蕉

- 橘子

### 2. 为什么需要 key？

`key` 是 React 用来识别列表元素的特殊属性。

当数组中的元素发生新增、删除或顺序变化时，React 可以通过 `key` 更准确地识别哪些元素发生了变化。

例如：

```js
const todos = [
    { id: 1, text: "学习 JavaScript" },
    { id: 2, text: "学习 React" },
    { id: 3, text: "练习 JSX" }
];

const element = (
    <ul>
        {todos.map(todo => (
            <li key={todo.id}>
                {todo.text}
            </li>
        ))}
    </ul>
);
```

注意： 尽量使用数据本身稳定且唯一的 ID 作为 `key`，不要在列表可能变化时随意使用数组下标。

## 五、JSX 中的属性

JSX 的属性写法与 HTML 有一些区别。

### 1. class 改为 className

HTML：

```js
<div class="box">Hello</div>
```

JSX：

```js
<div className="box">Hello</div>
```

因为 `class` 在 JavaScript 中是保留字，所以 JSX 使用 `className`。

### 2. for 改为 htmlFor

HTML：

```js
<label for="username">用户名</label>
<input id="username" />
```

JSX：

```js
<label htmlFor="username">用户名</label>
<input id="username" />
```

### 3. 属性值可以使用表达式

```js
const imgUrl = "/images/photo.png";

const element = (
    <img src={imgUrl} alt="图片" />
);
```

### 4. 行内样式

JSX 中的 `style` 接收一个 JavaScript 对象。

```js
const element = (
    <h1 style={{
        color: "red",
        fontSize: "30px",
        backgroundColor: "yellow"
    }}>
        Hello React
    </h1>
);
```

注意：

- CSS 属性通常使用小驼峰命名。

- `font-size` 写成 `fontSize`。

- `background-color` 写成 `backgroundColor`。

- `style` 的值是对象，而不是字符串。

## 六、JSX 中的事件处理

React 使用事件属性处理用户操作。

### 1. 基本语法

HTML：

```js
<button onclick="handleClick()">点击</button>
```

JSX：

```js
function handleClick() {
    alert("按钮被点击了");
}

const element = (
    <button onClick={handleClick}>
        点击我
    </button>
);
```

注意：

- React 事件名称通常采用驼峰命名，例如 `onClick`。

- 传入的是函数，而不是函数调用结果。

- `onClick={handleClick}` 是正确写法。

- `onClick={handleClick()}` 会在渲染时立即调用函数，通常不是想要的效果。

### 2. 事件传参

```js
function App() {
    function handleClick(name) {
        alert(`你好，${name}`);
    }

    return (
        <button onClick={() => handleClick("小明")}>
            点击
        </button>
    );
}
```

这里使用箭头函数，是为了在点击时才执行 `handleClick()`。

## 七、JSX 中的 Fragment（片段）

### 1. 什么是 Fragment？

***fragment n.碎片，片段，残存部分***

JSX 要求返回多个并列元素时有一个共同的根节点。

如果不想额外增加一个 `div`，可以使用 Fragment。

```js
function App() {
    return (
        <>
            <h1>Hello React</h1>
            <p>学习 JSX</p>
        </>
    );
}
```

`<>...</>` 就是 Fragment 的简写。

也可以写成：

```js
import { Fragment } from "react";

function App() {
    return (
        <Fragment>
            <h1>Hello React</h1>
            <p>学习 JSX</p>
        </Fragment>
    );
}
```

Fragment 不会额外生成 DOM 元素。

## 八、JSX 与 HTML 的区别

| 对比     | HTML          | JSX                |
| ------ | ------------- | ------------------ |
| CSS 类名 | `class`       | `className`        |
| 标签属性   | `for`         | `htmlFor`          |
| 事件     | `onclick`     | `onClick`          |
| 行内样式   | 字符串           | JavaScript 对象      |
| 插入变量   | 不支持直接插入 JS 变量 | 使用 `{}`            |
| 标签闭合   | 部分标签可省略       | 必须正确闭合             |
| 多个根元素  | 可以直接存在于文档中    | 一个 JSX 返回结构需要共同根节点 |

## 九、JSX 综合案例：TodoList

结合你之前写过的 JavaScript TodoList，我们用 JSX 实现一个简单的任务列表。

下面是 React 组件代码，可以放在支持 React 的项目中运行。

```js
import { useState } from "react";

function App() {
    const [todos, setTodos] = useState([
        { id: 1, text: "学习 JSX", completed: false },
        { id: 2, text: "学习 React", completed: true }
    ]);

    function deleteTodo(id) {
        setTodos(todos.filter(todo => todo.id !== id));
    }

    return (
        <div>
            <h1>我的 TodoList</h1>

            <ul>
                {todos.map(todo => (
                    <li key={todo.id}>
                        <span>
                            {todo.text}
                        </span>

                        <button onClick={() => deleteTodo(todo.id)}>
                            删除
                        </button>
                    </li>
                ))}
            </ul>
        </div>
    );
}

export default App;
```

这个案例涉及：

1. `class` / 函数组件：定义页面组件。

2. JSX：编写页面结构。

3. `{}`：插入 JavaScript 表达式。

4. `map()`：遍历任务数组。

5. `key`：识别列表元素。

6. `onClick`：绑定点击事件。

7. `filter()`：筛选出没有被删除的任务。

8. `useState()`：保存任务数据并在更新时触发页面重新渲染。

这里的 `useState` 是 React Hook，不属于 JSX 语法本身。

## 十、JSX 高频面试知识点总结

| 知识点      | 需要记住的内容                   |
| -------- | ------------------------- |
| JSX 是什么  | JavaScript 的语法扩展          |
| JSX 插入变量 | 使用 `{}`                   |
| JSX 根元素  | 返回结构需要共同根节点               |
| class    | 使用 `className`            |
| for      | 使用 `htmlFor`              |
| 条件渲染     | 三元运算符、`&&`                |
| 列表渲染     | 使用 `map()`                |
| key      | 用于识别列表元素                  |
| 事件绑定     | 使用驼峰命名，如 `onClick`        |
| 行内样式     | 使用 JavaScript 对象          |
| Fragment | `<>...</>`，不增加额外 DOM      |
| JSX 编译   | 需要经过转换才能被 JavaScript 引擎执行 |
