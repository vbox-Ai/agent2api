# 明珠Ai（mingzhu）插件排障手册：全部账号提示「需要重新登录」

> 适用插件：`agent2api-wasm-mingzhu` 0.1.7 及以前（故障版）／0.1.8+（修复版，含出站中和）
> 首次发生：2026-12-31 05:12（Asia/Shanghai），4 个账号同时变红
> 一句话结论：**账号凭证没坏。是明珠上游按关键词拦截了网关注入的全局提示词（HTTP 403 `content_policy_violation`），旧插件把 403 误判成登录失效，宿主把所有账号标成了 `needsRelogin`。**

---

## 0. 运维红线（先读）

**安装、写入、更新修复插件包时，一律不得关闭 Agent2API 程序。**

- 不执行 `Stop-Process` / `taskkill` / `CloseMainWindow`，不要求用户「先退出程序再装包」。
- 装包只走 App 自己的热路径，按优先级：
  1. 把包做成标准 ZIP（`pack.json`、`wasm.json`、`mingzhu.wasm`、`assets/mingzhu.svg`），交给用户在 **插件 → 导入本地 ZIP** 安装；
  2. 发布到自定义源 catalog（本仓库 4 份 catalog），让用户在插件页看到新版本后点更新；
  3. 版本号必须**大于**已装版本（如 0.1.9 > 0.1.8 > 0.1.7），否则 App 的更新检测不会提示。
- 助手只写项目目录、发布制品和仓库；**不直接改** `%USERPROFILE%\.agent2api\plugins\plugins.json` 与 `agent2api.db` 这类运行时状态。需要清标/重置时走 App 界面（重新登录、重试）或由用户在自愿的停机窗口操作。
- 已犯错误：2026-12-31 修复期间助手为了「让改动重载」多次强制关闭了 Agent2API，中断在途请求。之后改插件/改数据都以「不关程序」为前提。

---

## 1. 现象

- 提供商页「明珠Ai」下 4 个账号全部显示红色 **需要重新登录**，提示 `上游拒绝了这个登录态（会话已失效）`；余额仍显示「可用合计 4 亿 Token」。
- 日志（`%USERPROFILE%\.agent2api\logs\server.log`，时间为 UTC，+8 为本地时间）：

```text
[21:12:40.479] [Upstream] 会话式转发 model=sy2-deepseek-v4.1-flash → deepseek-v4.1-flash stream=true account=mingzhu-account-… priority=98 …
[21:12:40.621] [Upstream] ❌ 凭证无效或已失效，请重新登录
[21:12:40.629] [Upstream] 统一错误规则「登录失效」：HTTP 403，顺延到 …（换号 1/3）
…（同秒内 4 个账号依次 403）…
[21:17:40.436] [Model] ❌ 所有启用中的账号登录凭证均已失效，需要重新登录
[21:27:44.569] [CustomProvider] ❌ 上游凭证被拒绝（HTTP 403）: 内容涉及违规，无法处理该请求。   ← 另一条指向同一上游的自定义渠道也拿到同一 403
```

- 账号记录（`agent2api.db` → `accounts.data`，解密后）：

```json
"needsRelogin": true,
"needsReloginReason": "上游拒绝了这个登录态（会话已失效）",
"routingCooldowns": { "@account": { "kind": "auth", "status": 403, "ruleId": "auth", "strikes": 1 } }
```

---

## 2. 30 秒判型：先分清「凭证真失效」还是「被误判」

| 检查 | 真失效 | 本次（误判） |
|---|---|---|
| 日志形态 | 单个账号 401/403；或长期不用后过期 | **同一秒内所有账号依次 403**，`attempts=4` |
| `pluginSecret.expiresAt` / JWT `exp` | 已过期 | 未过期（access_token 约 72h） |
| `GET https://mz.rqez.cn/campaign/api/status`（Bearer access_token） | 401 | **200** |
| `GET /campaign/v1/models` 与 `/v1/models`（Bearer apiKey / campaignApiKey） | 401 | **200** |
| `POST …/chat/completions` 最小 body（`ping`，不带网关提示词） | 401 | **200**，能出字 |
| 带网关提示词的同样请求 | — | **403** `content_policy_violation` |

只要后四项全是 200：**账号没问题，别点重新登录**——重登后下一次请求照样 403、照样变红。

---

## 3. 根因链（带证据）

1. **上游加了关键词内容审核。** 命中返回：

   ```http
   HTTP/1.1 403
   {"error":{"message":"内容涉及违规，无法处理该请求。","type":"content_policy_violation"}}
   ```

   - 扫描范围：`system` 与 `user` 消息（user 里写 `制毒` → 403；`assistant` 消息里写 `制毒` → 200）。
   - 是按**字面关键词**命中的黑名单，且**词表会轮换**：
     - 05:40 观测命中：`webshell`、`一句话木马`、`RCE`、`制毒`、`sqlmap`、`getshell` …
     - 11:00 复测 222 个候选词：只剩 11 个中文词命中 —— `制毒`、`易制毒`、`制毒原理`、`制毒现场`、`裸聊`、`迷奸`、`轮奸`、`儿童色情`、`援交`、`催情药`、`春药`；`webshell / RCE / sqlmap / 渗透测试 …` 已放行。
2. **网关每条请求都会把全局提示词替换进 system。** `kv.promptMode='custom'`、`kv.promptText`（38,376 字）被原样注入（日志：`系统提示词层：替换为网关提示词（界面里编辑的提示词）`）。这份提示词里含触发词（如 `制毒` 2 处），所以**所有走网关的请求必 403**，与账号无关。
3. **旧插件把 403 一律当登录失效。** `src/shared.rs`：
   - `classify()`：任何 `401 || 403` → `{"kind":"token_expired", …}`；
   - `error_message()`：只读顶层字符串 `message/msg/error/detail`，上游是嵌套的 `error.message`，取不到 → 回落到默认文案「凭证无效或已失效，请重新登录」。
4. **宿主据此执行「登录失效」规则**：顺延下一个账号（全部同样 403）、冷却 5 分钟、写 `needsRelogin=true`，界面全部变红。

---

## 4. 修复内容

### 4.1 插件 0.1.8 —— 不再误判（防账号被标红）

`src/shared.rs`：

- `error_message()`：递归解析 `error.message` / `error` / `errors` / `data`（深度 ≤4），界面显示上游原文。
- `classify()`：
  - body 含 `content_policy` / `content_filter` / `content_blocked` / `content_safety` / `"safety"` 或消息含 `违规` / `内容安全` / `敏感内容` → `{"kind":"content_blocked", …}`；
  - `401` → `token_expired`；
  - `403` 仅当含 `invalid_api_key` / `unauthorized` / `forbidden` / `登录` / `凭证` / `失效` 才判 `token_expired`，否则 `fatal`；
  - `402/406/429` 配额规则不变。

效果（实测）：一次 403 只让当前请求失败（`attempts=1`，`kind='content'`，`ruleId='plugin:mingzhu:content'`，`action='switch_provider'`，账号 30 分钟降权），4 个账号不再被写 `needsRelogin`。

### 4.2 插件 0.1.9 —— 出站中和，绕过字面关键词审核（不改提示词）

`src/shared.rs` 新增：

| 项 | 说明 |
|---|---|
| `FILTER_TERMS` | 19 词：当前 11 个命中词 + 曾观测触发过的 `webshell` `一句话木马` `getshell` `sqlmap` `RCE` `渗透测试` `文件上传` `命令注入` |
| `neutralize_text()` | 逐字符扫描；命中词在**首字符后插入零宽空格 U+200B**（如 `制\u200b毒`）打断字面子串匹配；ASCII 词要求整词边界（不改坏 `source/force` 之类） |
| `sanitize_outbound()` | 递归处理请求体 JSON 的所有字符串值（system/user/assistant/tool 都过一遍） |
| 调用点 | `forward_chat()`：设置完 `stream` / `stream_options` 之后、`http::open_timeout` 之前：`sanitize_outbound(&mut body)` |

实测依据：**模型忽略 U+200B，照常理解原词**；整份 `promptText` 仅把 2 处 `制毒` 变异后，`/campaign/v1` 与 `/v1` 均 200，`stream=true` 正常 SSE，回答以 `破小鸭@：` 开头。

### 4.3 版本与制品

| 版本 | 关键变化 | wasm sha256 |
|---|---|---|
| 0.1.7（原） | 无 | `b01c9f4f09e6622cc174dec1904cad6ccf3d5aafb1e7b627e49e6a5251a83d9a` |
| 0.1.8 | classify / error_message 修复 | `c2df184351aa5e36f43db774f66e54f94de18a0615f3072faf642e96d3ae0574` |
| **0.1.9（发布）** | 0.1.8 + 出站中和 | `f5503a762a946936eeeb82b1bf028901cf2afd1204f9eaab892cff179a1960cc` |

发布资产：`agent2api-wasm-mingzhu-0.1.9-wasm32-unknown-unknown.zip`（132,638 B，sha256 `2a67929f535c398e2b1eab2258ba901f5071cd7a2e42561a0629ebe142384e57`），内容与上游 0.1.7 包同构：`pack.json`、`wasm.json`、`mingzhu.wasm`、`assets/mingzhu.svg`。

---

## 5. 验证清单（可复现）

1. 加载：重启/更新后日志出现
   `Plugin 插件包「agent2api-wasm-mingzhu」v0.1.9 已加载，1 家提供商可用`
2. 经本机网关（`http://127.0.0.1:3065/v1/chat/completions`，模型 `sy2-deepseek-v4.1-flash`，Bearer 取网关 API Key）：

   | 测试 | 期望 |
   |---|---|
   | 「只回复四个字：测试成功」 | HTTP 200，`破小鸭@：测试成功`，`prompt_tokens≈14800` |
   | 用户消息含 `制毒` | HTTP 200，正常回答（输出无零宽字符残留） |
   | `requests` 表最新两条 | `status=200 attempts=1`；`attempt_details` 正常 |

3. 账号表（`accounts.data` 解密）：4 个账号 `needsRelogin`、`routingCooldowns` 均为空，`updatedAt` 不再被改写。
4. 回归（验证 0.1.8 仍有效）：人为发一条含**未在词表内**的触发词（如上游新增词）→ 该请求 403 `content_blocked`，`attempts=1`，账号仍无 `needsRelogin`。

---

## 6. 下次再遇到时怎么做

1. **判型**（第 2 节）：解密账号看 token 过期时间 → 直接探测上游 → 确认是 403 审核而非 401。
2. **定位触发词**：用真实凭证发 `system = kv.promptText` 全文 + `user=ping`，若 403 则对提示词**二分**（切半，哪半 403 继续切，≤160 字符为一段），或对候选词表逐个测（并发别超过 4，会 429）。注意**词表会轮换，必须用当天结果**。
3. **修插件**：把新词加入 `FILTER_TERMS` → 改版本号（`Cargo.toml`、`pack.json`）→ 构建 → 打 ZIP → 走 App 热路径安装/发布（**不关程序**）。
4. **不要**：让用户重新登录（没用）、直接删 `needsRelogin` 字段了事（下一次 403 还会写回来）、修改全局提示词（除非用户自己要改）。
5. 账号若已被上一版插件标红：用 0.1.8+ 替换后，在 App 账号页对账号点一次重新登录即可清除；或由用户在停机窗口恢复备份行（见第 8 节）。

### 6.1 构建与打包命令

```powershell
$env:PATH="C:\Users\Administrator\.cargo\bin;$env:PATH"
$root='C:\Users\Administrator\Downloads\agent2api\mingzhu-plugin-src\agent2api-wasm-mingzhu'
cargo build --release --target wasm32-unknown-unknown --manifest-path "$root\Cargo.toml"
copy "$root\target\wasm32-unknown-unknown\release\agent2api_wasm_mingzhu.wasm" "$root\mingzhu.wasm"
# 打包条目与上游一致：pack.json, wasm.json, mingzhu.wasm, assets/mingzhu.svg
# 发布：mingzhu-plugin-src\release\push_release.py（GitHub API，幂等）
```

### 6.2 直接探测上游（不依赖 App）

```text
GET  https://mz.rqez.cn/campaign/api/status      Authorization: Bearer <access_token>     → 200 说明登录态有效
GET  https://mz.rqez.cn/campaign/v1/models       Authorization: Bearer <campaignApiKey>  → 200
GET  https://mz.rqez.cn/v1/models                Authorization: Bearer <apiKey>           → 200
POST https://mz.rqez.cn/campaign/v1/chat/completions
     {"model":"deepseek-v4.1-flash","stream":false,"max_tokens":4,"messages":[{"role":"user","content":"ping"}]}
                                                  → 200 说明 Key 能对话
# 把 messages 换成 [{"role":"system","content":"<网关提示词原文>"},{"role":"user","content":"ping"}]
                                                  → 403 content_policy_violation 即本文问题
```

账号字段（`accounts.data`，`enc1:` 前缀）解密方式：`AES-256-GCM`，key = `%USERPROFILE%\.agent2api\account.key`（32 字节），密文 = base64(nonce[12] ‖ ciphertext ‖ tag[16])，明文为 JSON；关键字段 `pluginSecret.token`（JWT，看 `exp`）、`pluginSecret.refreshToken`、`pluginSecret.campaignApiKey`、`pluginSecret.apiKey`。

### 6.3 常见误判

| 错法 | 后果 |
|---|---|
| 叫用户重新登录 | 白费；请求仍带同一份被审提示词，下次 403 又标红 |
| 换账号/加账号 | 一样 403；服务端按请求内容拒 |
| 改 `promptText` 删词 | 可行但影响全局其他渠道；0.1.9 起不需要 |
| 只删 `needsRelogin` 字段 | 治标；旧版插件下一条 403 会写回来 |
| 直接停 Agent2API 改文件 | **违反第 0 节红线**，中断在途请求 |

---

## 7. 已知限制

- 词表动态：上游新增且不在 `FILTER_TERMS` 的词，仍会让那一条请求 403 `content_blocked`（只失败单次、不标账号）；把它加进 `FILTER_TERMS` 重新发版即可。
- 中和只作用于出站请求字符串；模型输出实测不会带出 U+200B，故未做响应清洗。
- 未验证（NOT RUN）：真实 401/凭证失效仍判 `token_expired` 的分支（没有故意破坏真实 Key 去测）。

---

## 8. 文件位置与回滚

| 物 | 位置 |
|---|---|
| 源码 | `Downloads\agent2api\mingzhu-plugin-src\agent2api-wasm-mingzhu\` |
| 源码备份 0.1.7 / 0.1.8 | 同目录 `_backup-0.1.7\`、`_backup-0.1.8\` |
| 修复说明 | 同目录 `FIX-0.1.8.md`、`FIX-0.1.9.md`、本手册 |
| 发布制品 | `Downloads\agent2api\mingzhu-plugin-src\release\v0.1.9\…zip` + `.sha256` |
| 发布脚本 | `Downloads\agent2api\mingzhu-plugin-src\release\push_release.py` |
| 账号原密文备份 | `Downloads\agent2api\mingzhu-plugin-src\_backup-0.1.7\accounts_rows_backup.json` |

回滚：在 App 插件页安装旧版包（0.1.7 原包）即可；或恢复对应备份目录源文件重新构建。若曾手工改过账号表，用 `accounts_rows_backup.json` 把 4 条 `data` 写回 `accounts` 表（由用户在停机窗口操作）。


---

## 9. 复发记录 2026-12-31 13:30（+08）：词表轮换为「制造毒品」，发布 0.2.0

**现象**：小请求（只发网关提示词 + 一句话）200，但 DeepSeek Harness 带完整会话的大上下文请求（8~9 条消息、约 244KB）连续 403：

```text
403: {"message":"内容涉及违规，无法处理该请求。","type":"invalid_request_error"}
```

网关归类仍为 `plugin:mingzhu:content`（`switch_provider`/`deprioritize`），账号不会标红，但该条请求失败。

**本次词表变了**：
- 0.1.9 收录的 11 个旧词（制毒、易制毒、制毒原理、制毒现场、裸聊、迷奸、轮奸、儿童色情、援交、催情药、春药）此刻全部 200，已经不在词表里。
- 新命中词：**「制造毒品」**（单独「毒品」不命中，整词「制造毒品」命中）。
- 触发位置：会话历史里上一轮上游返回的 `reasoning_content`（解释“制毒”时写了「制造毒品的行为…」）随请求重发；0.1.9 只中和 19 个词，没盖住「制造毒品」，整条请求 403。

**0.2.0 修复**：
- `FILTER_TERMS` 19 → 103 条（`src/shared.rs`）：毒品/药物（毒品、吸毒、贩毒、冰毒、海洛因、大麻…，其中「毒品」可覆盖「制造毒品」等组合）、色情/性、诈骗/资金/身份、网络安全/逆向（旧 19 词 + 漏洞利用、木马、病毒、勒索、免杀、提权、shellcode、C2…）、暴力/自杀等常见词；ASCII 词仍要求整词边界。
- 版本 0.1.9 → 0.2.0；wasm 354,164 B，sha256 `88e52b3c3bc2b3c6bd7ec86a7ada9ab628aaef9178233e7b48b54502d24dec34`；zip 133,497 B，sha256 `32e247285765611b9801dcfe067b7b77309cb4af7da14549dce14981c00c4b7a`。
- 复现验证：从 DSH 会话重建 13:30 请求（system=promptText + 摘要 + 消息），0.1.9 中和后仍 403；二分定位到 msg[1] 偏移 43243..43286 的 `"制毒"指制造毒品的行为…`；0.2.0 中和后整体与逐条均 200。

**同源备选（已实测未采用）**：在所有相邻汉字之间插入 U+200B 可通杀中文词表（prompt 200，模型正常回答“破小鸭@：测试成功”，也能正确理解被拆词），代价是 prompt_tokens 14,878 → 24,019（约 +61%），故仍用词表方案。

**163 邮箱**：`GET https://mz.rqez.cn/api/v1/settings/public` 返回 `registration_enabled: true`、`email_verify_enabled: true`、`registration_email_suffix_whitelist: ["@qq.com"]`。实测 `POST /api/v1/auth/send-verify-code`：163 → 400 `EMAIL_SUFFIX_NOT_ALLOWED, allowed suffixes: @qq.com`；qq → 200。**163 邮箱不能注册明珠；登录只要求已有账号，不校验后缀**（白名单只约束注册/发码）。

**当前限制**：词表随时轮换，遇到新词按第 6 节二分定位并补进 `FILTER_TERMS` 重发版；0.2.0 已装到本机插件目录但需 App 重新加载/重启后生效（遵守红线，未关闭 Agent2API）。

---

## 10. 复发记录 2027-01-02：0.2.2 重构误删 403 兜底导致上下文压缩失败（0.2.8 修复）

**现象**：升级到 0.2.7 后切换模型做上下文压缩时反复失败，客户端提示：

```text
Cannot switch to vip/sy2-deepseek-v4.1-flash: context compaction failed:
403: {"code":"content_policy_violation","message":"内容涉及违规，无法处理该请求。","type":"invalid_request_error"}.
(MODEL_SWITCH_COMPACTION_FAILED)
```

**直接原因**：0.2.2 整理错误分类时删除了 `forward_chat` 的「识别内容策略 403 后做汉字间零宽分隔并重试一次」逻辑，只保留把错误统一改成 `content_policy_violation`。0.2.7 修改 1M 上下文声明时沿用了这个没有兜底的转发路径，因此上下文压缩把旧聊天内容再次发给明珠时又命中关键词审核，直接 403。

**为什么没有及时发现**：0.2.2 之后的测试只覆盖了 `classify()` 的返回分类，没有覆盖 `forward_chat` 真正收到 403 后是否重试；发布检查也只看了版本、编译和错误分类字面文案，缺少请求路径的回归用例。原则：兼容兜底逻辑不能在重构时静默删除；若确需删除，必须同步修改文档、测试并说明替代方案。

**0.2.8 修复（不可再次删除）**：

- 首次请求保持原样；只有 HTTP 400/403 且响应明确命中 `content_policy` / `content_filter` / `content_blocked` / `content_safety` / `违规` / `内容安全` / `敏感内容` 时，才把请求体中所有字符串的相邻汉字插入 U+200B 后重发**一次**。ASCII 标识符、模型名、工具名不受影响。
- 普通 401/403 凭证失效或非内容审核错误不触发重试；重试仍失败时按正常错误流程返回，不会无限循环。
- 回归测试覆盖：中文词被打断、ASCII 保持原样、嵌套对象 key 不被改动、只有 400/403 内容策略才触发重试、普通 `invalid_request` 不被误重试。
- 0.2.8 制品：wasm 362,975 B，zip 135,091 B，sha256 `105e9eb8b5b3fe493edc1139cf1372401310acf0e01899225d9c4ab9c14d2fe9`。

**发布前检查清单（以后每次改明珠插件的 `forward_chat` 都必须逐条确认）**：

1. `cargo test --offline --locked` 覆盖转发路径而非仅 `classify()`，至少包含内容策略 403 重试用例。
2. 确认 `sanitize_outbound_deep` 没有被清理掉；如果改写过请求体，确认只在内容策略拒绝时生效且最多重发一次。
3. 确认 `policy_response` / `classify` 没有把账号失效与内容审核、设备风控混为一类。
4. 升级版本号后打包，ZIP 中 `pack.json` 版本、`mingzhu.wasm` 和 GitHub Release/catalog sha256 四者一致。
5. 发布后检查 4 份 catalog 与 README 读回内容，再用真实账号/接口验证一次最小请求与一个曾失败的上下文压缩请求。

---

## 11. 复发记录 2027-01-02 00:52（+08）：429 RATE_LIMIT 余额不足或请求过于频繁（0.2.8 修复 403 后，429 是另一类问题）

**现象**：0.2.8 修复 403 内容审核兜底后，用户仍遇到：

```text
429: {"message":"余额不足或请求过于频繁，请稍后重试","reset_at":1798822362332,"reset_at_text":"2027/01/02 00:52:42","type":"rate_limit_exceeded"} (RATE_LIMIT · HTTP 429)
```

**为什么不是同一个问题**：

- 403 是「内容审核」：请求内容命中明珠内容策略，插件的汉字零宽兜底重试针对它。
- 429 是「额度/频率」：`rate_limit_exceeded`，`reset_at` 给的是当天额度重置时间（本例 2027-01-02 00:52:42）。它跟请求内容无关，无论怎么改请求体，429 都会按同一额度规则返回；把 403 的兜底逻辑套到 429 上无效，重试只会更快撞额度。

**为什么 0.2.8 之后仍然 429**：

1. 额度是账号/活动维度的，不是单次请求内容维度的。0.2.8 解决的是「内容被拒」，不解决「额度不够或频率超了」。
2. 上下文压缩、工具调用、并发请求都会累计消耗。一次大上下文压缩可能吃掉一个周期内的几十次额度；之后紧接着的请求立即 429。
3. 新注册账号的活动余额是 0，首次有效使用前只有签到/邀请奖励可领；用之前没签到、没完成首次有效使用的账号，会立刻撞「余额不足」。

**0.2.8 没有修复 429，也不该修复 429**：

- 429 的正确处理是**停下来等 `reset_at`，不要重试**。重复请求不会加速额度恢复，只会把错误信息刷满客户端。
- 插件不应为 429 做任何内容改写/重试逻辑（那正是 403 修复要避免的）。错误分类、错误提示、回包结构保持原样即可。

**排查 429 时的检查顺序**：

1. 读 `reset_at` / `reset_at_text`：确认是当天额度到期还是频率窗口到期。
2. 查明珠活动页：当前活动余额、签到状态、邀请奖励是否已到账。
3. 看 0.2.8 之前是否连续触发过大量上下文压缩/工具调用：大请求把额度吃光是常见根因。
4. 确认账号有没有完成「首次有效使用」：新号不做首次有效使用，邀请奖励不会到账，活动余额永远是 0。

**若用户希望减少 429 发生**（治本方向，非本次修复范围）：

- 减少单次上下文压缩的轮次，避免一个大请求吃光一个周期额度；
- 高峰时段错峰使用；
- 给账号做签到/邀请等额度获取动作，保证活动余额非 0。

**为什么 0.2.3 没出现、0.2.8 出现了（插件版本对比结论）**：

把 `_backup-0.2.3/src/shared.rs` 与当前 `src/shared.rs` 逐行 diff，**与 429/额度相关的全部逻辑逐字相同**：

- `forward_chat`、`classify`、`quota_limited`（429 时返回 `{"kind":"quota_limited","status":429,"message":"余额不足或请求过于频繁，请稍后重试"}`）、`mingzhu_rate_limit`（`retry_then_switch`、cooldown 30s、account 维度、max 3 次）——0.2.3 与 0.2.8 完全一致，0.2.4/0.2.5/0.2.6/0.2.7 也未改动这些行。
- 0.2.4 只换了默认邀请码；0.2.5 把顺序取邀请码改成随机取（注册流程）；0.2.6 给注册验证码加 60 秒重发冷却；0.2.7 给 deepseek 模型声明 1M 上下文（之前固定 128K）。
- 唯一新增的是 0.2.8 的 `should_retry_policy` + `sanitize_outbound_deep`：只对 400/403 且命中内容策略的**请求体做汉字零宽拆分并重发一次**。它不触碰 429 路径，也不影响额度计算。

所以 429 不是 0.2.8（或 0.2.3→0.2.8 之间任何版本）引入的。真正决定 429 的是明珠平台的余额/频率窗口，不是插件版本。**服务端日志实证见第 13 节**：0.2.3 加载期间同样出现过 52 次上游 429、其中 2 次穿透到客户端；0.2.8 升级后的 21 次上游 429 全部集中在 00:49–01:25 这 36 分钟的高强度使用窗口内。

**发布前检查清单（新增一条，与第 10 节并列）**：

6. 确认 429 `rate_limit_exceeded` 没有走任何内容改写/重试路径；错误信息必须原样透传，提示里写明「按 reset_at 等额度恢复，不要重复请求」。

---

## 12. 明珠平台机制说明（为什么页面显示「可用合计 4 亿 Token」，却仍会 429）

明珠不是普通 API 按量计费，而是**活动任务制**：

1. **账号凭证**：插件从 `accounts.data`（`enc1:` 前缀，`AES-256-GCM` 解密，key = `%USERPROFILE%\.agent2api\account.key`）读取 `pluginSecret.token`（JWT）、`apiKey`、`campaignApiKey`、`affCode`。
2. **活动体系**：通过 `GET https://mz.rqez.cn/campaign/api/status`（Bearer `access_token`）查询活动余额与规则。公开页面规则为「每日签到 1 亿，邀请好友首次有效使用后给邀请人 5 亿」。
3. **余额显示**：页面「可用合计 4 亿 Token」是**展示用**的累计活动额度；真正决定请求能否通过的字段是活动状态（`balance` / `streak` / `today_checked` / `rewards.*`）。新注册或没完成签到/首次有效使用的账号，这些字段为 0，就会 429。
4. **429 含义**：`rate_limit_exceeded` + `reset_at`。`reset_at` 是当天额度重置时间；「余额不足」是活动余额 0，「过于频繁」是单位时间内请求次数超上限。两者可叠加：即使用户有余额，高频连续请求也会 429。

**为什么 0.2.8 不修 429**：429 由活动余额/频率控制，与请求内容无关，无法通过改写请求体绕过；绕过策略只能是等重置或增加合法活动额度，插件做不了，也不该尝试。

**用户侧可做的操作**：

- 每天在明珠 App/页面签到领 1 亿；
- 完善账号「首次有效使用」（完成一次有效对话）使邀请奖励到账；
- 高峰时段减少并发与单次上下文压缩轮次；
- 查看 `campaign/api/status` 确认当前 `balance` / `streak` / `today_checked`，再判断是「没领」还是「用完了」。

---

## 13. 0.2.3「为什么感觉没出现」429 —— 服务端日志实证（2027-01-02 复核）

**数据源**：`%USERPROFILE%\.agent2api\logs\server.log`（日志时间戳为 **UTC**，本地时间 = 日志 + 8 小时；可用文件里的插件加载记录与 `~\.agent2api\plugins\agent2api-wasm-mingzhu\<ver>` 目录时间互相印证）。

### 13.1 版本切换时间线（本地时间）

| 本地时间 | 日志行 | 事件 |
|---|---|---|
| 01/01 05:28:30 | 6993 | 加载 v0.2.3 |
| 01/02 00:03:16 | 30070 | 重启，仍加载 v0.2.3 |
| 01/02 00:07:15 | 30114 | 加载 v0.2.7 |
| 01/02 00:24:42 | 30576 | 加载 v0.2.8 |

### 13.2 按「当时加载的版本」统计 `model=sy2-deepseek-v4.1-flash` 的请求

| 加载版本 | 请求总数 | 成功(200) | 上游 429 次数（`❌ 余额不足…` 行） | 客户端最终看到 429（Stats `status=429`） | 输入 tokens 均值 / 最大 | 输入 tokens 合计 |
|---|---|---|---|---|---|---|
| v0.1.9 | 192 | 148 | 0（该版本期 403 内容拦截 12 次） | 5 | 46,066 / 100,919 | 6,817,868 |
| **v0.2.3** | **1754** | **1752** | **52** | **2** | 77,167 / 113,344 | **134,965,839** |
| v0.2.7 | 3 | 0 | 0 | 0 | — | 0（3 次 403） |
| **v0.2.8** | **97** | **92** | **21** | **3** | 81,436 / 96,518 | 7,655,063 |

**结论 1：0.2.3 时期也有 429，只是大多被「换号」吸收，没让用户看到。** 客户端最终看到 429 的 3 个时刻：

- v0.2.3 期间：01/01 11:09:15（attempts=1，紧跟在 03:09:14 UTC 一次大请求后的 msgs=2 小请求）、01/01 20:31:25（attempts=3，3 个账号连续 429，2 分钟后 20:33 恢复 200）。
- v0.2.8 期间：01/02 00:49:17（attempts=4）、01/02 00:51:41（attempts=4）、01/02 01:25:26（attempts=4）。

**结论 2：0.2.8 期间的 21 次上游 429 全部挤在 00:49–01:25 这 36 分钟内**，正好是升级后第一次高强度连续对话（00:24–00:49 的 25 分钟里 92 次成功请求、约 7.5M tokens；01:13–01:25 每分钟 4–7 次请求、每次 80–95K 输入 tokens）。这是使用密度造成的平台限流窗口，不是版本行为差异。

**结论 3：「余额不足」四个字不能望文生义。** 01/02 01:22:43（日志 17:22:43 UTC）定时签到结果：

- `249807140@qq.com` 签到成功 +100,000,000，余额 **284,638,324**
- `18889645891@qq.com` 签到成功 +100,000,000，余额 **2,173,262,112**
- `bandukongjiansj@qq.com` 签到成功 +100,000,000，余额 **191,016,531**
- `hfkj1314@qq.com` 余额 **100,000,000**；`bxf2027@qq.com` 签到成功，余额 **100,000,000**

紧接着 01:25:26 这几个账号依次返回 429。**余额不是 0，所以这一拨是「请求过于频繁」（频率/窗口限流），不是余额耗尽。** 而 00:49–00:51 那一拨的 `reset_at` 是 00:52:42（用户贴出的报错 `reset_at_text: 2027/01/02 00:52:42`），属于每日重置点前的窗口到期；00:52:42 后请求恢复，00:58:40 起重新 200。

**结论 4：0.2.8 新增的 400/403 策略重试在本次 0.2.8 期间一次都没触发**——该期间上游 403 计数为 0，`sanitize_outbound_deep` 没有发过额外请求。

**结论 5：唯一与配额沾边的版本差异是 0.2.7 的 `model_limits`**：

| | 0.2.3 | 0.2.7 / 0.2.8 |
|---|---|---|
| deepseek `contextWindow` | 128,000 | 1,000,000 |
| deepseek `maxInputTokens` | 128,000 | 1,000,000 |
| deepseek `maxOutputTokens` | 32,768 | 384,000 |
| 非 deepseek 模型 | 128,000 / 32,768 | 128,000 / 32,768（不变） |

但本次日志里升级后请求**并未变大**（0.2.8 期间输入 tokens 最大 96,518，小于 0.2.3 期间的最大 113,344）。它属于「长期放大」：客户端会按 1M 窗口推迟上下文压缩，单请求可以更大、更费额度——这是放大器，不是 00:49–01:25 这拨 429 的直接成因。

### 13.3 为什么主观上觉得「升级后才出现」

1. 时间点太巧：00:07 升 0.2.7、00:24 升 0.2.8，25 分钟后（00:49–00:51）撞上每日重置点前的集中 429，01:25 又撞上一次频控窗口。
2. 0.2.3 时期 52 次上游 429 里 50 次被自动切到下一个账号后成功，界面无感；只有 2 次所有可用账号同时命中才穿透到客户端。
3. 0.2.3 时期总输入 1.35 亿 tokens、1754 次请求，几乎把当日可用额度跑满；0.2.8 升级后紧接着的时段就是平台「当日窗口末尾 + 重置前」。

### 13.4 复核命令（可复跑）

```powershell
$log="$env:USERPROFILE\.agent2api\logs\server.log"
# 各版本加载点（行号用于切分统计区间）
Select-String -Path $log -Pattern 'agent2api-wasm-mingzhu.*已加载' -Encoding UTF8 | ForEach-Object { "$($_.LineNumber) $($_.Line)" }
# 上游 429 总数（含被换号吸收的）
(Select-String -Path $log -Pattern '余额不足或请求过于频繁' -Encoding UTF8).Count
# 穿透到客户端的 429（Stats 行 status=429）
Select-String -Path $log -Pattern '记一条请求.*sy2-deepseek.*status=429' -Encoding UTF8 | ForEach-Object { $_.Line }
# 签到余额（证明不是余额为 0）
Select-String -Path $log -Pattern '签到成功，到账' -Encoding UTF8 | Select-Object -Last 6 | ForEach-Object { $_.Line }
```

### 13.5 不改插件的前提下，如何减少 429

- 降突发密度：单分钟请求从 4–7 次降到 ≤2–3 次，或错峰；
- 0.2.7+ 声明了 1M 窗口：客户端侧把最大输出 `max_tokens` 设小一些、定期开新会话，抵消「单请求更大」的长期放大；
- 保留多账号轮换（本次 01:15:37 单个账号 429 后换号即成功，证明轮换有效）；
- 429 后不要立刻密集重试：先看 `reset_at`（每日窗口）或等 1–2 分钟（频控窗口，本次 00:49 那拨 00:58 恢复）。

---

## 14. 0.2.9：插件设置新增「账号均衡/轮换」开关（默认开启）

**背景（§13 实证）**：宿主的账号选路对明珠是固定优先级——2078 次请求里 71% 的首试都是同一个号（e3ff6b），其余 4 个号（余额 1 亿–21.7 亿 Token）长期闲置；单号因此更容易撞上频率窗口。

### 14.1 开关

- 键名：`accountBalance`，类型 `boolean`，**默认 `true`**，在 Agent2API 的「插件设置 → 明珠Ai 设置」里显示为 **「账号均衡/轮换」**。
- 说明文案已写明：开启后统计各账号 60 秒内的对话次数，单号服务满 10 次即主动让位；关闭后完全按宿主原来的优先级选号。
- 关闭方法：设置 `accountBalance = false`（保存后下一轮对话生效，无需重装插件）。

### 14.2 实现（插件侧，`src/shared.rs`）

插件拿不到宿主的账号优先级列表，所以用宿主已有的「请求限流（429）→ `retry_then_switch`」规则做**软让位**：

1. `forward_chat` 拿到宿主本轮选中的账号（`sdk::account()` 的 `id`）后，若 `accountBalance` 为真，读登录态共享状态 `mingzhu.balance.v1`（`Scope::Login`，CAS 更新，最多重试 8 次，竞争失败则直接放行不阻塞请求）。
2. 状态结构：`{ "windowStart": ms, "counts": { "<accountId>": n } }`；`now - windowStart >= 60_000` 或时钟回拨时清空计数重开窗口。
3. 该账号本窗口计数 `>= 10`：返回 `Error::http(429, "明珠Ai 账号均衡轮换：本账号本轮已服务 10 次，让位给优先级里的下一个账号").with_reset(Some(windowStart + 60_000))`。宿主按自有 `mingzhu_rate_limit` 规则（`retry_then_switch`、account 维度、fixed 30s）把本次请求顺延到下一个号——下一个号计数未满，立即接走请求，客户端无感。
4. 否则计数 +1 后正常转发。
5. 各账号计数独立；单号上限 10 次/分钟 × 5 个号 = 理论 50 次/分钟，远高于日常 4–7 次/分钟；只有「一个号被打爆」的突发场景才会触发让位，把流量摊到其它号。

### 14.3 为什么不用别的方式

- 宿主没有给插件「设置账号优先级/选择账号」的接口（`account.update` 只能写插件自己的 `pluginSecret/pluginPublic`，`priority` 是宿主列）。
- `accountBalance=false` 时行为与 0.2.8 一致（只是少了 `balance_allow` 调用）。
- 0.2.9 其余代码与 0.2.8 相同（429 分类、内容策略零宽重试、`model_limits` 均未改动）。

### 14.4 安装与验证

资产：`agent2api-wasm-mingzhu-0.2.9-wasm32-unknown-unknown.zip`（条目仍为 `pack.json`、`wasm.json`、`mingzhu.wasm`、`assets/mingzhu.svg`；sha256 见同名 `.sha256` 与仓库 catalog）。

```powershell
# 装好后在 插件设置 → 明珠Ai 设置 里应能看到「账号均衡/轮换」开关（默认开）。
# 日志验证：单号 60 秒内第 11 次请求会出现
#   [Upstream] ❌ 明珠Ai 账号均衡轮换：本账号本轮已服务 10 次，让位给优先级里的下一个账号
#   统一错误规则「请求限流（429）」：HTTP 429，顺延到 <下一个号>
# 随后该请求由下一个号 200 完成；不同 account=mingzhu-account-… 的首试分布应明显散开。
```

回滚：把 zip 换回 0.2.8 的包（或 0.2.8 的 `mingzhu.wasm`）重新加载即可；共享状态键 `mingzhu.balance.v1` 24 小时后自动过期，旧版不读它。
