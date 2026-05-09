# Xingkong MES (星空MES) 架构文档

## 1. 项目概述

**项目名称**: Xingkong MES (星空科技MES管理系统)
**项目类型**: 制造执行系统 (Manufacturing Execution System)
**技术栈**: Spring Boot + Vue.js
**版本**: 1.7.1-snapshot

---

## 2. 技术架构

### 2.1 后端技术栈

| 组件 | 技术 | 版本 |
|------|------|------|
| 框架 | Spring Boot | 2.7.10 |
| Java | JDK | 1.8 |
| 构建工具 | Maven | 3.x |
| ORM | MyBatis / MyBatis-Plus | - |
| 数据库 | MySQL (推测) | - |
| 缓存 | Redis | - |
| 任务调度 | XXL-JOB | - |
| 工作流 | Flowable | - |

### 2.2 前端技术栈

| 组件 | 技术 | 版本 |
|------|------|------|
| 框架 | Vue.js | 3.x |
| 构建工具 | Vite | 4.x |
| 包管理 | pnpm | - |
| UI组件 | Element Plus | - |
| 图表 | ECharts | - |
| 表单 | Form | - |
| 表格 | Table | - |

---

## 3. 项目结构

```
xingkong-mes/
├── source-code/
│   ├── new_open_mes_server/          # MES后端服务
│   │   ├── metaxk-server/            # 主启动模块
│   │   ├── metaxk-module-mes/        # MES业务模块
│   │   │   ├── metaxk-module-mes-api/     # API接口定义
│   │   │   └── metaxk-module-mes-biz/     # 业务实现
│   │   └── pom.xml
│   │
│   ├── new_open_mes_front/           # MES前端
│   │   ├── src/
│   │   │   ├── components/           # 公共组件
│   │   │   ├── layout/               # 布局组件
│   │   │   ├── views/                # 页面视图
│   │   │   ├── api/                  # API请求
│   │   │   ├── router/               # 路由配置
│   │   │   └── store/                # 状态管理
│   │   └── package.json
│   │
│   └── metaxk-pro/                   # 基础框架(复用)
│       ├── metaxk-framework/         # 框架starter
│       ├── metaxk-module-bpm/        # 工作流模块
│       ├── metaxk-module-system/     # 系统模块
│       ├── metaxk-module-member/     # 会员模块
│       ├── metaxk-module-infra/      # 基础设施模块
│       ├── metaxk-module-report/     # 报表模块
│       └── metaxk-dependencies/      # 依赖版本管理
```

---

## 4. MES业务模块详解

### 4.1 模块分类

| 缩写 | 模块名称 | 功能描述 |
|------|----------|----------|
| CLA | 日排班管理 | 班组、排班、班次日历 |
| DV | 设备管理 | 设备类型、设备状态、机械设备 |
| Issue | 问题管理 | 问题组件、问题类型、问题提交 |
| MD | 主数据管理 | 物料、客户、供应商、颜色、规格、工作中心 |
| Order | 订单管理 | 采购、销售、入库、出库、退货 |
| PP | 生产计划 | 生产路线、工艺工序、工单、任务 |
| QM | 质量管理 | 过程检验、成品检验、质量标准 |
| WC | 车间管理 | 工时填报、报工反馈 |
| Data | 数据字典 | 自定义字典 |
| Dept | 部门管理 | 组织架构 |
| Auto | 代码生成 | 自动生成代码规则 |

### 4.2 CLA - 日排班管理

**功能**: 管理车间班组、排班计划、班次日历

| Controller | Service | 描述 |
|------------|---------|------|
| ClassTeamController | ClassTeamService | 班组管理 |
| ClassTeamTypeController | ClassTeamTypeService | 班组类型 |
| ClassPlanController | ClassPlanService | 排班计划 |
| ClassCalendarController | - | 班次日历 |
| ClassMemberController | ClassMemberService | 班组成员 |

**核心实体**:
- `ClassTeam` - 班组
- `ClassTeamType` - 班组类型
- `ClassPlan` - 排班计划
- `ClassMember` - 班组成员

### 4.3 DV - 设备管理

**功能**: 管理生产设备、设备类型、设备状态

| Controller | Service | 描述 |
|------------|---------|------|
| MachineryController | MachineryService | 设备管理 |
| MachineryTypeController | MachineryTypeService | 设备类型 |
| MachineryStatusController | MachineryStatusService | 设备状态 |

**核心实体**:
- `Machinery` - 机械设备
- `MachineryType` - 设备类型
- `MachineryStatus` - 设备状态

### 4.4 MD - 主数据管理

**功能**: 基础数据配置，是MES系统的数据基石

| Controller | Service | 描述 |
|------------|---------|------|
| ItemController | ItemService | 物料管理 |
| ItemTypeController | ItemTypeService | 物料类型 |
| ClientController | ClientService | 客户管理 |
| VendorController | VendorService | 供应商管理 |
| ColorController | - | 颜色管理 |
| SpecController | - | 规格管理 |
| ModelController | ModelService | 模具管理 |
| PanHaoController | PanHaoService | 盘号管理 |
| UnitMeasureController | UnitMeasureService | 单位管理 |
| UnitConversionController | - | 单位换算 |
| ProductBomController | ProductBomService | 产品BOM |
| ProductSopController | - | 产品SOP |
| WorkShopController | WorkShopService | 车间管理 |
| WorkStationController | WorkStationService | 工作站管理 |
| WorkStationMachineController | - | 工作站设备关联 |

**核心实体**:
- `Item` - 物料
- `ItemType` - 物料类型
- `Client` - 客户
- `Vendor` - 供应商
- `WorkShop` - 车间
- `WorkStation` - 工作站

### 4.5 Order - 订单管理

**功能**: 采购、销售、库存相关业务

| 模块 | Controller | 描述 |
|------|------------|------|
| 采购 | PurchaseOrderController | 采购订单 |
| 采购 | PurchaseOrderReturnController | 采购退货 |
| 销售 | SaleController | 销售订单 |
| 销售 | QuoteController | 报价单 |
| 销售 | QuoteModelController | 报价模具 |
| 入库 | InboundController | 入库单 |
| 入库 | OtherInboundController | 其他入库 |
| 出库 | OutboundController | 出库单 |
| 出库 | OutboundRecordController | 出库记录 |
| 退货 | ReturnsController | 退货单 |
| 标签 | LabelController | 标签管理 |
| 库存 | InventoryStatisticsController | 库存统计 |
| 拣货 | ProductPickController | 拣货单 |

### 4.6 PP - 生产计划

**功能**: 生产订单、工艺路线、工序管理

| Controller | Service | 描述 |
|------------|---------|------|
| RouteController | RouteService | 生产路线 |
| RouteProcessController | RouteProcessService | 路线工序 |
| RouteProductController | - | 路线产品 |
| ProcessController | ProcessService | 工艺工序 |
| WorkOrderController | WorkOrderService | 生产工单 |
| WorkOrderBomController | WorkOrderBomService | 工单BOM |
| TaskController | TaskService | 生产任务 |
| PlanMonthController | PlanMonthService | 月计划 |
| PlanDayController | PlanDayService | 日计划 |

**核心实体**:
- `Route` - 生产路线
- `Process` - 工艺工序
- `WorkOrder` - 生产工单
- `Task` - 生产任务

### 4.7 QM - 质量管理

**功能**: 质量检验、质量标准

| Controller | Service | 描述 |
|------------|---------|------|
| ProcessRecordController | ProcessRecordService | 过程检验 |
| ProcessRecordItemController | - | 检验项目 |
| ProcessRecordResultController | - | 检验结果 |
| ProcessPictureController | - | 检验图片 |
| OtherRecordController | OtherRecordService | 其他检验 |
| OtherStandardController | OtherStandardService | 质量标准 |
| OtherStandardItemController | - | 标准项目 |
| DeviceController | DeviceService | 质检设备 |
| ProjectClassifyController | ProjectClassifyService | 项目分类 |

### 4.8 WC - 车间管理

**功能**: 工时报工、生产反馈

| Controller | Service | 描述 |
|------------|---------|------|
| FeedbackController | FeedbackService | 生产报工 |
| FeedbackEquipmentController | - | 报工设备 |
| FeedbackEquStatusController | - | 设备状态 |
| FeedbackHoursController | - | 报工工时 |
| FeedbackStatusController | - | 报工状态 |
| WorkHoursTypeController | WorkHoursTypeService | 工时类型 |
| TemporaryWorkHoursController | - | 临时工时 |

---

## 5. 前端目录结构

```
new_open_mes_front/src/
├── api/                    # API接口定义
│   └── ...
├── components/             # 公共组件
│   ├── CommonTable/        # 通用表格
│   ├── CommonSearch/       # 通用搜索
│   ├── Form/               # 通用表单
│   ├── Table/              # 表格组件
│   ├── UploadFile/         # 文件上传
│   ├── XTable/             # 扩展表格
│   └── XModal/             # 模态框
├── layout/                 # 布局组件
│   └── components/         # 布局子组件
├── router/                 # 路由配置
├── store/                  # 状态管理
├── views/                  # 页面视图
│   ├── mes/                # MES业务页面
│   │   ├── cla/            # 日排班
│   │   ├── dv/             # 设备管理
│   │   ├── issue/          # 问题管理
│   │   ├── md/             # 主数据
│   │   ├── order/          # 订单管理
│   │   ├── pp/             # 生产计划
│   │   ├── qm/             # 质量管理
│   │   └── wc/             # 车间管理
│   ├── bpm/                # 工作流
│   ├── system/             # 系统管理
│   └── ...
└── App.vue
```

---

## 6. API设计规范

### 6.1 RESTful风格

```
GET    /api/mes/item/list          # 获取物料列表
POST   /api/mes/item                # 创建物料
PUT    /api/mes/item                # 更新物料
DELETE /api/mes/item/{id}           # 删除物料

GET    /api/mes/item/{id}           # 获取物料详情
```

### 6.2 响应格式

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    // 业务数据
  },
  "rows": [],
  "total": 0
}
```

---

## 7. 数据库设计规范

### 7.1 表命名规范

- 业务表: `mes_xxx` (如: `mes_item`, `mes_work_shop`)
- 关系表: `mes_xxx_xxx` (如: `mes_workstation_machine`)
- 日志表: `mes_xxx_log`

### 7.2 公共字段

所有表包含以下公共字段:
- `id` - 主键
- `create_time` - 创建时间
- `create_by` - 创建人
- `update_time` - 更新时间
- `update_by` - 更新人
- `remark` - 备注
- `del_flag` - 删除标志

---

## 8. 模块依赖关系

```
metaxk-server (启动模块)
    │
    ├── metaxk-module-mes-biz
    │   ├── metaxk-module-mes-api
    │   │
    │   └── 框架依赖 (metaxk-pro)
    │       ├── metaxk-framework (各种starter)
    │       ├── metaxk-module-system-api/biz
    │       ├── metaxk-module-bpm-api/biz
    │       ├── metaxk-module-infra-api/biz
    │       ├── metaxk-module-member-api/biz
    │       └── metaxk-module-report-api/biz
```

---

## 9. 开发规范

### 9.1 代码分层

```
controller/          # 控制层 - 请求处理
  ├── xxxController.java
  └── vo/            # View Object
      ├── xxxQueryVo.java    # 查询参数
      ├── xxxSaveVo.java     # 保存参数
      └── xxxExcelVo.java    # 导出参数

service/             # 业务层 - 业务逻辑
  ├── xxxService.java        # 接口定义
  └── impl/
      └── xxxServiceImpl.java # 实现

mapper/              # 持久层 - 数据库操作
  ├── xxxMapper.java         # 接口定义
  └── xxxMapper.xml          # SQL映射

entity/              # 实体层 - 数据模型
  └── xxx.java

enums/               # 枚举层
  └── xxxEnum.java
```

### 9.2 包组织结构

```
io.metaxk.module.mes
├── controller/admin/    # 后台管理接口
│   ├── cla/            # 日排班
│   ├── dv/             # 设备
│   ├── issue/          # 问题
│   ├── md/             # 主数据
│   ├── order/          # 订单
│   ├── pp/             # 生产
│   ├── qm/             # 质量
│   └── wc/             # 车间
├── service/            # 服务层
├── mapper/             # 持久层
├── entity/             # 实体
├── enums/              # 枚举
├── common/             # 公共组件
└── config/             # 配置类
```

---

## 10. 部署架构

```
                    ┌─────────────────┐
                    │   Nginx/网关    │
                    └────────┬────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
    ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
    │  Vue.js     │   │  Spring     │   │  Spring     │
    │  前端       │   │  Boot       │   │  Boot       │
    │  (Vite)     │   │  后端       │   │  后端       │
    └─────────────┘   └──────┬──────┘   └──────┬──────┘
                             │                 │
                    ┌────────┴────────┐  ┌────┴────┐
                    │     MySQL       │  │  Redis  │
                    └─────────────────┘  └─────────┘
```

---

## 11. 扩展性设计

### 11.1 模块化设计

- 业务模块独立: `metaxk-module-xxx`
- 模块间通过API通信
- 可插拔的业务扩展

### 11.2 代码生成

- 内置代码生成器 (`AutoCodeController`)
- 支持自定义生成规则
- 可生成: Controller, Service, Mapper, Entity, Vue页面

---

## 12. 相关文档

- [快速开始文档](./QUICKSTART.md)
- [API接口文档](./API.md)
- [数据库表结构](./DATABASE.md)
- [部署指南](./DEPLOY.md)