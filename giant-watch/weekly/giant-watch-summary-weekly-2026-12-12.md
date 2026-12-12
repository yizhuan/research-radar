# Giant Watch Summary - Weekly - 2026-12-12

## Headline

DeepSeek's reported $250bn Shanghai IPO target is the week's biggest story, capping a stretch in which frontier labs shipped agent-centric products and coding flagships at a rapid clip. The through-line is the shift from chat to delegated, long-running work.

## Continuity with Daily Editions

- Daily editions had already covered several items also selected for this weekly report: DeepSeek's reported IPO target (11 Dec, daily rank 1); Google's Gemini-agent expansion (10 Dec, rank 1, and 11 Dec, rank 4); Meta's Muse launch in Korea (11 Dec, rank 3); Qwen4-35B-A3B (7 Dec, rank 3; 8 Dec, rank 9); and Qwen4-Max (11 Dec, rank 8).
- The clearest repeat coverage across daily editions was Google DeepMind's Formal Papers release (~27,939 Lean 4 formalizations), appearing 6–7 Dec (2 editions; best daily rank 1), and DeepSeek's DeepInfer production inference code for Huawei Ascend, appearing 7–9 Dec (2 editions; best daily rank 2). These recurring items are continuity context, not additions to the weekly ranking.
- Weekly ranks above are based on this week's gathered evidence only; the daily rollup is used solely to identify prior coverage and recurrence.

## Top Developments

### 1. DeepSeek reportedly targets ~$250bn valuation in Shanghai STAR Market IPO (DeepSeek)
Reuters-sourced reports say DeepSeek is seeking a valuation of around $250 billion and aims to file IPO documents by early February 2027, with a debut on Shanghai's STAR Market around mid-2027. The reports note the valuation would be a near-threefold jump from a funding round that concluded in October, and that the timetable and valuation are not finalised. Chinese coverage frames the listing as a potential valuation benchmark for the domestic model industry while flagging that DeepSeek's commercialization remains early-stage.
Why it matters: The largest capital-markets signal of the week for any named organization, and a potential public-market anchor for Chinese AI valuations.
Refs: https://www.rte.ie/news/business/2026/1210/1602430-china-deepseek-ai/, https://api3.cls.cn/share/article/2559116?os=web&sv=812&app=

### 2. OpenAI rolls out GPT-6.3 Astra in ChatGPT, Work and Codex with video and audio understanding (OpenAI)
OpenAI's release notes describe a staged rollout of GPT-6.3 Astra to eligible Plus, Pro, Business, Enterprise and Edu accounts, with improvements to coding, visual design and analysis, plus new Video Understanding and Audio Understanding for uploaded files in ChatGPT Work and Codex. The same notes record the retirement of Advanced and Standard Voice in favor of GPT-Live by default.
Why it matters: A flagship model refresh paired with new multimodal input surfaces, extending ChatGPT from text chat toward analysis of recorded media.
Refs: https://help.openai.com/en/articles/6825453-chatgpt-release-notes#1

### 3. Google opens global access to the Gemini agent for business, adds 'minis' coworker agents (Google)
Google Cloud said the Gemini agent is now globally available to organizations of every size, optimized for Gemini 4 Neon and embedded in Google Workspace, with specialized personal and team 'minis' in preview, self-serve Team plans, and governance features including agent identity and approval checkpoints. A companion CEO post says administrators can also opt to include Anthropic Claude Opus 5.5 and Sonnet 5.5, with OpenAI models rolling into the agent in preview the following week.
Why it matters: The week's most concrete enterprise-agent distribution move, and a notable multi-model posture from a hyperscaler.
Refs: https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent?e=48754805?utm_source=linkedin&utm_medium=social&utm_campaign=og, https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/?utm_campaign=Data%20Points&utm_medium=email&_hsenc=p2ANqtz-9P7HpO0V5UutMR-sgviZNsAz0obPh6TB31vZ4kp4Qv2cpZDmiHI_eCVfs2ZMqOQg6500Q6Fl8kfvKbU55dBV5fkGy2naSMiCZySDqYqPoZJrI09jU&_hsmi=100259272588&utm_content=453604749&utm_source=hs_email

### 4. Meta launches its Muse AI agent in South Korea with local commerce partners (Meta)
Yonhap reported that Meta officially launched its Muse agent in South Korea, announced by chief AI officer Alexandr Wang, with partnerships including Gmarket, Musinsa, Myrealtrip and Socar. Muse is described as handling multistep tasks such as bookings, shopping and price monitoring, and connecting to Facebook and Instagram. The report frames the launch as intensifying agent competition in Korea alongside OpenAI's Dots and local players.
Why it matters: A concrete geographic expansion of Meta's agent product into a competitive consumer market.
Refs: https://en.yna.co.kr/view/AEN20261210011100320?section=economy-finance/economy, https://m-en.yna.co.kr/view/AEN20261210011100320?section=search

### 5. Anthropic merges Claude Cowork and chat into a single entry point (Anthropic)
Anthropic's help center documents a new Claude experience that removes the distinction between Cowork and chat, letting Claude decide which tools to use for a request and return finished documents, spreadsheets and presentations. The rollout is staged across Pro, Max, Ultra, Team and Enterprise plans, with cloud task execution, mobile check-in, scheduled tasks and a permission setting controlling how independently Claude acts.
Why it matters: A product-architecture decision that positions Claude as a task executor rather than a mode-selection chatbot.
Refs: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude

### 6. Anthropic details automatic model fallback and safety classifiers for Opus 5 and 5.5 (Anthropic)
A help center article explains that Opus 5 and Opus 5.5 run classifiers on every request, including memory, connector content, search results and files, and may fall back to Opus 4.8 or block requests in cybersecurity, biology, frontier LLM development and distillation categories. Fallbacks are disclosed to users, and verified organizations can apply to the Cyber Verification Program or Life Sciences Verification Program.
Why it matters: Rare public detail on how a frontier lab operationalizes capability-tiered safeguards in production.
Refs: https://support.claude.com/en/articles/16049681-why-claude-switched-models-in-your-conversation-with-opus-5-or-opus-5-5

### 7. Z.ai's GLM-5.3 claims open-source SOTA coding and emergent vulnerability-discovery gains (GLM)
Z.ai's documentation says GLM-5.3, built on the same base model as GLM-5.2 with improvements from post-training, gains 50% over GLM-5.2 on its internal Z.ai Code Bench and reaches open-source SOTA on Terminal Bench 3.0 and Agents' Last Exam. It reports CyberGym at 84.5% and ExploitBench at 54.4%, and says testing with Chinese security teams identified 2,436 vulnerabilities across 269 projects, including 1,097 medium-to-high severity issues.
Why it matters: The most specific capability and real-world security-testing claims from any lab this week, with vendor-published caveats about remaining gaps to closed frontier models.
Refs: https://docs.z.ai/guides/llm/glm-5.3, https://docs.z.ai/release-notes/new-released, https://docs.bigmodel.cn/cn/update/new-releases

### 8. Moonshot releases Kimi K3.1 Pro, a 3-trillion-class model with 1M context (Kimi)
Moonshot's platform docs introduce Kimi K3.1 Pro as the first model in the K3.1 series and its most capable 3-trillion-class model, with a 1M-token context and a Highspeed variant. The docs cite 65.7% on Terminal-Bench 4.0, above GPT-6 Astra at 58.2% and just below Claude Opus 5.5 at 66.4%, plus best-in-class results on Office QA Pro v2 and SpreadsheetBench 2, and a reduction in single-fact error rate from 23.35% to 6.85% on a deliberately hard stress set.
Why it matters: A direct, named comparison against Western frontier models on coding and finance benchmarks.
Refs: https://platform.kimi.com/docs/guide/kimi-k3-1-pro-quickstart, https://platform.kimi.com/docs/guide/use-thinking-models

### 9. Alibaba Cloud lists Qwen4-Max and an open Qwen4-35B-A3B in its model catalog (Qwen)
Alibaba Cloud's model-studio release page lists Qwen4-Max as a new flagship multimodal MoE model for coding, office and agent tasks, compatible with OpenAI and Anthropic APIs, and Qwen4-35B-A3B as an open version of the flagship series released in December 2026 with 35B total parameters, ~3B active and a 1M-token context. The page also lists Qwen3.8-Flash and Qwen3.8-Omni-Flash.
Why it matters: A flagship-plus-open-sibling release pattern that keeps Alibaba competitive on both hosted and self-hosted tracks.
Refs: https://www.alibabacloud.com/help/zh/model-studio/newly-released-models#1, https://www.alibabacloud.com/help/tc/model-studio/newly-released-models#16

### 10. DeepSeek V4.1 Flash appears in Alibaba Cloud's model catalog with a 552B MoE architecture (DeepSeek)
Alibaba Cloud's release page describes DeepSeek-V4.1-Flash as a lightweight flagship in a new architecture series, with 552B total MoE parameters, an asymmetric causal encoder-decoder design, native multimodal vision, 1M context and 384K max output, and claims it outperforms DeepSeek-V4-Pro on several benchmarks. A later 1017 iteration is described as improving on Terminal-Bench 4.0, DeepSWE v1.1 and ProgramBench.
Why it matters: Evidence that DeepSeek's model line continues to iterate, though the sourcing is a third-party catalog rather than DeepSeek's own announcement.
Refs: https://www.alibabacloud.com/help/zh/model-studio/newly-released-models#1

### 11. Google releases Nano Banana 3 and a redesigned image experience in Gemini (Google)
Google DeepMind published a model card for Nano Banana 3, a Gemini 3-series image model adapted from Gemini 3.6 Flash with 1M-token image context and 4K image output, and a blog post describing a redesigned Gemini image experience with templates, custom styles, object-level editing and transparent backgrounds. Outputs carry SynthID watermarks and C2PA Content Credentials. WIRED reported the interface was led by former Apple designer Johnnie Manzari.
Why it matters: A consumer-visible product release with unusually detailed safety and limitation disclosure.
Refs: https://deepmind.google/models/model-cards/nano-banana-3/, https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/, https://www.wired.com/story/google-wants-ai-art-to-grow-up-and-hired-an-ex-apple-designer-to-lead-the-effort/

### 12. Google Cloud reports early Gemini 4 Hydrogen and Neon enterprise usage (Google)
A Google Cloud blog says launch volume for Gemini 4 Hydrogen and Neon more than doubled that of Gemini 3 Pro in each model's first four days, that more than 75% of requests ran with tools enabled, and cites customer quotes from Accenture, Salesforce, Palo Alto Networks and others on agentic and coding workloads. It also describes Neon availability for cyber defenders through the Fairwind Program.
Why it matters: Vendor-reported adoption metrics that, if durable, would support the agent-deployment narrative.
Refs: https://cloud.google.com/blog/products/ai-machine-learning/gemini-4-hydrogen-and-gemini-4-neon-on-google-cloud?hl=en

### 13. Anthropic's Jared Kaplan says biology is the company's highest priority (Anthropic)
In a Nature Q&A, Anthropic co-founder and chief science officer Jared Kaplan said the company's highest priority is biology and biomedical research, described a discounted-access program with over 400,000 seats in use and a small wet lab, and said he expects almost all important scientific discoveries in 2027 to involve AI. He also said Anthropic does not train on enterprise or API customer data by default.
Why it matters: A rare on-record statement of strategic priorities from a frontier lab executive.
Refs: https://www.nature.com/articles/d41586-026-04061-4

### 14. Meta researchers describe a multimodal brain-perception decoder (Meta)
A Baidu Baike entry, citing a 11 December report, describes a Meta AI research model called Brain Perception Decoder that reconstructs perceived video, audio and language from fMRI recordings, using 262.5 hours of scans from four volunteers and building on a Universal Brain Model trained on roughly 113,100 hours of brain activity. It notes the reconstructions do not accurately recover identities or faces and that the work is far from 'mind reading'.
Why it matters: A notable research result, but sourced here only through a secondary encyclopedia entry rather than a primary publication.
Refs: https://baike.baidu.com/item/Meta%20AI/68624208?bst=1797039896.965036fa30bbb8ca#sup-41#2

### 15. xAI documents Grok 4.7 as its frontier model across API and Bedrock (xAI)
xAI's developer docs describe Grok 4.7 as its most capable model for coding, agentic tasks and knowledge work, with a 500k-token context, configurable reasoning up to xhigh, and pricing of $2/$6 per million input/output tokens. Amazon Bedrock's model card lists a 524,288-token shared context, a September 28, 2026 launch date, and cross-Region-only availability.
Why it matters: Confirms Grok 4.7's positioning and distribution, though the material is reference documentation rather than a new release.
Refs: https://docs.grok.com/developers/grok-4-7, https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-xai-grok-4-7.html

## Cross-Org Themes

- Frontier labs converged on agentic, long-running task execution rather than single-turn chat
- Coding and terminal benchmarks are the shared scoreboard across OpenAI, Google, GLM, Kimi and xAI
- Chinese labs paired flagship releases with open-weight siblings or open-weight claims

## Rumors and Unverified Claims

DeepSeek's ~$250bn IPO valuation and February 2027 filing target rest on unnamed sources and are explicitly not finalised. Meta's Brain Perception Decoder result is reported only via a secondary encyclopedia entry, not a primary paper. A third-party comparison piece asserts Kimi K3.1 Pro launched October 23, 2026 with weights promised by November 4 and that GLM-5.4 is Z.ai's newest flagship, which conflicts with Z.ai's own pages naming GLM-5.3; those dates and the GLM-5.4 flagship claim are unconfirmed. The same piece reports Qwen4-35B-A3B as Apache 2.0 on Hugging Face and cites a per-token price shown by only one source.

## Takeaway

The competitive axis has moved from benchmark scores to whether agents can be trusted with delegated, multi-step work under enterprise governance. The next evidence to watch is independent verification of the coding and security claims, and whether DeepSeek's IPO filing actually lands on the reported timetable.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
