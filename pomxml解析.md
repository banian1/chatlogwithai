# pom.xml 解析

## 什么是 pom.xml

pom.xml 是 Maven 项目的配置文件，定义了项目依赖、构建方式等信息。

## 整体结构

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="...">
    <!-- 父级依赖，统一管理版本 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
    </parent>

    <!-- 项目基本信息 -->
    <groupId>com.blog</groupId>
    <artifactId>blog-backend</artifactId>
    <version>1.0.0</version>

    <!-- 依赖列表 -->
    <dependencies>
        <dependency>...</dependency>
    </dependencies>
</project>
```

## 标签解释

| 标签 | 含义 |
|-----|------|
| `<parent>` | 继承 Spring Boot 父项目，自动获得版本管理 |
| `<groupId>` | 项目所属组织/公司（域名反写） |
| `<artifactId>` | 项目名称 |
| `<version>` | 版本号 |
| `<dependencies>` | 依赖列表 |
| `<dependency>` | 单个依赖 |

## dependencies 中的依赖

### Spring Boot Web
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
提供 Spring MVC 功能，用于开发 REST API。

### MyBatis
```xml
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
    <version>3.0.3</version>
</dependency>
```
提供数据库操作功能。

### MySQL 驱动
```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
</dependency>
```
Java 连接 MySQL 数据库的驱动。

### Lombok
```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```
自动生成 getter/setter/constructor 等代码，减少样板代码。

## 对比理解

```
pom.xml 就像 package.json（npm）
├── 定义项目依赖
├── 定义版本信息
└── Maven 自动下载依赖
```

## 常用 Maven 命令

| 命令 | 作用 |
|-----|------|
| `mvn clean` | 清理编译文件 |
| `mvn compile` | 编译项目 |
| `mvn package` | 打包项目 |
| `mvn spring-boot:run` | 运行 Spring Boot 项目 |
| `mvn dependency:tree` | 查看依赖树 |

## 版本管理机制

Spring Boot 的 `<parent>` 帮我们统一管理版本：
- 不写版本号 → 使用父项目定义的版本
- 写了版本号 → 使用自己指定的版本
