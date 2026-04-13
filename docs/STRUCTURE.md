# OpenClaw 文档知识库结构

## 概述

本目录包含 OpenClaw 项目的完整技术文档。OpenClaw 是一个自托管的多渠道 AI 代理网关，支持 Discord、Google Chat、iMessage、Matrix、Microsoft Teams、Signal、Slack、Telegram、WhatsApp、Zalo 等渠道连接 AI 编码代理。

## 根目录文件

### index.md
OpenClaw 项目主页，介绍多渠道 AI 代理网关的核心概念和功能概览。

### auth-credential-semantics.md
认证凭词语义规范，定义 `resolveAuthProfileOrder`、`resolveApiKeyForProfile` 等函数的凭据选择和解析逻辑。

### brave-search.md
Brave Search API 配置指南，说明如何设置 Brave Search 作为 `web_search` 提供商（旧路径）。

### ci.md
CI 流水线文档，描述 GitHub Actions 作业图、作用域门控和本地命令等价物。

### date-time.md
日期时间处理文档，涵盖消息信封时间戳、系统提示中的时区、工具时间语义等。

### logging.md
日志系统概览，介绍文件日志（JSON Lines）、控制台输出、CLI 日志查看和 Control UI 日志。

### network.md
网络架构中心文档，汇总网关网络模型、配对、发现和安全相关文档链接。

### perplexity.md
Perplexity Search API 配置指南，包括 Sonar/OpenRouter 兼容模式的设置。

### pi-dev.md
Pi 集成开发工作流，涵盖类型检查、代码检查和实时测试流程。

### pi.md
Pi 集成架构文档，描述 OpenClaw 如何嵌入 pi-coding-agent SDK 实现 AI 代理能力。

### prose.md
OpenProse 工作流系统文档，介绍 markdown-first 的 AI 会话编排格式和 `.prose` 文件用法。

### tts.md
文本转语音页面，已重定向到 `/tools/tts`。

### vps.md
Linux 服务器/VPS 部署指南，帮助选择云服务提供商并调优 Linux 服务器配置。

### docs.json
Mintlify 文档站点配置文件，定义主题、颜色、字体、导航和页面结构。

### nav-tabs-underline.js
导航标签下划线样式的 JavaScript 组件。

### style.css
文档站自定义 CSS 样式表。

### whatsapp-openclaw-ai-zh.jpg / whatsapp-openclaw.jpg
WhatsApp 联系方式的二维码/宣传图片（中文版和英文版）。

---

## 子目录

### .generated/
自动生成的文档制品目录，包含 SHA-256 哈希基线文件（`config-baseline.sha256`、`plugin-sdk-api-baseline.sha256`），用于漂移检测。

### .i18n/
国际化翻译配置目录，存储导航 JSON 和术语表 JSON 文件（支持 ar、de、es、fr、id、it、ja、ko、pl、pt-BR、tr、uk、zh-CN 等语言）。

### assets/
静态资源目录，包含 logo 图片（PNG/SVG）、安装脚本图标、macOS 引导图、展示截图和赞助商信息。
详细结构见 [assets/STRUCTURE.md](assets/STRUCTURE.md)

### automation/
自动化相关文档，涵盖 hooks、cron 定时任务、webhook、任务流（TaskFlow/ClawFlow）、Gmail PubSub、轮询机制等自动化功能。
详细结构见 [automation/STRUCTURE.md](automation/STRUCTURE.md)

### channels/
各聊天渠道的配置和集成文档，支持 WhatsApp、Telegram、Slack、Discord、Signal、iMessage、Matrix、飞书、QQ、Zalo 等近 30 个渠道。
详细结构见 [channels/STRUCTURE.md](channels/STRUCTURE.md)

### cli/
CLI 命令行工具完整参考文档，每个文件对应一个 CLI 子命令（如 `openclaw setup`、`openclaw doctor`、`openclaw models` 等）。
详细结构见 [cli/STRUCTURE.md](cli/STRUCTURE.md)

### concepts/
核心概念和架构文档，涵盖代理（Agent）、会话（Session）、上下文（Context）、内存（Memory）、模型（Models）、多代理、流式传输、系统提示等核心概念。
详细结构见 [concepts/STRUCTURE.md](concepts/STRUCTURE.md)

### debug/
调试相关文档，包含节点问题排查指南。
详细结构见 [debug/STRUCTURE.md](debug/STRUCTURE.md)

### diagnostics/
诊断标志文档，描述各种诊断标志（flags）的用途和配置方法。
详细结构见 [diagnostics/STRUCTURE.md](diagnostics/STRUCTURE.md)

### gateway/
网关配置和管理文档，涵盖网关配置、网络模型、OpenAI 兼容 API、沙箱、密钥管理、远程网关、Tailscale 集成、健康检查等。
详细结构见 [gateway/STRUCTURE.md](gateway/STRUCTURE.md)

### help/
帮助和故障排查文档，包含 FAQ、环境变量说明、调试技巧和测试指南。
详细结构见 [help/STRUCTURE.md](help/STRUCTURE.md)

### images/
文档中使用的图片资源，包括飞书配置截图、群组流程图、移动端 UI 截图等。
详细结构见 [images/STRUCTURE.md](images/STRUCTURE.md)

### install/
安装和部署文档，涵盖 Docker、Kubernetes、Ansible、各种云平台（DigitalOcean、Azure、GCP、Hetzner、Oracle、Fly.io）的安装方法，以及树莓派和 macOS VM 部署。
详细结构见 [install/STRUCTURE.md](install/STRUCTURE.md)

### nodes/
节点功能文档，描述音频输入/输出、摄像头、图片处理、语音唤醒、媒体理解、位置服务等节点能力。
详细结构见 [nodes/STRUCTURE.md](nodes/STRUCTURE.md)

### plans/
重构计划文档，记录重大架构重构的实施计划。
详细结构见 [plans/STRUCTURE.md](plans/STRUCTURE.md)

### platforms/
各平台特定文档，包括 macOS（含子目录详细文档）、Windows、Linux、Android、iOS、树莓派和 DigitalOcean 等。
详细结构见 [platforms/STRUCTURE.md](platforms/STRUCTURE.md)

### plugins/
插件开发和 SDK 文档，涵盖插件架构、构建插件、SDK 概览、渠道插件、提供商插件、扩展开发、测试和发布等。
详细结构见 [plugins/STRUCTURE.md](plugins/STRUCTURE.md)

### providers/
AI 模型提供商配置文档，涵盖 40+ 提供商的接入方法，包括 OpenAI、Anthropic、Google、Bedrock、Ollama、OpenRouter、DeepSeek、通义千问、智谱 GLM、月之暗面 Moonshot、百川等。
详细结构见 [providers/STRUCTURE.md](providers/STRUCTURE.md)

### refactor/
重构相关文档，包含 QA 重构说明。
详细结构见 [refactor/STRUCTURE.md](refactor/STRUCTURE.md)

### reference/
参考文档和模板，包含默认 AGENTS 配置、发布流程、API 使用费用、设备模型、内存配置、提示缓存、RPC 接口和会话管理等参考内容。`templates/` 子目录包含各种模板文件。
详细结构见 [reference/STRUCTURE.md](reference/STRUCTURE.md)

### security/
安全相关文档，包含威胁模型（ATLAS）、贡献威胁模型指南和形式化验证文档。
详细结构见 [security/STRUCTURE.md](security/STRUCTURE.md)

### snippets/
代码片段目录，包含插件发布的 JSON 配置示例（`minimal-openclaw.plugin.json` 和 `minimal-package.json`）。
详细结构见 [snippets/STRUCTURE.md](snippets/STRUCTURE.md)

### start/
快速入门和引导文档，包含新手引导、快速启动、初始设置、引导向导 CLI 参考等。
详细结构见 [start/STRUCTURE.md](start/STRUCTURE.md)

### tools/
工具使用文档，涵盖浏览器工具、各种搜索引擎（Brave、Perplexity、DuckDuckGo、Exa、Tavily等）、代码执行、图片生成、PDF 处理、技能系统、子代理、Web 抓取等。
详细结构见 [tools/STRUCTURE.md](tools/STRUCTURE.md)

### web/
Web 界面文档，描述控制台 UI（Control UI）、仪表板（Dashboard）、终端 UI（TUI）和网页聊天（Webchat）。
详细结构见 [web/STRUCTURE.md](web/STRUCTURE.md)
