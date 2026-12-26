# `order_view`

> 查询某个订单详情。order_id 和 order_no 至少传一个。

- **分组**：订单
- **所在模块**：`app/mcp/tools/order.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家ref |
| `order_id` | integer? | 否 | `None` | 订单 ID（从 checkout 结果中获取） |
| `order_no` | string? | 否 | `None` | 订单号（形如 A2A20261107123456000123） |

## 返回

{order: OrderView, attribution: {...}, currency_info} 所有金额字段单位是元（字符串）

---
[← 返回工具总览](./index.md)
