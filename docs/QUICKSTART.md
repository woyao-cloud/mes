# Xingkong MES 快速开始指南

## 1. 环境要求

### 后端
- JDK 1.8+
- Maven 3.6+
- MySQL 5.7+
- Redis 3.2+

### 前端
- Node.js 16+
- pnpm 7+

---

## 2. 后端启动

### 2.1 初始化数据库

```bash
# 创建数据库
CREATE DATABASE mes DEFAULT CHARACTER SET utf8mb4;

# 执行SQL脚本 (位置: source-code/new_open_mes_server/sql/)
# mes.sql - 基础数据
# mes_bpm.sql - 工作流数据
```

### 2.2 配置修改

cd D:\javaProjects\xingkong-mes 
docker-compose up -d
docker-compose down

编辑 `source-code/new_open_mes_server/metaxk-server/src/main/resources/application-local.yml`

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mes
    username: root
    password: your_password
  redis:
    host: localhost
    port: 6379

server:
  port: 48080
```

### 2.3 启动后端

1、源码包说明
metaxk-pro  MES核心依赖框架，首先要将这个框架打包、部署到自己的maven仓库中（mvn install -DskipTests）
D:\javaProjects\xingkong-mes\source-code\new_open_mes_server>mvn install -DskipTests
new_open_mes_server MES后端业务，需要依赖metaxk-pro的框架，运行 这个包里面的 MetaxkServerApplication.java
D:\javaProjects\xingkong-mes\source-code\new_open_mes_server\metaxk-server>mvn spring-boot:run -P dev
new_open_mes_front MES前端，具体运行查看文件夹下面的 代码运行说明.md

```bash
cd source-code/new_open_mes_server

# Maven构建
mvn clean package -DskipTests

# 启动
java -jar metaxk-server/target/metaxk-server.jar
```

访问: http://localhost:48080

---

## 3. 前端启动

  执行以下命令：
  1、安装node 18
  2、npx pnpm@7.33.6 install
  3、修改.env.dev中的VITE_BASE_URL、VITE_UPLOAD_URL中的URL为你的服务端API地址
  4、本地测试： npx pnpm@7.33.6 dev
  5、如果要打包正式版，修改.env.dev中的VITE_BASE_URL、VITE_UPLOAD_URL中的URL为你的服务端API地址
  执行npx pnpm@7.33.6 build:prod

  如果运行、构建时报错，按照以下方式操作：
  1、安装node 18
  2、安装 npm install -g pnpm@7.33.6，如果已经安装过pnpm，需要先执行删除 npm uninstall -g pnpm
  3、清理缓存 pnpm store prune
  4、执行 pnpm install --frozen-lockfile
  5 、修改.env.dev中的VITE_BASE_URL、VITE_UPLOAD_URL中的URL为你的服务端API地址
  6、pnpm dev
  7、如果要打包正式版，修改.env.dev中的VITE_BASE_URL、VITE_UPLOAD_URL中的URL为你的服务端API地址,执行pnpm build:prod

```

访问: http://localhost:5173

### 3.3 构建生产版本

```bash
pnpm build
```

---

## 4. 登录信息

默认管理员账号: 用户名：metaxk 密码：111111
默认账号: admin / admin123

---

## 5. 核心功能入口

| 模块 | 路径 | 说明 |
|------|------|------|
| 日排班 | /mes/cla | 班组、排班 |
| 设备管理 | /mes/dv | 设备类型、状态、机械 |
| 主数据 | /mes/md | 物料、客户、供应商 |
| 订单管理 | /mes/order | 采购、销售、入库、出库 |
| 生产计划 | /mes/pp | 工单、工艺路线 |
| 质量管理 | /mes/qm | 过程检验、成品检验 |
| 车间管理 | /mes/wc | 报工、工时 |

---

## 6. 常见问题

### Q: 启动报数据库连接错误
A: 检查 MySQL 是否启动，检查 application-local.yml 中的数据库配置

### Q: 前端页面空白
A: 检查后端是否正常启动，确认 API 地址配置正确

### Q: Redis 连接失败
A: 检查 Redis 是否启动，配置是否正确