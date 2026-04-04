# OPERATIONS

> 基于代码生成，最后更新：2026-04-04

部署、配置与运维指南。

---

## 凭据配置

服务启动时读取凭据，优先级从高到低：

1. 环境变量 `FEISHU_APP_ID` / `FEISHU_APP_SECRET`
2. `~/.claude/channels/feishu/.env` 文件

**推荐方式**——写入本地文件：

```bash
mkdir -p ~/.claude/channels/feishu
cat > ~/.claude/channels/feishu/.env <<EOF
FEISHU_APP_ID=<your-app-id>
FEISHU_APP_SECRET=<your-app-secret>
EOF
chmod 600 ~/.claude/channels/feishu/.env
```

App ID 和 App Secret 在**飞书开发者控制台 → 凭证与基础信息**页面获取。

> 切勿将凭据提交到 Git 仓库。`.env` 已加入 `.gitignore`。

---

## 飞书开发者控制台配置

进入 [https://open.feishu.cn/app](https://open.feishu.cn/app) 完成以下步骤：

### 1. 开启机器人能力

应用功能 → 机器人 → 开启

### 2. 添加权限

权限管理中添加以下三项：

| 权限标识 | 说明 |
|---|---|
| `im:message` | 读取用户发给机器人的消息 |
| `im:message:send_as_bot` | 以机器人身份发送消息 |
| `im:chat` | 获取群组/单聊信息 |

### 3. 配置事件订阅

事件订阅 → **使用长连接接收事件**（无需填写服务器地址）→ 添加事件：`im.message.receive_v1`

### 4. 发布应用版本

创建版本并提交发布（企业自建应用需管理员审批后生效）。

---

## 启动方式

**通过 Claude Code 启动（推荐）**

```bash
claude --dangerously-load-development-channels server:feishu
```

**独立运行（用于调试）**

```bash
npm start
# 或监听文件变化重启
npm run dev
```

---

## MCP 配置

`.mcp.json` 告知 Claude Code 如何启动本服务：

```json
{
  "mcpServers": {
    "feishu": {
      "command": "node",
      "args": ["--import", "tsx/esm", "server.ts"],
      "cwd": "${workspaceDir}"
    }
  }
}
```

无需构建步骤，`tsx` 直接运行 TypeScript 源文件。

---

## 使用方式

| 场景 | 操作 |
|---|---|
| **私聊** | 在飞书找到机器人，直接发送文本消息 |
| **群聊** | 将机器人添加到群，发送时 @机器人 |

消息实时推送到当前 Claude Code 会话，Claude 自动回复并通过机器人发回飞书。

---

## 安全注意事项

- 凭据只存于 `~/.claude/channels/feishu/.env`，权限设为 600
- Channels 协议存在 prompt injection 风险，仅在可信任环境中使用
- 无内置访问控制，建议在飞书侧通过应用可用范围限制可访问用户

---

## 常见问题排查

使用内置 Skill 快速诊断：

```
/feishu:status
```

该命令会检查凭据文件、API 连通性（调用飞书 token 接口验证）、依赖安装状态和 MCP 配置是否就绪。

若凭据有误或缺失，运行：

```
/feishu:setup
```

获取交互式配置引导。
