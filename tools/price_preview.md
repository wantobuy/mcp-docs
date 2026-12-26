# `price_preview`

> 预览一组商品对当前用户的实际结算价。

- **分组**：价格
- **所在模块**：`app/mcp/tools/pricing.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家 ref |
| `items` | list[dict] | 是 | `—` | [{"sku_id": 123, "quantity": 1}, ...] |
| `negotiation_id` | integer? | 否 | `None` | 可选。指定议价会话时强制校验并使用其成交价 |

## 返回

{items: [{sku_id, quantity, original_price_yuan, list_price_yuan, seller_quote_price_yuan, buyer_offer_price_yuan, negotiated_price_yuan, effective_price_yuan, price_source, negotiation_id, negotiation_status, negotiation_expires_at, subtotal_yuan, discount_yuan}], total_yuan, list_total_yuan, negotiated_total_yuan, savings_yuan, has_negotiation, currency_info}

---
[← 返回工具总览](./index.md)
