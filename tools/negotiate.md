# `negotiate`

> 与卖家 Agent 议价。

- **分组**：议价
- **所在模块**：`app/mcp/tools/negotiation.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家 ref |
| `sku_id` | integer | 是 | `—` | SKU ID |
| `quantity` | integer | 否 | `1` | 购买数量 |
| `offer_price_yuan` | string? | 否 | `None` | 你的出价，**单位是元（字符串）**，例如 "17.00" 表示 17 元。<br>首次只询价可不传 |
| `conversation_id` | integer? | 否 | `None` | 继续已有议价时传 |

## 返回

{ conversation_id, sku_id, quantity, base_price_yuan, action: "counter_offer" | "accepted" | "final_offer", price_yuan, round, max_rounds, is_final, expires_at, message, currency_info }

## 注意

- 金额字段单位是元（字符串），可直接展示给用户
- **卖家底价（floor_price）是商业机密，不会返回**
- 首轮纯询价（不传 offer_price_yuan）不创建会话
- action=accepted：直接成交；action=final_offer：需 accept_offer 确认
- 出价低于卖家底价返回 offer_below_floor

---
[← 返回工具总览](./index.md)
