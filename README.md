> [!WARNING]
> **关于 GitHub Actions 定时任务（`schedule` / `cron`）60 天自动停用政策**
>
> 根据 GitHub 官方规则：在**公有仓库（Public）**中，若连续 **60 天**没有任何仓库活动（如代码提交 `commit` / `push` 等；仅靠 `cron` 自动运行工作流不计入活动），GitHub 将自动禁用该仓库的定时工作流（禁用前会发送邮件警告，之后静默停止）。此外，Fork 公有仓库后定时工作流默认关闭，需手动开启。
>
> 本仓库默认未开启自动 `commit` 保活步骤，避免无限期污染提交记录。为防止到期断签，可任选以下方式应对：
> 1. **定期续命**：每 60 天内提交一次任意改动，或在收到 GitHub 警告邮件后前往 **Actions -> Katabump Auto Renew** 手动点击续期/重新启用；
> 2. **改为私有仓库（推荐自用）**：在仓库 **Settings -> Danger Zone** 转为 **Private**，可避开公有库 60 天规则（GitHub Free 账号私有库每月有 2,000 分钟免费额度，足够每日运行）；
> 3. **自行增加保活提交**：参考上游在 `.github/workflows/renew.yml` 中配置 `contents: write` 并定期自动提交时间戳文件。

## 🚀 katabump 自动续期（GitHub Actions）

这是一个基于 GitHub Actions 的自动化脚本，用于定时登录自动续期[katabump](https://dashboard.katabump.com) 应用。

⚠️ 有cf盾,太垃圾的机房节点可能过不了，建议用稍微干净点的节点。

━━━━━━━━━━━━━━━━━━━━━

🔐 Secrets 配置说明

| Secret 名称         | 是否必填 | 说明                                              |
|---------------------|----------|---------------------------------------------------|
| USERS_JSON         | ❌ 可选  | 多账号 JSON（配置后优先于单账号，格式见下）        |
| KATABUMP_EMAIL     | ❌ 可选  | katabump 登录邮箱（未配置 USERS_JSON 时使用）      |
| KATABUMP_PASSWORD  | ❌ 可选  | katabump 登录密码（未配置 USERS_JSON 时使用）      |
| NODE_LINK          | ❌ 可选  | 代理分享链接（与 HTTP_PROXY 二选一）vless:// vmess:// tuic:// hysteria2:// anttls:// socks5:// |
| HTTP_PROXY         | ❌ 可选  | HTTP(S) 代理地址，如 http://127.0.0.1:7890（脚本优先读取）|
| TG_BOT_TOKEN       | ❌ 可选  | Telegram Bot Token（用于发送通知）                     |
| TG_CHAT_ID         | ❌ 可选  | Telegram Chat ID（接收通知的用户或群组 ID）              |

━━━━━━━━━━━━━━━━━━━━━━
### 多账号（USERS_JSON）

配置 `USERS_JSON` 可一次续期多个账号（脚本会为每个账号独立登录续期）：

```json
[{"username": "your_email@example.com", "password": "your_password"}, {"username": "another@example.com", "password": "pwd"}]
```

未配置 `USERS_JSON` 时，使用 `KATABUMP_EMAIL` + `KATABUMP_PASSWORD` 单账号。

### 代理格式（确认在v2rayN里使用正常的节点）

`NODE_LINK` 支持以下任意一种代理协议的完整分享链接（不配置则直连）：

- **VLESS**：`vless://uuid@server:port?security=reality&sni=...&type=ws&...`
- **VMess**：`vmess://base64encoded...`
- **Trojan**：`trojan://password@server:port?sni=...&type=ws&...`
- **tuic**：`tuic://uuid:password@server:port...`
- **anytls**：`anytls://uuid@server:port...`
- **hysteria2**：`hysteria2://base64@server:port...`
- **SOCKS5**：`socks5://user:pass@server:port` 或 `socks://user:pass@server:port`

`HTTP_PROXY` 支持直接的 HTTP(S) 代理地址（如 `http://user:pass@host:port`），配置后脚本优先读取它；
不配置时回退到 `NODE_LINK`（sing-box 方案）或直连。

### 注意事项
- 尽量添加一个干净的节点，以免过不了cf盾
- cron时间根据自己的服务到期时间的前一天来修改

━━━━━━━━━━━━━━━━━━━━━━
## 🙏 鸣谢

- 过盾与续期方案参考自 [eooce/katabump-renew](https://github.com/eooce/katabump-renew)，感谢原作者 [eooce](https://github.com/eooce) 的分享与维护。
