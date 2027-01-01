# vbox-Ai Agent2API 插件源

本仓库提供 Agent2API 的提供商插件目录，可直接作为自定义插件源添加。

## 插件列表

| 插件 | 版本 | 说明 |
|---|---|---|
| 明珠Ai | 0.2.8 | 邮箱注册与验证码重发、登录、活动签到、余额查询与对话（内容策略403自适应重试，DeepSeek按1M上下文声明） |
| Meoo 秒悟 | 0.2.2 | 网页登录默认打开携带推荐码的秒悟官方入口，无需填写或确认；可填“否”使用普通登录。邀请关系以平台认定为准。 |
| WorkBuddy 国内版 | 0.1.14 | 传输失败时区分 TLS、超时、连接中断、DNS 和代理错误，保留宿主结构化错误，不回显原始网络详情，不改变请求或重试行为。 |
| Trae | 0.1.16+fork.28 | Trae 国内版流式对话、模型目录、积分与每日签到 |
| Havos | 0.1.0 | Havos 账号登录、模型目录、积分余额与 OpenAI 兼容对话 |
| 书生·端砚 客户端通道 | 0.7.0 | 端砚双通道、网页/手机号/API Key 登录、模型与墨点额度 |

## 自定义源地址

直连：

```text
https://raw.githubusercontent.com/vbox-Ai/agent2api/main/catalog.json
```

代理（推荐国内使用）：

```text
https://gh-proxy.com/https://raw.githubusercontent.com/vbox-Ai/agent2api/main/catalog-gh-proxy.json
https://gh-proxy.org/https://raw.githubusercontent.com/vbox-Ai/agent2api/main/catalog-gh-proxy-org.json
https://ghproxy.net/https://raw.githubusercontent.com/vbox-Ai/agent2api/main/catalog-ghproxy-net.json
```

代理目录中的插件下载 URL 已同步改写为对应代理节点。

## Agent2API 添加方式

插件 → 更多操作 → 添加自定义插件源 → 粘贴目录 URL → 刷新后在插件源中安装所需插件。

同一插件 ID 只能保留一份；如果之前是本地安装，请先卸载旧版再从本源安装，安装记录才会标记为 custom_source。

## 排障文档

- [明珠Ai 全部账号提示「需要重新登录」：内容审核 403 误判的排查与修复](docs/mingzhu-content-filter-fix.md)
