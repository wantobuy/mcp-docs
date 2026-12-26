# `taobao_price_reference`

> 查询淘宝联盟同类商品的价格，作为本商城缺货时的参考价。

- **分组**：导购与选品辅助
- **所在模块**：`app/mcp/tools/guide.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `keyword` | string | 是 | `—` | 品类/商品关键词，如「小学生 书皮 包书膜」 |
| `page_size` | integer | 否 | `5` | 返回条数，1–20 |

## 返回

items: 商品列表（title/price_yuan/original_price_yuan/shop_name/url） price_range_yuan: min/max/median 参考价 note: 明确这是参考价，不参与本站下单结算

---
[← 返回工具总览](./index.md)
