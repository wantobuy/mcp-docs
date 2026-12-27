用裸 curl 演示从「搜索商品」到「确认支付」的完整流程。不依赖任何 Agent 框架，看懂这一遍就理解了所有工具的协作方式。

## 前置

```bash
export MCP_URL="https://api.wantobuy.com.cn/mcp/"
export MCP_KEY="sk_xxx"
export USER_REF="user-001"   # 你的买家标识，稳定不变
```

所有请求都是对 `$MCP_URL` 的 POST，JSON-RPC 2.0 格式。

### 先握手（必须做一次）

```bash
# 从响应头拿 session ID
export SESSION=$(curl -s -D - -o /dev/null -X POST "$MCP_URL" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "Authorization: Bearer $MCP_KEY" \
  -d '{"jsonrpc":"2.0","id":0,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"e2e-demo","version":"1.0"}}}' \
  | grep -i 'mcp-session-id' | awk '{print $2}' | tr -d '\r')

echo "Session: $SESSION"
```

下面每一步的 `curl` 都要带 `-H "mcp-session-id: $SESSION"`，示例中为简洁省略了这一行。

## 第 1 步：搜索商品

```bash
curl -s -X POST "$MCP_URL" \
  -H "Authorization: Bearer $MCP_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0", "id": 1, "method": "tools/call",
    "params": {
      "name": "product_search",
      "arguments": {
        "query": "降噪耳机",
        "filters": {"price_max": "1500.00"},
        "pagination": {"page": 1, "page_size": 5}
      }
    }
  }'
```

返回里从 `products[].sku_id` 拿到候选 SKU，记下一个 `sku_id`（比如 `12345`）。

## 第 2 步：确认 SKU 详情（可选）

```bash
curl -s -X POST "$MCP_URL" \
  -H "Authorization: Bearer $MCP_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0", "id": 2, "method": "tools/call",
    "params": {
      "name": "product_lookup",
      "arguments": {"sku_ids": [12345]}
    }
  }'
```

确认价格、库存、成色符合预期。

## 第 3 步：加入购物车

```bash
curl -s -X POST "$MCP_URL" \
  -H "Authorization: Bearer $MCP_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0", "id": 3, "method": "tools/call",
    "params": {
      "name": "cart_add",
      "arguments": {
        "agent_user_ref": "'"$USER_REF"'",
        "sku_id": 12345,
        "quantity": 1,
        "idempotency_key": "idem-'"$(uuidgen)"'"
      }
    }
  }'
```

> 写操作都建议带 `idempotency_key`，网络重试不会重复加购。

## 第 4 步：结算下单

从购物车结算，产出支付批次：

```bash
curl -s -X POST "$MCP_URL" \
  -H "Authorization: Bearer $MCP_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0", "id": 4, "method": "tools/call",
    "params": {
      "name": "checkout",
      "arguments": {
        "agent_user_ref": "'"$USER_REF"'",
        "receiver_snapshot": {
          "name": "张三",
          "phone": "13800000000",
          "address": "上海市浦东新区xxx"
        },
        "idempotency_key": "idem-'"$(uuidgen)"'"
      }
    }
  }'
```

返回里记下 `batch_id`（比如 `batch-1001`）。

也可以跳过购物车，用 `items` 直购：

```json
"arguments": {
  "agent_user_ref": "user-001",
  "receiver_snapshot": {...},
  "items": [{"sku_id": 12345, "quantity": 1}]
}
```

## 第 5 步：创建支付链接

```bash
curl -s -X POST "$MCP_URL" \
  -H "Authorization: Bearer $MCP_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0", "id": 5, "method": "tools/call",
    "params": {
      "name": "pay",
      "arguments": {"batch_id": "batch-1001"}
    }
  }'
```

返回 `pay_url`（支付宝收银台链接），把它给买家去付款。

## 第 6 步：确认支付状态

**这一步必须调**——`pay_url` 只是链接，付款完成后子订单不会自动转 PAID，要靠主动查询驱动：

```bash
curl -s -X POST "$MCP_URL" \
  -H "Authorization: Bearer $MCP_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0", "id": 6, "method": "tools/call",
    "params": {
      "name": "payment_status",
      "arguments": {"batch_id": "batch-1001"}
    }
  }'
```

轮询这个接口，直到返回 `paid: true`。建议间隔 3-5 秒，最多轮询 5 分钟。

## 第 7 步：跟踪物流（发货后）

```bash
curl -s -X POST "$MCP_URL" \
  -H "Authorization: Bearer $MCP_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0", "id": 7, "method": "tools/call",
    "params": {
      "name": "shipment_status",
      "arguments": {"order_id": "<上一步返回的 order_id>"}
    }
  }'
```

## 常见问题

**付款后 `payment_status` 一直显示未支付？**
支付宝回调有延迟，正常 1-3 秒。超过 10 秒仍未更新，检查 `batch_id` 是否正确。

**`checkout` 报 `cart_empty`？**
没调 `cart_add` 或 `agent_user_ref` 和加购时不一致。同一买家全程用同一个 ref。

**`pay` 报 `payment_blocked`？**
支付被策略拦截，`fix_hint` 会说明原因（比如风险订单、金额异常），不要原地重试。

---

完整参数见 [工具参考](../tools/index.md)。
