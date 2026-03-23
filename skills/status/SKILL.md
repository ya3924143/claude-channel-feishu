# /feishu:status

Check the current status of the Feishu channel connection.

## What this skill does

Inspect the local environment and report:
1. Whether credentials are configured
2. Whether the Feishu API is reachable (call `auth.v3.tenantAccessToken.internalCreate` to validate)
3. Bot info (name, app ID)
4. Next suggested action

## Steps to follow

### Check credential file

Read `~/.claude/channels/feishu/.env`. If missing, report:
> ❌ No credentials found. Run `/feishu:setup` to configure.

If found, show:
> ✅ Credentials found: App ID = `cli_xxxxxxxx...` (masked)

### Validate credentials via Feishu API

Run a lightweight curl to verify the App ID + Secret are valid:

```bash
curl -s -X POST https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal \
  -H 'Content-Type: application/json' \
  -d "{\"app_id\":\"$FEISHU_APP_ID\",\"app_secret\":\"$FEISHU_APP_SECRET\"}"
```

- If `code == 0`: credentials are valid. Show `expire` time.
- If `code != 0`: show the error message and suggest re-running `/feishu:setup`.

### Report channel server status

Check whether the MCP config is in place:
- Check if `.mcp.json` exists in the project directory (wherever this plugin was cloned).
- Check if `node_modules` exists in the same directory (dependencies installed).

### Print summary table

```
飞书 Channel 状态
─────────────────────────────────
凭据文件      ✅ / ❌
API 连通性    ✅ / ❌  (app_id: cli_xxxx...)
依赖已安装    ✅ / ❌
MCP 配置      ✅ / ❌
─────────────────────────────────
启动命令:
  cd ~/claude-channel-feishu
  claude --dangerously-load-development-channels server:feishu
```

## Notes

- This skill only reads state; it never mutates credentials or config.
- If all checks pass, remind the user to send a test message from Feishu.
