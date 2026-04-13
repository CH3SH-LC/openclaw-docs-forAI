# web 文件结构

本目录包含 OpenClaw Web 界面相关文档，描述网关提供的浏览器控制台、仪表板、终端 UI 和网页聊天功能。

## 文件列表

### index.md
Web 界面总览，介绍网关如何通过 Vite + Lit 提供 Control UI，以及绑定模式和安全性说明。

### control-ui.md
Control UI（浏览器控制台）详细文档，描述基于 Vite + Lit 的单页应用，用于从浏览器操作网关，支持聊天、节点管理和配置编辑。默认地址 `http://<host>:18789/`。

### dashboard.md
Dashboard（仪表板）文档，说明网关仪表板的访问方式和认证配置，可自定义 `gateway.controlUi.basePath`。

### tui.md
TUI（终端 UI）完整使用指南，包含快速启动步骤、功能列表、命令和快捷键参考。

### webchat.md
WebChat 文档，描述网关 WebSocket 聊天 UI 的工作原理，macOS/iOS SwiftUI 原生聊天界面直接连接网关 WebSocket。
