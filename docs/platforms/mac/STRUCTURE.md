# platforms/mac 文件结构

本目录包含 OpenClaw macOS 应用的深度开发文档，涵盖网关生命周期、UI 组件、IPC 架构和权限管理等。

## 文件列表

### bundled-gateway.md
macOS 上的网关运行时文档，描述外部 launchd 服务的打包和调试。

### child-process.md
macOS 网关生命周期文档，说明 launchd 管理下的网关启动和停止流程。

### dev-setup.md
macOS 开发环境设置指南，面向 OpenClaw macOS 应用的开发者。

### canvas.md
Canvas 画板文档，描述通过 WKWebView + 自定义 URL Scheme 嵌入的代理控制画板。

### health.md
macOS 健康检查文档，说明应用如何报告网关和 Baileys 的健康状态。

### icon.md
菜单栏图标文档，描述 macOS 菜单栏图标的状态和动画。

### logging.md
macOS 日志文档，涵盖滚动诊断日志和统一日志隐私标志。

### menu-bar.md
菜单栏状态逻辑文档，说明菜单栏展示的状态信息。

### peekaboo.md
PeekabooBridge 文档，macOS UI 自动化集成，通过 Swift Package Manager 管理。

### permissions.md
macOS 权限文档，描述 TCC 权限持久化和签名要求。

### remote.md
远程控制文档，macOS 应用通过 SSH 控制远程 OpenClaw 网关的流程。

### signing.md
macOS 签名文档，打包脚本生成的调试构建签名步骤。

### skills.md
macOS 技能设置 UI 文档，描述技能界面和网关支持的状态管理。

### voice-overlay.md
语音覆盖层文档，描述唤醒词和一键通话模式重叠时的生命周期。

### voicewake.md
macOS 语音唤醒文档，说明语音唤醒、一键通话模式和路由机制。

### webchat.md
macOS WebChat 文档，描述应用内嵌的网关 WebChat 视图和调试方法。

### xpc.md
macOS IPC 架构文档，描述 OpenClaw 应用、网关节点传输和 PeekabooBridge 之间的进程间通信。
