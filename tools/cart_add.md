# `cart_add`

> 将商品加入买家购物车。

- **分组**：购物车
- **所在模块**：`app/mcp/tools/cart.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家ref（Agent代理的买家标记） |
| `sku_id` | integer | 是 | `—` | SKU ID（从 product_search / product_detail 获取，**不是 product_id**） |
| `quantity` | integer | 否 | `1` | 数量，1-999 |
| `idempotency_key` | string? | 否 | `None` | 可选。重试时传同一个 key，避免重复加购 |

## 返回

{cart: {...}, currency_info, attribution}

## 注意

- 金额字段单位是元（字符串），可直接展示给用户
- **同一 sku 多次 cart_add 会累加数量**
- **不要用 product_id 代替 sku_id**，会报 sku_not_found

---
[← 返回工具总览](./index.md)
