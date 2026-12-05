# 定制方案

### 1.全局定制

整个应用范围内的组件都生效

### 2.局部定制

只在某些元素内部的组件生效

---

# 实现方式

```js
<div className = "purple-theme">
    <Button color = "primary">局部测试</Button>
</div>
<Button color = "primary">测试</Button>
```

全局：

```css
:root:root {
    --adm-color-primary: #a062d4;
}
```

局部：

```css
.purple-theme {
    --adm-color-primary: #a062d4;
}
```




