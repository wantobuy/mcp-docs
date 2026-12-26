# `guide_search`

> 检索导购攻略/清单/评测等外部网页，用于生成采购规划。

- **分组**：导购与选品辅助
- **所在模块**：`app/mcp/tools/guide.py`

## 参数

| 名称 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `query` | string | 是 | `—` | 搜索词，建议带人群和场景，如「四年级 开学 文具 必备清单」 |
| `providers` | string | 否 | `'bocha,tavily'` | 数据源，逗号分隔：bocha / tavily，默认两者都查 |
| `count` | integer | 否 | `8` | 每个数据源返回条数，1–20 |
| `freshness` | string | 否 | `'noLimit'` | 时间范围 noLimit/oneDay/oneWeek/oneMonth/oneYear（仅博查生效） |
| `include_summary` | boolean | 否 | `True` | 是否要求博查返回摘要 |
| `include_domains` | string | 否 | `''` | 只搜这些域名，逗号分隔，如 xiaohongshu.com,zhihu.com |
| `exclude_domains` | string | 否 | `''` | 排除这些域名，逗号分隔 |

## 返回

results: 去重后的网页列表（title/url/snippet/summary/site_name/providers） errors: 单个数据源的失败信息，不影响其他数据源

---
[← 返回工具总览](./index.md)
