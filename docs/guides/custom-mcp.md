# 自定义 MCP 接入

如果你已经有自己的私有 MCP Server（内部工具、私有数据、第三方系统），可以把它和 Wantobuy 官方 MCP 一起接入同一个 Agent。

## 两种场景

### 场景 1：你的 Agent 同时调用"官方 MCP + 私有 MCP"

这是最常见的情况。Agent 框架（如 Claude Desktop、Cursor）本身支持配置多个 MCP Server：

```json
{
  "mcpServers": {
    "wantobuy": {
      "url": "https://api.wantobuy.com.cn/mcp/",
      "headers": { "Authorization": "Bearer sk_xxx" }
    },
    "my-internal": {
      "url": "https://internal.example.com/mcp/",
      "headers": { "Authorization": "Bearer <internal_key>" }
    }
  }
}
```

Agent 会根据用户意图自动选择调用哪个 Server 的工具。Wantobuy 侧无需任何配置。

### 场景 2：把 Wantobuy 官方 MCP 当作你私有 MCP 的上游

如果你想在自己的 MCP Server 里二次封装 Wantobuy 的工具（比如加一层业务校验、缓存、日志），就在你的 Server 内部用 MCP Client 反向调用官方端点：

```python
# 伪代码：你的私有 MCP Server 内部
from fastmcp import Client

async def my_cart_add(sku_id: int, quantity: int):
    async with Client("https://api.wantobuy.com.cn/mcp/") as mcp:
        result = await mcp.call_tool("cart_add", {
            "agent_user_ref": "user-001",
            "sku_id": sku_id,
            "quantity": quantity,
        })
    # 在这里加你的业务逻辑
    return result
```

## Key 隔离

- 官方 MCP 的 Key 和你私有 MCP 的 Key **不要混用**
- 官方 Key 放在你的服务端环境变量，不要下发到浏览器
- 如果你的私有 MCP 面向多个客户，建议为每个客户申请独立的 Wantobuy Key，便于配额隔离和审计

## 工具命名冲突

如果你的私有工具和 Wantobuy 工具同名（比如都有 `product_search`），Agent 框架通常会按 Server 前缀区分（如 `wantobuy.product_search`）。建议在私有侧避免使用同名工具，或在 Agent 的 prompt 里明确指定调用路由。

## 不要做的事

- 不要把官方 MCP 的 Key 写进浏览器前端代码
- 不要在公开仓库里提交 Key
- 不要用官方 Key 做非电商用途的探测（会被限流）
