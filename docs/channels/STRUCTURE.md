# channels 文件结构

本目录包含关于 OpenClaw 支持的所有聊天渠道（Chat Channels）的文档，涵盖各消息平台的接入配置、功能特性、路由规则、群组行为、配对机制和故障排除。

## 文件列表

### bluebubbles.md
介绍通过 BlueBubbles macOS 服务器接入 iMessage 的配置方法，支持 REST 收发消息、打字提示、回应反应、配对和高级操作，是推荐的 iMessage 集成方案。

### broadcast-groups.md
实验性功能，介绍广播组（Broadcast Groups）如何在 WhatsApp 上将同一条消息同时分发给多个代理处理，实现专业化代理团队协作。

### channel-routing.md
介绍渠道路由规则，说明 OpenClaw 如何将回复确定性路由回消息来源渠道，包括多账户设置、默认账户选择和路由配置。

### discord.md
Discord Bot API 的支持状态、功能特性和配置指南，支持 DM 和 Guild 频道，通过 Discord Gateway 连接。

### feishu.md
飞书（Lark）机器人的接入配置，使用 WebSocket 事件订阅接收消息，无需暴露公共 Webhook URL，为捆绑插件。

### googlechat.md
Google Chat API 的接入配置，通过 HTTP Webhook 支持 DM 和 Space 消息，包括 Google Cloud 项目和 Service Account 的创建步骤。

### group-messages.md
WhatsApp 群组消息处理的行为和配置说明，包括激活模式（mention/always）、群组策略、每群独立会话、上下文注入和发送者识别。

### groups.md
跨平台群聊行为统一说明，涵盖 Discord、iMessage、Matrix、Microsoft Teams、Signal、Slack、Telegram、WhatsApp、Zalo 的群组消息处理规则和 mention 触发机制。

### imessage.md
传统 iMessage 集成（imsg CLI）的配置说明，通过 JSON-RPC over stdio 通信，已被标记为 legacy，新部署建议使用 BlueBubbles。

### index.md
聊天渠道总览页面，列出 OpenClaw 支持的所有消息平台及各平台的功能支持概况（文本、媒体、回应等）。

### irc.md
IRC 插件的设置、访问控制和故障排除指南，支持频道和私信功能。

### line.md
LINE Messaging API 插件的配置和使用说明，支持私信、群聊、媒体、位置、Flex 消息、模板消息和快捷回复。

### location.md
渠道位置解析功能，说明 OpenClaw 如何将 Telegram、WhatsApp、Matrix 等平台分享的位置信息标准化为可读文本和结构化字段。

### matrix.md
Matrix 渠道的设置和配置指南，使用 matrix-js-sdk，支持 DM、房间、线程、媒体、回应、投票、位置和端到端加密（E2EE）。

### mattermost.md
Mattermost 机器人的接入配置，通过 Bot Token 和 WebSocket 事件连接，支持频道、群组和 DM。

### msteams.md
Microsoft Teams 机器人的支持状态和配置指南，支持文本和 DM 附件，群组文件发送需要 SharePoint Site ID 和 Graph 权限。

### nextcloud-talk.md
Nextcloud Talk 的接入配置，通过 Webhook Bot 连接，支持私信、房间、回应和 Markdown 消息。

### nostr.md
Nostr 去中心化协议渠道配置，通过 NIP-04 加密消息接收和响应 DM，为可选捆绑插件（默认禁用）。

### pairing.md
配对（Pairing）机制总览，包括 DM 配对（控制谁可以向机器人发消息）和节点配对（控制哪些设备可以加入 Gateway 网络）两种模式。

### qa-channel.md
合成 Slack 类渠道插件，用于确定性 QA 测试场景，不是生产渠道，仅在自动化测试中使用。

### qqbot.md
QQ 机器人接入配置，通过 QQ Bot API WebSocket Gateway 连接，支持 C2C 私聊、群组 @消息和频道消息。

### signal.md
Signal 渠道配置，通过 signal-cli 的 HTTP JSON-RPC + SSE 接入，包括注册流程和号码模型说明。

### slack.md
Slack 应用接入配置，支持 Socket Mode 和 HTTP Request URL 两种模式，适用于 DM 和频道消息。

### synology-chat.md
Synology Chat Webhook 渠道的接入配置，通过出站/入站 Webhook 收发消息，支持私信功能。

### telegram.md
Telegram Bot API 的支持状态和配置指南，使用 grammY 框架，默认长轮询模式，可选 Webhook 模式。

### tlon.md
Tlon/Urbit 去中心化消息平台的接入配置，支持 DM、群组 mention、线程回复、富文本和图片上传。

### troubleshooting.md
渠道级故障排除指南，提供按渠道分类的故障特征和修复方案，包括命令排查步骤和诊断流程。

### twitch.md
Twitch 聊天机器人接入配置，通过 IRC 连接以 Twitch 用户身份收发频道消息。

### whatsapp.md
WhatsApp 渠道的支持状态和运维指南，通过 WhatsApp Web（Baileys）连接，Gateway 管理关联会话。

### zalo.md
Zalo Bot API 的接入配置（实验性），支持 DM 功能，为捆绑插件。

### zalouser.md
Zalo 个人账户接入配置（实验性、非官方），通过原生 zca-js QR 登录，存在账号封禁风险。
