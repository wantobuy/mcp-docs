# `cart_clear`

> 清空购物车。

- **分组**：购物车
- **所在模块**：`app/mcp/tools/cart.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家ref |

## 返回

{message, cleared_items, attribution}

## 注意

- SELLER 作用域：只清空本店购物车
- GLOBAL 作用域：清空该用户在所有店铺的购物车（无资源 ID 可反查）
- 用户说"清空购物车"、"把购物车删了"时调用

---
[← 返回工具总览](./index.md)
