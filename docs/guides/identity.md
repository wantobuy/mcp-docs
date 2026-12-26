# 买家与身份

购物车、交易、订单类工具都需要标识"当前是哪个买家在操作"。这个标识由你的 Agent 侧提供，不是 Wantobuy 侧的账号体系。

## agent_user_ref

```json
{
  "agent_user_ref": "user-001"
}
```

约定：

- `agent_user_ref` 是**你的 Agent 侧对终端用户的稳定标识**
- **不要直接传手机号、身份证等敏感信息**——用哈希后的内部 ID 即可
- 同一个买家跨会话应保持同一个 `agent_user_ref`，这样购物车、订单、议价记录才能累积
- 商品搜索、详情类工具通常不需要该参数

## 首次出现的用户

当某个 `(agent_id, agent_user_ref)` 首次出现时，Wantobuy 会自动为它创建一个匿名用户，并默认授予 `cart` / `order` 两个 scope。你不需要预先调接口注册用户。

## 买家授权（scope）

写操作要求买家对 Agent 的显式授权：

| scope | 覆盖的工具 |
|---|---|
| `cart` | `cart_add` / `cart_update` / `cart_clear` |
| `order` | `checkout` / `order_update` / `order_status` / `refund` |

如果买家未授权对应 scope，调用会返回 `permission_denied`，`fix_hint` 会提示你先引导买家完成授权。

## 收货地址

`checkout` 时通过 `receiver_snapshot` 传入一次性的收货信息（姓名、电话、地址），不需要预先在平台录入。同一买家的历史地址可由你自己的系统缓存。

## 隐私边界

- Wantobuy 只存 `(agent_id, agent_user_ref)` 的映射，不知道你的真实用户是谁
- 不要把手机号、邮箱、身份证号直接当 `agent_user_ref`
- 如必须关联真实身份，在你的系统侧做哈希，平台只拿到不可逆的内部 ID
