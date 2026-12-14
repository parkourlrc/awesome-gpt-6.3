# Awesome GPT-6.3 Astra

GPT-6.3 Astra 相关资源合集：官方文档、接入教程、提示词写法、实测案例和基准成绩。模型于 2026 年 12 月 11 日由 OpenAI 发布。

**English**: [README.md](README.md)

收录截止 2026-12-14。价格、额度和产品行为变动快，进生产前请回官方页面复核。标注“厂商”的分数是 OpenAI 自报；独立评测单独注明。

## 目录

- [这个模型是什么](#这个模型是什么)
- [模型信息](#模型信息)
- [能做什么](#能做什么)
- [官方资源](#官方资源)
- [教程与接入](#教程与接入)
- [工具与 SDK](#工具与-sdk)
- [提示词](#提示词)
- [案例与实测](#案例与实测)
- [创作者作品](#创作者作品)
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

## 创作者作品

发布后三天里 X 上公开的 32 个作品，附作者原视频，以及作者公开的代码。“用了什么”一列按作者自述，不是推测。X 链接在浏览器里打开，可能需要登录；MP4 是作者在 X 上的原视频。

| 作品 | 作者 | 内容 | 用了什么 | 链接 |
|---|---|---|---|---|
| [发布宣传片，模型自己做的](https://x.com/OpenAI/status/2131466959531442389) | [@OpenAI](https://x.com/OpenAI) | OpenAI 官方的发布片，官方称整片由 Astra 完成；目前没有公开的制作过程说明。 | 文本到视频流程 | [原帖](https://x.com/OpenAI/status/2131466959531442389) · [视频 MP4](https://video.twimg.com/amplify_video/2131461993253273600/vid/avc1/1920x1080/1-DO9Bta6hp_8Dem.mp4) |
| [用 Blender 重建旧金山 Sutro Baths](https://x.com/sharifshameem/status/2131470229683548483) | [@sharifshameem](https://x.com/sharifshameem) | 1966 年被烧毁的旧金山 Sutro 海水浴场，被重建成 Blender 场景，输出 60 秒 4K 穿行动画；只给了两次提示，一次重建、一次迭代到照片级。 | Blender | [原帖](https://x.com/sharifshameem/status/2131470229683548483) · [视频 MP4](https://video.twimg.com/amplify_video/2131468268355637248/vid/avc1/3840x2160/vb9_BpydymmBVX1I.mp4) |
| [用 Blender 重建水晶宫](https://x.com/Dimillian/status/2131468152685121921) | [@Dimillian](https://x.com/Dimillian) | 1936 年毁于火灾的伦敦水晶宫，按历史图纸和老照片重建并渲染。 | Blender | [原帖](https://x.com/Dimillian/status/2131468152685121921) · [视频 MP4](https://video.twimg.com/amplify_video/2131286426536792064/vid/avc1/3840x1608/dYgVMHcPYODKeDGC.mp4) |
| [Unreal、fal 与 Blender 做的短片](https://x.com/xikhar/status/2131710174582960467) | [@xikhar](https://x.com/xikhar) | 发布周里把视觉上限拉满的一条：12 小时，Unreal 打底，fal 和 Blender 补素材。 | Unreal Engine, fal, Blender | [原帖](https://x.com/xikhar/status/2131710174582960467) · [视频 MP4](https://video.twimg.com/amplify_video/2131709398519336960/vid/avc1/1920x1080/Ft0wmp2EpYnzIVfR.mp4) |
| [把云散射论文变成体积云场景](https://x.com/OdinLovis/status/2131825651758125216) | [@OdinLovis](https://x.com/OdinLovis) | 让 Astra 读云的散射论文，直接写出一个 WebGL 2 体积云场景：程序化云团、流动气流、实时光照。 | WebGL 2 | [原帖](https://x.com/OdinLovis/status/2131825651758125216) · [视频 MP4](https://video.twimg.com/amplify_video/2131825545273057280/vid/avc1/1920x1080/FFGMb35UvlYeUb5M.mp4) · [代码](https://github.com/lovisdotio/cloud-lab) |
| [630 套可复用的 C++ 视频风格](https://x.com/petergostev/status/2131482853779349679) | [@petergostev](https://x.com/petergostev) | 630 种风格 + 15 支长片的 C++ 代码库，换个场景就能复用同一套观感。 | C++ | [原帖](https://x.com/petergostev/status/2131482853779349679) · [视频 MP4](https://video.twimg.com/amplify_video/2131482538837188608/vid/avc1/3014x1714/1NpaA7G2yeU83O9x.mp4) · [代码](https://github.com/petergpt/cpp-3d-styles) |
| [51 分钟写出一部科幻短片](https://x.com/RezAIT00/status/2131537596882825381) | [@RezAIT00](https://x.com/RezAIT00) | 一次会话写完的科幻短片，提示词和 Agent 的工作记录一起开源。 | Code | [原帖](https://x.com/RezAIT00/status/2131537596882825381) · [视频 MP4](https://video.twimg.com/amplify_video/2131536406421889024/vid/avc1/1080x1350/f7X2j1Ev3CZVyOpA.mp4) · [代码](https://github.com/RezAIT00/agent-demos) |
| [凯拉萨神庙的开凿过程复原](https://x.com/sansynx/status/2131654174882632118) | [@sansynx](https://x.com/sansynx) | 把埃洛拉凯拉萨神庙“怎么从山体里凿出来”做成可播放的三维推演，1200 年前的石匠工序可视化。 | Three.js | [原帖](https://x.com/sansynx/status/2131654174882632118) · [视频 MP4]() · [代码](https://github.com/sansynx/elloracaves) |
| [19 个镜头、3240 万面的 C++ 影片](https://x.com/studio_yebisu/status/2131579293029597259) | [@studio_yebisu](https://x.com/studio_yebisu) | 零实拍素材：19 个镜头、约 3240 万个面，生成耗时约 67 分钟。 | C++ | [原帖](https://x.com/studio_yebisu/status/2131579293029597259) · [视频 MP4](https://video.twimg.com/amplify_video/2131579184141185025/vid/avc1/2160x1080/eoEhFojsTU3dKFTz.mp4) |
| [64 KiB 的 ARM 汇编 demo](https://x.com/0x00B1/status/2131492760255369600) | [@0x00B1](https://x.com/0x00B1) | 整段音画塞进 64 KiB，用 ARM 汇编写成，典型 demoscene 规格。 | ARM assembly | [原帖](https://x.com/0x00B1/status/2131492760255369600) · [视频 MP4](https://video.twimg.com/amplify_video/2131492364266934272/vid/avc1/1280x720/tWWuEd9G7dle1fpm.mp4) |
| [一句提示词做出拆楼游戏](https://x.com/mattshumer_/status/2131474253505573013) | [@mattshumer_](https://x.com/mattshumer_) | 在浏览器里撞楼、看建筑逐块散架，帖子里直接可玩。 | Browser game | [原帖](https://x.com/mattshumer_/status/2131474253505573013) · [视频 MP4](https://video.twimg.com/amplify_video/2131474037519921152/vid/avc1/3022x1586/ECSwMM4SeIe6iOCj.mp4) |
| [LINEA GT：跑 24 小时做出来的赛车游戏](https://x.com/skirano/status/2131468244158726622) | [@skirano](https://x.com/skirano) | 车库、赛道、驾驶物理全从零写，靠一次持久模式长跑完成。 | Three.js | [原帖](https://x.com/skirano/status/2131468244158726622) · [视频 MP4](https://video.twimg.com/amplify_video/2131466621113769984/vid/avc1/1920x1080/mnrflVR_DNvLtxnz.mp4) |
| [50 分钟做出一个可玩的游戏](https://x.com/TokenGremlin/status/2131546330287784256) | [@TokenGremlin](https://x.com/TokenGremlin) | 一次 50 分钟的运行就产出可玩的三维游戏。 | Code | [原帖](https://x.com/TokenGremlin/status/2131546330287784256) · [视频 MP4](https://video.twimg.com/amplify_video/2131546136460537856/vid/avc1/2560x1440/43aRn2v3iO0OF-wc.mp4) |
| [Slopwater：水下探索游戏](https://x.com/theo/status/2131472985521607127) | [@theo](https://x.com/theo) | 水下探索类三维游戏，作者的原话是“比 demo 多一个游戏循环”。 | Three.js | [原帖](https://x.com/theo/status/2131472985521607127) · [视频 MP4](https://video.twimg.com/amplify_video/2131472570616872960/vid/avc1/1920x1080/_X_8zK0qo-8kqpOy.mp4) |
| [把《星际穿越》对接片段做成游戏](https://x.com/looper_in_time/status/2132028190524621077) | [@looper_in_time](https://x.com/looper_in_time) | 把空间站对接那段变成可操作的游戏，镜头语言照搬原片。 | Three.js | [原帖](https://x.com/looper_in_time/status/2132028190524621077) · [视频 MP4](https://video.twimg.com/amplify_video/2132027709135966208/vid/avc1/1920x1080/iFeQz78MbRGXrM0s.mp4) · [代码](https://github.com/sepehr071/interstellar-tars) |
| [20 分钟做出海盗对轰](https://x.com/akakuma0219/status/2131561938668945746) | [@akakuma0219](https://x.com/akakuma0219) | 一句“做海盗船对轰”，20 分钟出可玩版本。 | Code | [原帖](https://x.com/akakuma0219/status/2131561938668945746) · [视频 MP4](https://video.twimg.com/amplify_video/2131561086994497536/vid/avc1/1920x1080/PLa35cPTzqdT3lbd.mp4) |
| [Skyfire Descent：代码写出的龙背飞行](https://x.com/GrandVisionsAI/status/2131410478731530256) | [@GrandVisionsAI](https://x.com/GrandVisionsAI) | 两分钟骑龙穿越悬崖皇城，配乐与龙吼都有；作者明说是为了压过另一个模型的产出。 | Three.js | [原帖](https://x.com/GrandVisionsAI/status/2131410478731530256) · [视频 MP4](https://video.twimg.com/amplify_video/2131410171557548032/vid/avc1/3840x2160/hP8Xtf55hdx8LOx3.mp4) · [代码](https://github.com/grandvisionsai/Skyfire-Descent) |
| [给进球片段自动加箭头和解说](https://x.com/TheMoustafa_/status/2131471102853722370) | [@TheMoustafa_](https://x.com/TheMoustafa_) | 给一段进球视频，模型自己定位球员、逐帧画传球箭头，再写解说词。 | video_read, audio in | [原帖](https://x.com/TheMoustafa_/status/2131471102853722370) · [视频 MP4](https://video.twimg.com/amplify_video/2131468514510901248/vid/avc1/2160x1080/LLbJheHKu5Jqv2dP.mp4) |
| [一段录音变成逐音吉他教学](https://x.com/gakonst/status/2131513729556815971) | [@gakonst](https://x.com/gakonst) | 只听音频，就把 Hendrix《Little Wing》拆成逐音谱和指法核对。 | Audio in | [原帖](https://x.com/gakonst/status/2131513729556815971) · [视频 MP4](https://video.twimg.com/amplify_video/2131513622597890048/vid/avc1/1920x1080/hXHN6crTBfiZrBbw.mp4) |
| [40 分钟内做出 Three.js 场景](https://x.com/norio/status/2131707015533871262) | [@norio](https://x.com/norio) | 晚饭前发一句提示，吃完回来场景已经做完，跑的是 max 档。 | Three.js, max effort | [原帖](https://x.com/norio/status/2131707015533871262) · [视频 MP4](https://video.twimg.com/amplify_video/2131705034618687488/vid/avc1/1920x1080/FhoRIlmLBWhXcTNN.mp4) |
| [复刻电影名场面](https://x.com/filicroval/status/2131738485178486833) | [@filicroval](https://x.com/filicroval) | 影史名场面不是剪出来的，是用代码重建的。 | Code | [原帖](https://x.com/filicroval/status/2131738485178486833) · [视频 MP4](https://video.twimg.com/amplify_video/2131736495778054144/vid/avc1/1920x2160/TBw9h2zne5xJ6al8.mp4) |
| [故意做一条最“AI 味”的视频](https://x.com/MatthewBerman/status/2131483662709592168) | [@MatthewBerman](https://x.com/MatthewBerman) | 一句“做一条最像 AI 垃圾的视频”，产出 60 秒竖版成片，用来测模型的默认审美。 | Video out via agent | [原帖](https://x.com/MatthewBerman/status/2131483662709592168) · [视频 MP4](https://video.twimg.com/amplify_video/2131483325835694080/vid/avc1/1080x1920/5cHKICPQ-2_9VP92.mp4) |
| [格斗游戏录像自动变解说](https://x.com/gamemangaanime/status/2131524861654876578) | [@gamemangaanime](https://x.com/gamemangaanime) | 上传一局《街霸 6》，模型逐段报招式、讲局势，输出解说视频。 | video_read | [原帖](https://x.com/gamemangaanime/status/2131524861654876578) · [视频 MP4](https://video.twimg.com/amplify_video/2131524507374694400/vid/avc1/1366x768/ix_ebtEGn65D6UIt.mp4) |
| [爆款中国宣传片《China》，代码开源](https://x.com/leaf_sanren/status/2129569045469077869) | [@leaf_sanren](https://x.com/leaf_sanren) | 全网刷屏的三分钟《China》宣传片，代码、提示词、工作记录和流程全部开源，可换自己的 Agent 复刻。 | Code, Claude Code | [原帖](https://x.com/leaf_sanren/status/2129569045469077869) · [视频 MP4](https://video.twimg.com/amplify_video/2129561412754399232/vid/avc1/1280x1440/vwba8w1Pa-TkLVa-.mp4) · [代码](https://github.com/zahT3/china) |
| [浏览器里的全局光照 demo](https://x.com/Dimillian/status/2131676819099361417) | [@Dimillian](https://x.com/Dimillian) | 从零写的全局光照场景，浏览器里直接跑，可以自由走动看反射和阴影。 | WebGL | [原帖](https://x.com/Dimillian/status/2131676819099361417) · [视频 MP4](https://video.twimg.com/amplify_video/2131676259318939648/vid/avc1/3840x2160/z8vNYd89lhydwT0X.mp4) |
| [47 层 Live2D 头部跟随](https://x.com/misakagogogo/status/2131961229275197692) | [@misakagogogo](https://x.com/misakagogogo) | 一张插画拆成 47 层，在浏览器里跟着真人转头、眨眼。 | TypeScript, WebGL 2 | [原帖](https://x.com/misakagogogo/status/2131961229275197692) · [视频 MP4](https://video.twimg.com/amplify_video/2131961162371862528/vid/avc1/1920x1080/vyIDTBOrOu6LkbR3.mp4) · [代码](https://github.com/Misakago/langcore-live2d-studio) |
| [把 Astra 接进 AITuber OnAir](https://x.com/shinshin86/status/2131737080695038346) | [@shinshin86](https://x.com/shinshin86) | 开源虚拟主播工具包直接支持该模型，填入 API key 后在模型列表里选中即可对话。 | TypeScript | [原帖](https://x.com/shinshin86/status/2131737080695038346) · [视频 MP4](https://video.twimg.com/amplify_video/2131664041760456704/vid/avc1/1600x900/iFoXuctA462qjxwg.mp4) · [代码](https://github.com/shinshin86/aituber-onair) |
| [把《桃花源记》做成三维场景](https://x.com/dotey/status/2131909617349480880) | [@dotey](https://x.com/dotey) | 把古文做成可漫游的三维场景，反复迭代补细节，比如落英缤纷。 | Three.js | [原帖](https://x.com/dotey/status/2131909617349480880) · [视频 MP4](https://video.twimg.com/amplify_video/2131908161095221248/vid/avc1/1920x1080/h5GRyrENOmZLEkda.mp4) · [代码](https://github.com/JimLiu/taohuayuan) |
| [把《清明上河图》做成可行走的世界](https://x.com/Khazix0918/status/2131535183144996911) | [@Khazix0918](https://x.com/Khazix0918) | 三小时把宋代长卷做成三维世界，作者说还能开持久模式继续迭代。 | Three.js, persistent mode | [原帖](https://x.com/Khazix0918/status/2131535183144996911) · [视频 MP4](https://video.twimg.com/amplify_video/2131534807645696000/vid/avc1/1920x1080/X2jIO9WWFS9pwAxa.mp4) |
| [用平面像素图做出保时捷 930](https://x.com/dwhitedesign/status/2131530777359700018) | [@dwhitedesign](https://x.com/dwhitedesign) | 四张像素视图叠成可旋转的伪 3D 跑车，配套一个可复用的 Agent skill。 | Agent skill | [原帖](https://x.com/dwhitedesign/status/2131530777359700018) · [视频 MP4](https://video.twimg.com/amplify_video/2131530638335295488/vid/avc1/1920x1080/11wgKwyiU51QbgQh.mp4) · [代码](https://github.com/danielwh2/sprite-stacking) |
| [给索尼墨水屏补一个 macOS SDK](https://x.com/eta1ia/status/2131648736870998517) | [@eta1ia](https://x.com/eta1ia) | 索尼 ELF-MN1 只有 Windows 驱动，作者让模型补出 macOS SDK 并开源。 | Code | [原帖](https://x.com/eta1ia/status/2131648736870998517) · [视频 MP4](https://video.twimg.com/amplify_video/2131648481697861632/vid/avc1/1080x1920/u_PSG4yru7TNc6cU.mp4) · [代码](https://github.com/aRySt0cat/elf-mn1-mac-sdk) |
| [从 YouTube 独奏视频生成吉他谱](https://x.com/swaglord__420/status/2131934513991495809) | [@swaglord__420](https://x.com/swaglord__420) | 把应用的决策模型换成 Astra，现在能把独奏视频对成同步六线谱，并做指法可视校验。 | Code | [原帖](https://x.com/swaglord__420/status/2131934513991495809) · [视频 MP4](https://video.twimg.com/amplify_video/2131934114488229888/vid/avc1/1080x1350/W48yNB5oOWk-D1xU.mp4) · [代码](https://github.com/robinnnnn/yt-guitar-tabs) |

### 可运行的代码仓库

多数案例只发视频和提示词；下面这些仓库把代码也放了出来，可以直接复刻。

- [lovisdotio/cloud-lab](https://github.com/lovisdotio/cloud-lab): 论文级体积云的完整 WebGL 2 实现，575 星。
- [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles): 630 套 C++ 视频风格和 15 支长片，都带源码，1,384 星。
- [RezAIT00/agent-demos](https://github.com/RezAIT00/agent-demos): 固定提示词 + 多个模型的产出对照，含那支 51 分钟短片，365 星。
- [zahT3/china](https://github.com/zahT3/china): 《China》宣传片的代码、提示词、工作记录与流程，521 星。
- [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking): 把四张像素视图加成可旋转伪 3D 精灵的 Agent skill，2,345 星。
- [JimLiu/taohuayuan](https://github.com/JimLiu/taohuayuan): 《桃花源记》三维场景的可运行工程，151 星。
- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio): 47 层 Live2D 工作台，AGPL-3.0，商用前先看许可，3,148 星。
- [shinshin86/aituber-onair](https://github.com/shinshin86/aituber-onair): AI 虚拟主播的 TypeScript 工具包，已接好该模型，380 星。
- [robinnnnn/yt-guitar-tabs](https://github.com/robinnnnn/yt-guitar-tabs): 独奏视频同步六线谱，带指法可视校验，132 星。
- [sansynx/elloracaves](https://github.com/sansynx/elloracaves): 凯拉萨神庙开凿过程的推演场景。
- [grandvisionsai/Skyfire-Descent](https://github.com/grandvisionsai/Skyfire-Descent): 两分钟龙背穿城的 three.js 工程。
- [sepehr071/interstellar-tars](https://github.com/sepehr071/interstellar-tars): 《星际穿越》对接段落的可玩 three.js 游戏。
- [aRySt0cat/elf-mn1-mac-sdk](https://github.com/aRySt0cat/elf-mn1-mac-sdk): 索尼 ELF-MN1 墨水屏的 macOS SDK。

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

创作者作品请附原帖、一句话说明、作者自述用到的工具，以及作者公开的代码仓库；没有可打开的原帖或视频的作品不收录。

## 许可证

[CC0-1.0](LICENSE)，公有领域。

---

## 推广 / Promotion

本段为推广内容，不影响清单的收录标准。 / Promotional content. It does not affect the list's inclusion criteria.

**中文**：[bestapi.fugue.pro](https://bestapi.fugue.pro) 是 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

**English**: [bestapi.fugue.pro](https://bestapi.fugue.pro) is an AI API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

第三方服务，使用前请自行确认可用性、密钥处理和计费规则。 / Third-party service. Check availability, key handling, and billing terms before use.
