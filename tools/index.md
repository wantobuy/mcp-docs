# 工具参考

> 本页由 `script/gen_tool_docs.py` 从代码生成，最后更新于 2026-12-26。
> 工具名与参数以线上 `tools/list` 实时返回为准。

## 购物车

| 工具 | 说明 |
|---|---|
| [`cart_add`](./cart_add.md) | 将商品加入买家购物车。 |
| [`cart_view`](./cart_view.md) | 查询买家购物车（只包含当前卖家的商品）。 |
| [`cart_update`](./cart_update.md) | 更新购物车中某个商品的数量。 |
| [`cart_clear`](./cart_clear.md) | 清空购物车。 |

## 商品发现

| 工具 | 说明 |
|---|---|
| [`product_search`](./product_search.md) | 在店内按关键词搜索商品。 |
| [`product_lookup`](./product_lookup.md) | 按 Product ID 或 SKU ID 批量查询商品。 |
| [`product_detail`](./product_detail.md) | 获取商品完整信息，包含所有 SKU。 |

## 导购与选品辅助

| 工具 | 说明 |
|---|---|
| [`guide_search`](./guide_search.md) | 检索导购攻略/清单/评测等外部网页，用于生成采购规划。 |
| [`taobao_price_reference`](./taobao_price_reference.md) | 查询淘宝联盟同类商品的价格，作为本商城缺货时的参考价。 |

## 议价

| 工具 | 说明 |
|---|---|
| [`negotiate`](./negotiate.md) | 与卖家 Agent 议价。 |
| [`negotiate_auto`](./negotiate_auto.md) | 自动完成多轮议价（最多 5 轮），不需要用户逐轮确认。 |
| [`accept_offer`](./accept_offer.md) | 接受卖家最终报价，锁定成交价。 |
| [`negotiation_status`](./negotiation_status.md) | 查询议价会话当前状态。 |
| [`negotiation_history`](./negotiation_history.md) | 查询一次议价的完整留痕（每一轮出价/还价/成交）。 |

## 订单

| 工具 | 说明 |
|---|---|
| [`checkout`](./checkout.md) | 创建订单。 |
| [`order_view`](./order_view.md) | 查询某个订单详情。order_id 和 order_no 至少传一个。 |
| [`orders`](./orders.md) | 查询当前用户的订单列表，支持按状态过滤和分页。 |
| [`order_status`](./order_status.md) | 更新订单状态。只支持买家侧的操作。 |
| [`order_update`](./order_update.md) | 修改待支付订单（只支持 PENDING_PAYMENT 状态）。 |

## 支付与售后

| 工具 | 说明 |
|---|---|
| [`pay`](./pay.md) | 为支付批次创建支付宝支付链接（单店/跨店统一）。 |
| [`payment_status`](./payment_status.md) | 查询支付批次状态。已支付时所有子订单自动转为 PAID。 |
| [`refund`](./refund.md) | 为已支付订单发起退款 / 退货退款。 |
| [`refund_status`](./refund_status.md) | 查询退款进度。pending 时会主动同步支付宝状态。 |
| [`ship_return`](./ship_return.md) | 买家填写退货物流单号，通知卖家已寄回。 |

## 价格

| 工具 | 说明 |
|---|---|
| [`price_preview`](./price_preview.md) | 预览一组商品对当前用户的实际结算价。 |

## 研究清单

| 工具 | 说明 |
|---|---|
| [`research_list`](./research_list.md) | 查询当前用户的研究台清单。 |
| [`research_add`](./research_add.md) | 把商品加入研究台（重复加入幂等）。 |
| [`research_remove`](./research_remove.md) | 把商品移出研究台。 |
| [`research_clear`](./research_clear.md) | 清空当前用户的研究台。 |

## 物流

| 工具 | 说明 |
|---|---|
| [`shipment_status`](./shipment_status.md) | 查询订单或批次的物流信息和轨迹。 |

## 客服

| 工具 | 说明 |
|---|---|
| [`support_ticket`](./support_ticket.md) | 将对话升级到卖家人工客服。 |
| [`support_status`](./support_status.md) | 查询转人工后的会话状态和最新消息。 |
| [`support_send`](./support_send.md) | 向已有工单发送一条买家消息（Agent 作为买家代理发）。 |
| [`support_list`](./support_list.md) | 列出买家当前的客服工单（按最近活跃排序）。 |
