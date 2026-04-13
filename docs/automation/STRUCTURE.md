# automation 文件结构

本目录包含关于 OpenClaw 自动化与任务系统的文档，涵盖定时任务、后台任务、事件钩子、Standing Orders、Task Flow 等自动化机制的选择与使用指南。

## 文件列表

### auth-monitoring.md
重定向页面，认证监控相关内容已迁移至 /gateway/authentication。

### clawflow.md
重定向页面，ClawFlow 已更名为 Task Flow，内容已迁移至 /automation/taskflow。

### cron-jobs.md
核心文档，介绍 Gateway 内置调度器（Cron）的使用方法，包括一次性提醒、定时任务的创建与管理，以及 Webhook 触发器和 Gmail PubSub 集成。

### cron-vs-heartbeat.md
重定向页面，Cron 与 Heartbeat 的对比指南已迁移至 /automation 主页。

### gmail-pubsub.md
重定向页面，Gmail PubSub 集成文档已迁移至 /automation/cron-jobs#gmail-pubsub-integration。

### hooks.md
介绍 Hooks（事件驱动自动化）机制，包括内部钩子的发现、安装与调试。钩子在 /new、/reset、/stop 等代理生命周期事件触发时自动运行脚本。

### index.md
自动化与任务系统的总览页面，提供快速决策指南，帮助用户在 Task、Cron、Hooks、Standing Orders 等自动化机制之间做出正确选择。

### poll.md
重定向页面，投票功能文档已迁移至 /cli/message（Message tool）。

### standing-orders.md
介绍 Standing Orders（常驻指令）机制，用于为自主代理程序定义永久操作权限，包括作用域、触发条件和升级规则的设置。

### taskflow.md
介绍 Task Flow 流程编排层，管理跨多个步骤的持久化工作流，支持状态跟踪和修订管理，适用于需要跨 Gateway 重启保持进度的多步骤任务。

### tasks.md
介绍后台任务（Background Tasks）的跟踪机制，记录 ACP 运行、子代理派生、独立 Cron 执行和 CLI 操作等在主会话之外运行的工作。

### troubleshooting.md
重定向页面，自动化故障排除文档已迁移至 /automation/cron-jobs#troubleshooting。

### webhook.md
重定向页面，Webhook 文档已迁移至 /automation/cron-jobs#webhooks。
