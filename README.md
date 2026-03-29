<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:4158D0,100:43b5e0&height=180&section=header&text=Claude%20Channel%20Feishu&fontSize=42&fontColor=fff&animation=fadeIn&fontAlignY=36&desc=Feishu%20%E2%86%94%20Claude%20Code%20Bridge%20%E2%80%94%20WebSocket%20%C2%B7%20MCP%20Protocol&descSize=14&descAlignY=56&descAlign=50" alt="header"/>

# claude-channel-feishu

<p>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://claude.ai/code"><img src="https://img.shields.io/badge/Claude%20Code-v2.1.80+-CC785C?logo=anthropic&logoColor=white" alt="Claude Code"></a>
  <a href="https://open.feishu.cn/"><img src="https://img.shields.io/badge/Feishu%20%2F%20Lark-Bot%20API-00B0F0?logo=lark&logoColor=white" alt="Feishu"></a>
  <a href="https://modelcontextprotocol.io/"><img src="https://img.shields.io/badge/MCP-Channel%20Plugin-6C3082?logoColor=white" alt="MCP"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="Apache 2.0"></a>
</p>

**A [Claude Code](https://claude.ai/code) channel plugin that bridges Feishu (飞书/Lark) bot messages into your Claude Code session.**

WebSocket long-connection mode — no public IP, no reverse proxy needed.

**[English](#english)** · **[中文](#中文)**

</div>

---

## English

Built on the **Channels** protocol introduced in Claude Code v2.1.80.

### <img src="docs/icons/cpu.svg" width="18" height="18" /> Architecture

```
Feishu user sends message
        │
        ▼
Feishu server  ──(WebSocket long-connection push)──►  Local Channel Server
                                                              │ (MCP subprocess)
                                                              │ notifications/claude/channel
                                                              ▼
                                                       Claude Code session
                                                              │ reply tool
                                                              ▼
                                                 Channel Server → Feishu API
                                                              │
                                                              ▼
                                                  Message delivered to user
```

### <img src="docs/icons/check.svg" width="18" height="18" /> Prerequisites

| Requirement | Version / Notes |
|---|---|
| OS | macOS or Linux |
| Node.js | 18+ |
| Claude Code | v2.1.80+, requires a **claude.ai account** (API-key-only mode is not supported) |
| Feishu app | Self-built internal enterprise app on [Feishu Open Platform](https://open.feishu.cn/app) |

### <img src="docs/icons/rocket.svg" width="18" height="18" /> Quick Setup — 3 Steps

**Step 1 — Install**

```bash
git clone https://github.com/ya3924143/claude-channel-feishu.git
cd claude-channel-feishu
npm install
```

> **Note:** This project uses [tsx](https://github.com/privatenumber/tsx) as the TypeScript runtime. No separate build step is needed — TypeScript files are executed directly.

**Step 2 — Configure credentials**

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

> Find your App ID and App Secret in the Feishu Developer Console under **Credentials & Basic Info**.
> Credential priority: `environment variables` > `~/.claude/channels/feishu/.env`

**Step 3 — Launch**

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

### <img src="docs/icons/settings.svg" width="18" height="18" /> Feishu Developer Console Setup

1. Go to [Feishu Open Platform](https://open.feishu.cn/app) → select or create an app
2. **Enable Bot capability**: App features → Bot → Enable
3. **Add permissions** (Permission management):

   | Permission | Description |
   |---|---|
   | `im:message` | Read messages sent to the bot |
   | `im:message:send_as_bot` | Send messages as the bot |
   | `im:chat` | Access chat/group information |

4. **Enable event subscription**: Event subscription → **Use long-connection to receive events** (no server URL needed) → Add event: `im.message.receive_v1`
5. **Publish the app version** (enterprise self-built apps require admin approval)

> Tip: Run `/feishu:setup` inside Claude Code for an interactive walkthrough of this process.

### <img src="docs/icons/play.svg" width="18" height="18" /> Usage

| Scenario | How to use |
|---|---|
| **Direct message** | Find the bot in Feishu and send a text message |
| **Group chat** | Add the bot to a group, then @mention it |

Messages are pushed in real-time to your current Claude Code session. Claude replies automatically and the response is sent back via the bot.

### <img src="docs/icons/star.svg" width="18" height="18" /> Built-in Skills

| Command | Description |
|---|---|
| `/feishu:setup` | Interactive guide through Feishu Developer Console setup and credential configuration |
| `/feishu:status` | Check credentials, API connectivity, and dependency status |

### <img src="docs/icons/settings.svg" width="18" height="18" /> Lark CLI (Optional)

[Lark CLI](https://github.com/larksuite/cli) is an official command-line tool from Lark/Feishu that provides direct access to Feishu APIs (calendar, docs, sheets, IM, etc.) and Claude Code skills integration.

**Install:**

```bash
npm install -g @larksuite/cli
npx skills add larksuite/cli -y -g
```

**Configure & Authorize:**

```bash
lark-cli config init          # Configure app credentials
lark-cli auth login --recommend  # Authorize with recommended permissions
lark-cli auth status          # Verify authorization status
```

**Included Skills (19):**

| Category | Skills |
|---|---|
| Productivity | `lark-calendar`, `lark-task`, `lark-mail`, `lark-minutes` |
| Documents | `lark-doc`, `lark-sheets`, `lark-wiki`, `lark-whiteboard` |
| Storage | `lark-drive`, `lark-base` |
| Communication | `lark-im`, `lark-vc`, `lark-contact`, `lark-event` |
| Tools | `lark-openapi-explorer`, `lark-skill-maker`, `lark-shared` |
| Workflows | `lark-workflow-meeting-summary`, `lark-workflow-standup-report` |

> **Note:** Lark CLI is independent of this channel plugin. The channel plugin bridges Feishu messages into Claude Code sessions, while Lark CLI provides direct API access to Feishu services. They complement each other.

### <img src="docs/icons/folder.svg" width="18" height="18" /> Project Structure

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

### <img src="docs/icons/warning.svg" width="18" height="18" /> Limitations

- Text messages only — images, files, and voice messages are not supported
- Launched with `--dangerously-load-development-channels` (development-stage flag)
- No access control — any Feishu user who can message the bot will be forwarded to Claude Code

### Security

> **Never commit your App Secret to a git repository.**

- Store credentials in `~/.claude/channels/feishu/.env` (already in `.gitignore`)
- The Channels protocol carries prompt injection risk — only use in trusted environments

### License

Apache 2.0

---

## 中文

<div align="center">

将飞书（Feishu/Lark）机器人消息桥接到 Claude Code 会话的 Channel 插件。

WebSocket 长连接模式 — 无需公网 IP，无需内网穿透。

</div>

基于 Claude Code v2.1.80 引入的 **Channels** 协议构建。

### 工作原理

```
飞书用户发消息
      │
      ▼
飞书服务器  ──(WebSocket 长连接推送)──►  本地 Channel Server
                                              │ (MCP subprocess)
                                              │ notifications/claude/channel
                                              ▼
                                       Claude Code 会话
                                              │ reply 工具
                                              ▼
                                   Channel Server → 飞书 API
                                              │
                                              ▼
                                       消息发回给用户
```

### 前置要求

| 要求 | 版本 / 说明 |
|---|---|
| 操作系统 | macOS 或 Linux |
| Node.js | 18+ |
| Claude Code | v2.1.80+，需登录 **claude.ai 账号**（不支持纯 API Key 模式） |
| 飞书应用 | 在[飞书开放平台](https://open.feishu.cn/app)创建的企业自建应用 |

### 快速上手 — 三步完成

**第一步 — 安装**

```bash
git clone https://github.com/ya3924143/claude-channel-feishu.git
cd claude-channel-feishu
npm install
```

> **说明：** 本项目使用 [tsx](https://github.com/privatenumber/tsx) 作为 TypeScript 运行时，无需单独的构建步骤，TypeScript 文件可直接执行。

**第二步 — 配置凭据**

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

> App ID 和 App Secret 在飞书开发者控制台的**凭证与基础信息**页面获取。
> 凭据优先级：`环境变量` > `~/.claude/channels/feishu/.env`

**第三步 — 启动**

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

### 飞书开发者控制台配置

1. 进入[飞书开放平台](https://open.feishu.cn/app) → 选择或创建应用
2. **添加机器人能力**：应用功能 → 机器人 → 开启
3. **添加权限**（权限管理）：

   | 权限标识 | 说明 |
   |---|---|
   | `im:message` | 读取用户发给机器人的消息 |
   | `im:message:send_as_bot` | 以机器人身份发送消息 |
   | `im:chat` | 获取群组/单聊信息 |

4. **开启事件订阅**：事件订阅 → **使用长连接接收事件**（无需填写服务器地址）→ 添加事件：`im.message.receive_v1`
5. **发布应用版本**（企业自建应用需管理员审批）

> 提示：在 Claude Code 中运行 `/feishu:setup` 可获得交互式配置引导。

### 使用方式

| 场景 | 操作 |
|---|---|
| **私聊** | 在飞书找到机器人，直接发送文本消息 |
| **群聊** | 将机器人添加到群，发送时 @机器人 |

消息会实时推送到当前 Claude Code 会话，Claude 自动回复并通过机器人发回飞书。

### 内置 Skills

| 命令 | 说明 |
|---|---|
| `/feishu:setup` | 引导完成飞书开发者控制台配置和凭据设置 |
| `/feishu:status` | 检查凭据、API 连通性、依赖安装状态 |

### 飞书 CLI（可选）

[Lark CLI](https://github.com/larksuite/cli) 是飞书官方命令行工具，提供对飞书 API（日历、文档、表格、消息等）的直接访问和 Claude Code Skills 集成。

**安装：**

```bash
npm install -g @larksuite/cli
npx skills add larksuite/cli -y -g
```

**配置与授权：**

```bash
lark-cli config init          # 配置应用凭据
lark-cli auth login --recommend  # 授权登录（自动选择常用权限）
lark-cli auth status          # 查看授权状态
```

**包含 19 个 Skills：**

| 分类 | Skills |
|---|---|
| 效率工具 | `lark-calendar`、`lark-task`、`lark-mail`、`lark-minutes` |
| 文档协作 | `lark-doc`、`lark-sheets`、`lark-wiki`、`lark-whiteboard` |
| 存储管理 | `lark-drive`、`lark-base` |
| 通信协作 | `lark-im`、`lark-vc`、`lark-contact`、`lark-event` |
| 开发工具 | `lark-openapi-explorer`、`lark-skill-maker`、`lark-shared` |
| 工作流 | `lark-workflow-meeting-summary`、`lark-workflow-standup-report` |

> **说明：** Lark CLI 与本 Channel 插件相互独立。Channel 插件将飞书消息桥接到 Claude Code 会话，而 Lark CLI 提供对飞书服务的直接 API 访问，两者互补使用。

### 当前限制

- 仅支持**文本消息**（图片、文件、语音暂不支持）
- 使用 `--dangerously-load-development-channels` 启动（开发阶段标志）
- 无访问控制：所有能发消息给机器人的飞书用户都会被转发到 Claude Code

### 安全说明

> **切勿将 App Secret 提交到 Git 仓库。**

- 建议使用 `~/.claude/channels/feishu/.env` 存储凭据（已加入 `.gitignore`）
- Channels 协议存在 prompt injection 风险，只在受信任环境中使用

### 许可证

Apache 2.0

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:4158D0,100:43b5e0&height=100&section=footer" alt="footer"/>
