# `cart_update`

> 更新购物车中某个商品的数量。

- **分组**：购物车
- **所在模块**：`app/mcp/tools/cart.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家ref |
| `sku_id` | integer | 是 | `—` | SKU ID |
| `quantity` | integer | 是 | `—` | 新数量。> 0 更新（上限 999）；= 0 删除该商品 |
| `idempotency_key` | string? | 否 | `None` | 可选。重试时传同一个 key |

## 返回

{cart: {...}, removed: bool, currency_info, attribution}

## 注意

- quantity=0 等价于"删除该 sku"
- **如果商品不在购物车里，会报 cart_item_not_found**

---
[← 返回工具总览](./index.md)
