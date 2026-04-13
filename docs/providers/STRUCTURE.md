# providers 文件结构

本目录包含 OpenClaw 支持的所有 AI 模型提供商（LLM、图像/视频/音频生成、语音转写、网络搜索网关等）的配置与接入文档。每个文件对应一个提供商或网关服务，涵盖认证方式、API 端点、模型列表和快速配置步骤。

## 文件列表

### index.md
提供商目录总览页，列出 OpenClaw 支持的所有 LLM 后端，提供选择提供商、认证和设置默认模型的快速入门指引。

### models.md
模型提供商快速入门指南，介绍两步认证与默认模型配置流程，并提供各主流提供商的配置代码片段。

### alibaba.md
阿里巴巴 Model Studio / DashScope Wan 视频生成提供商文档，涵盖 `alibaba` provider 的 API Key 认证（`MODELSTUDIO_API_KEY` / `DASHSCOPE_API_KEY` / `QWEN_API_KEY`）和异步视频生成配置。

### anthropic.md
Anthropic Claude 系列模型接入文档，介绍通过 API Key 或 Claude CLI 复用两种认证方式使用 Claude 模型，包含 API Key 配置、Claude CLI 认证和遗留 Token 配置说明。

### arcee.md
Arcee AI 提供商文档，介绍通过 Arcee 平台或 OpenRouter 访问 Trinity 系列 MoE 模型，支持 `ARCEEAI_API_KEY` 直接认证或通过 OpenRouter 代理。

### bedrock.md
Amazon Bedrock（Converse API）提供商文档，介绍通过 AWS SDK 默认凭证链接入 Bedrock 模型，涵盖 AWS 凭证、区域配置和流式推理设置。

### bedrock-mantle.md
Amazon Bedrock Mantle 提供商文档，介绍通过 Mantle 的 OpenAI 兼容端点访问 Bedrock 上托管的开源模型（GPT-OSS、Qwen、Kimi、GLM 等），使用 `AWS_BEARER_TOKEN_BEDROCK` 或 IAM 凭证链认证。

### chutes.md
Chutes 提供商文档，介绍通过浏览器 OAuth 或 API Key 认证访问 Chutes 平台上的开源模型目录，支持模型发现和别名功能。

### claude-max-api-proxy.md
Claude Max API Proxy 社区工具文档，介绍如何将 Claude Max/Pro 订阅凭证转换为 OpenAI 兼容 API 端点，使订阅用户可以通过 OpenAI 格式 API 使用 Claude 模型。

### cloudflare-ai-gateway.md
Cloudflare AI Gateway 提供商文档，介绍如何通过 Cloudflare AI Gateway 代理访问 Anthropic 等模型提供商，添加分析、缓存和控制功能，使用 `CLOUDFLARE_AI_GATEWAY_API_KEY` 认证。

### comfy.md
ComfyUI 插件文档，介绍通过本地 ComfyUI 或 Comfy Cloud 运行工作流驱动的图像、视频和音乐生成，涵盖 ComfyUI 的 `/prompt`、`/history`、`/view` 端点配置。

### deepgram.md
Deepgram 语音转写提供商文档，介绍将 Deepgram 用于 OpenClaw 入站音频/语音笔记转录，使用预录制转录端点将音频文件转为文本。

### deepseek.md
DeepSeek 提供商文档，介绍通过 OpenAI 兼容 API 和 `DEEPSEEK_API_KEY` 认证接入 DeepSeek 模型，包含快速配置和模型选择步骤。

### fal.md
fal 图像/视频生成提供商文档，介绍通过 `FAL_KEY` 认证使用 fal 托管的图像和视频生成服务，涵盖 `image_generate` 和 `video_generate` 接口配置。

### fireworks.md
Fireworks 提供商文档，介绍通过 OpenAI 兼容 API 和 `FIREWORKS_API_KEY` 认证访问 Fireworks 上的开源和路由模型，默认模型为 `kimi-k2p5-turbo`。

### github-copilot.md
GitHub Copilot 提供商文档，介绍两种在 OpenClaw 中使用 GitHub Copilot 的方式：内置 `github-copilot` 提供商（通过设备流程认证）和通过 OpenRouter 代理。

### glm.md
GLM 模型家族概述文档，说明 GLM 是模型家族而非公司，在 OpenClaw 中通过 `zai` 提供商和 `zai/glm-5` 等模型 ID 访问 GLM 模型。

### google.md
Google Gemini 提供商文档，介绍通过 API Key 或 OAuth 认证接入 Gemini 模型，支持图像生成、媒体理解（图像/音频/视频）和通过 Gemini Grounding 的网络搜索功能。

### groq.md
Groq 提供商文档，介绍通过 `GROQ_API_KEY` 和 OpenAI 兼容 API 访问 Groq LPU 硬件上的高速推理服务，支持 Llama、Gemma、Mistral 等开源模型。

### huggingface.md
Hugging Face Inference 提供商文档，介绍通过 `HUGGINGFACE_HUB_TOKEN` / `HF_TOKEN` 认证使用 HF Inference Providers 的 OpenAI 兼容端点，一个 Token 即可访问多种模型。

### inferrs.md
inferrs 本地推理服务器文档，介绍如何将 OpenClaw 连接到 inferrs 提供的 OpenAI 兼容本地 `/v1` API，用于本地模型（如 Gemma）的推理服务。

### kilocode.md
Kilo Gateway 统一 API 文档，介绍通过单一 API Key 和端点访问多种 LLM 模型，OpenAI 兼容接口，涵盖 API Key 获取和 CLI 配置步骤。

### litellm.md
LiteLLM 代理文档，介绍通过 LiteLLM 开源网关统一接入 100+ 模型提供商，提供成本跟踪、日志记录、模型路由、虚拟密钥和自动故障转移功能。

### minimax.md
MiniMax 提供商文档，介绍 MiniMax M2.7 模型的接入，还包括语音合成（T2A v2）、图像理解（MiniMax-VL-01）、音乐生成（music-2.5+）和网络搜索功能。

### mistral.md
Mistral 提供商文档，介绍 Mistral 模型的文本/图像推理和通过 Voxtral 的音频转录功能，还支持记忆嵌入（`memorySearch.provider = "mistral"`）。

### moonshot.md
Moonshot AI（Kimi）提供商文档，介绍 Moonshot K2 和 Kimi Coding 两个独立提供商的配置，分别使用不同端点和 API Key，包含模型 ID 列表和配置片段。

### nvidia.md
NVIDIA 提供商文档，介绍通过 `NVIDIA_API_KEY` 和 NVIDIA OpenAI 兼容 API 免费访问开源模型，包含 API Key 获取和模型配置步骤。

### ollama.md
Ollama 本地 LLM 运行时文档，介绍通过 Ollama 原生 API（`/api/chat`）运行本地或云模型，支持流式传输、工具调用和本地模型自动发现，警告不要使用 `/v1` 兼容端点。

### openai.md
OpenAI 提供商文档，介绍通过 API Key 或 Codex 订阅 OAuth 两种方式接入 GPT 模型，包含 OpenAI 专属提示覆盖层配置和 Codex 订阅认证流程。

### opencode.md
OpenCode 统一文档，介绍 OpenCode Zen 和 Go 两个托管目录的接入，使用相同的 `OPENCODE_API_KEY`，运行时提供商 ID 分开以保持模型路由正确。

### opencode-go.md
OpenCode Go 目录文档，介绍 Go 托管目录的模型引用（如 `opencode-go/kimi-k2.5`、`opencode-go/glm-5`），使用与 Zen 目录相同的 API Key。

### openrouter.md
OpenRouter 统一 API 文档，介绍通过单一 API Key 和端点路由请求到多种模型，OpenAI 兼容接口，包含 CLI 配置和配置片段。

### perplexity-provider.md
Perplexity 网络搜索提供商文档（非模型提供商），介绍通过 Perplexity Search API 或 OpenRouter 代理配置网络搜索功能，使用 `PERPLEXITY_API_KEY` 认证。

### qianfan.md
百度千帆（Qianfan）提供商文档，介绍通过千帆 MaaS 平台的 OpenAI 兼容统一 API 接入多种模型，包含百度云账号准备和 API Key 获取步骤。

### qwen.md
Qwen 提供商文档，介绍通过 Qwen Cloud 的 API Key 接入 Qwen 模型（OAuth 已移除），涵盖端点配置、模型引用和兼容性别名说明。

### qwen_modelstudio.md
重定向页面，将旧的 Model Studio 链接指向新的 `/providers/qwen` 页面。

### runway.md
Runway 视频生成提供商文档，介绍通过 `RUNWAYML_API_SECRET` / `RUNWAY_API_KEY` 认证使用 Runway 托管视频生成服务，基于任务轮询模式。

### sglang.md
SGLang 自托管推理服务器文档，介绍将 OpenClaw 连接到 SGLang 的 OpenAI 兼容 HTTP API，支持自动模型发现和自定义模型部署。

### stepfun.md
StepFun（阶跃星辰）提供商文档，介绍 `stepfun`（标准端点）和 `stepfun-plan`（Step Plan 端点）两个提供商 ID 的配置，包含内置模型目录。

### synthetic.md
Synthetic 提供商文档，介绍通过 Anthropic 兼容端点接入 Synthetic 模型，使用 `SYNTHETIC_API_KEY` 认证和 `synthetic` provider ID。

### together.md
Together AI 提供商文档，介绍通过 `TOGETHER_API_KEY` 和 OpenAI 兼容 API 访问 Together AI 上的开源模型（Llama、DeepSeek、Kimi 等）。

### venice.md
Venice AI 提供商文档，介绍以隐私优先为特点的推理服务，支持无审查模型和通过匿名代理访问专有模型（Opus/GPT/Gemini），OpenAI 兼容端点。

### vercel-ai-gateway.md
Vercel AI Gateway 文档，介绍通过 `AI_GATEWAY_API_KEY` 和 Anthropic Messages 兼容 API 访问数百种模型，支持自动发现网关模型目录。

### vllm.md
vLLM 自托管推理服务器文档，介绍将 OpenClaw 连接到 vLLM 的 OpenAI 兼容 HTTP API，支持自动模型发现和自定义开源模型部署。

### volcengine.md
火山引擎（Volcengine / 豆包）提供商文档，介绍 `volcengine`（通用）和 `volcengine-plan`（编码）两个提供商 ID 的配置，使用 `VOLCANO_ENGINE_API_KEY` 认证。

### vydra.md
Vydra 媒体生成插件文档，介绍图像生成（`vydra/grok-imagine`）、视频生成（`vydra/veo3`、`vydra/kling`）和语音合成（ElevenLabs TTS）三种能力，统一使用 `VYDRA_API_KEY`。

### xai.md
xAI（Grok）提供商文档，介绍通过 `XAI_API_KEY` 认证接入 xAI Grok 模型，包含 API Key 创建和 CLI 配置步骤。

### xiaomi.md
小米 MiMo 提供商文档，介绍通过 `XIAOMI_API_KEY` 和 OpenAI 兼容端点接入小米 MiMo 模型，包含 MiMo 控制台 API Key 创建和模型目录。

### zai.md
Z.AI（GLM 模型）提供商文档，介绍通过 `ZAI_API_KEY` 和 API Key 自动检测接入 GLM 模型，包含 CLI 配置和 Coding Plan 用户推荐设置。
