# `support_ticket`

> 将对话升级到卖家人工客服。

- **分组**：客服
- **所在模块**：`app/mcp/tools/support.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` |  |
| `reason` | string | 是 | `—` | 转人工原因（简短描述） |
| `order_id` | integer? | 否 | `None` | 关联的订单。GLOBAL 下 order_id 和 seller_slug 二选一 |
| `seller_slug` | string? | 否 | `None` | 卖家店铺 slug（下单前联系卖家时用） |
| `context` | dict? | 否 | `None` | Agent 侧的上下文快照 |

## 返回

{conversation_id, status, message}

---
[← 返回工具总览](./index.md)
