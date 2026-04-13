# concepts 文件结构

本目录包含关于 OpenClaw 核心概念和架构设计的文档，涵盖代理运行时、上下文管理、内存系统、模型选择、会话管理、消息流等基础概念。

## 文件列表

### agent-loop.md
描述 OpenClaw 代理循环（Agent Loop）的完整生命周期，包括消息接入、上下文组装、模型推理、工具执行、流式回复和持久化等端到端流程。

### agent-workspace.md
说明代理工作空间（workspace）的位置、文件布局和备份策略。工作空间是代理的唯一工作目录，用于文件工具和上下文存储。

### agent.md
介绍代理运行时（Agent Runtime）的核心概念，包括工作空间约定、会话引导启动流程，以及运行时配置。

### architecture.md
概述 Gateway 架构，包括 WebSocket 网关如何管理消息通道（WhatsApp、Telegram、Slack 等）、控制面客户端和节点的连接方式。

### compaction.md
解释对话压缩（Compaction）机制：当对话接近模型上下文窗口限制时，如何将较早的消息总结为摘要以继续对话。

### context-engine.md
介绍可插拔的上下文引擎（Context Engine），控制 OpenClaw 如何为每次运行组装模型上下文、压缩历史记录以及管理子代理上下文。

### context.md
解释"上下文"的含义——模型每次运行所接收的全部内容，包括系统提示、对话历史、工具调用结果和附件等。

### delegate-architecture.md
描述委托代理架构（Delegate Architecture）：以独立身份代表组织中的人员运行代理，包含显式委派权限和身份管理。

### dreaming.md
介绍实验性的梦境（Dreaming）后台内存整合系统，包含轻睡、深睡和 REM 阶段，用于将短期记忆提升为持久记忆。

### features.md
列出 OpenClaw 的主要功能特性，包括多通道支持、插件系统、模型管理、工具执行等能力概览。

### markdown-formatting.md
描述出站消息的 Markdown 格式化管道，包括中间表示（IR）转换、通道特定的渲染和分块策略。

### memory-builtin.md
介绍内置内存引擎——基于 SQLite 的默认内存后端，支持 FTS5 关键词搜索、向量搜索和混合搜索。

### memory-honcho.md
介绍 Honcho 内存插件，通过 AI 原生方式实现跨会话持久化记忆和用户建模。

### memory-qmd.md
介绍 QMD 内存引擎——基于本地搜索侧车（sidecar）的高级内存后端，集成 BM25、向量搜索、重排序和查询扩展。

### memory-search.md
解释内存搜索（memory_search）的工作原理，包括嵌入索引、分块策略和混合检索方式。

### memory.md
内存系统总览：OpenClaw 如何通过在工作空间中写入纯 Markdown 文件来跨会话记忆信息。

### messages.md
描述消息处理的完整流程，包括入站消息路由、会话管理、队列机制、流式输出和推理可见性。

### model-failover.md
解释模型故障转移机制，包括认证配置文件轮换、模型降级回退策略和冷却时间规则。

### model-providers.md
按提供商分类的模型配置参考，包含各模型提供商的示例配置和 CLI 引导命令。

### models.md
描述模型 CLI 工具（models list/set/scan/aliases/fallbacks）的使用方式和模型选择规则。

### multi-agent.md
介绍多代理路由架构：在单个 Gateway 进程中运行多个隔离代理，各自拥有独立工作空间和认证，通过绑定规则路由消息。

### oauth.md
解释 OpenClaw 中的 OAuth 认证流程，包括令牌交换、存储方式和多账户模式。

### presence.md
描述 OpenClaw 的在线状态（Presence）系统，如何生成、合并和显示网关及客户端的连接状态信息。

### qa-e2e-automation.md
介绍私有端到端 QA 自动化框架，包括合成消息通道和仓库驱动的 QA 场景测试。

### queue.md
描述命令队列设计，如何序列化入站自动回复运行以防止多个代理运行冲突。

### retry.md
定义出站提供商调用的重试策略，包括默认重试行为和避免非幂等操作重复的规则。

### session-pruning.md
解释会话修剪机制：在每次 LLM 调用前裁剪旧的工具结果，减少上下文膨胀并优化缓存效率。

### session-tool.md
列出代理可用的会话工具，包括跨会话状态检查、消息发送和子代理编排工具。

### session.md
说明会话管理机制：消息如何根据来源（DM、群聊、定时任务等）路由到对应会话。

### soul.md
SOUL.md 人格指南：如何通过编辑 SOUL.md 文件为代理定义独特的声音和人格风格。

### streaming.md
描述流式输出和分块机制，包括块流式传输（block streaming）和预览流式传输（preview streaming）两种模式。

### system-prompt.md
详细说明 OpenClaw 系统提示词的组成和组装过程，包括工具列表、时间信息和技能注入等内容。

### timezone.md
解释代理的时间戳处理机制，如何将所有时间标准化为单一参考时区供模型使用。

### typebox.md
说明如何使用 TypeBox 作为 Gateway WebSocket 协议的单一数据源，驱动运行时验证、JSON Schema 导出和 Swift 代码生成。

### typing-indicators.md
描述打字指示器（Typing Indicators）的发送时机和配置选项，包括 typingMode 和 typingIntervalSeconds 参数。

### usage-tracking.md
说明使用量追踪机制，如何从提供商 API 拉取配额/使用量数据并以标准化格式展示。
