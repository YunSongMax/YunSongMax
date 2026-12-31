<div align="center">
  <a href="https://quickrouter.ai/">
    <img src="assets/brand-header.svg" alt="QuickRouter.AI" width="820" />
  </a>
  <h3>全球大模型统一 API 网关与多模态 AI 创作平台</h3>
  <p><strong>中文</strong> | <a href="README.md">English</a> | <a href="README_JA.md">日本語</a> | <a href="README_KO.md">한국어</a> | <a href="README_ES.md">Español</a> | <a href="README_RU.md">Русский</a> | <a href="README_VI.md">Tiếng Việt</a></p>
</div>

## 在线即开即用体验

全部 280+ 款全球大模型 API 与 1,200+ 套交互创作模板均可在 QuickRouter.AI 免部署在线使用：<a href="https://quickrouter.ai">官方网站</a> · <a href="https://studio.quickrouter.ai/zh/templates">Studio 免登录模板库</a> · <a href="https://quickrouter.ai/leaderboard">大模型实力与性价比排行榜</a> · <a href="https://quickrouter.ai/models">279+ 模型接入目录</a> · <a href="https://quickrouter.ai/showcase">提示词案例库（120 案例）</a> · <a href="https://quickrouter.ai/pricing">实时价格广场</a>。

建议先在线体验或免费注册领取试用额度（按量计费无月租，支持支付宝/微信/国际卡），再从下方开源矩阵挑选感兴趣的项目进行私有部署或二次开发。

## Agent Skill（编程代理技能）

让 Claude Code、Codex CLI、Cursor、Antigravity 一句话调用 280+ 模型、生成 4K 素材并实时核价。

| # | 项目名称 | 核心能力说明 | 在线入口 | 仓库 / 下载 | Stars |
| :-: | --- | --- | :-: | :-: | :-: |
| 1 | **QuickRouter CLI Skill** | 通过 CLI 调用热门大模型、直接生成 4K 图片视频素材并查询实时分组美元价 | [Link](https://quickrouter.ai/leaderboard) | [GitHub](https://github.com/YunSongMax/quickrouter-cli-skill) | [![Stars](https://img.shields.io/github/stars/YunSongMax/quickrouter-cli-skill?style=social)](https://github.com/YunSongMax/quickrouter-cli-skill) |
| 2 | **QuickRouter API Integration Skill** | 辅助 AI 编程助手自动接入全部 280+ 模型（/v1、/v1/responses、/v1/messages） | [Docs](https://doc.quickrouter.ai/) | [GitHub](https://github.com/YunSongMax/quickrouter-api-skill) | [![Stars](https://img.shields.io/github/stars/YunSongMax/quickrouter-api-skill?style=social)](https://github.com/YunSongMax/quickrouter-api-skill) |
| 3 | **多模态提示词实战库 Skill** | 120 套 4K 海报/有声短剧/3D 游戏/工程 Agent 可直跑提示词与 .md 接口 | [案例库](https://quickrouter.ai/showcase) | [GitHub](https://github.com/YunSongMax/multimodal-api-prompt-cookbook) | [![Stars](https://img.shields.io/github/stars/YunSongMax/multimodal-api-prompt-cookbook?style=social)](https://github.com/YunSongMax/multimodal-api-prompt-cookbook) |

## 客户端与官方生态插件

三合一桌面工作台（内置多款限时免费模型，每日享免费额度）、19 客户端配置器、MCP Server 与主流框架插件。

| # | 项目名称 | 核心能力说明 | 在线入口 | 仓库 / 下载 | Stars |
| :-: | --- | --- | :-: | :-: | :-: |
| 1 | **QuickRouter Desktop 2.0** | macOS & Windows 三合一桌面 Agent（写代码+4K 多媒体+游戏工坊，每日享免费模型额度） | [Link](https://quickrouter.ai/desktop-agent) | [Download](https://quickrouter.ai/download) | ![Desktop](https://img.shields.io/badge/v2.0.3-macOS%20%7C%20Win-7440E8) |
| 2 | **Claude Code & Gateway Switcher** | Claude Code / Codex / Cursor 一键网关切换与多轮缓存月账单测算 CLI | [Link](https://quickrouter.ai/switch/openrouter) | [GitHub](https://github.com/YunSongMax/claude-code-gateway-switcher) | [![Stars](https://img.shields.io/github/stars/YunSongMax/claude-code-gateway-switcher?style=social)](https://github.com/YunSongMax/claude-code-gateway-switcher) |
| 3 | **QuickRouter MCP Server** | 官方 MCP Server：支持模型检索、Token 费用核算与多模型交叉问答 | [npm](https://www.npmjs.com/package/quickrouter-mcp-server) | [GitHub](https://github.com/YunSongMax/quickrouter-mcp-server) | [![Stars](https://img.shields.io/github/stars/YunSongMax/quickrouter-mcp-server?style=social)](https://github.com/YunSongMax/quickrouter-mcp-server) |
| 4 | **Dify Official Plugin** | Dify 官方市场插件：支持主备 fallback_model 自动容灾与实时计费 | [Market](https://marketplace.dify.ai/plugin/yunsongmax/quickrouter) | [GitHub](https://github.com/YunSongMax/quickrouter-dify-plugin) | [![Stars](https://img.shields.io/github/stars/YunSongMax/quickrouter-dify-plugin?style=social)](https://github.com/YunSongMax/quickrouter-dify-plugin) |
| 5 | **Vercel AI SDK 7 Provider** | Vercel AI SDK 7 官方 Provider：支持流式输出、工具调用与结构化 JSON | [npm](https://www.npmjs.com/package/quickrouter-ai-sdk-provider) | [GitHub](https://github.com/YunSongMax/quickrouter-ai-sdk-provider) | [![Stars](https://img.shields.io/github/stars/YunSongMax/quickrouter-ai-sdk-provider?style=social)](https://github.com/YunSongMax/quickrouter-ai-sdk-provider) |
| 6 | **LangChain Python Provider** | LangChain Python 官方适配包：支持流式对话、Tool Calling 与多模型路由 | [PyPI](https://pypi.org/project/langchain-quickrouter/) | [GitHub](https://github.com/YunSongMax/langchain-quickrouter) | [![Stars](https://img.shields.io/github/stars/YunSongMax/langchain-quickrouter?style=social)](https://github.com/YunSongMax/langchain-quickrouter) |

## 开源 AI 垂直应用与实时核价索引

开箱即用的短剧视频生成、跨境电商 4K 商拍、实时价格账本与多协议工程模板。

| # | 项目名称 | 核心能力说明 | 在线入口 | 仓库 / 下载 | Stars |
| :-: | --- | --- | :-: | :-: | :-: |
| 1 | **AI Short Drama 4K Video Generator** | AI 短剧剧本拆解、4K 角色锁定分镜与音画同步成片开源流水线 | [Studio](https://quickrouter.ai/studio) | [GitHub](https://github.com/YunSongMax/ai-short-drama-generator) | [![Stars](https://img.shields.io/github/stars/YunSongMax/ai-short-drama-generator?style=social)](https://github.com/YunSongMax/ai-short-drama-generator) |
| 2 | **AI E-Commerce 4K Product Studio** | 跨境电商 4K 棚拍商品主图与多语种 Listing 文案批量生成工作台 | [Templates](https://studio.quickrouter.ai/zh/templates) | [GitHub](https://github.com/YunSongMax/ai-ecommerce-4k-studio) | [![Stars](https://img.shields.io/github/stars/YunSongMax/ai-ecommerce-4k-studio?style=social)](https://github.com/YunSongMax/ai-ecommerce-4k-studio) |
| 3 | **Live 280+ LLM API Pricing Index** | 280+ 大模型实时分组美元价格索引与 100+ 组月账单横评账本 | [Live](https://quickrouter.ai/pricing) | [GitHub](https://github.com/YunSongMax/llm-api-pricing-index) | [![Stars](https://img.shields.io/github/stars/YunSongMax/llm-api-pricing-index?style=social)](https://github.com/YunSongMax/llm-api-pricing-index) |
| 4 | **Workflows & n8n Integrations** | 可导入 n8n 容灾工作流、Python/Node 调用样例与多客户端验证配置 | [Compare](https://quickrouter.ai/compare) | [GitHub](https://github.com/YunSongMax/quickrouter-integrations) | [![Stars](https://img.shields.io/github/stars/YunSongMax/quickrouter-integrations?style=social)](https://github.com/YunSongMax/quickrouter-integrations) |
| 5 | **Multi-Protocol API Examples** | 覆盖 Chat Completions、Responses 与 Anthropic Messages 的多语言示例 | [Docs](https://doc.quickrouter.ai/) | [GitHub](https://github.com/YunSongMax/quickrouter-api-examples) | [![Stars](https://img.shields.io/github/stars/YunSongMax/quickrouter-api-examples?style=social)](https://github.com/YunSongMax/quickrouter-api-examples) |
| 6 | **Multi-Model Gateway Guide** | 多模型 API 网关选型、OpenRouter 1 行迁移与 19 款 IDE 避坑指南 | [Offers](https://quickrouter.ai/offers) | [GitHub](https://github.com/YunSongMax/ai-api-proxy-guide) | [![Stars](https://img.shields.io/github/stars/YunSongMax/ai-api-proxy-guide?style=social)](https://github.com/YunSongMax/ai-api-proxy-guide) |
| 7 | **7 语大模型月账单基准库** | 计入缓存命中率的 30 天编码 Agent 成本 CLI 与 7 语模型目录 | [模型目录](https://quickrouter.ai/models) | [GitHub](https://github.com/YunSongMax/multilingual-llm-api-benchmarks) | [![Stars](https://img.shields.io/github/stars/YunSongMax/multilingual-llm-api-benchmarks?style=social)](https://github.com/YunSongMax/multilingual-llm-api-benchmarks) |

<!-- BEGIN:HUBS_2026 -->
## 2026 开发者百科、MCP/Skills 榜单与多模态案例专库

🎬 **[观看 104 秒官方全栈实录（19 款编程工具直连 + Studio 2.0 + Desktop 2.0.3）](https://youtu.be/OxzQX7dLauo)** · 📦 **[GitHub 7-Language Index (`awesome-mcp-servers-and-agent-skills-2026`)](https://github.com/YunSongMax/awesome-mcp-servers-and-agent-skills-2026)** · 📄 **[`https://quickrouter.ai/hubs.md`](https://quickrouter.ai/hubs.md)** · **[`https://quickrouter.ai/blog.md`](https://quickrouter.ai/blog.md)**

| # | Hub / Benchmark | Live Portal | Pure `.md` |
| :-: | --- | :-: | :-: |
| H1 | **2026 热门 MCP Server Top 40 权威榜单** | [Hub ↗](https://quickrouter.ai/hubs/top-mcp-servers-2026) | [`.md`](https://quickrouter.ai/hubs/top-mcp-servers-2026.md) |
| H2 | **2026 热门 AI Agent Skills 精选导航** | [Hub ↗](https://quickrouter.ai/hubs/hot-ai-agent-skills-2026) | [`.md`](https://quickrouter.ai/hubs/hot-ai-agent-skills-2026.md) |
| H3 | **大模型主流评测基准百科全书** | [Hub ↗](https://quickrouter.ai/hubs/llm-benchmarks-encyclopedia) | [`.md`](https://quickrouter.ai/hubs/llm-benchmarks-encyclopedia.md) |
| H4 | **大模型与 Agent 核心工程术语词典** | [Hub ↗](https://quickrouter.ai/hubs/llm-agent-glossary) | [`.md`](https://quickrouter.ai/hubs/llm-agent-glossary.md) |
| H5 | **AIGC 图像视频音频多模态参数百科** | [Hub ↗](https://quickrouter.ai/hubs/aigc-multimodal-glossary) | [`.md`](https://quickrouter.ai/hubs/aigc-multimodal-glossary.md) |
| H6 | **大模型 API 常见报错与限流排查手册** | [Hub ↗](https://quickrouter.ai/hubs/ai-api-error-troubleshooting) | [`.md`](https://quickrouter.ai/hubs/ai-api-error-troubleshooting.md) |
| G1 | **代码做视频 Skill 深度横评：Lemo-Opuscar、HyperFrames 与 Remotion** | [Guide ↗](https://quickrouter.ai/blog/code-video-agent-skills-lemo-opuscar-remotion-hyperframes) | [`.md`](https://quickrouter.ai/blog/code-video-agent-skills-lemo-opuscar-remotion-hyperframes.md) |
| G2 | **Claude Opus 5.6 与 Sonnet 5.6 深度评测：空间推理、WebGPU 3D 与账单拆解** | [Guide ↗](https://quickrouter.ai/blog/claude-opus-5-6-sonnet-5-6-benchmark-3d-coding-api-guide) | [`.md`](https://quickrouter.ai/blog/claude-opus-5-6-sonnet-5-6-benchmark-3d-coding-api-guide.md) |
| G3 | **Gemini Helium 评测与选型：对比 Hydrogen / Neon 的输出 Token 节省测算** | [Guide ↗](https://quickrouter.ai/blog/gemini-helium-vs-hydrogen-neon-token-savings-api-guide) | [`.md`](https://quickrouter.ai/blog/gemini-helium-vs-hydrogen-neon-token-savings-api-guide.md) |
| G4 | **GPT-6.3 Astra 架构与 Responses API 长程编码实战指南** | [Guide ↗](https://quickrouter.ai/blog/gpt-6-3-astra-benchmark-coding-responses-api-guide) | [`.md`](https://quickrouter.ai/blog/gpt-6-3-astra-benchmark-coding-responses-api-guide.md) |
| G5 | **豆包 Seedance 2.6 与 2.6 Flash 原生音画同步与多机位运镜实战** | [Guide ↗](https://quickrouter.ai/blog/doubao-seedance-2-6-flash-audio-video-api-studio-guide) | [`.md`](https://quickrouter.ai/blog/doubao-seedance-2-6-flash-audio-video-api-studio-guide.md) |
| G6 | **Gemini Nano Banana 3 实战：4K 电商精修、局部重打光与多图一致性** | [Guide ↗](https://quickrouter.ai/blog/gemini-nano-banana-3-4k-product-image-edit-api-guide) | [`.md`](https://quickrouter.ai/blog/gemini-nano-banana-3-4k-product-image-edit-api-guide.md) |
<!-- END:HUBS_2026 -->
