# `refund`

> 为已支付订单发起退款 / 退货退款。

- **分组**：支付与售后
- **所在模块**：`app/mcp/tools/payment.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家 ref |
| `order_id` | integer | 是 | `—` | 订单 ID |
| `items` | list[dict]? | 否 | `None` | 可选。部分退款时传 [{order_item_id, quantity}, ...]<br>- 不传 = 全额退<br>- 传了必须每一项都明确 order_item_id 与数量 |
| `type` | string? | 否 | `None` | 可选。"refund" \| "return_refund"。不传时自动根据订单状态选择。 |
| `reason` | string? | 否 | `None` | 退款原因（可选） |

## 返回

{order_id, refund_id, refund_no, amount_yuan, status, message, currency_info} 所有金额字段单位是元（字符串）

---
[← 返回工具总览](./index.md)
