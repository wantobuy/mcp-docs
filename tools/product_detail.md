# `product_detail`

> 获取商品完整信息，包含所有 SKU。

- **分组**：商品发现
- **所在模块**：`app/mcp/tools/catalog.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `product_id` | integer | 是 | `—` | 商品 SPU ID（**不是 sku_id**） |
| `agent_user_ref` | string? | 否 | `None` |  |

## 返回

{product: {...}, skus: [...], currency_info, attribution}

## 注意

- **参数是 product_id，不是 sku_id**。如果你手上是 sku_id，
- 请用 product_lookup(sku_ids=[...])
- 金额字段单位是元（字符串）
- **不包含卖家底价**

---
[← 返回工具总览](./index.md)
