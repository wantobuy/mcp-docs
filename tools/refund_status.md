# `refund_status`

> 查询退款进度。pending 时会主动同步支付宝状态。

- **分组**：支付与售后
- **所在模块**：`app/mcp/tools/payment.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` |  |
| `refund_id` | integer | 是 | `—` |  |

## 返回

{refund_id, refund_no, order_id, status, amount_yuan, message, currency_info} 所有金额字段单位是元（字符串）

---
[← 返回工具总览](./index.md)
