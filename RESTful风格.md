# RESTful 风格

## 什么是 REST

REST（Representational State Transfer）是一种软件架构风格，用于设计网络应用程序的通信接口。

## RESTful 的核心原则

1. **用 HTTP 方法表达操作**
2. **用 URL 表达资源**
3. **无状态请求**

## 对比：传统风格 vs RESTful

| 操作 | 传统风格 | RESTful |
|-----|---------|---------|
| 获取列表 | `GET /getArticles` | `GET /api/articles` |
| 获取单条 | `GET /getArticle?id=1` | `GET /api/articles/1` |
| 创建 | `POST /createArticle` | `POST /api/articles` |
| 更新 | `POST /updateArticle?id=1` | `PUT /api/articles/1` |
| 删除 | `POST /deleteArticle?id=1` | `DELETE /api/articles/1` |

## RESTful 的优势

- **语义清晰**：HTTP 方法即操作，一看就懂
- **路径简洁**：资源路径 + HTTP 方法
- **统一接口**：所有 API 都遵循相同风格
- **可读性好**：`DELETE /api/articles/1` 明显比 `POST /deleteArticle?id=1` 更清晰

## 常见 HTTP 方法

| 方法 | 语义 | 幂等性 | 典型用途 |
|-----|------|-------|---------|
| GET | 获取资源 | ✓ | 查询数据 |
| POST | 创建资源 | ✗ | 新增数据 |
| PUT | 更新资源（完整） | ✓ | 全量更新 |
| DELETE | 删除资源 | ✓ | 删除数据 |

## 状态码

RESTful API 通过 HTTP 状态码表达结果：

| 状态码 | 含义 |
|-------|------|
| 200 | 成功 |
| 201 | 创建成功 |
| 400 | 请求参数错误 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |

## 博客项目示例

```
GET    /api/articles        # 获取文章列表
GET    /api/articles/1      # 获取 id=1 的文章
POST   /api/articles        # 创建文章
PUT    /api/articles/1      # 更新 id=1 的文章
DELETE /api/articles/1      # 删除 id=1 的文章
```

这就是典型的 RESTful 设计。
