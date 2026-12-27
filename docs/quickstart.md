注册开发者账号，拿到 Key 和 Endpoint，跑通第一次官方 MCP 调用。

## 1. 注册开发者账号

打开 [开发者登录 / 注册](https://www.wantobuy.com.cn/dev-login)，用手机号完成验证（未注册手机号会自动创建开发者账号）。

登录后系统会自动创建开发者账号和沙箱 Key。你可以在开发者控制台看到：

- `sk_` 开头的 API Key
- 当前账号可用的 MCP Endpoint
- 沙箱额度与调用记录

> **Key 只显示在服务端或你自己的后端**，不要写进浏览器前端、GitHub 仓库或 Agent 框架安装包。

## 2. 选择 Endpoint

官方 MCP 有两个入口：

| 场景 | Endpoint |
|---|---|
| 单店 | `https://<seller-slug>.wantobuy.com.cn/mcp/` |
| 全局目录（跨店） | `https://api.wantobuy.com.cn/mcp/` |

单店 Endpoint 里的 `<seller-slug>` 换成你要接入的卖家标识；全局入口适合跨店搜索和比价。

## 3. 带上鉴权头

所有 MCP 请求都需要：

```http
Authorization: Bearer sk_xxx
Content-Type: application/json
Accept: application/json, text/event-stream
```

> `initialize` 和 `tools/list` 可以匿名调用（方便客户端发现工具），但**所有工具调用必须带 Key**，否则返回 `missing_bearer_token` 错误。

## 4. 跑通第一次调用

### 方式 A：用 curl 手动握手（无需任何框架）

MCP Streamable HTTP 协议要求**先 initialize 握手拿 session ID**，再调 tools/call：

```bash
# 第 1 步：initialize 握手，从响应头拿 mcp-session-id
SESSION=$(curl -s -D - -o /dev/null -X POST 'https://api.wantobuy.com.cn/mcp/' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Authorization: Bearer sk_xxx' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2024-11-05",
      "capabilities": {},
      "clientInfo": {"name": "curl-test", "version": "1.0.0"}
    }
  }' | grep -i 'mcp-session-id' | awk '{print $2}' | tr -d '\r')

# 第 2 步：tools/call，带上 session ID
curl -s -X POST 'https://api.wantobuy.com.cn/mcp/' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Authorization: Bearer sk_xxx' \
  -H "mcp-session-id: $SESSION" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "product_search",
      "arguments": {"query": "降噪耳机", "pagination": {"page": 1, "page_size": 5}}
    }
  }'
```

返回的是 JSON 或 SSE 流，解析后即可拿到商品列表。

> 直接跳过 initialize 调 tools/call 会报 `Missing session ID` 错误——这是 MCP 协议的强制要求。

### 方式 B：在 Cursor / VS Code / Claude Desktop 里配置

通用配置（Cursor / Windsurf / Zed / Continue 等）：

```json
{
  "mcpServers": {
    "wantobuy": {
      "url": "https://api.wantobuy.com.cn/mcp/",
      "headers": { "Authorization": "Bearer sk_xxx" }
    }
  }
}
```

VS Code 用 `servers` 块，且必须写 `type: http`，存到 `.vscode/mcp.json`：

```json
{
  "servers": {
    "wantobuy": {
      "type": "http",
      "url": "https://api.wantobuy.com.cn/mcp/",
      "headers": { "Authorization": "Bearer sk_xxx" }
    }
  }
}
```

Claude Desktop 不原生支持 HTTP，用 `mcp-remote` 桥接（需 Node.js）：

```json
{
  "mcpServers": {
    "wantobuy": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.wantobuy.com.cn/mcp/",
               "--header", "Authorization: Bearer sk_xxx"]
    }
  }
}
```

### 方式 C：fastmcp CLI 列出工具

```bash
fastmcp list https://api.wantobuy.com.cn/mcp --auth "Bearer sk_xxx"
```

> fastmcp 对 HTTP URL 默认走 OAuth，必须显式 `--auth` 传 Key，否则会去打 `/register` 报 404。

## 5. 确认工具列表

官方 MCP 当前覆盖（完整参数见 [工具参考](../tools/index.md)）：

- 商品：搜索、详情、批量查询
- 购物车：加购、查看、修改、删除
- 交易：议价、结算、支付
- 订单：列表、详情、物流
- 售后：退款、退货、客服
- 全局目录：跨店搜索与下单

工具名和参数以线上 `tools/list` 实时返回为准。

## 下一步

- 端点、鉴权、错误码、限流 → [官方 MCP](./official-mcp.md)
- 工具参数与返回 → [工具参考](../tools/index.md)
- 买家标识与授权 → [买家与身份](./guides/identity.md)
