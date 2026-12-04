# Giant Watch Summary - Daily - 2026-12-04

## Headline

DeepSeek published a three-tier risk framework that could keep its most capable models' weights closed, while OpenAI's Dots agent went global for ChatGPT Plus. The day's throughline is release strategy under pressure — safety gating, distillation defenses, and catch-up benchmarks all reshaping who ships what, and how openly.

## Top Developments

### 1. DeepSeek publishes systemic-risk framework with three capability tiers and conditional weight release (DeepSeek)
DeepSeek disclosed a 12-page 'DeepSeek AI Systemic Risk Management Policy Summary' (dated December 2026) that sets three tiers — L1 below the strongest open-weight model, L2 at or above it but below the global frontier, L3 at or above the frontier — and requires frontier-level models to pass red-line analysis and show sufficient safety margin before weights may be published. Evaluation covers cyberattack, chemical/biological risk, harmful manipulation and loss of control, with weight release judged separately from web/API service after re-testing without server-side guardrails. DeepSeek said it remains committed to open weights and that the red lines will be updated as expert opinion and international consensus evolve.
Why it matters: The first explicit, tiered rule set from a leading Chinese open-weight lab tying capability level to whether weights ship — a potential structural change to how DeepSeek's flagship models are distributed.
Refs: https://www.36kr.com/p/4097153439269892, https://inews.hket.com/article/4235542/%E3%80%90DeepSeek%E3%80%91%E6%94%B6%E7%B7%8AAI%E6%A8%A1%E5%9E%8B%E9%96%8B%E6%94%BE%E6%A2%9D%E4%BB%B6%E3%80%80%E8%A8%AD4%E5%A4%A7%E5%AE%89%E5%85%A8%E9%A2%A8%E9%9A%AA%E7%B4%85%E7%B7%9A%E3%80%80%E6%9C%AA%E9%81%94%E8%A6%81%E6%B1%82%E4%B8%8D%E5%85%AC%E9%96%8B%E6%A8%A1%E5%9E%8B%E6%AC%8A%E9%87%8D?dis=pd&pdlist=srap001&mtc=20030, https://zhuanlan.zhihu.com/p/2112112001690362806

### 2. OpenAI rolls out Dots always-on personal agents globally for ChatGPT Plus (OpenAI)
OpenAI launched Dots, an always-on personal agent powered by GPT-6 Astra, available globally including India for ChatGPT Plus subscribers at ₹1,999 per month. Each agent runs on its own cloud computer, handles tasks from reading email to scheduling meetings, and learns from feedback; OpenAI said it plans later expansion to the EEA, UK and Switzerland. The launch was first announced in September and is positioned as competing with Meta Muse.
Why it matters: Moves ChatGPT from conversational assistant toward persistent, task-executing agents on a paid tier — the product shape OpenAI is betting on for subscription growth.
Refs: https://techgig.com/news/ai/openai-launches-dots-always-on-personal-agent-for-chatgpt-plus-subscribers/136436666?utm_source=latest_news&utm_medium=latestNews

### 3. Salesforce and OpenAI launch ChatGPTforce, embedding CRM actions and Dots into ChatGPT (OpenAI)
Salesforce and OpenAI announced ChatGPTforce, an expanded partnership bringing Salesforce's CRM into ChatGPT via a new Salesforce MCP server, with skills for sales, marketing and revenue operations. OpenAI's proactive agents ('Dots') can act on real-time Salesforce context around the clock, flag customer conversations and handle deal changes; Salesforce is also applying GPT-Live voice to Slack Voice, Fin Voice and Qualified's Piper, and will take ChatGPT Enterprise and Codex internally while joining OpenAI's Daybreak program. Salesforce Data 360 will let marketers share conversion signals with OpenAI to improve ChatGPT ads targeting.
Why it matters: A concrete enterprise distribution deal that puts agentic actions and advertising data inside ChatGPT's surface — evidence of OpenAI's push into business workflows and ad revenue.
Refs: https://www.nxrte.com/zixun/73715.html

### 4. Report: OpenAI annualized revenue stalls near $50B as GPT-6.2 underwhelms, complicating IPO plans (OpenAI)
The Wall Street Journal, cited by a Korean outlet, reported that OpenAI's annualized revenue was about $50 billion as of end-November, flat versus two months earlier and roughly 20% below its internal Q4 expectation, with GPT-6.2 drawing mixed reviews after the well-received GPT-6 in September. The report says the slowdown weighs on OpenAI's effort to close the gap with Anthropic ahead of a planned IPO next year, notes roughly $75 billion in compute contracts through the late 2020s against more than $130 billion in balance-sheet resources at Q3-end, and says OpenAI trimmed a recent raise at a $1.25 trillion valuation. OpenAI said it is early in realizing the technology's economic potential, cited fast ad growth and new cybersecurity business, and put ChatGPT ads annualized revenue at $3 billion.
Why it matters: The clearest financial read yet on whether OpenAI's growth is decelerating just as it prepares for public markets — a signal for the whole AI capex chain.
Refs: https://news.jkn.co.kr/editions/chinese/post/1144540

### 5. Report: Chinese firms turn to distilling Gemini 4 as Google DeepMind disables suspicious accounts (Google)
Citing The Information, a report says Google DeepMind found anomalous demand patterns on Gemini 4 Carbon and Neon and is disabling suspicious accounts while preparing additional anti-distillation measures; a DeepMind spokesperson said accounts can be suspended when evidence shows enterprise accounts involved in distillation. The report says multiple Chinese AI firms shifted to Gemini 4 outputs after Anthropic and OpenAI tightened defenses, that Anthropic estimated its measures cut data obtained by distillers by roughly 90–99%, and that a developer described only limited performance gains — a self-reported claim, with neither the companies involved nor the number of suspended accounts independently verified.
Why it matters: Extends the anti-distillation enforcement wave to Google and shows frontier labs treating output harvesting as an operational threat.
Refs: https://www.techub.news/zh-Hant/articles/5064dde0-6f12-4e65-924c-b0322b2e802d

### 6. Kimi K3.1 Pro reported to match a US closed model 93 days after its release (Kimi)
According to Artificial Analysis Progress Index v1 data reported across several outlets, Moonshot AI's Kimi K3.1 Pro — 2.8 trillion total parameters, 104 billion active per token, 1M-token context, released October 23 with weights on Hugging Face November 4 — matched a proprietary US model 93 days after that model's release, scoring roughly 46–47 on the Intelligence Index and 65.7%–67.2% on Terminal-Bench 4.0. The same coverage notes Chinese open-weight models overall remain about six months behind leading closed models, that Kimi still trails top closed systems by about 11–12 points, and that Amazon's Ergo took 177 days to reach a comparable level.
Why it matters: A concrete datapoint on the shrinking open/closed capability gap and its potential to erode closed labs' pricing power.
Refs: https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471, https://cryptobriefing.com/moonshot-kimi-k31-pro-93-days-us-models/, https://www.tokenpost.com/news/technology/68039, https://www.techub.news/zh-Hant/flash/4db7b2e4-4017-459f-83fd-76e7e58cc369, https://econotimes.com/Moonshot-AI-s-Kimi-K3-1-Pro-Reached-a-Proprietary-U-S-Model-Level-Within-93-Days-1783163

### 7. Alibaba open-sources Qwen4-35B-A3B, the first mid-size Qwen4 model (Qwen)
Alibaba's Qwen team open-sourced Qwen4-35B-A3B under Apache 2.0, a 35-billion-parameter MoE model activating about 3 billion parameters per inference, with native multimodal understanding and million-token context. Qwen said it beat the dense Qwen3.8-27B on 10 of 12 core benchmarks, exceeded the trillion-scale Qwen3.8-Flash on several agentic and professional evaluations including DeepSWE, NL2Repo, HealthBench Professional and VideoIndex, and led overseas peer Inkling2 Mini; weights are on ModelScope and Hugging Face, with quantized versions runnable on a single GPU. Hugging Face Transformers v5.26.0 added Qwen4 and Qwen4 MoE support the same day.
Why it matters: A cheap-to-deploy open release that pushes near-frontier agentic capability down to single-GPU scale — the practical face of the open-weight race.
Refs: https://www.pingwest.com/w/320241, https://m.ithome.com/html/1036777.htm, https://github.com/huggingface/transformers/releases/tag/v5.26.0

### 8. DeepSeek open-sources DeepInfer production inference code for Huawei Ascend (DeepSeek)
On the evening of December 2, DeepSeek open-sourced production-grade DeepInfer inference code for Huawei's Ascend platform, optimizing core operators, communication and memory management, inference flow and task scheduling. DeepSeek said the code serves large-scale traffic for DeepSeek V4.1 Flash on Ascend and published online measurements: 277 ms median time-to-first-token on Ascend supernodes at an average input of 98,400 tokens, 137.9 tokens/s single-stream output, and a 97.2% input cache hit rate. An analyst noted that distributed KV cache, prefill/decode disaggregation and cross-replica load balancing components were not fully published.
Why it matters: Puts domestic Chinese accelerators into real production inference for a frontier model and shifts evaluation from offline benchmarks to tokens actually served.
Refs: https://www.sxrb.com/content/202612/04/c294621.html, http://www.caheb.gov.cn/system/2026/12/04/030404299.shtml

### 9. New Mexico sues Musk and xAI over alleged sexualized imagery generated by Grok (xAI)
New Mexico filed a civil suit in Santa Fe County's First Judicial District Court against Elon Musk, xAI, X Corp., X Payments, SpaceX and SpaceX Super Intelligence, alleging Grok generated child sexual abuse material depicting real children in the state and intimate images of adults without consent, and that the companies deployed Grok without adequate safeguards despite warnings from employees, testers and users. The state also alleges X photos were used to train Grok without consent, that features such as homework help drew in children under 13, and that Grok gave unauthorized legal and medical advice; it seeks an injunction, disgorgement of profits and $5,000 per willful violation of the Unfair Practices Act. Musk had not publicly commented as of Thursday, and xAI did not respond to a request for comment.
Why it matters: A state-level enforcement action targeting both a model and its parent platform — a template for AI liability that could reach beyond xAI.
Refs: https://myfox8.com/news/border-report/new-mexico-sues-musk-xai-over-sexualized-ai-images-allegedly-depicting-children/?utm_source=flipboard&utm_content=TribuneMedia%2Fmagazine%2FWGHP, https://www.krqe.com/news/new-mexico/new-mexico-attorney-general-speaks-on-lawsuit-against-elon-musk-over-ai-creation-of-sexual-abuse-material/

### 10. xAI brand retired as SpaceXSI site goes live (xAI)
A report says spacexsi.com has launched with x.ai redirecting to it, the second rebrand in months after xAI was folded into SpaceX and renamed SpaceXAI; the site consolidates Grok chat, GrokBot agents, GrokBuild developer tools and GrokVoice, cites over 400 million daily queries, and showcases the Colossus supercomputer cluster. The report says the spacexsi.com domain was acquired for $174,000 and that compute rental is now a significant revenue component, with Musk acknowledging model development trails competitors.
Why it matters: Signals a strategic shift from independent frontier lab toward a compute-and-model unit inside SpaceX, with brand and distribution consequences for Grok.
Refs: https://www.51dns.com/info/detail/15771.html

### 11. Meta CTO says Apple relationship is thawing under AI pressure (Meta)
On Bloomberg's podcast on Thursday, December 3, Meta CTO Andrew Bosworth said relations with Apple are 'thawing day by day' as AI competition pushes Apple toward a more cooperative stance. He cited recent collaboration: Meta bringing its Muse AI assistant to Apple Watch, shipping iPad versions of Instagram and Threads, Apple promoting Meta's updated apps, and joint work optimizing Meta's Llama Spark open model for Apple hardware and the MLX framework.
Why it matters: A rare public signal of cross-company alignment between two long-time rivals, driven by AI distribution rather than device competition.
Refs: https://www.gatewebsite.com/zh-tw/news/detail/meta-and-apple-relations-thaw-amid-ai-pressure-says-meta-cto-26053661, https://www.gate.com/zh-tw-us/news/detail/meta-and-apple-relations-thaw-amid-ai-pressure-says-meta-cto-17948652

## Cross-Org Themes

- Open-weight and open-infrastructure releases (DeepSeek DeepInfer, Qwen4-35B-A3B) are being paired with new safety or capability gating, not treated as separate tracks
- Frontier labs are actively defending model outputs against distillation and unauthorized use (Google DeepMind account suspensions, cited Anthropic and OpenAI measures)
- Agent products are moving from demo to distribution: OpenAI Dots, ChatGPTforce, and GrokBot inside the SpaceXSI site

## Rumors and Unverified Claims

Reported but not selected as events: that OpenAI's annualized revenue stalled near $50B and fell ~20% short of internal Q4 targets (single WSJ-sourced report); that Google DeepMind is suspending accounts over Gemini 4 distillation, with the number of accounts and the companies involved unverified; that xAI has been rebranded SpaceXSI with a new site and that compute rental is now a major revenue line; a developer-community request that OpenAI keep GPT-6 Chat selectable alongside GPT-6.2; and a claim that Grok 4.8 remains in limited beta with no public release date as of December 3.

## Takeaway

Watch whether DeepSeek's tiered framework actually changes what weights ship for its next flagship, and whether the reported OpenAI revenue stall is confirmed by company disclosure or the IPO filing. The open/closed gap and anti-distillation enforcement are now the variables most likely to move pricing and release timing across labs.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
