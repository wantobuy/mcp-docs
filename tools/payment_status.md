# `payment_status`

> 查询支付批次状态。已支付时所有子订单自动转为 PAID。

- **分组**：支付与售后
- **所在模块**：`app/mcp/tools/payment.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家 ref |
| `batch_id` | integer | 是 | `—` | 支付批次 ID |

## 返回

{batch_id, batch_no, status, paid, child_orders, message}

---
[← 返回工具总览](./index.md)
