# `cart_view`

> 查询买家购物车（只包含当前卖家的商品）。

- **分组**：购物车
- **所在模块**：`app/mcp/tools/cart.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家ref |

## 返回

{cart: {...含 total_yuan / items[].subtotal_yuan...}, currency_info, attribution}

## 注意

- 用户问"购物车有什么"、"购物车里有多少商品"时用这个工具
- **不要用 product_search 搜"购物车"**
- GLOBAL 作用域下返回跨店汇总（按店铺分组）

---
[← 返回工具总览](./index.md)
