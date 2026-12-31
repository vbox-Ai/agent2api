# vbox-Ai Agent2API 插件源

本仓库提供 Agent2API 的提供商插件目录，可直接作为自定义插件源添加。

## 插件列表

| 插件 | 版本 | 说明 |
|---|---|---|
| 明珠Ai | 0.2.1 | 邮箱密码登录/注册、邀请码轮换、活动签到、活动 Token 余额与对话（0.2.1 增加 403 内容审核自动兜底：词表未覆盖的新词触发时自动全汉字插零宽重发） |
| Meoo 秒悟 | 0.2.0 | 网页登录/API Key/凭据导入、会话续接、模型目录、积分用量、每日签到（0.2.0 修复网页登录只转发两个 Cookie 导致登录后仍报 NEED_LOGIN） |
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
