# plans 文件结构

本目录包含重大架构重构的实施计划文档，记录重构的目标、步骤和进展。

## 文件列表

### 2026-04-05-002-refactor-real-plugin-sdk-workspace-plan.md
插件 SDK 工作区重构计划，目标是将 `packages/plugin-sdk` 转变为真正的 workspace 包，使部分扩展在 `tsc` 下强制执行包边界，消除非法的相对路径导入。
