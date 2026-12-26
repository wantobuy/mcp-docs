# `negotiation_history`

> 查询一次议价的完整留痕（每一轮出价/还价/成交）。

- **分组**：议价
- **所在模块**：`app/mcp/tools/negotiation.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` |  |
| `conversation_id` | integer | 是 | `—` |  |

## 返回

{conversation_id, sku_id, quantity, base_price_yuan, current_round, max_rounds, last_offer_yuan, last_counter_yuan, agreed_price_yuan, business_status, expires_at, consumed_at, consumed_order_id, cancelled_reason, status, created_at, resolved_at, rounds: [{message_id, sender_type, sender_name, content_type, content, price_yuan, round, agreed, is_final, created_at}]}

---
[← 返回工具总览](./index.md)
