# help 文件结构

本目录包含关于 OpenClaw 帮助与支持的文档，涵盖故障排除、调试工具、环境变量、常见问题、测试套件和仓库脚本等内容。

## 文件列表

### debugging.md
介绍调试工具的使用，包括 watch mode 运行 Gateway、查看原始模型输出流、检测推理泄露（reasoning leakage），以及 /debug 命令的运行时配置覆盖功能。

### environment.md
说明 OpenClaw 加载环境变量的来源和优先级顺序，包括进程环境、当前目录 .env、全局 .env、配置文件 env 块和可选的登录 Shell 导入。

### faq.md
常见问题解答，涵盖安装、配置、使用中的常见问题，包括本地开发、VPS、多代理、OAuth/API 密钥、模型故障转移等实际场景的快速解答。

### index.md
帮助中心入口页面，提供"快速解决问题"导航，指向故障排除、安装检查、Gateway 问题、日志和修复等关键页面。

### scripts.md
仓库 scripts/ 目录的说明文档，介绍辅助脚本的用途、使用范围和安全注意事项，建议优先使用 CLI 而非脚本。

### testing.md
测试指南，介绍 OpenClaw 的三套 Vitest 测试套件（unit/integration、e2e、live）和 Docker 运行器，说明各套件的覆盖范围、运行命令和如何为真实模型/提供商问题添加回归测试。

### troubleshooting.md
通用故障排除入口页面，提供以症状为导向的快速诊断流程，包括前 60 秒排查步骤和命令执行顺序。
