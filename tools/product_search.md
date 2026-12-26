# `product_search`

> 在店内按关键词搜索商品。

- **分组**：商品发现
- **所在模块**：`app/mcp/tools/catalog.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `query` | string | 否 | `''` | 搜索关键词，支持中文自然语言 |
| `filters` | SearchFiltersInput? | 否 | `None` | 筛选条件<br>- category_ids: 类目 ID 列表（如卷纸=1680）<br>- brand_id: 品牌 ID<br>- condition: 商品成色（new/used）<br>- **price_min/price_max: 单位是元（字符串）**，如 "50.00" 表示 50 元<br>- negotiable: 是否可议价（true 只看可议价，false 只看不可议价） |
| `pagination` | PaginationInput? | 否 | `None` | 分页 {page, page_size}，默认 (1, 12)，page_size 最大 100 |
| `include_facets` | boolean | 否 | `False` | 是否返回品牌/类目聚合。普通购物流程保持 False |
| `agent_user_ref` | string? | 否 | `None` |  |

## 返回

{ucp, products, total, page, page_size, facets, currency_info, attribution} 所有金额字段单位是元（字符串），可直接展示给用户

## 注意

- **不要用 product_search 搜"购物车/订单/物流"**，那些用 cart_view / order_view
- 如果前 5 条结果和 query 不匹配，可以换词再搜一次，但**同一会话最多 3 次**
- 用户提到"大包/整箱/30卷"等量词时，建议加到 query 里

---
[← 返回工具总览](./index.md)
