# Wantobuy MCP 文档

面向 AI Agent 开发者的电商 MCP（Model Context Protocol）接口文档。通过一个 Streamable HTTP 端点，让你的 Agent 完成「发现商品 → 比价议价 → 加购 → 下单 → 支付 → 履约 → 售后」的全流程。

> 本仓库**只包含文档**，不含服务端代码。服务由 Wantobuy 托管，无需本地部署。

---

## 快速入口

| 文档 | 说明 |
|---|---|
| [快速开始](./docs/quickstart.md) | 注册、拿 Key、跑通第一次调用 |
| [官方 MCP](./docs/official-mcp.md) | 端点、鉴权、错误码、限流 |
| [端到端购物链路](./docs/e2e-shopping-flow.md) | 裸 curl 演示从搜索到支付确认 |
| [工具参考](./tools/index.md) | 34 个工具的完整参数与返回 |
| [买家与身份](./docs/guides/identity.md) | `agent_user_ref` 约定 |
| [自定义 MCP](./docs/guides/custom-mcp.md) | 私有 MCP 与官方 MCP 共存 |

---

## 两个端点

| 场景 | Endpoint |
|---|---|
| 单店 | `https://<seller-slug>.wantobuy.com.cn/mcp/` |
| 全局目录（跨店） | `https://api.wantobuy.com.cn/mcp/` |

所有请求都需要在 Header 里带 `Authorization: Bearer <api_key>`。

---

## 仓库结构

```
mcp-docs/
├── README.md              本文件
├── docs/
│   ├── quickstart.md      快速开始
│   ├── official-mcp.md    端点/鉴权/错误/限流
│   └── guides/
│       ├── identity.md    买家与身份
│       └── custom-mcp.md  自定义 MCP 接入
└── tools/
    ├── index.md           工具总览（自动生成）
    └── <tool_name>.md     每个工具一页（自动生成）
```

`tools/` 下的页面由 `a2a/script/gen_tool_docs.py` 从服务端代码生成，**请勿手动编辑**；工具变更后重新运行生成器即可。

---

## 协议与许可

本文档以 [CC-BY-4.0](./LICENSE) 发布。可自由转载、修改，但需保留署名。
