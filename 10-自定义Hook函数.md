# React 自定义 Hook

**自定义 Hook** 是你自己编写的函数，用来复用组件中的状态逻辑或 Effect 逻辑。

它本身不是组件：通常不返回 JSX，而是把一段可复用的逻辑和数据提供给组件。

```js
import {useState} from "react"

function useToggle () {
    //可复用的逻辑代码
    const [value, setValue] = useState(true)
    const toggle = () => setValue(!value)
    return {
        value,
        toggle
    }
}

function App () {
    const {value, toggle} = useToggle()
    return (
        <div>
            {value && <div>this is div</div>}
            <button onClick = {toggle}>toggle</button>
        </div>
    )
}

export default App
```

- 封装自定义hook通用思路
  
  - 声明一个以use开头的函数
  
  - 在函数内封装可复用逻辑（只要是可复用的逻辑即可）
  
  - 把组件中用到的状态或回调return除去（以对象或数组）
  
  - 在哪个组件中要用到这个逻辑，就执行这个函数，解构出来状态和回调进行使用

## 自定义 Hook 的规则

1. **名称通常以 `use` 开头**，例如 `useWindowWidth`、`useUser`。这样 React 和代码检查工具能识别 Hook。
2. 自定义 Hook 中可以调用其他 Hook，例如 `useState`、`useEffect`。
3. 它必须遵守 Hook 规则：在函数组件或其他自定义 Hook 的顶层调用，不要放在条件语句或循环中。
4. 调用自定义 Hook **不会让多个组件自动共享同一份状态**。每次调用通常有各自独立的状态。
5. 自定义Hook只能在组件中或其它自定义Hook函数中调用。

## 自定义 Hook 和组件的区别

| 对比   | 自定义 Hook                      | 组件                            |
| ---- | ----------------------------- | ----------------------------- |
| 命名   | 通常以 `use` 开头                  | 通常首字母大写                       |
| 用途   | 复用状态和逻辑                       | 返回 JSX，显示界面                   |
| 调用方式 | 在组件顶层调用，例如 `useWindowWidth()` | 通过 JSX 使用，例如 `<WindowInfo />` |

**记忆：**组件负责显示界面；自定义 Hook 负责复用组件逻辑。
