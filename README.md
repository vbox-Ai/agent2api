# 明珠Ai Agent2API 提供商源

本仓库提供「明珠Ai」（https://mz.rqez.cn）的 Agent2API 提供商插件与自定义插件源。

## 自定义源地址

```text
https://raw.githubusercontent.com/vbox-Ai/agent2api/main/catalog.json
```

GitHub 访问受阻时可用：

```text
https://ghfast.top/https://raw.githubusercontent.com/vbox-Ai/agent2api/main/catalog.json
```

Agent2API → 插件 → 更多操作 → 添加自定义插件源，粘贴上面的地址。

## 插件

- 插件 ID：`agent2api-wasm-mingzhu`
- 提供商：`mingzhu`（明珠Ai）
- 版本：`0.1.6`
- 登录：邮箱密码登录、邮箱验证码注册（自动邀请码）、API Key / access_token 导入
- 活动账户：自动绑定「十亿启航」活动 Key，每日签到领取 Token
- 对话：优先 `/campaign/v1/chat/completions`，回退 `/v1/chat/completions`

Release 资产：

```text
agent2api-wasm-mingzhu-0.1.6-wasm32-unknown-unknown.zip
SHA-256: 05e8c493671d3c6343f7adaded6efc42b55b997eb0fc08e95e427a3e590c1034
```


## 备用代理源

```text
https://raw.githubusercontent.com/vbox-Ai/agent2api/main/catalog-gh-proxy.json
https://raw.githubusercontent.com/vbox-Ai/agent2api/main/catalog-gh-proxy-org.json
https://raw.githubusercontent.com/vbox-Ai/agent2api/main/catalog-ghproxy-net.json
```

上面的 `catalog-gh-proxy*.json` 已把插件下载 URL 一并指向对应代理节点。
