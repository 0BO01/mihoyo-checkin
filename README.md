# 米游社每日签到（GitHub Actions）

- 每天 UTC 23:30（北京时间 07:30）自动签到
- 多账号：Secrets 里配置 `COOKIE_JSON_B64`、`COOKIE_JSON_B64_2` … 最多 5 个
- 看板：GitHub Pages `docs/index.html`
- 记录：`history.json`（昵称、UID 已脱敏）

## Cookie 从哪来
在手机上用米游社 App 扫码登录后，把 `cookie.json` 做 base64：
```bash
base64 -w0 cookie.json
```
格式：
```bash
{
  "cookies": {
    "cookie_token": "填你抓包获取的cookie_token值",
    "ltoken": "填你抓包获取的ltoken值",
    "account_id": "你的米游社数字UID",
    "ltuid": "你的米游社数字UID",
    "ltuid_v2": "你的数字UID",
    "account_id_v2": "你的数字UID",
    "ltoken_v2": "你的v2版本ltoken（如果有的话）",
    "cookie_token_v2": "你的v2版本cookie_token（如果有的话）"
  },
  "user": {
    "aid": "你的米游社数字UID"
  },
  "device": "随便填一串英文字母和数字，比如 abcdef123456"
}
```
把结果存进仓库 Secret `COOKIE_JSON_B64`（第二个账号用 `_2`）。

## 手动触发
Actions → mihoyo-checkin → Run workflow
