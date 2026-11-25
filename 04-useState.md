# React useState

`useState` 是 React 中最基础、最重要的 Hook 之一。

它主要用于：在函数组件中定义状态，并且通过修改状态来更新页面。

## 一、什么是 useState？

在普通 JavaScript 中，我们可以使用变量存储数据：

```js
let count = 0;

function add() {
    count++;
    console.log(count);
}
```

但是在 React 中，普通变量有一个问题：

修改普通变量，不会自动触发页面重新渲染。

因此，React 提供了 `useState`。

### 1. 基本语法

```js
import { useState } from 'react';

function App() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <h1>{count}</h1>
            <button onClick={() => setCount(count + 1)}>
                点击增加
            </button>
        </div>
    );
}
```

### 2. 语法拆解

```js
const [count, setCount] = useState(0);
```

这行代码可以拆成三个部分：

| 部分         | 含义      |
| ---------- | ------- |
| `count`    | 当前状态值   |
| `setCount` | 修改状态的函数 |
| `0`        | 状态的初始值  |

理解：

- `count`：获取当前的数字。

- `setCount`：修改 `count` 的值。

- `0`：第一次渲染时，`count` 的初始值是 0。

这里的 `[]` 是 JavaScript 的数组解构赋值。

可以理解为从 `useState()` 返回的数组中，分别取出状态值和修改状态的方法。

## 二、useState 如何修改状态？

React 中不能直接修改状态变量。

### 1. 错误写法

```js
const [count, setCount] = useState(0);

function add() {
    count++;
}
```

为什么不行？

因为直接修改 `count` 不会通知 React 重新渲染组件。

### 2. 正确写法

```js
const [count, setCount] = useState(0);

function add() {
    setCount(count + 1);
}
```

调用 `setCount()` 后，React 会安排组件重新渲染。

### 3. 完整案例

```js
import { useState } from 'react';

function App() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>当前数字：{count}</h2>

            <button onClick={() => setCount(count + 1)}>
                +1
            </button>

            <button onClick={() => setCount(count - 1)}>
                -1
            </button>

            <button onClick={() => setCount(0)}>
                重置
            </button>
        </div>
    );
}

export default App;
```

运行效果示意

# 0

−1+1重置

点击按钮，观察状态值变化。

## 三、useState 的函数式更新

这是一个非常重要的知识点，也是 React 面试常考内容。

### 1. 普通更新

```js
const [count, setCount] = useState(0);

setCount(count + 1);
```

意思是：

获取当前的 `count`，然后加 1，再把结果交给 `setCount`。

### 2. 函数式更新

```js
setCount(prev => prev + 1);
```

这里的 `prev` 表示上一次的状态值。

也可以写成普通函数：

```js
setCount(function(prev) {
    return prev + 1;
});
```

两种写法效果一样。

### 3. 为什么要使用函数式更新？

看下面的代码：

```js
function add() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
}
```

假设当前 `count = 0`。

你可能认为结果是 3，但实际上结果是 1。

为什么？

因为这三次调用都读取了当前这次渲染中的 `count`，也就是 0。

相当于：

```js
setCount(1);
setCount(1);
setCount(1);
```

最终结果就是 1。

### 4. 使用函数式更新解决

```js
function add() {
    setCount(prev => prev + 1);
    setCount(prev => prev + 1);
    setCount(prev => prev + 1);
}
```

执行过程：

| 执行次数 | prev | 新状态 |
| ---- | ---- | --- |
| 第一次  | 0    | 1   |
| 第二次  | 1    | 2   |
| 第三次  | 2    | 3   |

最终结果是 3。

记忆：

- 普通更新：`setCount(count + 1)`

- 函数式更新：`setCount(prev => prev + 1)`

- 当新状态需要根据旧状态计算时，优先使用函数式更新。

## 四、useState 可以存储哪些数据类型？

`useState` 不仅可以存储数字，还可以存储字符串、布尔值、数组、对象等。

### 1. 数字 Number

```js
const [count, setCount] = useState(0);

setCount(10);
```

### 2. 字符串 String

```js
const [name, setName] = useState('张三');

setName('李四');
```

### 3. 布尔值 Boolean

通常用于控制显示和隐藏。

```js
const [show, setShow] = useState(true);
```

例如：

```js
function App() {
    const [show, setShow] = useState(true);

    return (
        <div>
            <button onClick={() => setShow(!show)}>
                切换显示
            </button>

            {show && <p>这是一段内容</p>}
        </div>
    );
}
```

### 4. 数组 Array

例如存储 TodoList 任务：

```js
const [todos, setTodos] = useState([]);
```

添加任务：

```js
function addTodo() {
    setTodos([...todos, '学习 React']);
}
```

这里的：

```js
[...todos, '学习 React']
```

使用了扩展运算符。

作用是：

1. 复制原来的 todos 数组。

2. 在数组末尾添加新任务。

3. 生成一个新数组。

删除任务：

```js
function deleteTodo(index) {
    setTodos(todos.filter((item, i) => i !== index));
}
```

`filter()` 会返回一个新数组，保留不满足删除条件的其他元素。

### 5. 对象 Object

```js
const [user, setUser] = useState({
    name: '张三',
    age: 18
});
```

修改对象中的某个属性：

```js
setUser({
    ...user,
    age: 20
});
```

为什么要使用 `...user`？

因为我们只想修改 `age`，但又不想丢失原来的 `name`。

相当于：

```js
{
    name: '张三',
    age: 20
}
```

注意：不要直接这样写：

```js
user.age = 20;
setUser(user);
```

这会直接修改原对象，React 可能无法正确识别状态变化。应该覆盖。

## 五、useState 与事件绑定

React 中经常通过事件调用状态修改函数。

### 1. 点击事件 onClick

```js
function App() {
    const [count, setCount] = useState(0);

    function handleClick() {
        setCount(count + 1);
    }

    return (
        <button onClick={handleClick}>
            点击
        </button>
    );
}
```

注意两种写法：

```js
<button onClick={handleClick}>
```

点击时执行 `handleClick`。

```js
<button onClick={handleClick()}>
```

渲染时就会调用 `handleClick()`，而不是等待点击。

如果需要传递参数：

```js
<button onClick={() => handleClick(10)}>
    点击
</button>
```

这里使用箭头函数，是为了让点击时才执行函数。

### 2. 输入框 onChange

```js
function App() {
    const [name, setName] = useState('');

    return (
        <div>
            <input
                value={name}
                onChange={(e) => setName(e.target.value)}
            />

            <p>输入的内容：{name}</p>
        </div>
    );
}
```

解释：

| 代码               | 含义             |
| ---------------- | -------------- |
| `value={name}`   | 输入框的值由 name 控制 |
| `onChange`       | 输入内容发生变化时触发    |
| `e`              | 事件对象           |
| `e.target`       | 当前触发事件的元素      |
| `e.target.value` | 输入框当前的内容       |
| `setName()`      | 更新状态           |

这种写法叫做受控组件。

## 六、useState 的使用规则

使用 `useState` 时，需要注意以下规则。

规则 1：只能在函数组件或者自定义 Hook 的顶层调用。

正确：

```js
function App() {
    const [count, setCount] = useState(0);

    return <div>{count}</div>;
}
```

错误：

```js
function App() {
    if (true) {
        const [count, setCount] = useState(0);
    }

    return <div></div>;
}
```

不能在条件语句、循环或普通嵌套函数中调用 Hook。

规则 2：不要直接修改状态。

错误：

```js
count = 10;
```

正确：

```js
setCount(10);
```

规则 3：状态更新是异步调度的，不要认为调用 setState 后，当前代码中的状态变量立即改变。

例如：

```js
function add() {
    setCount(count + 1);

    console.log(count);
}
```

这里打印的仍然是当前这次渲染中的旧值。

React 会在后续渲染中提供新的状态值。

## 七、useState 常见面试题

1. 什么是 useState？

答：`useState` 是 React 提供的一个 Hook，用于在函数组件中添加状态。调用状态更新函数后，React 会安排组件重新渲染。

2. useState 返回什么？

答：返回一个包含两个元素的数组：

- 当前状态值。

- 更新状态的函数。
3. 为什么不能直接修改 state？

答：直接修改状态不会通知 React 进行重新渲染，而且可能导致状态引用没有发生变化，造成页面显示不正确。

4. setState 和 useState 有什么关系？

答：`useState` 是 Hook 名称，而 `setCount` 是调用 `useState` 后获得的状态更新函数。它们不是同一个东西。

5. useState 可以存储对象和数组吗？

答：可以。修改对象或数组时，通常应该创建新的对象或数组，而不是直接修改原来的数据。

6. 什么是函数式更新？

答：通过传入一个函数来更新状态，例如：

```js
setCount(prev => prev + 1);
```

当新状态依赖旧状态时，这种方式更加可靠。

## 八、知识点总结

| 知识点   | 代码                           | 作用      |
| ----- | ---------------------------- | ------- |
| 定义状态  | `useState(0)`                | 设置初始状态  |
| 获取状态  | `count`                      | 获取当前状态  |
| 修改状态  | `setCount(10)`               | 修改状态    |
| 函数式更新 | `setCount(prev => prev + 1)` | 根据旧状态更新 |
| 布尔状态  | `useState(true)`             | 控制显示隐藏  |
| 数组状态  | `useState([])`               | 存储列表    |
| 对象状态  | `useState({})`               | 存储对象    |
| 输入框绑定 | `value` + `onChange`         | 实现受控组件  |

最重要的一句话：

`useState` = 定义状态 + 修改状态 + 触发组件重新渲染。

下一步建议学习 useEffect：它通常和 `useState` 配合使用，用于处理数据请求、定时器、监听事件等副作用。
