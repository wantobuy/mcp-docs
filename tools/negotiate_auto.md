# `negotiate_auto`

> 自动完成多轮议价（最多 5 轮），不需要用户逐轮确认。

- **分组**：议价
- **所在模块**：`app/mcp/tools/negotiation.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家 ref |
| `sku_id` | integer | 是 | `—` | SKU ID |
| `quantity` | integer | 否 | `1` | 购买数量 |
| `max_rounds` | integer | 否 | `3` | 买家希望最多自动议价的轮数（1-5） |
| `target_price_yuan` | string? | 否 | `None` | 目标价（元字符串，可选）；不传时按首轮报价的 90% 尝试 |

## 返回

{ conversation_id, sku_id, quantity, base_price_yuan, target_price_yuan, max_rounds, status: accepted | final_offer | counter_offer | max_rounds_reached | target_below_floor, agreed_price_yuan, last_offer_yuan, last_counter_yuan, can_accept, rounds: [{round, buyer_offer_yuan, seller_price_yuan, action}], message }

## 注意

- 过程轮次会写入议价会话，前端据此展示议价过程
- 不要再用同样的参数循环调用 negotiate

---
[← 返回工具总览](./index.md)
