# Xingkong MES 文档索引

## 文档列表

| 文档 | 说明 |
|------|------|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | 系统架构文档 - 包含技术栈、项目结构、业务模块详解 |
| [QUICKSTART.md](./QUICKSTART.md) | 快速开始指南 - 环境准备、后端/前端启动 |
| [API.md](./API.md) | API接口文档 - 所有业务模块的接口列表 |
| [DATABASE.md](./DATABASE.md) | 数据库表结构 - 核心表的字段说明 |

---

## 快速导航

### 开发人员
- 新加入团队: 先读 [QUICKSTART.md](./QUICKSTART.md) 搭建开发环境
- 了解系统架构: 阅读 [ARCHITECTURE.md](./ARCHITECTURE.md)
- 查找接口: 查看 [API.md](./API.md)
- 了解数据模型: 查看 [DATABASE.md](./DATABASE.md)

### 模块对应关系

| 业务模块 | 后端包路径 | 前端路径 |
|----------|-----------|----------|
| 日排班CLA | controller/admin/cla | views/mes/cla |
| 设备DV | controller/admin/dv | views/mes/dv |
| 主数据MD | controller/admin/md | views/mes/md |
| 订单Order | controller/admin/order | views/mes/order |
| 生产PP | controller/admin/pp | views/mes/pp |
| 质量QM | controller/admin/qm | views/mes/qm |
| 车间WC | controller/admin/wc | views/mes/wc |

---

## 版本信息

- 项目版本: 1.7.1-snapshot
- Spring Boot: 2.7.10
- Java: 1.8
- Vue.3.x
- Element Plus