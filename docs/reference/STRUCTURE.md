# reference 文件结构

本目录包含 OpenClaw 的参考文档和模板，提供配置参考、API 用量、会话管理、测试等深度技术资料。

## 文件列表

### AGENTS.default.md
默认 AGENTS.md 模板，包含 OpenClaw 代理的默认指令和技能列表，用于个人助手设置。

### RELEASING.md
发布策略文档，定义公开发布渠道、版本命名规范和发布节奏。

### api-usage-costs.md
API 用量和费用文档，说明哪些功能会产生付费 API 调用、密钥使用审计和用量查看方法。

### credits.md
项目致谢和贡献者页面，包含项目起源故事和许可证信息。

### device-models.md
设备模型数据库文档，描述 OpenClaw 如何将 Apple 设备标识符映射为友好名称。

### memory-config.md
内存配置参考，涵盖内存搜索提供商、嵌入模型、QMD 后端、混合搜索和多媒体索引的所有配置选项。

### prompt-caching.md
提示缓存文档，介绍缓存机制、合并顺序、提供商行为和调优模式，用于降低 prompt token 成本。

### rpc.md
RPC 适配器文档，描述外部 CLI 集成（signal-cli、旧版 imsg）和网关 RPC 模式。

### secretref-credential-surface.md
SecretRef 凭据面文档，规范支持和不支持的 SecretRef 凭据范围。

### session-management-compaction.md
会话管理深度文档，详解会话存储、transcript JSONL、生命周期和（自动）压缩内部机制。

### test.md
测试文档，说明如何使用 vitest 在本地运行测试，以及强制模式/覆盖率模式的用法。

### token-use.md
Token 使用文档，描述 OpenClaw 如何构建 prompt 上下文和报告 token 用量与费用。

### transcript-hygiene.md
Transcript 清理文档，参考提供商特定的 transcript 清理和修复规则。

### wizard.md
CLI 引导完整参考，详细说明每一步、每个标志和配置字段。

## 子目录

### templates/
工作区模板文件目录，包含代理配置的默认模板。详见 [templates/STRUCTURE.md](templates/STRUCTURE.md)。
