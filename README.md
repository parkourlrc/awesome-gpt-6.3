# Awesome GPT-6.3 Astra

A curated list of documentation, tooling, prompts, case studies and benchmarks for **GPT-6.3 Astra**, the OpenAI flagship model released on 11 December 2026.

**中文版**: [README.zh-CN.md](README.zh-CN.md)

Snapshot: 11–14 December 2026. Model access, prices, limits and product behaviour change often; re-check the official pages before relying on a number in production. Benchmark figures marked "vendor" are OpenAI's own; independent numbers are labelled.

## Contents

- [What it is](#what-it-is)
- [Model card](#model-card)
- [Core capabilities](#core-capabilities)
- [Official resources](#official-resources)
- [Tutorials and API guides](#tutorials-and-api-guides)
- [Tools and SDKs](#tools-and-sdks)
- [Prompts](#prompts)
- [Case studies](#case-studies)
- [Creator works](#creator-works)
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

## Creator works

Thirty-one works posted publicly on X in the first three days after launch, with the author's own video and, where published, the code. The Stack column is what the author said they used, not an inference. X links open in a browser and may ask you to sign in; the MP4 links are the author's uploads on X.

| Work | Creator | What it shows | Stack | Links |
|---|---|---|---|---|
| [The launch film, made by the model itself](https://x.com/OpenAI/status/2131466959531442389) | [@OpenAI](https://x.com/OpenAI) | OpenAI's own launch film. The company says Astra produced it end to end; no public account of the process has been published. | Text to video pipeline | [Post](https://x.com/OpenAI/status/2131466959531442389) · [Video (MP4)](https://video.twimg.com/amplify_video/2131461993253273600/vid/avc1/1920x1080/1-DO9Bta6hp_8Dem.mp4) |
| [Sutro Baths rebuilt in Blender](https://x.com/sharifshameem/status/2131470229683548483) | [@sharifshameem](https://x.com/sharifshameem) | San Francisco's Sutro Baths, destroyed by fire in 1966, rebuilt as a Blender scene and rendered as a 60-second 4K flythrough; two prompts, one to rebuild and one to refine. | Blender | [Post](https://x.com/sharifshameem/status/2131470229683548483) · [Video (MP4)](https://video.twimg.com/amplify_video/2131468268355637248/vid/avc1/3840x2160/vb9_BpydymmBVX1I.mp4) |
| [Crystal Palace rebuilt in Blender](https://x.com/Dimillian/status/2131468152685121921) | [@Dimillian](https://x.com/Dimillian) | London's Crystal Palace, destroyed in 1936, modelled and rendered from historical drawings and photographs. | Blender | [Post](https://x.com/Dimillian/status/2131468152685121921) · [Video (MP4)](https://video.twimg.com/amplify_video/2131286426536792064/vid/avc1/3840x1608/dYgVMHcPYODKeDGC.mp4) |
| [Unreal, fal and Blender short](https://x.com/xikhar/status/2131710174582960467) | [@xikhar](https://x.com/xikhar) | A 12-hour short that set the visual bar for launch week: a coded scene rendered in Unreal, with fal and Blender filling the gaps. | Unreal Engine, fal, Blender | [Post](https://x.com/xikhar/status/2131710174582960467) · [Video (MP4)](https://video.twimg.com/amplify_video/2131709398519336960/vid/avc1/1920x1080/Ft0wmp2EpYnzIVfR.mp4) |
| [Volumetric clouds from cloud-scattering papers](https://x.com/OdinLovis/status/2131825651758125216) | [@OdinLovis](https://x.com/OdinLovis) | Asked Astra to turn research papers on how clouds scatter light into a WebGL 2 scene with seeded cloud formations, animated airflow and real-time lighting. | WebGL 2 | [Post](https://x.com/OdinLovis/status/2131825651758125216) · [Video (MP4)](https://video.twimg.com/amplify_video/2131825545273057280/vid/avc1/1920x1080/FFGMb35UvlYeUb5M.mp4) · [Code](https://github.com/lovisdotio/cloud-lab) |
| [630 reusable C++ video styles](https://x.com/petergostev/status/2131482853779349679) | [@petergostev](https://x.com/petergostev) | A library of 630 styles and 15 longer films, each shipped with the C++ that produces it, so a look can be moved onto a new scene. | C++ | [Post](https://x.com/petergostev/status/2131482853779349679) · [Video (MP4)](https://video.twimg.com/amplify_video/2131482538837188608/vid/avc1/3014x1714/1NpaA7G2yeU83O9x.mp4) · [Code](https://github.com/petergpt/cpp-3d-styles) |
| [Lanternfall: a sci-fi film written in 51 minutes](https://x.com/RezAIT00/status/2131537596882825381) | [@RezAIT00](https://x.com/RezAIT00) | A complete short film coded in one session, with the prompts and the agent's working notes published. | Code | [Post](https://x.com/RezAIT00/status/2131537596882825381) · [Video (MP4)](https://video.twimg.com/amplify_video/2131536406421889024/vid/avc1/1080x1350/f7X2j1Ev3CZVyOpA.mp4) · [Code](https://github.com/RezAIT00/agent-demos) |
| [Kailasa Temple carved, step by step](https://x.com/sansynx/status/2131654174882632118) | [@sansynx](https://x.com/sansynx) | A 3D reconstruction of how Ellora's Kailasa Temple may have been carved out of a hillside 1,200 years ago, built as an explainer. | Three.js | [Post](https://x.com/sansynx/status/2131654174882632118) · [Video (MP4)]() · [Code](https://github.com/sansynx/elloracaves) |
| [19-cut C++ film, 32.4M polygons](https://x.com/studio_yebisu/status/2131579293029597259) | [@studio_yebisu](https://x.com/studio_yebisu) | No live footage: 19 shots and about 32.4 million polygons, produced in roughly 67 minutes. | C++ | [Post](https://x.com/studio_yebisu/status/2131579293029597259) · [Video (MP4)](https://video.twimg.com/amplify_video/2131579184141185025/vid/avc1/2160x1080/eoEhFojsTU3dKFTz.mp4) |
| [A 64 KiB demoscene piece in ARM assembly](https://x.com/0x00B1/status/2131492760255369600) | [@0x00B1](https://x.com/0x00B1) | A demoscene-style audio-visual piece that fits in 64 KiB, written in ARM assembly. | ARM assembly | [Post](https://x.com/0x00B1/status/2131492760255369600) · [Video (MP4)](https://video.twimg.com/amplify_video/2131492364266934272/vid/avc1/1280x720/tWWuEd9G7dle1fpm.mp4) |
| [A destruction game from one prompt](https://x.com/mattshumer_/status/2131474253505573013) | [@mattshumer_](https://x.com/mattshumer_) | A browser game where you wreck buildings and watch them come apart, playable from the post. | Browser game | [Post](https://x.com/mattshumer_/status/2131474253505573013) · [Video (MP4)](https://video.twimg.com/amplify_video/2131474037519921152/vid/avc1/3022x1586/ECSwMM4SeIe6iOCj.mp4) |
| [LINEA GT: a racing game built over 24 hours](https://x.com/skirano/status/2131468244158726622) | [@skirano](https://x.com/skirano) | A racing game with a garage, circuits from scratch and driving physics, built inside one persistent-mode run. | Three.js | [Post](https://x.com/skirano/status/2131468244158726622) · [Video (MP4)](https://video.twimg.com/amplify_video/2131466621113769984/vid/avc1/1920x1080/mnrflVR_DNvLtxnz.mp4) |
| [A playable game in 50 minutes](https://x.com/TokenGremlin/status/2131546330287784256) | [@TokenGremlin](https://x.com/TokenGremlin) | A third-person game built in a single 50-minute run. | Code | [Post](https://x.com/TokenGremlin/status/2131546330287784256) · [Video (MP4)](https://video.twimg.com/amplify_video/2131546136460537856/vid/avc1/2560x1440/43aRn2v3iO0OF-wc.mp4) |
| [Slopwater: an underwater game](https://x.com/theo/status/2131472985521607127) | [@theo](https://x.com/theo) | A 3D exploration game set under water, built as a step up from a demo to something with a loop. | Three.js | [Post](https://x.com/theo/status/2131472985521607127) · [Video (MP4)](https://video.twimg.com/amplify_video/2131472570616872960/vid/avc1/1920x1080/_X_8zK0qo-8kqpOy.mp4) |
| [Interstellar docking scene, playable](https://x.com/looper_in_time/status/2132028190524621077) | [@looper_in_time](https://x.com/looper_in_time) | The station-docking sequence turned into a playable game with the same camera language. | Three.js | [Post](https://x.com/looper_in_time/status/2132028190524621077) · [Video (MP4)](https://video.twimg.com/amplify_video/2132027709135966208/vid/avc1/1920x1080/iFeQz78MbRGXrM0s.mp4) · [Code](https://github.com/sepehr071/interstellar-tars) |
| [Pirate cannon battle in 20 minutes](https://x.com/akakuma0219/status/2131561938668945746) | [@akakuma0219](https://x.com/akakuma0219) | Two ships firing cannons at each other, built from a one-sentence brief in 20 minutes. | Code | [Post](https://x.com/akakuma0219/status/2131561938668945746) · [Video (MP4)](https://video.twimg.com/amplify_video/2131561086994497536/vid/avc1/1920x1080/PLa35cPTzqdT3lbd.mp4) |
| [Skyfire Descent: dragon flight in code](https://x.com/GrandVisionsAI/status/2131410478731530256) | [@GrandVisionsAI](https://x.com/GrandVisionsAI) | A two-minute dragon flight through an imperial cliff city, with score and roars, built explicitly to beat a competitor model's output. | Three.js | [Post](https://x.com/GrandVisionsAI/status/2131410478731530256) · [Video (MP4)](https://video.twimg.com/amplify_video/2131410171557548032/vid/avc1/3840x2160/hP8Xtf55hdx8LOx3.mp4) · [Code](https://github.com/grandvisionsai/Skyfire-Descent) |
| [A goal, annotated with arrows and voiceover](https://x.com/TheMoustafa_/status/2131471102853722370) | [@TheMoustafa_](https://x.com/TheMoustafa_) | Given a match clip, Astra located the players, drew passing arrows over the frames and wrote a voiceover script. | video_read, audio in | [Post](https://x.com/TheMoustafa_/status/2131471102853722370) · [Video (MP4)](https://video.twimg.com/amplify_video/2131468514510901248/vid/avc1/2160x1080/LLbJheHKu5Jqv2dP.mp4) |
| [A live recording turned into a guitar lesson](https://x.com/gakonst/status/2131513729556815971) | [@gakonst](https://x.com/gakonst) | Hendrix's Little Wing turned into note-by-note tablature with fingering checks, from the audio alone. | Audio in | [Post](https://x.com/gakonst/status/2131513729556815971) · [Video (MP4)](https://video.twimg.com/amplify_video/2131513622597890048/vid/avc1/1920x1080/hXHN6crTBfiZrBbw.mp4) |
| [A Three.js scene in under 40 minutes](https://x.com/norio/status/2131707015533871262) | [@norio](https://x.com/norio) | One prompt before dinner, a finished scene after; run at max effort. | Three.js, max effort | [Post](https://x.com/norio/status/2131707015533871262) · [Video (MP4)](https://video.twimg.com/amplify_video/2131705034618687488/vid/avc1/1920x1080/FhoRIlmLBWhXcTNN.mp4) |
| [Recreating an iconic film sequence](https://x.com/filicroval/status/2131738485178486833) | [@filicroval](https://x.com/filicroval) | One of cinema's most recognisable sequences rebuilt as a coded scene rather than a video edit. | Code | [Post](https://x.com/filicroval/status/2131738485178486833) · [Video (MP4)](https://video.twimg.com/amplify_video/2131736495778054144/vid/avc1/1920x2160/TBw9h2zne5xJ6al8.mp4) |
| [The most AI-slop video possible](https://x.com/MatthewBerman/status/2131483662709592168) | [@MatthewBerman](https://x.com/MatthewBerman) | A 60-second vertical video from the one-line prompt “Make the most AI-slop video you possibly can”. | Video out via agent | [Post](https://x.com/MatthewBerman/status/2131483662709592168) · [Video (MP4)](https://video.twimg.com/amplify_video/2131483325835694080/vid/avc1/1080x1920/5cHKICPQ-2_9VP92.mp4) |
| [A fighting-game match turned into commentary](https://x.com/gamemangaanime/status/2131524861654876578) | [@gamemangaanime](https://x.com/gamemangaanime) | A Street Fighter 6 match uploaded as video, returned as a commentary track that names the moves. | video_read | [Post](https://x.com/gamemangaanime/status/2131524861654876578) · [Video (MP4)](https://video.twimg.com/amplify_video/2131524507374694400/vid/avc1/1366x768/ix_ebtEGn65D6UIt.mp4) |
| [The China promo film, code open](https://x.com/leaf_sanren/status/2129569045469077869) | [@leaf_sanren](https://x.com/leaf_sanren) | A viral three-minute China promo film, with the code, prompts, work log and workflow published so another agent can redo it. | Code, Claude Code | [Post](https://x.com/leaf_sanren/status/2129569045469077869) · [Video (MP4)](https://video.twimg.com/amplify_video/2129561412754399232/vid/avc1/1280x1440/vwba8w1Pa-TkLVa-.mp4) · [Code](https://github.com/zahT3/china) |
| [A browser global-illumination demo](https://x.com/Dimillian/status/2131676819099361417) | [@Dimillian](https://x.com/Dimillian) | A cleanroom global-illumination build that runs in the browser and can be walked around. | WebGL | [Post](https://x.com/Dimillian/status/2131676819099361417) · [Video (MP4)](https://video.twimg.com/amplify_video/2131676259318939648/vid/avc1/3840x2160/z8vNYd89lhydwT0X.mp4) |
| [47-layer Live2D head tracking](https://x.com/misakagogogo/status/2131961229275197692) | [@misakagogogo](https://x.com/misakagogogo) | A single illustration turned into 47 split layers that follow head turns and blinks in the browser. | TypeScript, WebGL 2 | [Post](https://x.com/misakagogogo/status/2131961229275197692) · [Video (MP4)](https://video.twimg.com/amplify_video/2131961162371862528/vid/avc1/1920x1080/vyIDTBOrOu6LkbR3.mp4) · [Code](https://github.com/Misakago/langcore-live2d-studio) |
| [Astra inside AITuber OnAir](https://x.com/shinshin86/status/2131737080695038346) | [@shinshin86](https://x.com/shinshin86) | The open-source VTuber toolkit adds the model: paste a key, pick it from the model list, and the character chats with it. | TypeScript | [Post](https://x.com/shinshin86/status/2131737080695038346) · [Video (MP4)](https://video.twimg.com/amplify_video/2131664041760456704/vid/avc1/1600x900/iFoXuctA462qjxwg.mp4) · [Code](https://github.com/shinshin86/aituber-onair) |
| [桃花源记 turned into a 3D scene](https://x.com/dotey/status/2131909617349480880) | [@dotey](https://x.com/dotey) | The classical text turned into an explorable 3D scene, iterated over many rounds to add details such as falling petals. | Three.js | [Post](https://x.com/dotey/status/2131909617349480880) · [Video (MP4)](https://video.twimg.com/amplify_video/2131908161095221248/vid/avc1/1920x1080/h5GRyrENOmZLEkda.mp4) · [Code](https://github.com/JimLiu/taohuayuan) |
| [清明上河图 as a walkable world](https://x.com/Khazix0918/status/2131535183144996911) | [@Khazix0918](https://x.com/Khazix0918) | A three-hour build of the Song-dynasty scroll as a 3D world, with persistent mode left running to keep adding detail. | Three.js, persistent mode | [Post](https://x.com/Khazix0918/status/2131535183144996911) · [Video (MP4)](https://video.twimg.com/amplify_video/2131534807645696000/vid/avc1/1920x1080/X2jIO9WWFS9pwAxa.mp4) |
| [Porsche 930 from flat pixel sprites](https://x.com/dwhitedesign/status/2131530777359700018) | [@dwhitedesign](https://x.com/dwhitedesign) | Four pixel views turned into a spinnable pseudo-3D car with an agent skill that stacks the sprites. | Agent skill | [Post](https://x.com/dwhitedesign/status/2131530777359700018) · [Video (MP4)](https://video.twimg.com/amplify_video/2131530638335295488/vid/avc1/1920x1080/11wgKwyiU51QbgQh.mp4) · [Code](https://github.com/danielwh2/sprite-stacking) |
| [A macOS SDK for a Sony e-ink display](https://x.com/eta1ia/status/2131648736870998517) | [@eta1ia](https://x.com/eta1ia) | Wrote the missing macOS SDK for the Sony ELF-MN1 after finding the vendor shipped Windows only. | Code | [Post](https://x.com/eta1ia/status/2131648736870998517) · [Video (MP4)](https://video.twimg.com/amplify_video/2131648481697861632/vid/avc1/1080x1920/u_PSG4yru7TNc6cU.mp4) · [Code](https://github.com/aRySt0cat/elf-mn1-mac-sdk) |
| [Guitar tabs from solo YouTube videos](https://x.com/swaglord__420/status/2131934513991495809) | [@swaglord__420](https://x.com/swaglord__420) | The app's decision model switched to Astra; it now syncs tablature to solo performances and checks fingering visually. | Code | [Post](https://x.com/swaglord__420/status/2131934513991495809) · [Video (MP4)](https://video.twimg.com/amplify_video/2131934114488229888/vid/avc1/1080x1350/W48yNB5oOWk-D1xU.mp4) · [Code](https://github.com/robinnnnn/yt-guitar-tabs) |

### Repositories you can run

The case posts mostly ship a video and a prompt. These repositories go further and include the code you can rebuild from.

- [lovisdotio/cloud-lab](https://github.com/lovisdotio/cloud-lab): WebGL 2 volumetric clouds rebuilt from papers; 575 stars.
- [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles): 630 C++ video styles plus 15 longer films, each with source; 1,384 stars.
- [RezAIT00/agent-demos](https://github.com/RezAIT00/agent-demos): Fixed prompts and the outputs several models produced from them, including the 51-minute film; 365 stars.
- [zahT3/china](https://github.com/zahT3/china): Code, prompts, work log and workflow for the viral China promo film; 521 stars.
- [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking): Agent skill that turns four pixel views into a spinnable pseudo-3D sprite; 2,345 stars.
- [JimLiu/taohuayuan](https://github.com/JimLiu/taohuayuan): The 桃花源记 scene as a runnable Three.js project; 151 stars.
- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio): 47-layer Live2D studio; AGPL-3.0, so check the licence before commercial use; 3,148 stars.
- [shinshin86/aituber-onair](https://github.com/shinshin86/aituber-onair): TypeScript toolkit for AI VTubers, with the model already wired in; 380 stars.
- [robinnnnn/yt-guitar-tabs](https://github.com/robinnnnn/yt-guitar-tabs): Guitar tablature synced to solo performances, with visual fingering checks; 132 stars.
- [sansynx/elloracaves](https://github.com/sansynx/elloracaves): Kailasa Temple reconstruction as an explainer scene.
- [grandvisionsai/Skyfire-Descent](https://github.com/grandvisionsai/Skyfire-Descent): Two-minute dragon flight through a cliff city, built in three.js.
- [sepehr071/interstellar-tars](https://github.com/sepehr071/interstellar-tars): The Interstellar docking sequence as a playable three.js game.
- [aRySt0cat/elf-mn1-mac-sdk](https://github.com/aRySt0cat/elf-mn1-mac-sdk): macOS SDK for the Sony ELF-MN1 e-ink display.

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

For creator works, send the original post, one sentence on what it shows, the tools the author says they used, and the code repository if one exists. Works without an openable post or video link are not added.

## License

[CC0-1.0](LICENSE) — public domain.

---

## Promotion

本段为推广内容，不影响清单的收录标准。 / Promotional content. It does not affect the list's inclusion criteria.

**中文**：[bestapi.fugue.pro](https://bestapi.fugue.pro) 是 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

**English**: [bestapi.fugue.pro](https://bestapi.fugue.pro) is an AI API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

第三方服务，使用前请自行确认可用性、密钥处理和计费规则。 / Third-party service. Check availability, key handling, and billing terms before use.
