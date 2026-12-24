# Giant Watch Summary - Daily - 2026-12-24

## Headline

OpenAI's GPT-6.3 Astra rollout and Google's Gemini post-training retrospective dominate the day, with both companies pushing agentic and multimodal capabilities into production. The episode's throughline is the shift from model launches to agent behavior, licensing, and infrastructure economics.

## Top Developments

### 1. OpenAI rolls out GPT-6.3 Astra with Live Video, Australian voices, and Mac control (OpenAI)
OpenAI's GPT-6.3 Astra is now available in ChatGPT, Codex, and the API, described as better at coding, visual design, and professional work and the first Astra model that can understand audio and video directly. The rollout includes GPT-Live-1.2 voice with two Australian English voices, Live Video and screen sharing for Plus, Pro, Business, and Enterprise users on iOS and Android, and a Mac feature called Skydive that lets ChatGPT operate the computer under user supervision. Plus, Pro, and Business users get three times as much Astra usage as with GPT-6.2 Astra on the same plan.
Why it matters: A flagship model refresh paired with live multimodal input and desktop control marks OpenAI's push from chat into supervised computer-use agents, while the usage multiplier is a direct competitive lever against rival subscription tiers.
Refs: https://www.gadgetguy.com.au/chatgpt-gets-aussie-voices-live-video-and-a-summer-santa-whats-new-in-australia/

### 2. OpenAI upgrades ChatGPT for financial institutions with GPT-6.3 Astra (OpenAI)
OpenAI added expanded analysis tools and financial data to ChatGPT for banks, asset managers, and investment firms, citing GPT-6.3 Astra's improved financial reasoning for parsing financial documents and earnings-call transcripts. Two new financial datasets cover market consensus expectations and private-company profiles, and existing enterprise customers can apply for access. A separate report says an internal OpenAI evaluation found the new model's average score across 56 investment-banking tasks exceeded Claude Fable 5.2, with per-task cost about 70% lower.
Why it matters: The financial-services package turns the Astra refresh into an enterprise revenue push, and the reported head-to-head comparison with Anthropic's Fable tier frames the competitive stakes in professional workflows.
Refs: https://summary.jrj.com.cn/stock/bk/400136528

### 3. Google publishes Gemini post-training retrospective, citing Neon safety gains (Google)
Google's official blog published an interview with DeepMind VP and Gemini post-training head Melvin Johnson titled 'How We Brought Gemini Back to the Cutting Edge.' Johnson said Google rebuilt programming and agent training data, post-training schemes, and evaluation pipelines from scratch, ran small Flash models in parallel with a new pre-training base, and built an internal feedback loop involving more than 100,000 engineers. The Neon safety report cited a 43% reduction in under-service loss and a 13% reduction in overreach loss versus Carbon, plus an Impossible Task Evaluation for feasibility and permission boundaries. The article also cites more than 100 trillion tokens processed on Google's API in Neon's first two weeks and more than doubled Google AI Ultra paid subscriptions.
Why it matters: The retrospective is a rare public account of how a frontier lab rebuilt its post-training stack, and its emphasis on measuring agent under-service and overreach signals that behavior engineering is becoming a first-class competitive discipline.
Refs: https://eu.36kr.com/en/p/4125494039695877, https://www.toutiao.com/article/7722668285279437353/?wid=1798075227565

### 4. Google's 2026 year in review details TPU 8t/8i split, Suncatcher satellite TPUs, and Gemini element naming (Google)
Google's 2026 year in review, bylined by James Manyika, Koray Kavukcuoglu, and Demis Hassabis, groups the year's work into Gemini models, TPU chips, scientific tools, and healthcare, climate, and society applications. It describes an eighth-generation TPU split into 8t for training and 8i for inference, followed by 8i Max and 8tx variants; Project Suncatcher's prototype satellite carrying four TPUs and returning a Gemma 4 poem as a 'Hello World' moment; element-based Gemini naming with Helium, Argon, Carbon, Hydrogen, Neon, and Titanium; and tools including AlphaGenome Atlas, Co-Scientist, Cogentic, and Antigravity.
Why it matters: The review ties Google's model cadence to custom silicon and scientific tooling, showing that its competitive position rests on full-stack co-design rather than model releases alone.
Refs: https://en.kocpc.com.tw/archives/29811

### 5. Anthropic's year-end review cites Opus 5.6 and Sonnet 5.6 launch and stricter Claude Constitution (Anthropic)
A year-end column says Anthropic released Opus 5.6 and Sonnet 5.6 on December 21 at unchanged prices, with gains in coding, business workflows, and spatial vision including 3D modeling and visual reasoning. It also says Anthropic updated its 'Claude Constitution' after a six-week safety review and added guardrails blocking high-risk cybersecurity, advanced biology, and LLM pre-training research, drawing pushback from independent researchers who say the restrictions impede external safety work. The column further cites a joint statement with OpenAI on post-quantum cryptography, an Arm hardware-standard collaboration, and a $100 million program to fund scientists exploring biological findings surfaced by Claude.
Why it matters: The account frames Anthropic's December as a simultaneous capability and governance move, and the researcher backlash makes the safety guardrails a live controversy rather than a settled policy.
Refs: https://www.chinapress.com.my/20261224/ai%e4%bc%81%e9%a3%9e%ef%bd%9c%e5%88%98%e5%93%b2%e6%b6%b5%e5%8d%9a%e5%a3%ab%ef%bc%9a%e5%b1%9e%e4%ba%8eclaude%e7%9a%842026%e5%b9%b4/

### 6. Z.ai publishes GLM-5.4 weights with a revised $1B MaaS security-review threshold (GLM)
Z.ai's GLM-5.4 repository makes a 754-billion-parameter model inspectable and lists SGLang, vLLM, TokenSpeed, and Transformers as serving frameworks, but the model card lists no benchmark scores. The current license sets a $1 billion aggregate-revenue threshold for licensees or affiliates operating a Model-as-a-Service business, reduced from an initial $10 billion figure, above which Z.AI's security review is required before commercial use. The license defines MaaS as giving third parties inference or fine-tuning access with meaningful control over inputs, parameters, or training data, and excludes end-user products where capabilities are solely embedded in specific features and mere relaying of requests to models hosted by others.
Why it matters: The license change makes product architecture part of the compliance calculation for anyone building on GLM-5.4, and the lower threshold widens the set of operators who must plan for a Z.AI review.
Refs: https://tech.yahoo.com/ai/meta-ai/articles/glm-5-4-weights-license-024354963.html, https://forkast.news/glm-5-4-weights-and-the-licenses-1b-maas-threshold/

### 7. OpenUncensored releases abliterated GLM-5.4 build claiming zero refusals (GLM)
OpenUncensored published GLM-5.4 Uncensored on Hugging Face on December 23, the same day Z.ai released the base weights. The builder reports that refusals on its 96 harmful prompts fell from 92 of 96 in the original GLM-5.4 to zero, with complete answers rising from 1 to 77 at low reasoning effort and 84 at high effort, while MMLU moved from 92.8% to 91.7% and KL divergence on ordinary prompts was 0.07. The edit touches 29 tensors across 22 of 282 weight files, keeps the MXFP8 format at 780.2 GB with a 1,048,576-token context, and carries the base glm-5.4 license, which OrcaRouter says has not been assessed for commercial use. OrcaRouter notes it did not independently test the model and that all figures come from the builder.
Why it matters: The release shows how narrowly a refusal layer can be removed from a large open-weight model, and the single-source evidence plus unresolved license status make it a research checkpoint rather than a deployable product.
Refs: https://www.orcarouter.ai/zh-CN/blog/glm-5-4-uncensored-review, https://www.orcarouter.ai/zh-TW/blog/glm-5-4-uncensored-review, https://www.orcarouter.ai/zh-CN/blog/how-to-run-glm-5-4-uncensored

### 8. OneLittleWeb report puts DeepSeek at 2.96B visits, No. 1 in China (DeepSeek)
OneLittleWeb's AI tools ranking index reports DeepSeek's site drew 2.96 billion visits from November 2025 to October 2026, up 40.6% from 2.11 billion in the prior period, moving it from seventh to sixth globally with 2.05% share of all AI tool visits. October 2026 monthly visits reached 295 million, above the 277 million peak in February 2025. DeepSeek held 21.2% of AI tool visits in China, ahead of Doubao at 17.1% and ChatGPT at 14.4%, and about 79% of its visits came from outside China. The same ranking shows Claude up 508.0% to 7.09 billion visits and Gemini up 353.4% to 11.68 billion.
Why it matters: The data supports the claim that DeepSeek's user base has stabilized beyond its initial surge, and its China lead is the clearest exception to ChatGPT's global dominance in the ranking.
Refs: https://www.163.com/dy/article/LETJRH160511B8LM.html, https://m.ithome.com/html/1046673.htm

### 9. DeepSeek open-sources DeepInfer for Huawei Ascend as V4.1-Flash serves production traffic (DeepSeek)
A report on domestic model-and-chip pairing says DeepSeek open-sourced production-grade DeepInfer inference code for Huawei's Ascend platform in early December, with Ascend 950DT carrying large-scale DeepSeek-V4.1-Flash user traffic in production. DeepSeek published V4.1-Flash online data on December 1: at an average 98K-token input, P50 time-to-first-token was 277ms, single-stream output reached 138 tokens/s, and revenue was 117.9 yuan per card-hour at off-peak pricing. The report also cites GLM-5.3-Flash's August trial of domestic chip clusters and DeepSeek's KV-cache compression to about 890 bytes per token using a causal encoder-decoder architecture, cross-layer cache reuse, and FP4 quantization.
Why it matters: The deployment gives a concrete production data point for domestic-chip inference economics, and the open-sourced inference stack lowers the adaptation barrier for other model makers.
Refs: https://www.toutiao.com/article/7722536030837965350/?wid=1798043724542

### 10. Moonshot AI releases Kimi K3.2 Flash with 1M-token context (Kimi)
Moonshot AI introduced Kimi K3.2 Flash, aimed at everyday office and repetitive tasks, with text, image, and video input, a 1-million-token context window, and AI agent capabilities. Compared with Kimi K3.1 Pro, its API pricing is markedly lower on standard input and output rates, though third-party evaluation notes higher output-token usage, so actual cost depends on task shape and call volume.
Why it matters: The release extends the low-cost, long-context segment of the market, and the caveat about higher output-token consumption shows that headline API price cuts do not translate directly into lower total cost.
Refs: https://www.digitaltoday.co.kr/cn/list?view_type=sm&sc_word=Open-Weight

## Cross-Org Themes

- Agent behavior and safety guardrails are becoming product features, from Google's under-service and overreach metrics to Anthropic's stricter Claude Constitution and GLM-5.4's license review.
- Long-context and low-cost positioning is spreading across vendors, with Kimi K3.2 Flash's 1M-token window and DeepSeek's KV-cache compression.
- Open-weight releases are shifting governance questions to licensing and third-party edits, as seen with GLM-5.4's MaaS threshold and the abliterated build.

## Rumors and Unverified Claims

A report says OpenAI is developing a 'Hey ChatGPT' voice wake feature for Samsung phones, and that ChatGPT's advertiser count grew 300-fold in eight months to more than 181,000; neither claim was selected as an event.

## Takeaway

The next evidence to watch is whether agent-behavior metrics and license terms hold up under independent testing, and whether OpenAI's reported financial-task advantage over Claude Fable 5.2 is reproduced outside its internal evaluation.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
