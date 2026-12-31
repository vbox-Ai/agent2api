# Meoo 秒悟网页登录 NEED_LOGIN 修复（0.2.0）

## 现象
桌面内嵌窗口完成 Meoo 网页登录后，添加账号仍提示：

```
登录失败：Meoo 网页登录状态已失效（NEED_LOGIN），请重新发起「Meoo 网页登录」
```

## 原因
1. 网页登录的 Cookie 自动捕获（`wasm.json` `webview_capture.cookie_names` + `weblogin.rs`）只保留 `oneday_sid`、`login_oneday_ticket` 两个 Cookie；Meoo 网页会话还依赖同站其他 Cookie，缺一个就会在 `POST /api/v1/cli/auth/approve` 返回 401 `NEED_LOGIN`。
2. `GET /api/v1/user/me` 未登录时返回 HTTP 200 `{"success":true,"data":null,"redirectUrl":...}`，旧代码未把 `data:null` 判为未登录，导致错误延后到 approve 步骤，只显示 NEED_LOGIN。

## 0.2.0 修复
- `wasm.json` 的 `webview_capture.cookie_names` 改为 `[]`：抓取 `oneday_sid` 之外的 meoo.com 全部同站 Cookie（仍用 `required_cookies` 判断登录完成）。
- `weblogin.rs` 回调不再按 `REQUIRED_COOKIES` 白名单删 Cookie，而是对 meoo.com 域内全部合法 Cookie 去重拼接后转发。
- `client::web_need_login` 把 `success:true && data:null` 判为未登录；`verify_web_cookie` 要求返回对象且 `user_id` 非空，否则立即报清晰的 NEED_LOGIN 错误。

## 制品
- zip：`meoo-agent2api-0.2.0-wasm32-unknown-unknown.zip` 261,899 B
- sha256：`42fe32e54e125a54e731f5657dd1901c5923d4e45f8919695a26602ad7e8613a`
- wasm sha256：`7d0543354b7f79005d53f7aad874bf8dda3a3fcaf869492d6807e0413f96da3f`
