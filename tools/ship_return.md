# `ship_return`

> 买家填写退货物流单号，通知卖家已寄回。

- **分组**：支付与售后
- **所在模块**：`app/mcp/tools/payment.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家 ref |
| `refund_id` | integer | 是 | `—` | 退款单 ID（refund 返回的 refund_id） |
| `logistics_no` | string | 是 | `—` | 退货快递单号 |

## 返回

{refund_id, refund_no, return_status, return_logistics_no, message}

---
[← 返回工具总览](./index.md)
