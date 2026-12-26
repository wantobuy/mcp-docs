# `accept_offer`

> 接受卖家最终报价，锁定成交价。

- **分组**：议价
- **所在模块**：`app/mcp/tools/negotiation.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` |  |
| `conversation_id` | integer | 是 | `—` |  |

## 返回

{conversation_id, agreed_price_yuan, sku_id, quantity, message, currency_info}

## 注意

- agreed_price_yuan 是展示用的元字符串
- 仅在 negotiate 返回 action=final_offer 后调用

---
[← 返回工具总览](./index.md)
