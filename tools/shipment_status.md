# `shipment_status`

> 查询订单或批次的物流信息和轨迹。

- **分组**：物流
- **所在模块**：`app/mcp/tools/shipment.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` |  |
| `order_id` | integer? | 否 | `None` | 订单 ID（单笔查询） |
| `batch_id` | integer? | 否 | `None` | 支付批次 ID（批次查询，跨店返回多条运单） |

## 返回

order_id 模式： {shipment: {...物流详情含 events 时间线...} 或 null} batch_id 模式： {shipments: [{...}, {...}]}

---
[← 返回工具总览](./index.md)
