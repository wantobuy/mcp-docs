# `order_update`

> 修改待支付订单（只支持 PENDING_PAYMENT 状态）。

- **分组**：订单
- **所在模块**：`app/mcp/tools/order.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家ref |
| `order_id` | integer | 是 | `—` | 订单 ID |
| `receiver_snapshot` | dict? | 否 | `None` | 可选，收货信息快照 |
| `items` | list[dict]? | 否 | `None` | 可选，完整的新商品列表 [{"sku_id": ..., "quantity": ...}, ...] |

## 返回

{order: OrderView, changes: {receiver, items, payment_reset}, attribution, currency_info} 所有金额字段单位是元（字符串）

---
[← 返回工具总览](./index.md)
