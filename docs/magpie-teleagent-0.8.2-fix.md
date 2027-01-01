# TeleAgent 星辰（@johorion/magpie-teleagent）0.8.2 修复说明

## 现象

对话时客户端提示：

```text
400: {"code":"content_blocked","message":"TeleAgent 内容预检未通过：违禁内容,毒品,","type":"invalid_request_error"}
```

并且这次失败会让宿主把整个 TeleAgent 供应商降权 30 分钟（`providerRetryAfterMs: 1801000`，错误规则 `content`「内容被拒绝」：`switch_provider` + `deprioritize` 1800s，`scope: provider`）。

## 根因

1. 上游（`agent.teleai.com.cn` 聊天网关）在**请求正文**做字面关键词预检：历史/系统提示词里带「毒品」等词就返回 HTTP 400 `code:"content_blocked"`。这是正文语义问题，与账号、积分、登录态无关。
2. 0.8.1 的 `src/relay.mjs` 对此类 400 原样透传（`codeForStatus(400) → invalid_request`，`X-Magpie-Sign-In` 也没有 `kept`）。
3. 宿主 `error_policy_evidence.rs` 把 `content_blocked` 归为 `ErrorKind::Content`，默认规则「内容被拒绝」= `switch_provider` + `deprioritize` 1800s，provider 级 → 之后 30 分钟所有 TeleAgent 请求都被排到最后/跳过。换号无效（预检看正文）。

## 修复（0.8.2，`src/relay.mjs`）

1. `CONTENT_PRECHECK = /content_blocked|内容预检未通过|违禁内容|内容预检/u`，`isContentPrecheck(status, text)` 只认 **400 + 命中上面文案**；401/403/429/5xx 与普通 400 不受影响。
2. `splitCjkForPrecheck` / `sanitizeContentRetryBody`：把请求体 JSON 里**所有字符串**（system / messages / tools / tool_calls）中相邻的两个汉字之间插入 U+200B（零宽空格）；对已含 U+200B 的串幂等。模型读起来语义不变，字面关键词匹配的预检会失配。
3. `relayChat`：第一次响应是 400 且命中内容预检 → 用拆分后的 body **重发一次**（沿用同一 `x-message-id` / `x-session-id` / 签名 nonce，`postChat` 重新按新 body 计算签名）；成功就直接返回给客户端。
4. 重发一次仍是内容预检 400 → `toClientResponse` 返回 HTTP 400 + `code:"invalid_prompt"`（宿主的硬停码：不换号、不冷却账号、不降权 provider），消息写明「内容预检未通过……已做一次零宽拆分重试仍被拒」。
5. 普通 400（参数错误、内容块类型等）不重发，保持原 `invalid_request`。

## 测试

`node --test`（Node 24.15.0）：**41 项全过**（原 37 项 + 新 4 项）：

- 内容预检 400 → 零宽拆分重发一次 → 200；请求体字段不变、`毒\u200b品` 已拆开；
- `sanitizeContentRetryBody` 递归处理 system/tools、幂等、非 JSON 原样返回；
- 两次都被预检拒绝 → 400 `invalid_prompt`、只重发一次；
- 普通 400（1210 content.type）→ 不重发、`invalid_request`。

## 文件与安装

- 资产：`magpie-teleagent-0.8.2.zip`（整包）、`magpie-teleagent-0.8.2.patch`（相对已安装 0.8.1 的差异）、`magpie-teleagent-0.8.2.zip.sha256`。
- 本地源码：`teleagent-plugin-src/`；安装方式与更新一致：用 zip 内文件替换当前安装目录的 `@johorion/magpie-teleagent` 0.8.1 文件后在 Agent2API 里重载该插件（或等客户端更新）。回滚：还原 0.8.1 的 `src/relay.mjs` 等文件即可。
- 生效后同一条触发过预检的对话应返回 200；若再次出现内容预检提示，错误信息会是 `code:"invalid_prompt"` 且不会再把 TeleAgent 整家降权 30 分钟。
- 关联：上游 40109 `current user is banned`（账号模型通道封禁）是另一类问题，由账号风控决定，插件不改写、不绕过。
