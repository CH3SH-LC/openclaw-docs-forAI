# tools 文件结构

本目录包含 OpenClaw 工具和插件的完整使用文档，涵盖代理可用的各种内置工具、搜索引擎、媒体生成、代码执行等能力。

## 文件列表

### index.md
工具和插件总览，介绍 OpenClaw 提供的工具、配置/允许/拒绝工具的方法，以及内置工具、技能和插件的区别。

### acp-agents.md
ACP 运行时会话文档，说明如何通过 ACP 运行 Codex、Claude Code、Cursor、Gemini CLI 等编码代理。

### agent-send.md
Agent Send 文档，从 CLI 触发代理运行并将回复发送到聊天渠道。

### apply-patch.md
apply_patch 工具文档，描述多文件补丁的结构化编辑能力。

### brave-search.md
Brave Search 配置文档，设置 Brave Search API 作为 web_search 提供商。

### browser.md
浏览器控制服务文档，介绍代理控制的浏览器自动化、设置和生命周期管理。

### browser-login.md
浏览器登录文档，说明浏览器自动化的手动登录流程和 X/Twitter 发布功能。

### browser-linux-troubleshooting.md
Linux 浏览器故障排查，修复 Chrome/Brave/Edge/Chromium CDP 启动问题。

### browser-wsl2-windows-remote-cdp-troubleshooting.md
WSL2 + Windows + 远程 Chrome CDP 故障排查文档。

### btw.md
BTW 临时提问文档，描述 `/btw` 命令的临时性问题功能。

### capability-cookbook.md
能力添加指南（贡献者），说明如何向 OpenClaw 插件系统添加新的共享能力。

### clawhub.md
ClawHub 文档，公开注册中心、原生安装流程和 CLI 工作流。

### code-execution.md
代码执行文档，通过 xAI 运行沙箱化的远程 Python 分析。

### creating-skills.md
技能创建指南，使用 SKILL.md 构建和测试自定义工作区技能。

### diffs.md
Diffs 差异查看器文档，代理的只读差异查看和文件渲染工具。

### duckduckgo-search.md
DuckDuckGo 搜索文档，无需 API Key 的实验性 HTML 搜索回退方案。

### elevated.md
提权执行模式文档，允许沙箱代理在沙箱外执行命令。

### exa-search.md
Exa AI 搜索文档，支持神经搜索、关键词搜索和内容提取。

### exec.md
Exec 工具文档，描述命令执行工具的用法、stdin 模式和 TTY 支持。

### exec-approvals.md
执行审批文档，说明审批机制、白名单和沙箱逃逸提示。

### firecrawl.md
Firecrawl 文档，提供搜索、抓取和 web_fetch 回退的反爬虫提取能力。

### gemini-search.md
Gemini 搜索文档，使用 Google Search grounding 的 Gemini 网页搜索。

### grok-search.md
Grok 搜索文档，通过 xAI 网页搜索实现的 Grok 搜索。

### image-generation.md
图片生成文档，支持 OpenAI、Google Gemini、fal、MiniMax、ComfyUI、Vydra 等提供商。

### kimi-search.md
Kimi 搜索文档，通过 Moonshot API 实现的 Kimi 网页搜索。

### llm-task.md
LLM Task 文档，工作流中的 JSON-only LLM 步骤，支持 Schema 验证输出。

### lobster.md
Lobster 文档，OpenClaw 的类型化工作流运行时，支持可恢复的审批关卡。

### loop-detection.md
工具循环检测文档，检测和调优重复工具调用的防护机制。

### media-overview.md
媒体能力总览，汇总媒体生成、理解和语音功能的统一入口。

### minimax-search.md
MiniMax 搜索文档，通过 Coding Plan 搜索 API 实现的搜索。

### multi-agent-sandbox-tools.md
多代理沙箱和工具文档，描述每个代理的沙箱隔离和工具允许/拒绝策略。

### music-generation.md
音乐生成文档，通过共享提供商生成音乐或音频。

### ollama-search.md
Ollama 搜索文档，通过本地 Ollama 主机实现无需 Key 的网页搜索。

### pdf.md
PDF 工具文档，分析一个或多个 PDF 文档，支持原生提供商和提取回退。

### perplexity-search.md
Perplexity 搜索文档，Perplexity Search API 和 Sonar/OpenRouter 兼容模式。

### plugin.md
插件管理文档，安装、配置和管理 OpenClaw 插件。

### reactions.md
Reaction 反应工具文档，描述所有支持渠道的表情反应语义。

### searxng-search.md
SearXNG 搜索文档，自托管、无需 Key 的元搜索引擎。

### skills.md
技能文档，描述托管技能和工作区技能的区别、门控规则和配置。

### skills-config.md
技能配置文档，技能配置 Schema 和示例。

### slash-commands.md
斜杠命令文档，文本命令和原生命令的配置和支持列表。

### subagents.md
子代理文档，生成隔离的代理运行并将结果返回请求者聊天。

### tavily.md
Tavily 搜索和提取工具文档。

### thinking.md
思考级别文档，描述 `/think`、`/fast`、`/verbose` 指令的语法和推理可见性。

### tts.md
文本转语音文档，为出站回复启用 TTS，配置提供商和限制。

### video-generation.md
视频生成文档，支持 12 个提供商后端，从文本/图片/现有视频生成视频。

### web.md
Web 搜索总览，涵盖 `web_search`、`x_search` 和 `web_fetch` 工具和提供商选择。

### web-fetch.md
web_fetch 工具文档，HTTP 抓取和可读内容提取。
