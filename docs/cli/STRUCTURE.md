# cli 文件结构

本目录包含 OpenClaw CLI 所有命令的完整参考文档，涵盖网关管理、代理控制、频道配置、插件管理、模型推理、安全审计、设备配对等方面的命令行接口说明。

## 文件列表

### acp.md
介绍 `openclaw acp` 命令，用于运行 ACP（Agent Client Protocol）桥接，将 IDE 集成与 OpenClaw 网关对接，通过 stdio 转发提示到网关。

### agent.md
介绍 `openclaw agent` 命令，用于通过网关运行单个代理回合（agent turn），支持 `--local` 嵌入模式和 `--agent <id>` 定向调用。

### agents.md
介绍 `openclaw agents` 命令，用于管理多个隔离代理（工作区、路由、认证），包括列出/添加/删除代理及绑定/解绑操作。

### approvals.md
介绍 `openclaw approvals` 命令（别名 `exec-approvals`），用于管理本地主机、网关主机或节点主机上的 exec 审批白名单。

### backup.md
介绍 `openclaw backup` 命令，用于创建本地备份归档，涵盖状态、配置、认证配置、频道/提供商凭据、会话和可选工作区。

### browser.md
介绍 `openclaw browser` 命令，用于管理浏览器控制面（生命周期、配置文件、标签页、截图、导航、输入、状态模拟和调试）。

### channels.md
介绍 `openclaw channels` 命令，用于管理聊天频道账户（WhatsApp/Telegram/Discord/Google Chat/Slack/Mattermost/Signal/iMessage/Matrix）及其运行时状态。

### clawbot.md
介绍 `openclaw clawbot` 命令，这是旧版别名命名空间，为向后兼容保留，提供迁移指导。

### completion.md
介绍 `openclaw completion` 命令，用于生成和安装 shell 自动补全脚本（支持 zsh/bash/fish/PowerShell）。

### config.md
介绍 `openclaw config` 命令，用于非交互式读写 `openclaw.json` 配置（get/set/unset/file/schema/validate），无子命令时启动配置向导。

### configure.md
介绍 `openclaw configure` 命令，交互式配置向导，用于设置凭据、设备、代理默认值和模型白名单。

### cron.md
介绍 `openclaw cron` 命令，用于管理网关定时任务（cron jobs），包括添加/删除/列出定时任务和调试执行日志。

### daemon.md
介绍 `openclaw daemon` 命令，这是网关服务管理的旧版别名，映射到 `openclaw gateway` 的服务控制命令。

### dashboard.md
介绍 `openclaw dashboard` 命令，用于使用当前认证打开控制面板 UI（Control UI）。

### devices.md
介绍 `openclaw devices` 命令，用于管理设备配对请求和设备令牌（轮换/撤销）。

### directory.md
介绍 `openclaw directory` 命令，用于查询支持目录功能的频道的联系人/对等方/群组/自身 ID。

### dns.md
介绍 `openclaw dns` 命令，用于广域发现（DNS-SD）的 DNS 辅助工具，基于 Tailscale + CoreDNS（当前聚焦 macOS + Homebrew）。

### docs.md
介绍 `openclaw docs` 命令，用于从终端搜索 OpenClaw 实时文档索引。

### doctor.md
介绍 `openclaw doctor` 命令，用于运行健康检查和引导修复（网关连接、认证问题排查）。

### flows.md
说明 `openclaw flows` 命令已迁移为 `openclaw tasks flow` 的子命令，提供重定向指引。

### gateway.md
介绍 `openclaw gateway` 命令，网关 CLI 的核心参考，用于运行、查询和发现网关（WebSocket 服务器），涵盖认证、绑定模式和 Bonjour/DNS-SD 发现。

### health.md
介绍 `openclaw health` 命令，用于通过 RPC 获取运行中网关的健康快照。

### hooks.md
介绍 `openclaw hooks` 命令，用于管理代理钩子（事件驱动自动化，如 `/new`、`/reset` 和网关启动钩子）。

### index.md
CLI 参考的总索引页面，列出所有 CLI 命令页面的链接和导航。

### infer.md
介绍 `openclaw infer` 命令，推理 CLI 的规范无头接口，暴露能力族（模型、图像、音频、TTS、视频、Web、嵌入），而非原始网关 RPC 名称。

### logs.md
介绍 `openclaw logs` 命令，用于通过 RPC 远程尾随网关文件日志（支持远程模式，无需 SSH）。

### mcp.md
介绍 `openclaw mcp` 命令，双功能：将 OpenClaw 作为 MCP 服务器运行（`serve`），以及管理 OpenClaw 保存的出站 MCP 服务器定义。

### memory.md
介绍 `openclaw memory` 命令，用于管理语义记忆索引和搜索，支持状态查看、索引、搜索、提升短期记忆到 MEMORY.md。

### message.md
介绍 `openclaw message` 命令，单一出站命令用于发送消息和频道操作（支持 Discord/Google Chat/iMessage/Matrix/Mattermost/Teams/Signal/Slack/Telegram/WhatsApp）。

### models.md
介绍 `openclaw models` 命令，用于模型发现、扫描和配置（默认模型、回退、认证配置、提供商状态）。

### node.md
介绍 `openclaw node` 命令，用于运行无头节点主机（headless node host），连接网关 WebSocket 并暴露 `system.run`/`system.which` 能力。

### nodes.md
介绍 `openclaw nodes` 命令，用于管理已配对节点（设备），包括状态查看、配对审批、命令调用、摄像头/画布/屏幕操作。

### onboard.md
介绍 `openclaw onboard` 命令，交互式引导设置（网关、工作区、认证、频道和技能）。

### pairing.md
介绍 `openclaw pairing` 命令，用于审批或查看 DM 配对请求（适用于支持配对的频道）。

### plugins.md
介绍 `openclaw plugins` 命令，用于管理网关插件/扩展，包括安装、卸载、启用/禁用、市场搜索和调试加载失败。

### qr.md
介绍 `openclaw qr` 命令，用于生成移动端配对二维码和设置码。

### reset.md
介绍 `openclaw reset` 命令，用于重置本地配置/状态（保留 CLI 安装），支持干运行预览。

### sandbox.md
介绍 `openclaw sandbox` 命令，用于管理沙箱运行时和检查沙箱策略（Docker/SSH/OpenShell 后端），用于隔离代理执行。

### secrets.md
介绍 `openclaw secrets` 命令，用于管理 SecretRefs：重新解析引用、审计明文残留、交互式配置计划和执行清理。

### security.md
介绍 `openclaw security` 命令，用于运行快速安全审计并可选应用修复建议（权限、默认值收紧）。

### sessions.md
介绍 `openclaw sessions` 命令，用于列出已存储的对话会话和查看近期活动。

### setup.md
介绍 `openclaw setup` 命令，用于初始化 `~/.openclaw/openclaw.json` 配置和代理工作区（首次运行设置）。

### skills.md
介绍 `openclaw skills` 命令，用于检查本地技能、从 ClawHub 搜索/安装/更新技能，以及调试缺失的二进制/环境/配置。

### status.md
介绍 `openclaw status` 命令，用于频道健康诊断和会话使用快照，支持深度探测和可粘贴的完整状态输出。

### system.md
介绍 `openclaw system` 命令，系统级辅助工具：入队系统事件、控制心跳、查看在线状态。

### tui.md
介绍 `openclaw tui` 命令，用于打开连接到网关的终端 UI（TUI），支持远程连接和脚本化参数传递。

### uninstall.md
介绍 `openclaw uninstall` 命令，用于卸载网关服务和本地数据（CLI 保留），支持干运行和分范围卸载。

### update.md
介绍 `openclaw update` 命令，用于安全更新 OpenClaw 并切换 stable/beta/dev 更新通道。

### voicecall.md
介绍 `openclaw voicecall` 命令，语音通话插件提供的命令界面（call/continue/status/tail/expose），仅在该插件安装后可用。

### webhooks.md
介绍 `openclaw webhooks` 命令，Webhook 辅助工具和集成（包括 Gmail Pub/Sub 事件接入）。

### wiki.md
介绍 `openclaw wiki` 命令，用于检查和维护 memory-wiki 知识库（状态、搜索、编译、lint、应用、桥接和 Obsidian 辅助）。
