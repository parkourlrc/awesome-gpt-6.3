# Awesome GPT-6.3 Astra

A curated list of documentation, tooling, prompts, case studies and benchmarks for **GPT-6.3 Astra**, the OpenAI flagship model released on 11 December 2026.

**中文版**: [README.zh-CN.md](README.zh-CN.md)

Snapshot: 11–12 December 2026. Model access, prices, limits and product behaviour change often; re-check the official pages before relying on a number in production. Benchmark figures marked "vendor" are OpenAI's own; independent numbers are labelled.

## Contents

- [What it is](#what-it-is)
- [Model card](#model-card)
- [Core capabilities](#core-capabilities)
- [Official resources](#official-resources)
- [Tutorials and API guides](#tutorials-and-api-guides)
- [Tools and SDKs](#tools-and-sdks)
- [Prompts](#prompts)
- [Case studies](#case-studies)
- [Articles and reviews](#articles-and-reviews)
- [Benchmarks](#benchmarks)
- [How it differs from GPT-6.2 Astra](#how-it-differs-from-gpt-62-astra)
- [Limits and caveats](#limits-and-caveats)
- [Contributing](#contributing)
- [License](#license)

## What it is

GPT-6.3 Astra is OpenAI's flagship reasoning model, shipping in ChatGPT, Codex and the API under the model ID `gpt-6.3-astra`. It replaces GPT-6.2 Astra after less than a month.

Three changes define the release. It takes audio in directly as tokens and reads video through a new `video_read` tool, so it can hear a change in tone or watch what happens on screen instead of reading a transcript. A beta "persistent mode" lets one request keep running for hours, up to 24 hours. And the API price is unchanged from 6.2, while Plus, Pro and Business usage caps tripled.

## Model card

| Item | Value |
|---|---|
| Release date | 2026-12-11 |
| API model ID | `gpt-6.3-astra` |
| Predecessor | GPT-6.2 Astra (2026-11-17) |
| Input | Text, image, audio (video via the `video_read` tool) |
| Output | Text |
| Context window | 1,050,000 tokens |
| Max input / output | 922,000 / 128,000 tokens |
| Knowledge cutoff | 2026-05-18 |
| Reasoning effort | `low`, `medium`, `high`, `xhigh`, `max` |
| Persistent mode | Beta, Codex and Responses API, deadline up to `24h` |
| Price (per 1M tokens) | $8 input, $0.40 cached input, $40 output |
| Availability | ChatGPT Plus/Pro/Business/Edu/Enterprise, Codex, API, Azure AI Foundry |

## Core capabilities

- **Native audio and video.** Audio is tokenised directly; video frames are encoded together, with the option to revisit a few seconds at a higher frame rate. This is perception inside the model, not a transcription pre-step.
- **Persistent mode.** In Codex click the infinity button, or send `/persistent` or `/goal`; in the Responses API set `background: true`, add the `clock` tool and a persistent deadline. Reasoning effort is fixed while it is on, and token spend can rise sharply.
- **Coding and long projects.** Follows a repository's conventions, runs its own tests and retries when a check fails. Terminal-Bench 4.1: 67.3% at about $4.40 per task (vendor).
- **Visual design and engineering.** Roughly four out of five blind comparisons preferred its websites over 6.2's; it also converts 3D models into 2D technical drawings and lays out circuit boards.
- **Professional work.** Vals Index v2.3: 71.7% at $15.94 per task (vendor).
- **Speed and quota.** 25% faster API serving in standard and fast modes; 3x usage on Plus, Pro and Business.

## Official resources

- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/): launch post with capability claims, benchmark tables, pricing and rollout.
- [GPT-6.3 Astra System Card](https://deploymentsafety.openai.com/gpt-6-3-astra): Preparedness ratings, cyber and bio evaluations, jailbreak and monitoring results.
- [Model page: gpt-6.3-astra](https://platform.openai.com/docs/models/gpt-6.3-astra): context and token limits, modalities, supported tools, reasoning levels.
- [API pricing](https://openai.com/api/pricing/): token prices and per-plan limits.
- [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes): staged rollout, model picker behaviour, video understanding availability.
- [Developer announcement thread](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/): official summary plus developer questions.
- [Azure AI Foundry model card](https://ai.azure.com/catalog/models/gpt-6.3-astra): hosted listing with GA status, 1.05M context and the May 2026 cutoff.

## Tutorials and API guides

- [Native audio, video and a 24-hour persistent mode](https://mer.vin/news/gpt-6-3-astra-native-audio-video-persistent-mode/): Python snippet for audio input and the video tool, plus the prompt changes OpenAI recommends.
- [Persistent mode in the API](https://dev.to/epifive/gpt-63-astra-persistent-mode-what-it-is-and-how-to-use-it-in-the-api-2ao4): a working curl request with `background`, the `clock` tool and the experimental persistent deadline.
- [A deep dive into GPT-6.3 Astra](https://flaviocopes.com/gpt-6-3-astra/): hands-on tests with video bug reports, four web design showdowns, coding tasks and the 24-hour mode.
- [Who gets it and how persistent mode works](https://enjoy.dev/blog/gpt-6-3-astra/): rollout scope, Codex steps, `/persistent` and `/goal`, and the token-cost warning.

## Tools and SDKs

- [openai-python](https://github.com/openai/openai-python): official Python SDK for the Responses API, including audio input and background runs.
- [openai-node](https://github.com/openai/openai-node): official TypeScript/JavaScript SDK.
- [openai/codex](https://github.com/openai/codex): the Codex CLI and app where persistent mode ships first.
- [Vercel AI Gateway changelog](https://vercel.com/changelog/gpt-6-3-astra-now-available-on-ai-gateway): model ID `openai/gpt-6.3-astra` and the `-fast` variant, with an AI SDK example.
- [vercel/ai](https://github.com/vercel/ai): AI SDK for streaming calls to the model through the gateway.
- [OpenRouter model page](https://openrouter.ai/openai/gpt-6.3-astra): provider routing and price comparison across hosts.
- [LiteLLM OpenAI provider docs](https://litellm.ai/docs/providers/openai): proxy configuration for calling `gpt-6.3-astra` behind a gateway.

## Prompts

- [A prompting guide tested in Laravel](https://news.sulat.com/2026/12/12/gpt-6-3-astra-prompting/): the "delete before you add" approach — strip old-model scaffolding one instruction at a time and compare on the same tasks.
- [Release guide with prompt trimming and migration checks](https://en.aistacknav.com/openai-gpt-6-3-astra-release-guide/): what to remove from front-end and coding prompts, plus a before/after review checklist.

## Case studies

- [I hated GPT-6.2, 6.3 changed my mind](https://www.lennysnewsletter.com/p/i-hated-gpt-62-gpt-63-astra-changed): Claire Vo runs 70 subagents overnight, removes nearly 250,000 lines across three repos, and names where the model still falls short.
- [Latent Space: 11th birthday release notes](https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07): condensed release summary covering 3D rendering, persistent mode and cost per task.
- [36kr: launch coverage](https://36kr.com/p/4108533341095683): Chinese report on the release, including the point that the promo film was produced by Astra itself.
- [Android Authority: fastest frontier model yet](https://www.androidauthority.com/gpt-6-3-astra-3745840/): explains audio-as-tokens and multi-frame video encoding, and the ~80% design preference result.

## Articles and reviews

- [The Decoder](https://the-decoder.com/openai-launches-gpt-6-3-astra-with-direct-audio-video-processing-and-a-day-long-persistent-mode/): independent summary — second on the AA index, roughly a quarter of the cost per task.
- [Simon Willison's link blog](https://simonwillison.net/2026/Dec/11/gpt-63-astra/): short take with the AA cost note and why the 3x usage increase matters.
- [Hacker News discussion](https://news.ycombinator.com/item?id=50857431): the main launch thread, 1,300+ points, mostly practitioner reactions and cost arguments.
- [Unite.AI](https://www.unite.ai/openai-launches-gpt-6-3-astra-with-native-audio-and-video-perception/): safety testing on the new modalities, including the dip in the personal-data category.
- [机器之心 (Synced)](https://www.jiqizhixin.com/articles/2026-12-12): Chinese technical summary of native audio/video, Terminal-Bench results and pricing.
- [WEEL](https://weel.co.jp/media/tech/gpt-6-3-astra/): Japanese walkthrough that tests a one-prompt 3D browser game and compares plan tiers.

## Benchmarks

- [Terminal-Bench 4.1 release note](https://www.tbench.ai/news/terminal-bench-4-1): the updated verifiers used for the 67.3% figure, plus regraded 4.0 scores.
- [Artificial Analysis: GPT-6.3 Astra](https://artificialanalysis.ai/models/gpt-6-3-astra): independent index placement, $6.13 per evaluation task, 11.7 minutes per task.
- [HN: one point behind Fable 5.2 at ~4x lower cost](https://news.ycombinator.com/item?id=50859326): a thread built around the cost-per-task comparison rather than raw score.

## How it differs from GPT-6.2 Astra

- **New input modalities.** Audio is a native input; video arrives through the `video_read` tool. On 6.2 both required an external transcription or frame-extraction step.
- **Persistent mode.** New in 6.3: one request can run for up to 24 hours. On OpenAI's open math set this moved 67.3% (max effort) to 78.5%; on KernelGen 1P, 60.8% to 76.5% (vendor).
- **Modest index gain, large cost gap.** Artificial Analysis puts it about one point behind Claude Fable 5.2, while spending far fewer output tokens per task — OpenAI's framing is one-tenth of Fable's cost per Terminal-Bench task.
- **Same price, more quota.** Token prices are unchanged; Plus, Pro and Business get 3x the 6.2 allowance, and API serving is 25% faster.

## Limits and caveats

- No open weights; access is hosted only (ChatGPT, Codex, API, Azure).
- Output is text. It can analyse video and audio but does not generate either.
- Persistent mode is beta, only accepts a `24h` deadline today, and can burn far more tokens than a normal run.
- Audio and video analysis availability differs between ChatGPT Work, Codex and API clients, and can depend on workspace settings.
- The system card rates cybersecurity at the Critical threshold, so higher-risk security requests face stricter default refusals; plan around that if you build security tooling.
- Most headline numbers are vendor-reported. Independent checks exist for the index placement and cost, not for every row.

## Contributing

Send a PR with: the link, one sentence on what it adds, the publication date, and whether the source is first-party. Inclusion criteria: directly about GPT-6.3 Astra; primary sources first; working link; no marketing landing pages, no gated PDFs with no public abstract, no duplicate entries. Newer versions of an already-listed resource replace the old entry rather than stacking.

## License

[CC0-1.0](LICENSE) — public domain.

---

## Promotion

本段为推广内容，不影响清单的收录标准。 / Promotional content. It does not affect the list's inclusion criteria.

**中文**：[bestapi.fugue.pro](https://bestapi.fugue.pro) 是 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

**English**: [bestapi.fugue.pro](https://bestapi.fugue.pro) is an AI API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

第三方服务，使用前请自行确认可用性、密钥处理和计费规则。 / Third-party service. Check availability, key handling, and billing terms before use.
