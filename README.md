# claude-channel-feishu

**English** | [中文](#中文)

A [Claude Code](https://claude.ai/code) channel plugin that bridges Feishu (飞书/Lark) bot messages into your Claude Code session — using Feishu's **WebSocket long-connection mode**, so no public IP or reverse proxy is needed.

Built on the **Channels** protocol introduced in Claude Code v2.1.80.

---

## How It Works

```
Feishu user sends message
        │
        ▼
Feishu server (WebSocket push)
        │
        ▼
Local Channel Server (MCP subprocess)
        │  notifications/claude/channel
        ▼
Claude Code session
        │  reply tool
        ▼
Channel Server → Feishu API → message delivered
```

---

## Requirements

- macOS / Linux
- Node.js 18+
- Claude Code v2.1.80+ (requires a claude.ai account; API-key-only mode is not supported)
- A Feishu self-built app (internal enterprise app)

---

## Feishu Developer Console Setup

1. Go to [Feishu Open Platform](https://open.feishu.cn/app) → select or create an app

2. **Enable Bot capability**
   - App features → Bot → Enable

3. **Add permissions** (Permission management → add the following)

   | Permission | Description |
   |---|---|
   | `im:message` | Read messages sent to the bot |
   | `im:message:send_as_bot` | Send messages as the bot |
   | `im:chat` | Access chat/group information |

4. **Enable event subscription**
   - Event subscription → **Use long-connection to receive events** (no server URL needed)
   - Add event: `im.message.receive_v1`

5. **Publish the app version** (enterprise self-built apps require admin approval)

---

## Installation

```bash
git clone https://github.com/ya3924143/claude-channel-feishu.git
cd claude-channel-feishu
npm install
```

> **Note:** This project uses [tsx](https://github.com/privatenumber/tsx) as the TypeScript runtime. No separate build step is needed — TypeScript files are executed directly.

---

## Configure Credentials

Credential priority: `environment variables` > `~/.claude/channels/feishu/.env`

**Recommended**: save to a local `.env` file

```bash
mkdir -p ~/.claude/channels/feishu
cat > ~/.claude/channels/feishu/.env <<EOF
FEISHU_APP_ID=cli_xxxxxxxxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
EOF
chmod 600 ~/.claude/channels/feishu/.env
```

Your App ID and App Secret can be found in the Feishu Developer Console under **Credentials & Basic Info**.

---

## Launch

From the project directory:

```bash
claude --dangerously-load-development-channels server:feishu
```

On success, Claude Code shows:
```
Listening for channel messages from: server:feishu
```

To run the server independently (useful for testing):

```bash
npm start
```

---

## Usage

| Scenario | How to use |
|---|---|
| **Direct message** | Find the bot in Feishu and send a text message |
| **Group chat** | Add the bot to a group, then @mention it |

Messages are pushed in real-time to your current Claude Code session. Claude replies automatically and the response is sent back via the bot.

---

## Skills

Two built-in skills are available once the plugin is loaded:

| Command | Description |
|---|---|
| `/feishu:setup` | Interactive guide through Feishu Developer Console setup and credential configuration |
| `/feishu:status` | Check credentials, API connectivity, and dependency status |

---

## Project Structure

```
claude-channel-feishu/
├── server.ts                    # MCP Channel Server (main entry)
├── package.json
├── .mcp.json                    # MCP config (tells Claude Code how to start this server)
├── .claude-plugin/
│   └── plugin.json              # Plugin metadata
├── skills/
│   ├── setup/
│   │   └── SKILL.md             # /feishu:setup skill
│   └── status/
│       └── SKILL.md             # /feishu:status skill
└── README.md
```

---

## Limitations

- Text messages only (images, files, and voice messages are not supported)
- Launched with `--dangerously-load-development-channels` (development-stage flag)
- No access control — any Feishu user who can message the bot will be forwarded to Claude Code

---

## Security

- **Never commit your App Secret** to a git repository
- Store credentials in `~/.claude/channels/feishu/.env` (already in `.gitignore`)
- The Channels protocol carries prompt injection risk — only use in trusted environments

---

## License

Apache 2.0

---

---

# 中文

**[English](#claude-channel-feishu)** | 中文

将飞书（Feishu/Lark）机器人消息桥接到 Claude Code 会话的 Channel 插件，使用飞书 **WebSocket 长连接模式**，无需公网 IP 或内网穿透。

基于 Claude Code v2.1.80 引入的 **Channels** 协议构建。

---

## 工作原理

```
飞书用户发消息
     │
     ▼
飞书服务器（WebSocket 推送）
     │
     ▼
本地 Channel Server（MCP subprocess）
     │  notifications/claude/channel
     ▼
Claude Code 会话
     │  reply 工具
     ▼
Channel Server → 飞书 API → 发回消息给用户
```

---

## 前置要求

- macOS / Linux
- Node.js 18+
- Claude Code v2.1.80+（需登录 claude.ai 账号，不支持纯 API Key 模式）
- 飞书开放平台自建应用（企业内部应用）

---

## 飞书开发者控制台配置

1. 进入 [飞书开放平台](https://open.feishu.cn/app) → 选择或创建应用

2. **添加机器人能力**
   - 应用功能 → 机器人 → 开启

3. **添加权限**（权限管理 → 添加以下权限）

   | 权限标识 | 说明 |
   |---|---|
   | `im:message` | 读取用户发给机器人的消息 |
   | `im:message:send_as_bot` | 以机器人身份发送消息 |
   | `im:chat` | 获取群组/单聊信息 |

4. **开启事件订阅**
   - 事件订阅 → **使用长连接接收事件**（无需填写服务器地址）
   - 添加事件：`im.message.receive_v1`

5. **发布应用版本**（企业自建应用需管理员审批）

---

## 安装

```bash
git clone https://github.com/ya3924143/claude-channel-feishu.git
cd claude-channel-feishu
npm install
```

> **说明：** 本项目使用 [tsx](https://github.com/privatenumber/tsx) 作为 TypeScript 运行时，无需单独的构建步骤，TypeScript 文件可直接执行。

---

## 配置凭据

凭据优先级：`环境变量` > `~/.claude/channels/feishu/.env`

**推荐方式**：保存到本地 `.env` 文件

```bash
mkdir -p ~/.claude/channels/feishu
cat > ~/.claude/channels/feishu/.env <<EOF
FEISHU_APP_ID=cli_xxxxxxxxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
EOF
chmod 600 ~/.claude/channels/feishu/.env
```

App ID 和 App Secret 在飞书开发者控制台的**凭证与基础信息**页面获取。

---

## 启动

在项目目录下执行：

```bash
claude --dangerously-load-development-channels server:feishu
```

启动成功后，Claude Code 会显示：
```
Listening for channel messages from: server:feishu
```

如需单独运行服务器（例如测试用）：

```bash
npm start
```

---

## 使用方式

| 场景 | 操作 |
|---|---|
| **私聊** | 在飞书找到机器人，直接发送文本消息 |
| **群聊** | 将机器人添加到群，发送时 @机器人 |

消息会实时推送到当前 Claude Code 会话，Claude 自动回复并通过机器人发回飞书。

---

## 可用 Skills

插件加载后，以下技能即可使用：

| 命令 | 说明 |
|---|---|
| `/feishu:setup` | 引导完成飞书开发者控制台配置和凭据设置 |
| `/feishu:status` | 检查凭据、API 连通性、依赖安装状态 |

---

## 当前限制

- 仅支持**文本消息**（图片、文件、语音暂不支持）
- 使用 `--dangerously-load-development-channels` 启动（开发阶段标志）
- 无访问控制：所有能发消息给机器人的飞书用户都会被转发到 Claude Code

---

## 安全说明

- **切勿将 App Secret 提交到 Git 仓库**
- 建议使用 `~/.claude/channels/feishu/.env` 存储凭据（已加入 `.gitignore`）
- Channels 协议存在 prompt injection 风险，只在受信任环境中使用

---

## 许可证

Apache 2.0
