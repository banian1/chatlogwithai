# event.target 解释

## target = 触发事件的元素

```javascript
button.addEventListener('click', function(event) {
    // event.target = 那个被点击的按钮
    console.log(event.target);
});
```

## 例子

```html
<button id="btn">点我</button>
```

```javascript
document.getElementById('btn').addEventListener('click', function(event) {
    console.log(event.target);                    // <button id="btn">点我</button>
    console.log(event.target.id);                // "btn"
    console.log(event.target.textContent);        // "点我"
});
```

## admin.js 中的例子

```javascript
document.getElementById('fileInput').addEventListener('change', function(e) {
    // e.target = fileInput 元素（用户选择文件的地方）
    // e.target.files = 用户选择的文件列表

    const file = e.target.files[0];  // 获取第一个文件
});
```

## 对比 this

```javascript
button.addEventListener('click', function(event) {
    console.log(event.target);  // 被点击的元素
    console.log(this);           // 监听器绑定的元素（通常是同一个）
});
```

普通函数中 `this` 和 `event.target` 通常相同，但 `this` 在箭头函数中不会绑定。

## 总结

| 属性 | 含义 |
|-----|------|
| `event.target` | 触发事件的元素 |
| `event.type` | 事件类型，如 "click"、"change" |
| `event.currentTarget` | 监听器绑定的元素 |