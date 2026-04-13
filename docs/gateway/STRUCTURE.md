# gateway 文件结构

本目录包含关于 OpenClaw Gateway 网关服务的完整文档，涵盖配置、协议、安全、远程访问、沙箱、故障排查等运维和开发指南。Gateway 是 OpenClaw 的核心长驻服务，负责管理所有消息通道连接和 WebSocket 控制面。

## 子目录

### security/
包含 Gateway 安全相关的文档，详见 security/STRUCTURE.MD。

## 文件列表

### authentication.md
介绍模型提供商的认证方式，包括 OAuth、API 密钥、Claude CLI 复用和 Anthropic setup-token 等认证流程。

### background-process.md
描述后台执行（Background Exec）和进程管理工具，说明 exec 工具如何运行 shell 命令以及 process 工具如何管理后台长驻任务。

### bonjour.md
说明 Bonjour/mDNS 发现机制，Gateway 如何通过组播 DNS 发布服务以及客户端如何发现活跃的 Gateway 端点。

### bridge-protocol.md
历史遗留的桥接协议文档（TCP JSONL），该协议已被移除，仅作历史参考。当前应使用 Gateway Protocol。

### cli-backends.md
介绍 CLI 后端——当 API 提供商不可用时，如何使用本地 AI CLI（如 Codex CLI）作为文本回退运行时，包括 MCP 回环桥接。

### configuration-examples.md
提供与当前配置 schema 对齐的常见配置示例，从最简配置到完整的多通道、多代理配置。

### configuration-reference.md
`~/.openclaw/openclaw.json` 的完整配置参考手册，包含每个配置字段的详细语义、默认值和子系统链接。

### configuration.md
配置概览和快速入门指南，介绍 OpenClaw 的 JSON5 配置文件结构和常见配置任务。

### discovery.md
说明节点发现和传输机制，包括 Bonjour 发现、Tailscale 连接和 SSH 传输等不同的 Gateway 发现方式。

### doctor.md
介绍 `openclaw doctor` 修复和迁移工具，用于检查配置健康状态、修复过期配置和执行迁移。

### gateway-lock.md
描述 Gateway 单例锁机制，如何确保每个主机端口只运行一个 Gateway 实例，以及在崩溃后不留下过期锁文件。

### health.md
健康检查 CLI 命令指南，包括 `openclaw status`、`openclaw health` 等命令用于诊断通道连接和网关健康状态。

### heartbeat.md
描述 Gateway 心跳轮询机制，如何在主会话中定期执行代理轮次以主动关注需要处理的事项。

### index.md
Gateway 运维手册首页，提供 Gateway 服务的生命周期管理和日常运维入口导航。

### local-models.md
本地模型运行指南，介绍如何通过 LM Studio、vLLM、LiteLLM 等工具在本地 GPU 上运行 LLM 并接入 OpenClaw。

### logging.md
描述 Gateway 日志系统，包括控制台输出和 JSON Lines 文件日志两种日志面的配置和格式。

### multiple-gateways.md
说明如何在同一主机上运行多个 Gateway 实例，包括隔离配置、端口分配和状态目录分离。

### network-model.md
网络模型概述（内容已迁移至 /network），说明 Gateway、节点和画布主机之间的连接方式。

### openai-http-api.md
介绍 Gateway 暴露的 OpenAI 兼容 `/v1/chat/completions` HTTP 端点，用于集成期望 OpenAI API 的工具。

### openresponses-http-api.md
介绍 Gateway 暴露的 OpenResponses 兼容 `/v1/responses` HTTP 端点，支持基于 item 的输入和客户端工具调用。

### openshell.md
介绍 OpenShell 托管沙箱后端，OpenClaw 如何通过 OpenShell CLI 委托沙箱生命周期管理以替代本地 Docker。

### pairing.md
描述 Gateway 拥有的节点配对流程，如何通过 Gateway（而非 macOS UI）审批远程节点加入。

### protocol.md
Gateway WebSocket 协议规范，定义握手、帧格式、版本控制和所有客户端（CLI/Web/macOS/iOS/Android）的通信协议。

### remote-gateway-readme.md
远程 Gateway 的 SSH 隧道设置指南（内容已迁移至 remote.md），说明 macOS 应用如何连接远程 Gateway。

### remote.md
远程访问完整指南，包括 SSH 隧道、Tailnet 连接和不同网络拓扑下的 Gateway 远程连接方案。

### sandbox-vs-tool-policy-vs-elevated.md
区分沙箱运行时、工具允许/拒绝策略和提权执行这三个相关但不同的控制层，帮助排查工具被阻止的原因。

### sandboxing.md
详细说明 OpenClaw 沙箱机制，包括沙箱模式（Docker/SSH/主机）、作用域、工作空间访问和镜像管理。

### secrets-plan-contract.md
定义 `openclaw secrets apply` 计划的严格合约，包括目标验证、路径匹配和 auth-profiles.json 目标范围规则。

### secrets.md
密钥管理指南，介绍 SecretRef 合约、运行时快照行为和安全的单向擦除机制，使凭据无需明文存储在配置中。

### tailscale.md
介绍如何通过 Tailscale Serve/Funnel 自动配置 Gateway 仪表板和 WebSocket 端口的对外访问。

### tools-invoke-http-api.md
介绍 Gateway 的 `/tools/invoke` HTTP 端点，用于直接调用单个工具而无需运行完整的代理轮次。

### troubleshooting.md
Gateway 深度故障排查手册，提供基于症状的诊断流程、精确命令序列和日志特征匹配。

### trusted-proxy-auth.md
可信代理认证指南，说明如何将 Gateway 认证委托给反向代理（Pomerium、Caddy、nginx + OAuth），包括 WebSocket 认证处理。
