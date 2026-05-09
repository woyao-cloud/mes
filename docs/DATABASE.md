# Xingkong MES 数据库表结构

## 公共字段
所有业务表包含以下公共字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键ID |
| create_time | datetime | 创建时间 |
| create_by | varchar(64) | 创建人 |
| update_time | datetime | 更新时间 |
| update_by | varchar(64) | 更新人 |
| remark | varchar(500) | 备注 |
| del_flag | tinyint | 删除标志(0-正常,1-删除) |

---

## 一、日排班管理 (CLA)

### mes_class_team - 班组表
| 字段 | 类型 | 说明 |
|------|------|------|
| team_code | varchar(64) | 班组编码 |
| team_name | varchar(64) | 班组名称 |
| team_type_id | bigint | 班组类型ID |
| workshop_id | bigint | 所属车间ID |
| leader_id | bigint | 班组长ID |
| status | tinyint | 状态(0-禁用,1-正常) |

### mes_class_team_type - 班组类型表
| 字段 | 类型 | 说明 |
|------|------|------|
| name | varchar(64) | 类型名称 |
| code | varchar(32) | 类型编码 |
| sort | int | 排序 |

### mes_class_plan - 排班计划表
| 字段 | 类型 | 说明 |
|------|------|------|
| plan_date | date | 计划日期 |
| team_id | bigint | 班组ID |
| shift_id | bigint | 班次ID |
| status | tinyint | 状态 |

### mes_class_member - 班组成员表
| 字段 | 类型 | 说明 |
|------|------|------|
| team_id | bigint | 班组ID |
| user_id | bigint | 用户ID |
| join_date | date | 加入日期 |

---

## 二、设备管理 (DV)

### mes_machinery - 机械设备表
| 字段 | 类型 | 说明 |
|------|------|------|
| machinery_code | varchar(64) | 设备编码 |
| machinery_name | varchar(64) | 设备名称 |
| machinery_type_id | bigint | 设备类型ID |
| machinery_status_id | bigint | 设备状态ID |
| workshop_id | bigint | 所属车间ID |
| specification | varchar(255) | 规格型号 |
| manufacturer | varchar(128) | 制造商 |
| purchase_date | date | 购买日期 |
| status | tinyint | 状态(0-禁用,1-正常) |

### mes_machinery_type - 设备类型表
| 字段 | 类型 | 说明 |
|------|------|------|
| name | varchar(64) | 类型名称 |
| code | varchar(32) | 类型编码 |
| parent_id | bigint | 父类型ID |
| sort | int | 排序 |

### mes_machinery_status - 设备状态表
| 字段 | 类型 | 说明 |
|------|------|------|
| name | varchar(64) | 状态名称 |
| code | varchar(32) | 状态编码 |
| color | varchar(16) | 颜色标识 |

---

## 三、主数据管理 (MD)

### mes_item - 物料表
| 字段 | 类型 | 说明 |
|------|------|------|
| item_code | varchar(64) | 物料编码 |
| item_name | varchar(128) | 物料名称 |
| item_type_id | bigint | 物料类型ID |
| unit_measure_id | bigint | 单位ID |
| specification | varchar(255) | 规格 |
| color | varchar(64) | 颜色 |
| status | tinyint | 状态(0-禁用,1-正常) |
| item_level | int | 物料等级 |
| min_stock | decimal(18,2) | 最小库存 |
| max_stock | decimal(18,2) | 最大库存 |

### mes_item_type - 物料类型表
| 字段 | 类型 | 说明 |
|------|------|------|
| name | varchar(64) | 类型名称 |
| code | varchar(32) | 类型编码 |
| parent_id | bigint | 父类型ID |
| sort | int | 排序 |

### mes_client - 客户表
| 字段 | 类型 | 说明 |
|------|------|------|
| client_code | varchar(64) | 客户编码 |
| client_name | varchar(128) | 客户名称 |
| contact | varchar(64) | 联系人 |
| phone | varchar(32) | 电话 |
| address | varchar(255) | 地址 |
| status | tinyint | 状态 |

### mes_vendor - 供应商表
| 字段 | 类型 | 说明 |
|------|------|------|
| vendor_code | varchar(64) | 供应商编码 |
| vendor_name | varchar(128) | 供应商名称 |
| contact | varchar(64) | 联系人 |
| phone | varchar(32) | 电话 |
| address | varchar(255) | 地址 |
| status | tinyint | 状态 |

### mes_work_shop - 车间表
| 字段 | 类型 | 说明 |
|------|------|------|
| workshop_code | varchar(64) | 车间编码 |
| workshop_name | varchar(64) | 车间名称 |
| workshop_type | varchar(32) | 车间类型 |
| area | decimal(18,2) | 面积 |
| status | tinyint | 状态 |

### mes_work_station - 工作站表
| 字段 | 类型 | 说明 |
|------|------|------|
| workstation_code | varchar(64) | 工作站编码 |
| workstation_name | varchar(64) | 工作站名称 |
| workshop_id | bigint | 所属车间ID |
| workstation_type | varchar(32) | 工作站类型 |
| status | tinyint | 状态 |

### mes_unit_measure - 单位表
| 字段 | 类型 | 说明 |
|------|------|------|
| unit_code | varchar(32) | 单位编码 |
| unit_name | varchar(32) | 单位名称 |
| status | tinyint | 状态 |

### mes_product_bom - 产品BOM表
| 字段 | 类型 | 说明 |
|------|------|------|
| product_id | bigint | 产品ID |
| item_id | bigint | 物料ID |
| quantity | decimal(18,4) | 数量 |
| unit_id | bigint | 单位ID |
| version | varchar(32) | 版本号 |

---

## 四、订单管理 (Order)

### mes_purchase_order - 采购订单表
| 字段 | 类型 | 说明 |
|------|------|------|
| order_no | varchar(64) | 订单编号 |
| vendor_id | bigint | 供应商ID |
| order_date | date | 订单日期 |
| expected_date | date | 预计到货日期 |
| total_amount | decimal(18,2) | 总金额 |
| status | tinyint | 状态(1-待审核,2-已审核,3-执行中,4-已完成,5-已关闭) |
| source | varchar(32) | 来源 |

### mes_sale_order - 销售订单表
| 字段 | 类型 | 说明 |
|------|------|------|
| order_no | varchar(64) | 订单编号 |
| client_id | bigint | 客户ID |
| order_date | date | 订单日期 |
| delivery_date | date | 交货日期 |
| total_amount | decimal(18,2) | 总金额 |
| status | tinyint | 状态 |

### mes_inbound - 入库单表
| 字段 | 类型 | 说明 |
|------|------|------|
| inbound_no | varchar(64) | 入库单号 |
| order_no | varchar(64) | 关联订单号 |
| inbound_type | varchar(32) | 入库类型 |
| warehouse_id | bigint | 仓库ID |
| inbound_date | date | 入库日期 |
| status | tinyint | 状态 |

### mes_outbound - 出库单表
| 字段 | 类型 | 说明 |
|------|------|------|
| outbound_no | varchar(64) | 出库单号 |
| order_no | varchar(64) | 关联订单号 |
| outbound_type | varchar(32) | 出库类型 |
| warehouse_id | bigint | 仓库ID |
| outbound_date | date | 出库日期 |
| status | tinyint | 状态 |

---

## 五、生产计划 (PP)

### mes_route - 生产路线表
| 字段 | 类型 | 说明 |
|------|------|------|
| route_code | varchar(64) | 路线编码 |
| route_name | varchar(128) | 路线名称 |
| product_id | bigint | 产品ID |
| version | varchar(32) | 版本 |
| status | tinyint | 状态 |

### mes_route_process - 路线工序表
| 字段 | 类型 | 说明 |
|------|------|------|
| route_id | bigint | 路线ID |
| process_id | bigint | 工序ID |
| sequence | int | 序号 |
| process_time | int | 工序时间(分钟) |

### mes_process - 工艺工序表
| 字段 | 类型 | 说明 |
|------|------|------|
| process_code | varchar(64) | 工序编码 |
| process_name | varchar(64) | 工序名称 |
| process_type | varchar(32) | 工序类型 |
| status | tinyint | 状态 |

### mes_work_order - 生产工单表
| 字段 | 类型 | 说明 |
|------|------|------|
| work_order_no | varchar(64) | 工单编号 |
| product_id | bigint | 产品ID |
| quantity | decimal(18,4) | 计划数量 |
| route_id | bigint | 生产路线ID |
| workshop_id | bigint | 生产车间ID |
| start_date | date | 计划开始日期 |
| end_date | date | 计划结束日期 |
| status | tinyint | 状态(1-创建,2-已下达,3-执行中,4-已完成,5-已关闭) |
| priority | int | 优先级 |

### mes_task - 生产任务表
| 字段 | 类型 | 说明 |
|------|------|------|
| task_no | varchar(64) | 任务编号 |
| work_order_id | bigint | 工单ID |
| workstation_id | bigint | 工作站ID |
| process_id | bigint | 工序ID |
| plan_quantity | decimal(18,4) | 计划数量 |
| status | tinyint | 状态 |

---

## 六、质量管理 (QM)

### mes_process_record - 过程检验记录表
| 字段 | 类型 | 说明 |
|------|------|------|
| record_no | varchar(64) | 检验单号 |
| task_id | bigint | 生产任务ID |
| workstation_id | bigint | 工作站ID |
| check_date | datetime | 检验日期 |
| inspector_id | bigint | 检验员ID |
| check_quantity | int | 检验数量 |
| qualified_quantity | int | 合格数量 |
| status | tinyint | 状态 |

### mes_other_record - 其他检验记录表
| 字段 | 类型 | 说明 |
|------|------|------|
| record_no | varchar(64) | 检验单号 |
| record_type | varchar(32) | 检验类型 |
| check_date | datetime | 检验日期 |
| status | tinyint | 状态 |

### mes_other_standard - 质量标准表
| 字段 | 类型 | 说明 |
|------|------|------|
| standard_name | varchar(128) | 标准名称 |
| standard_type | varchar(32) | 标准类型 |
| version | varchar(32) | 版本 |
| status | tinyint | 状态 |

---

## 七、车间管理 (WC)

### mes_feedback - 生产报工表
| 字段 | 类型 | 说明 |
|------|------|------|
| task_id | bigint | 任务ID |
| workstation_id | bigint | 工作站ID |
| user_id | bigint | 报工人员ID |
| feedback_date | date | 报工日期 |
| feedback_quantity | int | 报工数量 |
| work_hours | decimal(18,2) | 工时 |
| work_hours_type_id | bigint | 工时类型ID |
| status | tinyint | 状态(1-待审核,2-已审核) |

### mes_work_hours_type - 工时类型表
| 字段 | 类型 | 说明 |
|------|------|------|
| type_name | varchar(64) | 类型名称 |
| type_code | varchar(32) | 类型编码 |
| status | tinyint | 状态 |