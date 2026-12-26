# `pay`

> 为支付批次创建支付宝支付链接（单店/跨店统一）。

- **分组**：支付与售后
- **所在模块**：`app/mcp/tools/payment.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `agent_user_ref` | string | 是 | `—` | 买家 ref |
| `batch_id` | integer | 是 | `—` | 支付批次 ID（checkout 返回的 batch_id，**不是 order_id**） |

## 返回

{batch_id, batch_no, amount_yuan, pay_url, qr_code, expires_at, child_order_count, message, currency_info}

## 注意

- 单店下单也会生成批次，同样用 batch_id 支付
- 返回的 pay_url 是网页收银台链接，打开后收银台自己展示二维码
- qr_code 固定为 null，需要二维码图片时用 pay_url 自行生成
- 付款后调用 payment_status(batch_id=...) 确认

---
[← 返回工具总览](./index.md)
