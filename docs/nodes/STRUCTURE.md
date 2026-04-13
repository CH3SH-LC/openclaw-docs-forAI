# nodes 文件结构

本目录包含 OpenClaw 节点（Nodes）功能相关文档，描述 iOS/Android 节点设备的配对、权限、多媒体能力和故障排查。

## 文件列表

### index.md
节点总览文档，介绍节点的配对流程、能力系统、权限管理和 CLI 工具（canvas/camera/screen/device/notifications/system）。

### audio.md
音频和语音消息处理文档，描述入站语音消息的下载、转录和注入回复的流程。

### camera.md
摄像头捕获文档，说明 iOS/Android 节点和 macOS 应用的照片（jpg）和短视频（mp4）拍摄功能。

### images.md
图片和媒体支持文档，涵盖发送、网关和代理回复中的图片与媒体处理规则。

### location-command.md
位置命令文档，描述节点的 `location.get` 命令、权限模式和 Android 前台行为。

### media-understanding.md
媒体理解文档，介绍入站图片/音频/视频的理解处理流程，包括提供商和 CLI 回退机制。

### talk.md
Talk 模式文档，描述基于 ElevenLabs TTS 的连续语音对话功能，支持 macOS/iOS/Android。

### troubleshooting.md
节点故障排查指南，涵盖配对问题、前台要求、权限和工具失败等常见问题。

### voicewake.md
语音唤醒词文档，说明网关级全局唤醒词的工作机制及其在节点间的同步方式。
