# plugins 文件结构

本目录包含 OpenClaw 插件开发和管理的完整文档，涵盖插件架构、SDK 参考、构建指南和社区插件。

## 文件列表

### index.md
（无 index.md，目录入口由 docs.json 定义）

### building-plugins.md
插件构建入门指南，帮助在几分钟内创建第一个 OpenClaw 插件，支持添加渠道、提供商、工具等能力。

### building-extensions.md
插件构建重定向页面，指向当前版本的 Building Plugins 指南。

### architecture.md
插件内部机制文档，详细介绍能力模型、所有权、合约、加载管线和运行时辅助工具。

### manifest.md
插件清单和 JSON Schema 文档，定义插件配置的严格验证要求。

### bundles.md
插件包文档，说明如何安装和使用 Codex、Claude、Cursor 兼容的插件包。

### community.md
社区插件文档，浏览、安装和提交第三方 OpenClaw 插件。

### sdk-overview.md
Plugin SDK 概览，包括 import map、注册 API 参考和 SDK 架构。

### sdk-entrypoints.md
插件入口点参考，详细说明 `definePluginEntry`、`defineChannelPluginEntry`、`defineSetupPluginEntry` 的类型签名。

### sdk-channel-plugins.md
渠道插件构建指南，分步说明如何开发消息渠道插件。

### sdk-provider-plugins.md
提供商插件构建指南，说明如何为 OpenClaw 添加模型提供商插件（含认证、目录和运行时钩子）。

### sdk-runtime.md
插件运行时辅助工具文档，描述 `api.runtime` 暴露的 TTS、STT、图片生成、Web 搜索、子代理等核心辅助功能。

### sdk-setup.md
插件设置和配置文档，涵盖设置向导、setup-entry.ts、配置 Schema 和 package.json 元数据。

### sdk-testing.md
插件测试文档，提供测试工具和模式，包括打包插件的合约测试。

### sdk-migration.md
SDK 迁移指南，从旧版兼容层迁移到现代插件 SDK 的步骤。

### agent-tools.md
代理工具注册重定向页面，指向 Building Plugins 中的工具注册章节。

### memory-wiki.md
Memory Wiki 插件文档，描述编译型知识库（带来源追踪、声明、仪表板和桥接模式）。

### voice-call.md
语音通话插件文档，通过 Twilio/Telnyx/Plivo 实现呼入/呼出通话功能。

### webhooks.md
Webhooks 插件文档，为可信外部自动化提供认证的 TaskFlow 入口。

### zalouser.md
Zalo 个人插件文档，通过原生 zca-js 实现 QR 码登录和消息收发。
