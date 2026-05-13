# event 参数和 onload 解释

## 谁调用了 onload？

**浏览器自动调用。**

```javascript
reader.onload = function(event) {
    // 浏览器在文件读取完成后，自动调用这个函数
    // 并把 Event 对象传进来
};
```

## 对比理解

**Java 的事件监听：**
```java
button.addActionListener(new ActionListener() {
    public void actionPerformed(ActionEvent e) {
        // Java  Swing/AWT 也会把事件对象传进来
        System.out.println(e.getSource());
    }
});
```

**JavaScript 的事件监听：**
```javascript
button.addEventListener('click', function(event) {
    // 浏览器自动调用，并传入 Event 对象
    console.log(event.target);
});
```

## onload 是什么？

`onload` 是 `FileReader` 的一个**回调函数**，不是普通参数。

```javascript
const reader = new FileReader();

// onload = 当读取完成时要执行的函数
reader.onload = function(event) {
    console.log('文件读取完成了！');
};

// 读取文件（异步）
reader.readAsText(file);

// 下一行代码会立即执行，不会等文件读取完成
console.log('这句先输出');
```

## 执行顺序

```javascript
console.log('1');              // 先输出

reader.onload = function(e) {
    console.log('3');          // 文件读取完成后才输出
};

reader.readAsText(file);

console.log('2');              // 后输出
```

## 完整例子

```javascript
document.getElementById('fileInput').addEventListener('change', function(e) {
    // e.target 是 fileInput 元素
    const file = e.target.files[0];

    // 创建 FileReader
    const reader = new FileReader();

    // 设置 onload 回调（浏览器在文件读取完成后自动调用）
    reader.onload = function(event) {
        // event.target.result 是文件内容
        document.getElementById('content').value = event.target.result;
    };

    // 开始读取文件
    reader.readAsText(file);
});
```

## 总结

| 概念 | 说明 |
|-----|------|
| `event` | 浏览器调用时自动传入的事件对象 |
| `onload` | 回调函数，读取完成后自动执行 |
| 异步 | `readAsText` 不会等文件读完，会立即执行下一行代码 |