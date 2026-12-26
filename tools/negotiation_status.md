# `negotiation_status`

> 查询议价会话当前状态。

- **分组**：议价
- **所在模块**：`app/mcp/tools/negotiation.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` |  |
| `conversation_id` | integer | 是 | `—` |  |

## 返回

{ conversation_id, sku_id, quantity, base_price_yuan, current_round, last_counter_yuan, agreed_price_yuan, business_status, is_final, status, expires_at, currency_info }

## 注意

- 金额字段单位是元（字符串）
- **不返回卖家底价等机密信息**
- business_status: open / accepted / rejected / expired

---
[← 返回工具总览](./index.md)
