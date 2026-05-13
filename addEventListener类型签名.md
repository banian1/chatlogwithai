# addEventListener 类型签名解读

## 完整签名

```typescript
HTMLElement.addEventListener(
    type: "change",
    listener: (this: HTMLElement, ev: Event) => any,
    options?: boolean | AddEventListenerOptions
): void
```

## 各部分解释

### 1. `type: "change"`

事件类型，是个字符串常量。

常见的 `type` 值：
- `"click"` - 点击
- `"change"` - 输入框内容改变
- `"submit"` - 表单提交
- `"load"` - 加载完成
- `"input"` - 输入时触发
- `"keydown"` - 键盘按下

```javascript
// "change" 表示监听 change 事件
element.addEventListener("change", function(e) {
    // 当 input/select/textarea 的值改变时触发
});
```

### 2. `listener: (this: HTMLElement, ev: Event) => any`

事件处理函数，有两个参数：

| 参数 | 含义 |
|-----|------|
| `this: HTMLElement` | 触发事件的元素（类似 Java 的 this） |
| `ev: Event` | 事件对象，包含事件信息 |

```javascript
// 完整写法
element.addEventListener("click", function(this, ev) {
    console.log(this);      // div 元素
    console.log(ev.target); // 点击的目标
});

// 箭头函数写法（不常用 this）
element.addEventListener("click", (ev) => {
    console.log(ev.target); // 点击的目标
});
```

### 3. `options?: boolean | AddEventListenerOptions`

可选参数，控制事件行为：

```javascript
// boolean: 是否在捕获阶段触发
element.addEventListener("click", handler, true);  // 捕获阶段
element.addEventListener("click", handler, false); // 冒泡阶段（默认）

// AddEventListenerOptions 对象
element.addEventListener("click", handler, {
    once: true,      // 只触发一次
    capture: true,   // 捕获阶段
    passive: true    // 不阻止默认行为（提升性能）
});
```

## 实际例子

```javascript
// admin.html 中的代码
document.getElementById('fileInput').addEventListener('change', function(e) {
    const file = e.target.files[0];  // 获取选择的文件
    // ...
});

// 等价于（不用 this）
document.getElementById('fileInput').addEventListener('change', (e) => {
    const file = e.target.files[0];
    // ...
});
```

## 总结

| 位置 | 含义 |
|-----|------|
| `HTMLElement.addEventListener` | 在 HTML 元素上添加事件监听 |
| `type: "change"` | 监听 change 事件 |
| `listener: (this, ev) => any` | 回调函数，接收 this 和事件对象 |
| `options?` | 可选配置项 |