# Giant Watch Summary - Daily - 2026-12-13

## Headline

OpenAI 将 GPT-6.3 Astra 推向付费用户，这是首个原生处理音频和视频 token 的 Astra 模型；与此同时，Anthropic 披露了一款未发布的内部模型，其能力超过其 8 月风险报告所覆盖的范围。

## Top Developments

### 1. OpenAI 向付费 ChatGPT 层级推出 GPT-6.3 Astra，支持原生音频和视频 (OpenAI)
据一篇报道，OpenAI 于 12 月 11 日开始向付费 ChatGPT 订阅用户推出 GPT-6.3 Astra。该报道称，这是首个直接处理视频和音频、不依赖转录文本或逐帧提取的 Astra 模型；Plus、Pro 和 Business 用户获得的使用量是 GPT-6.2 Astra 的三倍。Plus 和 Pro 上的新 Work 对话默认使用该模型，Plus 上采用 Light 推理；Free 和 Go 计划无法访问。OpenAI 的定价页面将 GPT-6.3 Astra 列为 Plus 和 Pro 层级可用的高级推理模型，Pro 层级由 GPT-6 Astra 驱动。
Why it matters: 这是本周唯一一个已确认的前沿模型发布，并且它把原生音视频 token 处理作为差异化卖点，而不是依赖转录或抽帧工具。
Refs: https://arynews.tv/openai-launches-gpt-6-3-astra-with-native-audio-and-video-tokens, https://chatgpt.com/zh-Hant-HK/pricing/?openaicom_referred=true

### 2. Anthropic 披露未发布的 Model 7，并将自动化 AI 研发风险评级上调至“不确定” (Anthropic)
据一篇汇总报道，Anthropic 在 12 月发布的风险更新中描述了一款内部模型 Model 7，称其能力显著强于 2026 年 8 月风险报告所评估的模型。报道称，一份工作论文给 Model 7 的能力指数评分为 186.32，而 Model 6 为 183.59、Model 5 为 179.99；Anthropic 将关键领域自动化 AI 研发的风险评级从“低”上调至“不确定”，并将错位风险从“非常低”上调至“低”，同时降低了信心。报道称，Anthropic 未宣布发布日期、价格或产品名称，并称该模型已在内部使用数周。
Why it matters: 这是首个具体案例：一个前沿模型已经存在并运行，但被留在市场之外；同时，实验室自身的风险框架被用来证明这一决定。
Refs: https://shattered.io/anthropic-model-7-186-32-capability-score-ai-rd-risk-uncertain-dec-13/

### 3. 阿里云发布 Qwen3.8-Omni-Flash 原生全模态模型 (Qwen)
阿里云开发者文章将 Qwen3.8-Omni-Flash 描述为通义千问新一代原生全模态在线模型，基于 Qwen3.8-Flash-Next 架构，接受文本、图像、音频和视频输入，仅输出文本。文章称其上下文长度为 100 万 token，支持空间音频解析，覆盖 113 种语言和方言的音频输入，并支持可调思考强度。文章称，在 29 项综合评测中，该模型平均分较 Qwen3.5-Omni-Plus 提升超过 25%，并称音频输入 API 价格下降超过 98%。
Why it matters: 这是对 OpenAI 原生音视频方向的直接竞争回应，并且定价明显更低。
Refs: https://developer.aliyun.com/article/1798168

### 4. DeepSeek 开源昇腾生产级推理代码；Kimi 和 MiniMax 详述昇腾合作 (DeepSeek, Kimi)
据一篇报道，DeepSeek 于 12 月 1 日开源了其在华为昇腾平台上的生产级推理代码。报道称，在平均输入长度约 9.8 万 token 的情况下，昇腾 950DT 平台的首 token 延迟中位数为 277 毫秒，单流输出速度为每秒 138 token。报道还称，月之暗面 Kimi 表示，其 K3.1 Pro 模型已在昇腾超节点上完成 0Day 推理适配，并在 128 卡昇腾 Atlas 950 超节点上完成 LoRA 训练微调验证；MiniMax 则描述了其 M4 模型与昇腾的联合优化。
Why it matters: 这表明中国模型厂商正在把生产工作负载迁移到国产加速器上，并围绕这些加速器发布开源代码。
Refs: https://www.163.com/dy/article/LE17MGDE05198CJN.html

### 5. OpenAI 将在 Telangana 敲定 AI 与数据中心路线图 (OpenAI)
据一篇报道，由 OpenAI 首席技术官 Uday Ruddarraju 率领的代表团会见了 Telangana 首席部长 A Revanth Reddy，讨论该邦的数字计划。报道称，OpenAI 计划敲定在 Telangana 建设 AI 计算和数据中心基础设施的投资路线图，双方同意探索一套数字安全套件，并将 AI 纳入治理，下一次正式会议将在 Davos 举行以敲定协议。
Why it matters: 这标志着 OpenAI 在印度邦一级的算力布局，并将在 Davos 进入正式谈判阶段。
Refs: https://datacenters.economictimes.indiatimes.com/news/investments-deals/openai-to-finalise-ai-and-data-centre-roadmap-in-telangana/136692709

### 6. Nvidia 称 OpenAI、Meta、CoreWeave 和 Nscale 已采用 Vera CPU (OpenAI, Meta, Anthropic)
根据一份 Nvidia 财报电话会议记录，CoreWeave、Meta、Nscale 和 OpenAI 已采用 Nvidia 的 Vera CPU，加入了 AWS、OCI 和 SpaceXSI 的行列。记录还称，Meta 的 Muse agent 在 Nvidia 基础设施上推出后，前六周内在美国和加拿大完成了超过 1000 万次设置；Meta 计划扩大 Vera Rubin 硬件的部署。记录称，Anthropic 的年化收入在 10 月底达到 810 亿美元，并称 OpenAI 和 Anthropic 的前沿模型持续进步。
Why it matters: 这显示了前沿实验室的算力采购，以及 Meta 的 Muse agent 在 Nvidia 硬件上的规模。
Refs: https://www.google.com/finance/quote/NVDA:NASDAQ#3

## Cross-Org Themes

- 原生多模态输入（音频/视频 token）正成为前沿模型和低成本模型的差异化卖点
- 中国模型厂商正在围绕国产昇腾加速器整合生产工作负载
- 前沿实验室的算力采购正与模型发布同步推进

## Rumors and Unverified Claims

一篇报道称，Anthropic 的 Model 7 内部可用日期为 2026 年 11 月 10 日，但该日期未被确认为官方产品日期，不应解读为发布。

## Takeaway

本周的对比在于：OpenAI 把多模态模型推向市场，而 Anthropic 把更强的模型留在内部并上调风险评级。接下来要关注的是，Anthropic 的 Responsible Scaling Officer 门槛是否会在商业压力下维持，以及 Qwen 的低价全模态层级是否会在实际使用中侵蚀 Astra 的付费用户基础。

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
