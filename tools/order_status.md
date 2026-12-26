# `order_status`

> 更新订单状态。只支持买家侧的操作。

- **分组**：订单
- **所在模块**：`app/mcp/tools/order.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家ref |
| `order_id` | integer | 是 | `—` | 订单 ID |
| `action` | string | 是 | `—` | 见上 |
| `reason` | string? | 否 | `None` | 可选，取消或退款的备注 |

## 返回

{order: OrderView, action: str, previous_status: int, attribution, currency_info} 所有金额字段单位是元（字符串）

---
[← 返回工具总览](./index.md)
