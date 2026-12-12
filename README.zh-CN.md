# Awesome GPT-6.3 Astra

GPT-6.3 Astra 相关资源合集：官方文档、接入教程、提示词写法、实测案例和基准成绩。模型于 2026 年 12 月 11 日由 OpenAI 发布。

**English**: [README.md](README.md)

收录截止 2026-12-12。价格、额度和产品行为变动快，进生产前请回官方页面复核。标注“厂商”的分数是 OpenAI 自报；独立评测单独注明。

## 目录

- [这个模型是什么](#这个模型是什么)
- [模型信息](#模型信息)
- [能做什么](#能做什么)
- [官方资源](#官方资源)
- [教程与接入](#教程与接入)
- [工具与 SDK](#工具与-sdk)
- [提示词](#提示词)
- [案例与实测](#案例与实测)
- [文章与评测](#文章与评测)
- [基准测试](#基准测试)
- [与 GPT-6.2 Astra 的区别](#与-gpt-62-astra-的区别)
- [限制与注意](#限制与注意)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 这个模型是什么

GPT-6.3 Astra 是 OpenAI 当前的旗舰推理模型，在 ChatGPT、Codex 和 API 里以 `gpt-6.3-astra` 这个 ID 提供，接替发布不到一个月的 GPT-6.2 Astra。

这一版有三处实质变化。它能直接“听”音频，把声音当 token 处理；看视频走一个叫 `video_read` 的新工具，不用先转成文字稿或抽帧。第二是 beta 的“持久模式”，一条请求可以连续跑几小时，最长 24 小时。第三是 API 价格和 6.2 完全一样，但 Plus、Pro、Business 的用量额度翻了三倍。

## 模型信息

| 项目 | 内容 |
|---|---|
| 发布日期 | 2026-12-11 |
| API 模型 ID | `gpt-6.3-astra` |
| 上一代 | GPT-6.2 Astra（2026-11-17） |
| 输入 | 文本、图像、音频；视频走 `video_read` 工具 |
| 输出 | 文本 |
| 上下文 | 1,050,000 tokens |
| 最大输入 / 输出 | 922,000 / 128,000 tokens |
| 知识截止 | 2026-05-18 |
| 推理强度 | `low`、`medium`、`high`、`xhigh`、`max` |
| 持久模式 | Beta，Codex 与 Responses API，截止时间最长 `24h` |
| 价格（每百万 tokens） | 输入 $8，缓存输入 $0.40，输出 $40 |
| 可用渠道 | ChatGPT Plus/Pro/Business/Edu/Enterprise、Codex、API、Azure AI Foundry |

## 能做什么

- **原生音视频理解。** 音频直接进模型，能听出语气变化和背景声；视频多帧一起编码，遇到关键片段可以回头用更高帧率重看。省掉了外部转录这一步。
- **持久模式。** 在 Codex 里点推理滑块旁的 ∞ 按钮，或输入 `/persistent`、`/goal`；在 Responses API 里设 `background: true`，挂上 `clock` 工具并给一个持久截止时间。开启后推理强度固定，token 消耗会明显上升。
- **写代码与长项目。** 会跟着仓库既有约定写，自己跑测试，失败后换个思路重试。Terminal-Bench 4.1 得分 67.3%，单任务约 $4.40（厂商口径）。
- **视觉设计与工程图。** 网页生成的盲评里约八成偏好它的结果；能把 3D 模型转成 2D 工程图，也能排电路板布局。
- **专业工作。** Vals Index v2.3 得分 71.7%，单任务 $15.94（厂商口径）。
- **速度与额度。** API 标准和快速模式都快了 25%；Plus、Pro、Business 额度为 6.2 的三倍。

## 官方资源

- [发布公告](https://openai.com/index/introducing-gpt-6-3-astra/)：能力说明、跑分表、定价和上线范围都在这一页。
- [系统卡](https://deploymentsafety.openai.com/gpt-6-3-astra)：Preparedness 分级、网络安全与生物评估、越狱和监控测试结果。
- [模型文档页](https://platform.openai.com/docs/models/gpt-6.3-astra)：上下文与 token 上限、模态、支持的工具、推理档位。
- [API 定价](https://openai.com/api/pricing/)：token 价格与各套餐额度。
- [ChatGPT 发布说明](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)：分批推送节奏、模型选择器行为、视频理解开放范围。
- [开发者公告帖](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/)：官方摘要加开发者提问。
- [Azure AI Foundry 模型页](https://ai.azure.com/catalog/models/gpt-6.3-astra)：托管版本信息，含 GA 状态、105 万上下文、5 月知识截止。

## 教程与接入

- [原生音频、视频与 24 小时持久模式](https://mer.vin/news/gpt-6-3-astra-native-audio-video-persistent-mode/)：Python 代码演示音频输入和视频工具，附官方建议的提示词精简方向。
- [在 API 里用持久模式](https://dev.to/epifive/gpt-63-astra-persistent-mode-what-it-is-and-how-to-use-it-in-the-api-2ao4)：可直接跑的 curl 请求，含 `background`、`clock` 工具和实验性截止参数。
- [GPT-6.3 Astra 深度实测](https://flaviocopes.com/gpt-6-3-astra/)：拿录屏报 bug、四组网页设计对比、编码任务和 24 小时模式的真实体验。
- [谁能用、持久模式怎么开](https://enjoy.dev/blog/gpt-6-3-astra/)：推送范围、Codex 操作步骤、`/persistent` 与 `/goal`，以及 token 成本提醒。

## 工具与 SDK

- [openai-python](https://github.com/openai/openai-python)：官方 Python SDK，支持 Responses API 的音频输入与后台任务。
- [openai-node](https://github.com/openai/openai-node)：官方 TypeScript/JavaScript SDK。
- [openai/codex](https://github.com/openai/codex)：Codex CLI 与应用，持久模式最先在这里上线。
- [Vercel AI Gateway 更新](https://vercel.com/changelog/gpt-6-3-astra-now-available-on-ai-gateway)：模型名 `openai/gpt-6.3-astra` 与 `-fast` 变体，附 AI SDK 调用示例。
- [vercel/ai](https://github.com/vercel/ai)：通过网关流式调用该模型的 AI SDK。
- [OpenRouter 模型页](https://openrouter.ai/openai/gpt-6.3-astra)：多家托管方的路由与价格对比。
- [LiteLLM OpenAI 接入文档](https://litellm.ai/docs/providers/openai)：在网关后面调用 `gpt-6.3-astra` 的代理配置。

## 提示词

- [在 Laravel 项目里验证过的提示词指南](https://news.sulat.com/2026/12/12/gpt-6-3-astra-prompting/)：核心就一句“先删再加”——把给旧模型写的格式、代码风格、设计规范逐条删掉，在同一批任务上对比。
- [发布解读与迁移检查清单](https://en.aistacknav.com/openai-gpt-6-3-astra-release-guide/)：前端与编码提示词该删什么，以及上线前的对比复核流程。

## 案例与实测

- [我曾讨厌 GPT-6.2，6.3 让我改观](https://www.lennysnewsletter.com/p/i-hated-gpt-62-gpt-63-astra-changed)：Claire Vo 用 70 个子 Agent 通宵清理三个仓库、删掉近 25 万行代码，也写清了哪些场景她仍会换模型。
- [Latent Space 发布速览](https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07)：把 3D 渲染、持久模式和单任务成本压缩成一页。
- [36kr 发布报道](https://36kr.com/p/4108533341095683)：中文视角的发布解读，提到那条宣传片本身由 Astra 制作。
- [Android Authority 报道](https://www.androidauthority.com/gpt-6-3-astra-3745840/)：解释“声音当 token”和多帧视频编码，以及网页设计盲评约八成的偏好结果。

## 文章与评测

- [The Decoder](https://the-decoder.com/openai-launches-gpt-6-3-astra-with-direct-audio-video-processing-and-a-day-long-persistent-mode/)：独立视角总结，AA 榜单第二、单任务成本约为对手四分之一。
- [Simon Willison 的链接笔记](https://simonwillison.net/2026/Dec/11/gpt-63-astra/)：短文，重点在 AA 的成本注脚和“额度三倍”为什么重要。
- [Hacker News 主帖](https://news.ycombinator.com/item?id=50857431)：1300 多分的发布讨论，主要是开发者实测和成本争论。
- [Unite.AI](https://www.unite.ai/openai-launches-gpt-6-3-astra-with-native-audio-and-video-perception/)：新模态的安全测试，包括个人数据类别得分下降这一点。
- [机器之心](https://www.jiqizhixin.com/articles/2026-12-12)：中文技术梳理，原生音视频、Terminal-Bench 成绩与定价。
- [WEEL](https://weel.co.jp/media/tech/gpt-6-3-astra/)：日文上手，用“一句提示词做一个 3D 浏览器游戏”做对照测试。

## 基准测试

- [Terminal-Bench 4.1 说明](https://www.tbench.ai/news/terminal-bench-4-1)：67.3% 这个数字用的是更新后的校验器，文中也给了 4.0 的重打分结果。
- [Artificial Analysis 模型页](https://artificialanalysis.ai/models/gpt-6-3-astra)：独立榜单位置、单次评测 $6.13、每题 11.7 分钟。
- [HN：落后 Fable 5.2 一分，成本约四分之一](https://news.ycombinator.com/item?id=50859326)：围绕“单位任务成本”而不是裸分展开的讨论帖。

## 与 GPT-6.2 Astra 的区别

- **输入模态。** 6.3 原生吃音频，视频走 `video_read` 工具；6.2 时代这两类要先转录或抽帧。
- **持久模式。** 6.3 新增，一条请求最长跑 24 小时。OpenAI 自报在一组公开数学难题上从 67.3%（max 档）提到 78.5%，KernelGen 1P 从 60.8% 提到 76.5%。
- **分数小涨、成本差距大。** Artificial Analysis 上它比 Claude Fable 5.2 低约 1 分，但每题消耗的输出 token 少得多；OpenAI 的说法是 Terminal-Bench 单任务成本约为 Fable 的十分之一。
- **同价更多量。** token 单价没变，Plus/Pro/Business 额度是 6.2 的三倍，API 服务速度快 25%。

## 限制与注意

- 没有开放权重，只能通过 ChatGPT、Codex、API 或 Azure 使用。
- 输出只有文本。它能看视频、听音频，但不生成视频或语音。
- 持久模式是 beta，目前只接受 `24h` 这一种截止时间，token 消耗可能远超普通请求。
- 音视频分析的可用性在 ChatGPT Work、Codex 和 API 客户端之间不一致，还受工作区设置影响。
- 系统卡把网络安全能力定在 Critical 档，涉及高风险安全请求时默认拒绝会更严，做安全工具要提前设计绕行方案。
- 大部分亮眼数字是厂商自报；独立验证覆盖的是榜单排名和成本，不是每一行成绩。

## 参与贡献

提 PR 请附：链接、一句话说明它补了什么、发布日期、是否一手来源。收录标准：主题必须直接关于 GPT-6.3 Astra；一手来源优先；链接可访问；不收纯营销页、无公开摘要的付费墙 PDF、重复条目。同一资源有新版本时替换旧条目，不叠加。

## 许可证

[CC0-1.0](LICENSE)，公有领域。

---

## 推广 / Promotion

本段为推广内容，不影响清单的收录标准。 / Promotional content. It does not affect the list's inclusion criteria.

**中文**：[bestapi.fugue.pro](https://bestapi.fugue.pro) 是 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

**English**: [bestapi.fugue.pro](https://bestapi.fugue.pro) is an AI API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

第三方服务，使用前请自行确认可用性、密钥处理和计费规则。 / Third-party service. Check availability, key handling, and billing terms before use.
