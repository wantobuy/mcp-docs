# `orders`

> 查询当前用户的订单列表，支持按状态过滤和分页。

- **分组**：订单
- **所在模块**：`app/mcp/tools/order.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家ref（Agent代理的买家标记） |
| `status` | integer? | 否 | `None` | 可选。订单状态过滤。不传则查询所有状态。<br>状态枚举值对照：<br>1: 待支付 (PENDING_PAYMENT)<br>2: 已支付 (PAID)<br>3: 已发货 (DELIVERED)<br>4: 已完成 (COMPLETED)<br>5: 已取消 (CANCELLED)<br>6: 退款中 (REFUNDING)<br>7: 已退款 (REFUNDED)<br>8: 部分退款 (PARTIALLY_REFUNDED) |
| `page` | integer | 否 | `1` | 页码，默认 1 |
| `page_size` | integer | 否 | `20` | 每页数量，默认 20 |

## 返回

{batches: [{batch_id, batch_no, status, status_text, total_yuan, shops: [{order_id, order_no, seller_slug, seller_name, status_text, total_yuan, items}], shops_count}], total, page, page_size, currency_info} 两种作用域返回同一套结构；店 Agent 的 shops 只含本店订单。

---
[← 返回工具总览](./index.md)
