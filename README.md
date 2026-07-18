# Awesome AIGC API [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 🚀 精选的 AIGC (AI Generated Content) API 资源列表，涵盖文本、图像、音频、视频、3D等领域

**[English](#english) | [中文](#中文)**

<p align="center">
  <img src="https://img.shields.io/github/stars/your-username/awesome-aigc-api?style=social" alt="Stars">
  <img src="https://img.shields.io/github/forks/your-username/awesome-aigc-api?style=social" alt="Forks">
  <img src="https://img.shields.io/github/watchers/your-username/awesome-aigc-api?style=social" alt="Watchers">
  <img src="https://img.shields.io/github/last-commit/your-username/awesome-aigc-api" alt="Last Commit">
</p>

---

## 📑 目录

- [🔤 大语言模型 (LLM)](#-大语言模型-llm)
- [🎨 图像生成](#-图像生成)
- [🎵 音频与语音](#-音频与语音)
- [🎬 视频生成](#-视频生成)
- [🧊 3D 生成](#-3d-生成)
- [💻 代码生成](#-代码生成)
- [🔍 多模态模型](#-多模态模型)
- [🛠️ AI 开发平台](#️-ai-开发平台)
- [🔗 API 聚合服务](#-api-聚合服务)
- [📊 向量数据库](#-向量数据库)
- [🧠 AI Agent 框架](#-ai-agent-框架)
- [📝 提示工程](#-提示工程)
- [💰 定价对比](#-定价对比)
- [📚 学习资源](#-学习资源)
- [🤝 贡献指南](#-贡献指南)

---

## 🔤 大语言模型 (LLM)

### 闭源模型

| 提供商 | 模型 | 特点 | 定价 | 文档 |
|--------|------|------|------|------|
| **OpenAI** | GPT-4o, GPT-4 Turbo, o1, o3 | 业界标杆，多模态支持 | $2.5-15/1M tokens | [文档](https://platform.openai.com/docs) |
| **Anthropic** | Claude 4 Opus/Sonnet | 200K上下文，代码能力强 | $3-15/1M tokens | [文档](https://docs.anthropic.com) |
| **Google** | Gemini 2.0, Gemini 1.5 Pro | 1M tokens上下文，原生多模态 | $1.25-5/1M tokens | [文档](https://ai.google.dev/docs) |
| **xAI** | Grok-2, Grok-3 | 实时信息访问，长上下文 | $2-10/1M tokens | [文档](https://docs.x.ai) |
| **Cohere** | Command R+ | 企业级RAG优化 | $3/1M tokens | [文档](https://docs.cohere.com) |
| **阿里云** | 通义千问 (Qwen-Max) | 中文能力强，性价比高 | ¥0.02/千tokens | [文档](https://help.aliyun.com/zh/dashscope/) |
| **百度** | 文心一言 (ERNIE 4.0) | 中文理解优秀 | ¥0.12/千tokens | [文档](https://cloud.baidu.com/doc/WENXINWORKSHOP) |
| **智谱AI** | GLM-4 | 中英双语，128K上下文 | ¥0.1/千tokens | [文档](https://open.bigmodel.cn/dev/api) |
| **月之暗面** | Kimi | 200K超长上下文 | ¥0.012/千tokens | [文档](https://platform.moonshot.cn/docs) |
| **MiniMax** | abab6.5 | 多模态，API稳定 | ¥0.015/千tokens | [文档](https://api.minimax.chat/document) |
| **零一万物** | Yi-Large | 开源友好，性能均衡 | ¥0.02/千tokens | [文档](https://platform.lingyiwanwu.com/docs) |
| **深度求索** | DeepSeek-V3 | 超高性价比，MoE架构 | ¥1/1M tokens | [文档](https://platform.deepseek.com/api-docs) |
| **字节跳动** | 豆包 (Doubao) | 多场景优化 | ¥0.0008/千tokens | [文档](https://www.volcengine.com/docs/82379) |

### 开源模型托管

| 平台 | 支持模型 | 特点 | 定价 |
|------|----------|------|------|
| **Together AI** | Llama 3.1, Mixtral, Qwen | 高性能推理，低延迟 | $0.2-2/1M tokens |
| **Fireworks AI** | 70+ 开源模型 | 最快推理速度 | $0.2-1/1M tokens |
| **Groq** | Llama 3, Mixtral | 极速推理 (LPU) | $0.27-0.7/1M tokens |
| **Replicate** | 开源模型集合 | 按需付费，易于部署 | $0.0001/秒起 |
| **Hugging Face** | 全部开源模型 | 生态完整 | 免费-$0.06/小时 |
| **Modal** | 任意模型 | Serverless GPU | $0.001/秒 |
| **硅基流动** | Qwen, GLM, Llama | 国内访问友好 | ¥0.005/千tokens |

### 开源模型 (自部署)

| 模型 | 参数量 | 许可证 | 特点 | 下载 |
|------|--------|--------|------|------|
| **Llama 3.1** | 8B-405B | Meta License | Meta最新，性能强劲 | [HuggingFace](https://huggingface.co/meta-llama) |
| **Qwen 2.5** | 0.5B-72B | Apache 2.0 | 中文最佳开源 | [HuggingFace](https://huggingface.co/Qwen) |
| **Mistral** | 7B-8x22B | Apache 2.0 | 高效MoE架构 | [HuggingFace](https://huggingface.co/mistralai) |
| **DeepSeek-V3** | 671B (MoE) | MIT | 性价比之王 | [HuggingFace](https://huggingface.co/deepseek-ai) |
| **Yi-1.5** | 6B-34B | Apache 2.0 | 双语能力均衡 | [HuggingFace](https://huggingface.co/01-ai) |
| **Phi-3** | 3.8B-14B | MIT | 微软小模型 | [HuggingFace](https://huggingface.co/microsoft) |
| **Gemma 2** | 2B-27B | Gemma License | Google开源 | [HuggingFace](https://huggingface.co/google) |

---

## 🎨 图像生成

### 文生图 (Text-to-Image)

| 服务 | 模型 | 特点 | 定价 | API文档 |
|------|------|------|------|---------|
| **Midjourney** | V6.1 | 艺术风格最佳 | $10-60/月 | [文档](https://docs.midjourney.com) |
| **OpenAI** | DALL-E 3 | GPT集成，理解精准 | $0.04-0.12/图 | [文档](https://platform.openai.com/docs/guides/images) |
| **Stability AI** | SDXL, SD3 | 开源可控，生态丰富 | $0.002-0.065/图 | [文档](https://platform.stability.ai/docs) |
| **Black Forest Labs** | FLUX.1 Pro/Dev | 最新SOTA，细节惊艳 | $0.055/图 | [文档](https://docs.bfl.ml) |
| **Ideogram** | Ideogram 2.0 | 文字渲染最强 | $7-48/月 | [文档](https://developer.ideogram.ai) |
| **Leonardo.AI** | Phoenix, Kino | 游戏美术专长 | $10-60/月 | [文档](https://docs.leonardo.ai) |
| **Recraft** | V3 | 矢量图专家 | $20/月起 | [文档](https://www.recraft.ai/docs) |
| **阿里云** | 通义万相 | 国内访问快 | ¥0.16/图 | [文档](https://help.aliyun.com/zh/dashscope/developer-reference/tongyi-wanxiang) |
| **百度** | 文心一格 | 中文理解好 | ¥0.2/图 | [文档](https://wenxin.baidu.com/moduleApi/ernieVilg) |

### 图像编辑与增强

| 服务 | 功能 | 特点 | 定价 |
|------|------|------|------|
| **Clipdrop** | 背景移除、扩图 | Stability旗下 | 免费-$13/月 |
| **Remove.bg** | 背景移除 | 专业抠图 | $0.2/图起 |
| **Photoroom** | 产品图编辑 | 电商专用 | $9.99/月起 |
| **Topaz Labs** | 超分辨率、降噪 | 专业图像处理 | $199一次性 |
| **Magnific AI** | 图像放大增强 | 细节重建 | $39/月起 |
| **Krea AI** | 实时生成 | 快速迭代 | $24/月起 |

### 开源模型 (自部署)

| 模型 | 类型 | 显存需求 | 仓库 |
|------|------|----------|------|
| **FLUX.1 Dev** | 文生图 | 24GB+ | [GitHub](https://github.com/black-forest-labs/flux) |
| **Stable Diffusion 3** | 文生图 | 16GB+ | [HuggingFace](https://huggingface.co/stabilityai/stable-diffusion-3-medium) |
| **SDXL** | 文生图 | 12GB+ | [HuggingFace](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) |
| **ControlNet** | 可控生成 | 8GB+ | [GitHub](https://github.com/lllyasviel/ControlNet) |
| **IP-Adapter** | 风格迁移 | 8GB+ | [GitHub](https://github.com/tencent-ailab/IP-Adapter) |
| **InstantID** | 人脸保持 | 12GB+ | [GitHub](https://github.com/InstantID/InstantID) |

---

## 🎵 音频与语音

### 语音识别 (Speech-to-Text)

| 服务 | 模型 | 支持语言 | 定价 | API文档 |
|------|------|----------|------|---------|
| **OpenAI** | Whisper | 99种语言 | $0.006/分钟 | [文档](https://platform.openai.com/docs/guides/speech-to-text) |
| **Deepgram** | Nova-2 | 36种语言 | $0.0043/分钟 | [文档](https://developers.deepgram.com) |
| **AssemblyAI** | Universal-2 | 多语言 | $0.00025/秒 | [文档](https://www.assemblyai.com/docs) |
| **Google Cloud** | Speech-to-Text | 125种语言 | $0.006/15秒 | [文档](https://cloud.google.com/speech-to-text/docs) |
| **Azure** | Speech Services | 100+语言 | $1/小时 | [文档](https://learn.microsoft.com/en-us/azure/cognitive-services/speech-service/) |
| **讯飞** | 语音识别 | 中文最佳 | ¥0.33/千次 | [文档](https://www.xfyun.cn/doc/asr/voicedictation/API.html) |

### 语音合成 (Text-to-Speech)

| 服务 | 特点 | 声音数量 | 定价 | API文档 |
|------|------|----------|------|---------|
| **ElevenLabs** | 最自然音质 | 3000+声音 | $5-330/月 | [文档](https://elevenlabs.io/docs) |
| **OpenAI** | GPT集成 | 6种声音 | $15/1M字符 | [文档](https://platform.openai.com/docs/guides/text-to-speech) |
| **Play.ht** | 声音克隆 | 900+声音 | $29/月起 | [文档](https://docs.play.ht) |
| **Resemble AI** | 声音克隆 | 自定义 | $0.006/秒 | [文档](https://docs.resemble.ai) |
| **Murf AI** | 商用配音 | 120+声音 | $19/月起 | [文档](https://murf.ai/api) |
| **Cartesia** | 超低延迟 | 多语言 | $15/1M字符 | [文档](https://docs.cartesia.ai) |
| **Azure** | 企业级 | 400+声音 | $15/1M字符 | [文档](https://learn.microsoft.com/en-us/azure/cognitive-services/speech-service/) |
| **火山引擎** | 国内优选 | 300+声音 | ¥2/万字符 | [文档](https://www.volcengine.com/docs/6561) |

### 音乐生成

| 服务 | 类型 | 特点 | 定价 | API |
|------|------|------|------|-----|
| **Suno** | 歌曲生成 | 完整歌曲+人声 | $8-48/月 | [文档](https://suno.com/api) |
| **Udio** | 歌曲生成 | 高保真音质 | $10-30/月 | 开发中 |
| **Stable Audio** | 音乐/音效 | Stability旗下 | $11.99/月 | [文档](https://platform.stability.ai/docs/api-reference#tag/Audio) |
| **AIVA** | 配乐生成 | 古典/电影配乐 | €15/月起 | [文档](https://www.aiva.ai/api) |
| **Mubert** | 背景音乐 | 无限生成 | $14/月起 | [文档](https://mubert.com/render/api) |
| **Beatoven** | 免版税音乐 | 情绪驱动 | $20/月起 | [文档](https://www.beatoven.ai/api) |

### 音频增强与处理

| 服务 | 功能 | 定价 |
|------|------|------|
| **Adobe Podcast** | 降噪、增强 | 免费 |
| **Descript** | 全流程编辑 | $12/月起 |
| **Auphonic** | 自动母带 | €2/小时 |
| **Krisp** | 实时降噪 | $8/月 |

---

## 🎬 视频生成

### 文生视频 (Text-to-Video)

| 服务 | 模型 | 时长 | 分辨率 | 定价 | 文档 |
|------|------|------|--------|------|------|
| **OpenAI** | Sora | 60秒 | 1080p | 邀请制 | [文档](https://openai.com/sora) |
| **Google** | Veo 2 | 2分钟 | 4K | 邀请制 | [文档](https://deepmind.google/technologies/veo) |
| **Runway** | Gen-3 Alpha | 10秒 | 1080p | $15-95/月 | [文档](https://docs.runwayml.com) |
| **Pika** | Pika 1.5 | 4秒 | 1080p | $8-58/月 | [文档](https://pika.art) |
| **Luma AI** | Dream Machine | 5秒 | 1080p | $23.99/月起 | [文档](https://lumalabs.ai/dream-machine/api) |
| **Kling AI** | Kling 1.5 | 10秒 | 1080p | ¥66/月起 | [文档](https://klingai.kuaishou.com) |
| **Minimax** | Video-01 | 6秒 | 1280×720 | API定价 | [文档](https://www.minimaxi.com) |
| **字节** | 即梦AI | 5秒 | 1080p | 免费体验 | [文档](https://jimeng.jianying.com) |
| **智谱** | CogVideoX | 6秒 | 720p | ¥0.5/次 | [文档](https://open.bigmodel.cn) |

### 图生视频 (Image-to-Video)

| 服务 | 特点 | 定价 |
|------|------|------|
| **Runway Gen-3** | 运动控制强 | $0.05/秒 |
| **Pika** | 风格一致性好 | $0.04/秒 |
| **Stable Video** | 开源可部署 | 免费/API价格 |
| **Luma AI** | 相机控制 | $0.035/秒 |
| **Haiper** | 快速生成 | $9.99/月起 |

### 视频编辑与增强

| 服务 | 功能 | 特点 | 定价 |
|------|------|------|------|
| **Runway** | 全能编辑 | AI一体化平台 | $15/月起 |
| **Descript** | 文字编辑视频 | 像编辑文档一样 | $12/月起 |
| **Kapwing** | 在线编辑 | 协作友好 | $16/月起 |
| **HeyGen** | 数字人 | 口型同步 | $24/月起 |
| **Synthesia** | 数字人 | 企业级 | $22/月起 |
| **D-ID** | 数字人 | 照片驱动 | $5.9/月起 |
| **Topaz Video AI** | 超分辨率 | 本地处理 | $299一次性 |

---

## 🧊 3D 生成

### 3D模型生成

| 服务 | 输入类型 | 输出格式 | 定价 | 文档 |
|------|----------|----------|------|------|
| **Meshy** | 文本/图像 | GLB, FBX, OBJ | $16/月起 | [文档](https://docs.meshy.ai) |
| **Tripo AI** | 文本/图像 | GLB, OBJ | $9.9/月起 | [文档](https://www.tripo3d.ai) |
| **Luma AI Genie** | 文本 | GLB | $23.99/月起 | [文档](https://lumalabs.ai/genie) |
| **Rodin Gen-1** | 文本/图像 | 多格式 | $20/月起 | [文档](https://hyperhuman.deemos.com) |
| **CSM AI** | 图像 | GLB | $20/月起 | [文档](https://csm.ai) |
| **Kaedim** | 图像 | 游戏资产 | $149/月起 | [文档](https://www.kaedim3d.com) |

### 3D场景与扫描

| 服务 | 功能 | 用途 |
|------|------|------|
| **Luma AI** | NeRF/3D高斯 | 场景捕捉 |
| **Polycam** | 3D扫描 | 移动端扫描 |
| **Matterport** | 空间捕捉 | 室内场景 |
| **RealityCapture** | 摄影测量 | 专业扫描 |

### 开源模型

| 模型 | 类型 | 仓库 |
|------|------|------|
| **OpenLRM** | 单图转3D | [GitHub](https://github.com/3DTopia/OpenLRM) |
| **TripoSR** | 快速重建 | [GitHub](https://github.com/VAST-AI-Research/TripoSR) |
| **InstantMesh** | 多视角生成 | [GitHub](https://github.com/TencentARC/InstantMesh) |
| **Wonder3D** | 单图转3D | [GitHub](https://github.com/xxlong0/Wonder3D) |
| **Zero123++** | 多视角生成 | [GitHub](https://github.com/SUDO-AI-3D/zero123plus) |

---

## 💻 代码生成

### 代码助手

| 服务 | 模型 | 集成 | 定价 | 文档 |
|------|------|------|------|------|
| **GitHub Copilot** | GPT-4 + 专有 | VS Code, JetBrains | $10-39/月 | [文档](https://docs.github.com/copilot) |
| **Cursor** | Claude/GPT | 专用IDE | $20-40/月 | [文档](https://docs.cursor.com) |
| **Codeium** | 专有模型 | 全平台 | 免费-$15/月 | [文档](https://codeium.com/docs) |
| **Amazon CodeWhisperer** | 专有模型 | VS Code, JetBrains | 免费-$19/月 | [文档](https://docs.aws.amazon.com/codewhisperer/) |
| **Tabnine** | 专有模型 | 全平台 | $12/月起 | [文档](https://docs.tabnine.com) |
| **Replit AI** | 专有模型 | Replit | $7-20/月 | [文档](https://docs.replit.com) |
| **Sourcegraph Cody** | Claude/GPT | 全平台 | $9/月起 | [文档](https://sourcegraph.com/docs/cody) |

### 代码专用模型

| 模型 | 提供商 | 上下文 | 特点 |
|------|--------|--------|------|
| **Claude 4** | Anthropic | 200K | 长上下文代码理解 |
| **GPT-4o** | OpenAI | 128K | 全能型 |
| **DeepSeek Coder V2** | DeepSeek | 128K | 开源最强 |
| **CodeLlama** | Meta | 100K | 开源经典 |
| **StarCoder 2** | BigCode | 16K | 开源协作 |
| **Qwen2.5-Coder** | 阿里 | 128K | 中文优化 |

---

## 🔍 多模态模型

### 视觉-语言模型 (VLM)

| 模型 | 提供商 | 能力 | 定价 |
|------|--------|------|------|
| **GPT-4o** | OpenAI | 图像理解、生成 | $2.5/1M tokens |
| **Claude 4 Opus** | Anthropic | 图像分析、文档理解 | $15/1M tokens |
| **Gemini 2.0** | Google | 原生多模态 | $1.25-5/1M tokens |
| **Qwen-VL-Max** | 阿里 | 中文图像理解 | ¥0.02/千tokens |
| **GLM-4V** | 智谱 | 视频理解 | ¥0.05/千tokens |

### 文档理解

| 服务 | 功能 | 定价 |
|------|------|------|
| **Azure Document Intelligence** | OCR + 结构化 | $1.50/千页 |
| **Google Document AI** | 全类型文档 | $1.50/千页 |
| **Amazon Textract** | 表格提取 | $1.50/千页 |
| **Mathpix** | 数学公式OCR | $0.004/页 |
| **LlamaIndex** | 文档解析 | 开源 |

---

## 🛠️ AI 开发平台

### 开发框架

| 平台 | 用途 | 特点 | 链接 |
|------|------|------|------|
| **LangChain** | LLM应用开发 | 生态最大 | [GitHub](https://github.com/langchain-ai/langchain) |
| **LlamaIndex** | RAG框架 | 数据连接专家 | [GitHub](https://github.com/run-llama/llama_index) |
| **Haystack** | NLP Pipeline | 企业级 | [GitHub](https://github.com/deepset-ai/haystack) |
| **Semantic Kernel** | .NET/Python | 微软出品 | [GitHub](https://github.com/microsoft/semantic-kernel) |
| **Dify** | 低代码平台 | 可视化编排 | [GitHub](https://github.com/langgenius/dify) |
| **FastGPT** | 知识库问答 | 开箱即用 | [GitHub](https://github.com/labring/FastGPT) |
| **Flowise** | 可视化构建 | 无代码 | [GitHub](https://github.com/FlowiseAI/Flowise) |

### 推理部署

| 工具 | 用途 | 特点 |
|------|------|------|
| **vLLM** | 高性能推理 | PagedAttention | [GitHub](https://github.com/vllm-project/vllm) |
| **TensorRT-LLM** | NVIDIA优化 | 最快推理 | [GitHub](https://github.com/NVIDIA/TensorRT-LLM) |
| **llama.cpp** | CPU推理 | 量化高手 | [GitHub](https://github.com/ggerganov/llama.cpp) |
| **Ollama** | 本地部署 | 极简易用 | [GitHub](https://github.com/ollama/ollama) |
| **LocalAI** | 本地API | OpenAI兼容 | [GitHub](https://github.com/mudler/LocalAI) |
| **LMDeploy** | 国产优化 | 商汤出品 | [GitHub](https://github.com/InternLM/lmdeploy) |

### 微调训练

| 工具 | 用途 | 链接 |
|------|------|------|
| **Axolotl** | 全能微调 | [GitHub](https://github.com/OpenAccess-AI-Collective/axolotl) |
| **LLaMA-Factory** | 中文友好 | [GitHub](https://github.com/hiyouga/LLaMA-Factory) |
| **Unsloth** | 2x加速 | [GitHub](https://github.com/unslothai/unsloth) |
| **PEFT** | 参数高效 | [GitHub](https://github.com/huggingface/peft) |

---

## 🔗 API 聚合服务

### 统一网关

| 服务 | 支持模型数 | 特点 | 定价 |
|------|------------|------|------|
| **OpenRouter** | 200+ | 智能路由 | 各模型原价+20% |
| **PortKey** | 100+ | 可观测性 | $49/月起 |
| **LiteLLM** | 100+ | 开源代理 | 开源免费 |
| **Helicone** | 50+ | 日志分析 | 免费-$500/月 |
| **One API** | 主流模型 | 开源自建 | 开源免费 |
| **JiuRelay** | 20+ (Claude/GPT-4o/Gemini/DeepSeek/GLM/Kimi/Qwen) | 零注册·每小时自动刷新API Key·OpenAI/Anthropic兼容 | 免费 |

### API 管理

| 服务 | 功能 |
|------|------|
| **Kong** | API网关 |
| **Tyk** | 全生命周期 |
| **AWS API Gateway** | 云原生 |

---

## 📊 向量数据库

| 数据库 | 类型 | 特点 | 定价 |
|--------|------|------|------|
| **Pinecone** | 托管 | 开箱即用，极速 | 免费-$70/月起 |
| **Weaviate** | 托管/自建 | 多模态原生 | 免费-$25/月起 |
| **Milvus** | 自建 | 开源强大 | 开源免费 |
| **Qdrant** | 托管/自建 | Rust高性能 | 免费-$25/月起 |
| **Chroma** | 自建 | 轻量易用 | 开源免费 |
| **LanceDB** | 嵌入式 | Serverless | 开源免费 |
| **pgvector** | PostgreSQL | SQL友好 | 开源免费 |
| **Supabase** | 托管pg | 全栈友好 | 免费-$25/月起 |

---

## 🧠 AI Agent 框架

| 框架 | 用途 | 特点 | 链接 |
|------|------|------|------|
| **AutoGPT** | 自主Agent | 经典先驱 | [GitHub](https://github.com/Significant-Gravitas/AutoGPT) |
| **CrewAI** | 多Agent协作 | 易于编排 | [GitHub](https://github.com/joaomdmoura/crewAI) |
| **AutoGen** | 微软出品 | 对话式Agent | [GitHub](https://github.com/microsoft/autogen) |
| **AgentGPT** | Web UI | 可视化 | [GitHub](https://github.com/reworkd/AgentGPT) |
| **MetaGPT** | 软件公司模拟 | 角色扮演 | [GitHub](https://github.com/geekan/MetaGPT) |
| **OpenDevin** | 编程Agent | 全栈开发 | [GitHub](https://github.com/OpenDevin/OpenDevin) |
| **SWE-agent** | 代码修复 | Issue解决 | [GitHub](https://github.com/princeton-nlp/SWE-agent) |
| **Claude Code** | CLI助手 | Anthropic官方 | [GitHub](https://github.com/anthropics/claude-code) |

---

## 📝 提示工程

### 工具

| 工具 | 用途 | 链接 |
|------|------|------|
| **PromptPerfect** | 提示优化 | [链接](https://promptperfect.jina.ai) |
| **Promptbase** | 提示市场 | [链接](https://promptbase.com) |
| **PromptLayer** | 版本管理 | [链接](https://promptlayer.com) |
| **Langfuse** | 提示追踪 | [GitHub](https://github.com/langfuse/langfuse) |
| **Promptfoo** | 提示测试 | [GitHub](https://github.com/promptfoo/promptfoo) |

### 学习资源

| 资源 | 类型 | 链接 |
|------|------|------|
| **Prompt Engineering Guide** | 教程 | [链接](https://www.promptingguide.ai) |
| **Learn Prompting** | 课程 | [链接](https://learnprompting.org) |
| **OpenAI Cookbook** | 示例 | [GitHub](https://github.com/openai/openai-cookbook) |
| **Anthropic Cookbook** | 示例 | [GitHub](https://github.com/anthropics/anthropic-cookbook) |

---

## 💰 定价对比

### LLM 定价 (USD/1M tokens)

| 模型 | 输入 | 输出 | 上下文 |
|------|------|------|--------|
| GPT-4o | $2.50 | $10.00 | 128K |
| GPT-4o-mini | $0.15 | $0.60 | 128K |
| Claude Opus 4 | $15.00 | $75.00 | 200K |
| Claude Sonnet 4 | $3.00 | $15.00 | 200K |
| Gemini 1.5 Pro | $1.25 | $5.00 | 1M |
| Gemini 1.5 Flash | $0.075 | $0.30 | 1M |
| DeepSeek-V3 | $0.27 | $1.10 | 64K |
| Llama 3.1 405B (Together) | $3.50 | $3.50 | 128K |
| Qwen-Max | ¥0.02 | ¥0.06 | 32K |

### 图像生成定价

| 服务 | 标准图 | 高清图 |
|------|--------|--------|
| DALL-E 3 | $0.040 | $0.080 |
| Midjourney | ~$0.04 | ~$0.08 |
| Stable Diffusion | $0.002 | $0.010 |
| FLUX.1 Pro | $0.055 | $0.055 |

---

## 📚 学习资源

### 官方文档

- [OpenAI API 文档](https://platform.openai.com/docs)
- [Anthropic Claude 文档](https://docs.anthropic.com)
- [Google AI 文档](https://ai.google.dev)
- [Hugging Face 文档](https://huggingface.co/docs)

### 教程与课程

- [DeepLearning.AI 短课程](https://www.deeplearning.ai/short-courses/)
- [Fast.ai 实践课程](https://www.fast.ai)
- [Hugging Face 课程](https://huggingface.co/learn)
- [LangChain 教程](https://python.langchain.com/docs/tutorials/)

### 社区

- [Hugging Face 社区](https://huggingface.co/spaces)
- [Reddit r/MachineLearning](https://reddit.com/r/MachineLearning)
- [Reddit r/LocalLLaMA](https://reddit.com/r/LocalLLaMA)
- [Discord AI 服务器](https://discord.gg/openai)

### 博客与新闻

- [OpenAI Blog](https://openai.com/blog)
- [Anthropic Research](https://www.anthropic.com/research)
- [Google AI Blog](https://ai.googleblog.com)
- [The Gradient](https://thegradient.pub)
- [Machine Learning Mastery](https://machinelearningmastery.com)

---

## 🤝 贡献指南

欢迎贡献！请遵循以下步骤：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingAPI`)
3. 提交更改 (`git commit -m 'Add some AmazingAPI'`)
4. 推送到分支 (`git push origin feature/AmazingAPI`)
5. 开启 Pull Request

### 贡献规范

- 确保链接有效且指向官方来源
- 添加准确的定价信息（如有）
- 保持格式一致
- 简洁描述 API 特点

---

## 📜 许可证

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

本作品采用 [CC0 1.0 通用 (CC0 1.0) 公共领域贡献](https://creativecommons.org/publicdomain/zero/1.0/deed.zh) 许可协议。

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=your-username/awesome-aigc-api&type=Date)](https://star-history.com/#your-username/awesome-aigc-api&Date)

---

<p align="center">
  <b>如果这个项目对你有帮助，请给一个 ⭐ Star 支持！</b>
</p>
朋友们现在的Tardis API是solo 1200每月的档位，年付年付！（14400美元折合人民币10万多人民币）
现货、期货、期权的数据都有啦！需要数据的联系微信a13479004101，代下载每一T收费249，单次最低99。

致富证券可能是一张内地身份证5分钟线上开户美港股的最后一台车了。
开户奖励很丰厚，总价值高达HK$8,800，包括现金券、返现、股票和转仓回赠。推荐好友还能额外拿钱，上不封顶。具体奖励有：1. 开户直接拿HK$200现金券+交易券；2. 入金最高返HK$1,300，还送NVIDIA股票；3. 转仓最高回赠HK$7,000；4. 推荐好友每成功一个得HK$300。

注意需要通过我的邀请码XC6774（二维码：https://image2url.com/r2/default/images/1770021823559-f8b6c7cb-d63d-4b01-9ead-48455da15c08.png或者https://mp.weixin.qq.com/s/NnIA1hszlLCyQ6BVxTmMAw）注册才有数千额外奖励QAQ。

致富支持大陆用户无港卡开户 ，可尝试用工商银行等快速入金，需开户7天内入金1万港币等值的前才有上述奖励。

致富chief.apk
链接: https://pan.baidu.com/s/1gpI4JSYY6MwZqP8Ywor9Tw?pwd=hmec 提取码: hmec

![32ed3917f1f7f20f3e561e3b386da68e](https://github.com/user-attachments/assets/e6ad42c2-3bd1-4426-a4ac-53458cf2ce84)
![f2ded2c901a4e731b32d4addcce25f3c](https://github.com/user-attachments/assets/10d5fefd-a939-435a-b252-ec29f2bbbbea)
![微信图片_20260203141110_215_152](https://github.com/user-attachments/assets/bced6473-80cd-4569-9d20-44c46ffde382)
![微信图片_20260203141111_216_152](https://github.com/user-attachments/assets/320f2928-8201-4977-b81d-9dd47f94c48f)
