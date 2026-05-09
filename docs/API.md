# Xingkong MES API接口文档

## 基础信息

- **基础URL**: `/api/mes`
- **认证方式**: JWT Token (Authorization: Bearer {token})
- **响应格式**: JSON

## 通用响应格式

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {},
  "rows": [],
  "total": 0
}
```

---

## 一、日排班管理 (CLA)

### 1.1 班组管理
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /cla/team/list | 获取班组列表 |
| GET | /cla/team/{id} | 获取班组详情 |
| POST | /cla/team | 创建班组 |
| PUT | /cla/team | 更新班组 |
| DELETE | /cla/team/{id} | 删除班组 |
| POST | /cla/team/export | 导出班组 |

### 1.2 排班计划
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /cla/plan/list | 获取排班计划列表 |
| GET | /cla/plan/{id} | 获取排班计划详情 |
| POST | /cla/plan | 创建排班计划 |
| PUT | /cla/plan | 更新排班计划 |
| DELETE | /cla/plan/{id} | 删除排班计划 |

---

## 二、设备管理 (DV)

### 2.1 机械设备
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /dv/machinery/list | 获取设备列表 |
| GET | /dv/machinery/{id} | 获取设备详情 |
| POST | /dv/machinery | 创建设备 |
| PUT | /dv/machinery | 更新设备 |
| DELETE | /dv/machinery/{id} | 删除设备 |
| PUT | /dv/machinery/changeStatus | 改变设备状态 |

### 2.2 设备类型
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /dv/type/list | 获取设备类型列表 |
| POST | /dv/type | 创建设备类型 |
| PUT | /dv/type | 更新设备类型 |
| DELETE | /dv/type/{id} | 删除设备类型 |

### 2.3 设备状态
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /dv/status/list | 获取设备状态列表 |
| POST | /dv/status | 创建设备状态 |
| PUT | /dv/status | 更新设备状态 |
| DELETE | /dv/status/{id} | 删除设备状态 |

---

## 三、主数据管理 (MD)

### 3.1 物料管理
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /md/item/list | 获取物料列表 |
| GET | /md/item/{id} | 获取物料详情 |
| POST | /md/item | 创建物料 |
| PUT | /md/item | 更新物料 |
| DELETE | /md/item/{id} | 删除物料 |
| POST | /md/item/export | 导出物料 |
| POST | /md/item/import | 导入物料 |

### 3.2 客户管理
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /md/client/list | 获取客户列表 |
| POST | /md/client | 创建客户 |
| PUT | /md/client | 更新客户 |
| DELETE | /md/client/{id} | 删除客户 |

### 3.3 供应商管理
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /md/vendor/list | 获取供应商列表 |
| POST | /md/vendor | 创建供应商 |
| PUT | /md/vendor | 更新供应商 |
| DELETE | /md/vendor/{id} | 删除供应商 |

### 3.4 车间管理
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /md/workshop/list | 获取车间列表 |
| POST | /md/workshop | 创建车间 |
| PUT | /md/workshop | 更新车间 |
| DELETE | /md/workshop/{id} | 删除车间 |

### 3.5 工作站管理
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /md/workstation/list | 获取工作站列表 |
| POST | /md/workstation | 创建工作站 |
| PUT | /md/workstation | 更新工作站 |
| DELETE | /md/workstation/{id} | 删除工作站 |

### 3.6 物料类型
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /md/itemType/list | 获取物料类型列表 |
| POST | /md/itemType | 创建物料类型 |
| PUT | /md/itemType | 更新物料类型 |
| DELETE | /md/itemType/{id} | 删除物料类型 |

### 3.7 单位管理
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /md/unitMeasure/list | 获取单位列表 |
| POST | /md/unitMeasure | 创建单位 |
| PUT | /md/unitMeasure | 更新单位 |
| DELETE | /md/unitMeasure/{id} | 删除单位 |

---

## 四、订单管理 (Order)

### 4.1 采购订单
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /order/purchase/list | 获取采购订单列表 |
| GET | /order/purchase/{id} | 获取采购订单详情 |
| POST | /order/purchase | 创建采购订单 |
| PUT | /order/purchase | 更新采购订单 |
| DELETE | /order/purchase/{id} | 删除采购订单 |
| PUT | /order/purchase/submit | 提交采购订单 |

### 4.2 销售订单
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /order/sale/list | 获取销售订单列表 |
| GET | /order/sale/{id} | 获取销售订单详情 |
| POST | /order/sale | 创建销售订单 |
| PUT | /order/sale | 更新销售订单 |
| DELETE | /order/sale/{id} | 删除销售订单 |

### 4.3 入库单
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /order/inbound/list | 获取入库单列表 |
| GET | /order/inbound/{id} | 获取入库单详情 |
| POST | /order/inbound | 创建入库单 |
| PUT | /order/inbound | 更新入库单 |
| DELETE | /order/inbound/{id} | 删除入库单 |

### 4.4 出库单
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /order/outbound/list | 获取出库单列表 |
| GET | /order/outbound/{id} | 获取出库单详情 |
| POST | /order/outbound | 创建出库单 |
| PUT | /order/outbound | 更新出库单 |
| DELETE | /order/outbound/{id} | 删除出库单 |

---

## 五、生产计划 (PP)

### 5.1 生产路线
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /pp/route/list | 获取生产路线列表 |
| GET | /pp/route/{id} | 获取生产路线详情 |
| POST | /pp/route | 创建生产路线 |
| PUT | /pp/route | 更新生产路线 |
| DELETE | /pp/route/{id} | 删除生产路线 |

### 5.2 工艺工序
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /pp/process/list | 获取工序列表 |
| GET | /pp/process/{id} | 获取工序详情 |
| POST | /pp/process | 创建工序 |
| PUT | /pp/process | 更新工序 |
| DELETE | /pp/process/{id} | 删除工序 |

### 5.3 生产工单
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /pp/workOrder/list | 获取工单列表 |
| GET | /pp/workOrder/{id} | 获取工单详情 |
| POST | /pp/workOrder | 创建工单 |
| PUT | /pp/workOrder | 更新工单 |
| DELETE | /pp/workOrder/{id} | 删除工单 |
| PUT | /pp/workOrder/release | 下达工单 |
| PUT | /pp/workOrder/close | 关闭工单 |

### 5.4 生产任务
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /pp/task/list | 获取任务列表 |
| GET | /pp/task/{id} | 获取任务详情 |
| POST | /pp/task | 创建任务 |
| PUT | /pp/task | 更新任务 |
| DELETE | /pp/task/{id} | 删除任务 |

---

## 六、质量管理 (QM)

### 6.1 过程检验
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /qc/processRecord/list | 获取过程检验列表 |
| GET | /qc/processRecord/{id} | 获取过程检验详情 |
| POST | /qc/processRecord | 创建过程检验 |
| PUT | /qc/processRecord | 更新过程检验 |
| DELETE | /qc/processRecord/{id} | 删除过程检验 |

### 6.2 其他检验
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /qc/otherRecord/list | 获取其他检验列表 |
| POST | /qc/otherRecord | 创建其他检验 |
| PUT | /qc/otherRecord | 更新其他检验 |
| DELETE | /qc/otherRecord/{id} | 删除其他检验 |

### 6.3 质量标准
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /qc/standard/list | 获取质量标准列表 |
| POST | /qc/standard | 创建质量标准 |
| PUT | /qc/standard | 更新质量标准 |
| DELETE | /qc/standard/{id} | 删除质量标准 |

---

## 七、车间管理 (WC)

### 7.1 生产报工
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /wc/feedback/list | 获取报工列表 |
| GET | /wc/feedback/{id} | 获取报工详情 |
| POST | /wc/feedback | 创建报工 |
| PUT | /wc/feedback | 更新报工 |
| DELETE | /wc/feedback/{id} | 删除报工 |

### 7.2 工时类型
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /wc/workHoursType/list | 获取工时类型列表 |
| POST | /wc/workHoursType | 创建工时类型 |
| PUT | /wc/workHoursType | 更新工时类型 |
| DELETE | /wc/workHoursType/{id} | 删除工时类型 |

---

## 错误代码

| 错误码 | 说明 |
|--------|------|
| 200 | 成功 |
| 400 | 请求参数错误 |
| 401 | 未授权 |
| 403 | 禁止访问 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |