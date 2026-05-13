# Markdown 转 HTML

## 方法：使用 marked.js

**1. 引入 marked.js**
```html
<script src="https://cdn.bootcdn.net/ajax/libs/marked/9.1.6/marked.min.js"></script>
```

**2. 使用**
```javascript
const html = marked.parse('## 标题\n这是**内容**');
console.log(html);
```

## article.js 修改示例

```javascript
// 渲染文章
function renderArticle(article) {
    const container = document.getElementById('articleDetail');

    // 把 Markdown 转成 HTML
    const contentHtml = marked.parse(article.content);

    container.innerHTML = `
        <div class="article-header">
            <h1>${escapeHtml(article.title)}</h1>
        </div>
        <div class="article-content">
            ${contentHtml}  // 这里放 HTML，不是 Markdown
        </div>
    `;
}
```

## marked.js 功能

```javascript
marked.parse('# Hello');  // -> '<h1 id="hello">Hello</h1>'
```

支持：
- 标题 (# ## ###)
- 加粗 (**text**)
- 斜体 (*text*)
- 链接 [text](url)
- 代码块 (\`code\`)
- 列表 (- item)
- 等等...

## 注意

用户输入的内容转 HTML 后可能有 XSS 风险，需要处理：
```javascript
// 先转义用户输入，再用 marked 解析
const safeContent = marked.parse(escapeHtml(article.content));
```
