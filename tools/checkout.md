# `checkout`

> 创建订单。

- **分组**：订单
- **所在模块**：`app/mcp/tools/order.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家ref（Agent代理的买家标记） |
| `receiver_snapshot` | ReceiverSnapshotInput | 是 | `—` | 收货信息快照<br>- name: 收货人姓名<br>- phone: 手机号<br>- province / city / district / detail: 地址 |
| `items` | list[OrderItemInput]? | 否 | `None` | 可选。直购商品列表。**不传 = 从购物车下单**。多个商品都放这里<br>[{"sku_id": 11291, "quantity": 2}, ...] |
| `negotiation_thread_id` | integer? | 否 | `None` | 可选。议价会话 ID，传了则用议价成交价下单。<br>- 必须在 negotiate 返回 accepted 后调用<br>- 议价 SKU 的 quantity 必须和议价时一致<br>- 议价会话只能用一次<br>- 传了此参数必须同时传 items |
| `idempotency_key` | string? | 否 | `None` |  |

## 返回

{batch_id, batch_no, total_yuan, child_order_count, child_orders: [...], source, attribution, message} 所有金额字段单位是元（字符串），可直接展示给用户。 单店下单同样产出支付批次，后续统一用 pay(batch_id=...) 支付。

## 注意

- 仅可在店铺作用域调用（Host 含卖家子域）
- 需要 Agent 对 user_id 拥有 "order" scope 的有效授权
- 从购物车下单会清空本店购物车
- 直接下单不影响购物车内容
- items 不传 vs 传空列表语义一样（都走购物车）
- 传了 negotiation_thread_id 必须同时传 items

---
[← 返回工具总览](./index.md)
