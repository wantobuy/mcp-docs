# 官方 MCP：端点、鉴权与错误

官方 MCP 是默认接入方式：注册后拿 Key 和 Endpoint，直接调用，不需要自己实现 MCP Server。

## 端点

| 场景 | Endpoint | 说明 |
|---|---|---|
| 单店 | `https://<seller-slug>.wantobuy.com.cn/mcp/` | 只访问该卖家的商品和交易能力 |
| 全局目录 | `https://api.wantobuy.com.cn/mcp/` | 跨店搜索、比价、全局商品目录 |

`<seller-slug>` 是卖家标识，在开发者控制台或卖家后台可以看到。

**作用域由 Host 决定**：同一个工具名，在不同 Host 下行为不同——

- 单店 Host：操作限定当前店铺，搜索只返回本店商品
- 全局 Host：跨店聚合，搜索只返回加入全局目录（`in_global_catalog=true`）的商品

## 鉴权

```http
Authorization: Bearer sk_xxx
```

要求：

- Key 放在服务端，不要下发到浏览器
- 一个 Key 对应一个开发者账号和可用范围
- 不要在前端代码、公开仓库、日志里出现完整 Key
- Key 泄露后立即在控制台轮换
- 服务端以 SHA-256 哈希存储比对 Key，不存明文

### 买家授权（写操作）

加购、下单、支付等涉及买家资源的工具，还需要**买家对该 Agent 的显式授权**（scope：`cart` / `order`），并通过 `agent_user_ref` 指定买家标识。详见 [买家与身份](./guides/identity.md)。

### 租户隔离

- 用户由 `(agent_id, agent_user_ref)` 解析
- 资源类工具额外校验资源归属，禁止跨 Agent、跨用户、跨店操作
- 全局 Host 下，平台 Agent 可通过 `X-Agent-Code` 头代指定租户执行

## 金额约定

所有金额字段单位为**元（字符串）**，可直接展示给用户；服务端内部按分存储。例如 `"50.00"` 表示 50 元。

## 错误处理

工具失败返回结构化 JSON（`isError: true`），每个错误都带 `retryable` 与 `fix_hint`：

```json
{
  "error": "insufficient_stock",
  "message": "SKU 123 库存不足（要 2，剩 1）",
  "retryable": false,
  "detail": { "sku_id": 123, "requested": 2, "available": 1 },
  "fix_hint": "把 quantity 改成 <= 1，或向用户说明缺货"
}
```

- `retryable: true` — 改参数后重试可能成功（如 `invalid_argument`）
- `retryable: false` — 原地重试一定失败，必须先做其他事（如 `cart_empty` → 先 `cart_add`）

### 常见错误码

| 错误码 | 含义 |
|---|---|
| `invalid_argument` / `missing_argument` | 参数不合法或缺失 |
| `missing_bearer_token` | 没带 Key |
| `cart_empty` | 购物车为空 |
| `sku_not_found` | SKU 不存在或不属于当前店铺 |
| `insufficient_stock` | 库存不足 |
| `order_not_found` | 订单不存在 |
| `payment_blocked` | 支付被策略拦截 |
| `state_conflict` | 订单状态不允许当前操作 |
| `quota_exceeded` | 日配额超限 |
| `rate_limited` | RPS 超限 |
| `permission_denied` | 资源归属校验失败 |
| `idempotency_in_progress` | 幂等键冲突 |

HTTP 状态码层面：

| 状态码 | 处理 |
|---|---|
| `401` | 检查 `Authorization` 头 |
| `403` | 检查 Endpoint 与 Key 的可用范围 |
| `404` | 检查 URL 或工具名 |
| `429` | 退避重试 |

## 幂等

写操作（`cart_add` / `checkout` / `pay` / `refund` 等）支持 `idempotency_key`：

- 同一键并发提交会返回 `idempotency_in_progress`
- 同一键重复提交会回放首次结果，避免重复下单/支付
- 建议每个写操作都生成一个 UUID 作为幂等键

## 限流

双层限流：

- **日配额**（数据库）：超限返回 `quota_exceeded`
- **RPS**（Redis 滑动窗口）：超限返回 `rate_limited`

对 `429` 使用指数退避；单次工具调用建议设置 30 秒左右超时；批量搜索时控制并发，避免同一 Key 被限流。

## 安全建议

1. Key 只存在服务端环境变量
2. 每个终端用户使用稳定的 `agent_user_ref`
3. 支付、退款等写操作要求买家明确确认
4. 不要把官方 MCP 的 Key 和自定义 MCP 的 Key 混用
5. 生产环境开启日志脱敏
