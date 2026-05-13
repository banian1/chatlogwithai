# Swagger 使用指南

## 1. 添加依赖

在 `pom.xml` 中添加：

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.3.0</version>
</dependency>
```

## 2. 访问文档

启动项目后访问：
- Swagger UI：`http://localhost:8080/swagger-ui.html`
- API JSON：`http://localhost:8080/v3/api-docs`

## 3. 添加 API 注释

在 Controller 方法上加 `@Operation` 和 `@Parameter`：

```java
@GetMapping("/{id}")
@Operation(summary = "获取文章详情", description = "根据ID获取单篇文章")
@ApiResponse(responseCode = "200", description = "成功")
@ApiResponse(responseCode = "404", description = "文章不存在")
public ResponseEntity<Map<String, Object>> getArticle(
    @Parameter(description = "文章ID")
    @PathVariable Long id
) {
    // ...
}
```

## 4. 全局配置

创建 `OpenApiConfig.java`：

```java
@Configuration
public class OpenApiConfig {

    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("博客API")
                .version("1.0")
                .description("博客后端接口文档"));
    }
}
```

## 5. 给 Controller 加分组

```java
@RestController
@RequestMapping("/api/articles")
@Tag(name = "文章管理", description = "文章 CRUD 接口")
public class ArticleController {
    // ...
}
```

## 常用注解

| 注解 | 位置 | 说明 |
|-----|------|-----|
| `@Tag` | Controller 类 | 分组名称 |
| `@Operation` | 方法 | API 描述 |
| `@Parameter` | 参数 | 参数说明 |
| `@ApiResponse` | 方法 | 响应说明 |
| `@Schema` | 属性 | 模型属性说明 |

## 部署到生产

生产环境最好关闭 Swagger：
```yaml
springdoc:
  swagger-ui:
    enabled: false
```

或者加个简单的权限验证。