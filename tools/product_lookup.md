# `product_lookup`

> 按 Product ID 或 SKU ID 批量查询商品。

- **分组**：商品发现
- **所在模块**：`app/mcp/tools/catalog.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `product_ids` | list[integer]? | 否 | `None` | Product（SPU）ID 列表。返回 SPU 完整信息 + 全部 SKU |
| `sku_ids` | list[integer]? | 否 | `None` | SKU ID 列表。返回 SKU 所属 SPU 的全部 SKU<br>注意：**两者至少传一个**。`product_ids=[100]` 和 `sku_ids=[100]` 语义不同。 |
| `agent_user_ref` | string? | 否 | `None` |  |

## 返回

{ucp, products: [...], currency_info, messages} 每个 product 带 matched_by / matched_sku_ids 便于定位

## 注意

- 用户问"这个商品有哪些规格" → 传 product_ids
- 用户问"这个 sku 属于哪个商品" → 传 sku_ids
- **不包含卖家底价**（商业机密）

---
[← 返回工具总览](./index.md)
