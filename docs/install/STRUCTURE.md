# install 文件结构

本目录包含 OpenClaw 的安装和部署文档，覆盖各种平台和方式的安装指南。

## 文件列表

### index.md
安装总览页面，汇总安装脚本、npm/pnpm/bun、源码构建、Docker 等各种安装方法。

### installer.md
安装脚本内部机制文档，详细说明 `install.sh`、`install-cli.sh`、`install.ps1` 的工作原理、参数和自动化用法。

### node.md
Node.js 安装配置文档，涵盖版本要求、安装选项和 PATH 故障排查。

### docker.md
Docker 安装文档，提供容器化网关的设置和引导流程。

### docker-vm-runtime.md
Docker VM 运行时文档，描述云 VM 上长期运行的 OpenClaw 网关的共享二进制烘焙、持久化和更新流程。

### podman.md
Podman 容器化安装文档，使用无根 Podman 运行 OpenClaw。

### kubernetes.md
Kubernetes 部署文档，使用 Kustomize 将 OpenClaw 网关部署到 K8s 集群。

### ansible.md
Ansible 自动化部署文档，包含 Tailscale VPN 和防火墙隔离的安全加固安装方案。

### azure.md
Azure 部署文档，在 Azure Linux VM 上运行 24/7 网关，包含 Network Security Group 加固。

### gcp.md
GCP 部署文档，在 Google Compute Engine VM 上以 Docker 方式运行持久化网关。

### digitalocean.md
DigitalOcean 部署文档，在 DigitalOcean Droplet 上托管 OpenClaw。

### hetzner.md
Hetzner 部署文档，在 Hetzner VPS 上以 Docker 方式运行持久化网关。

### oracle.md
Oracle Cloud 部署文档，利用 Oracle 永久免费 ARM 层托管 OpenClaw。

### fly.md
Fly.io 部署文档，包含持久存储和 HTTPS 的分步部署指南。

### exe-dev.md
exe.dev 部署文档，使用 VM + HTTPS 代理实现远程网关访问。

### raspberry-pi.md
树莓派部署文档，在 ARM 设备上构建低成本始终在线的个人 AI 助手。

### macos-vm.md
macOS VM 文档，在沙箱化的 macOS 虚拟机中运行 OpenClaw（支持 iMessage/BlueBubbles）。

### clawdock.md
ClawDock Shell 工具文档，提供 Docker 安装方式下的快捷命令（仪表板、日志、配对等）。

### bun.md
Bun 运行时文档（实验性），对比 Bun 与 pnpm 的工作流差异和注意事项。

### nix.md
Nix 安装文档，使用 Nix/NixOS/Home Manager 进行声明式可回滚安装。

### development-channels.md
发布渠道文档，说明 stable/beta/dev 渠道的语义、切换、版本锁定和标签策略。

### migrating.md
迁移指南，将 OpenClaw 安装从一台机器迁移到另一台，保留会话、认证和渠道登录。

### migrating-matrix.md
Matrix 迁移文档，说明 OpenClaw 如何就地升级旧版 Matrix 插件，包括加密状态恢复。

### updating.md
更新文档，安全更新 OpenClaw 的方法和回滚策略。

### uninstall.md
卸载文档，完全移除 OpenClaw（CLI、服务、状态和工作区）。
