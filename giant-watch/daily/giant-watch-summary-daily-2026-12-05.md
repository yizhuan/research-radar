# Giant Watch Summary - Daily - 2026-12-05

## Headline

Alibaba open-sourced Qwen4-35B-A3B, a natively multimodal MoE model with a 1M-token context that runs on a single consumer GPU, while Google moved on the economics of agent workloads with a deferred Gemini tier. The day's episode is a shift from raw model launches toward deployment cost, reliability and local execution.

## Top Developments

### 1. Alibaba Qwen releases Qwen4-35B-A3B, the first open-weight Qwen4 model (Qwen)
Qwen released Qwen4-35B-A3B on December 4, the first open-weight model in the Qwen4 series. It is a mixture-of-experts model with 35B total parameters and roughly 3B active per token, natively supports text, image and video input, and carries a 1M-token context. Weights are on Hugging Face and ModelScope under Apache 2.0 for commercial use, and quantized versions run on a 24GB GPU or a 24GB-unified-memory Mac. Reported benchmarks show 61.8 on DeepSWE v1.1 versus 58.7 for the larger Qwen3.8-Flash-Next, but 16.1 on FrontierCode-AA 2.0 versus 27.1 for the predecessor.
Why it matters: A frontier-adjacent multimodal model released under a permissive license with single-GPU deployment lowers the barrier for private and on-device enterprise deployments, and puts pressure on closed API pricing.
Refs: https://ai.ltn.com.tw/article/breakingnews/5663542, https://www.163.com/dy/article/LDBPO9B20511CMF5.html, https://www.cnu.com.cn/trends/202612/304970.html, http://news.si163.com/daily/2026-12-05

### 2. Google Cloud makes deferred Gemini service tier generally available (Google)
Google Cloud launched a generally available deferred service tier for the Gemini platform, covering the Interactions API, Agent Development Kit and Deep Research, across gemini-4-argon, gemini-4-carbon, gemini-3.x and gemini-deep-research-1.0. Completed turns are priced at a 50% discount to standard pay-as-you-go rates, combinable with prompt caching, while cancelled, expired or failed turns are not charged. The tier adds server-side queuing and retries to avoid 429 errors and supports previous_interaction_id chaining for stateful multi-turn agents.
Why it matters: It applies batch-style pricing to dynamic, stateful agent workloads, targeting the cost and rate-limit problems that emerge as enterprises run longer autonomous agents.
Refs: https://itbrief.co.nz/story/google-cloud-launches-deferred-gemini-tier-for-ai-tasks

### 3. Pichai says Gemini 4 Neon passed 100T cumulative API tokens in two weeks (Google)
Sundar Pichai reportedly said Gemini 4 Neon surpassed 100 trillion cumulative tokens on Google's API within two weeks of launch, reaching that scale 50% faster than any prior model. The same report says Antigravity daily active users grew more than 60% and are still growing. The report notes that a section on paid Google AI Ultra uptake after the Gemini 4 launch was truncated and disclosed no figures.
Why it matters: A claimed adoption record for Google's newest flagship is the strongest usage signal in the window, though the underlying figures come from a single secondary report.
Refs: https://thinkai.news/zh-CN/news/207885916661858304

### 4. Google DeepMind's Humanity's First Exam finds a consistency gap in frontier models (Google)
Coverage of DeepMind's Humanity's First Exam benchmark, announced November 24, reports that 18 advanced models scored 96-98% on single-attempt pass@1 but averaged 85.8% under the strict family pass^4 metric, with individual models ranging from 80.5% to 92.4%. Visual perception errors accounted for roughly 73% of failures, concentrated in position, direction, path-following and counting tasks. GPT-6.2 Astra had the smallest gap at 7.6 points. DeepMind used Gemini 3.1 Pro as a deterministic judge and opened a Kaggle leaderboard with a community hackathon ending December 15, 2026.
Why it matters: It reframes model evaluation around repeat reliability rather than one-shot scores, with direct implications for agents and multimodal products that run the same task thousands of times.
Refs: https://cryptobriefing.com/google-deepmind-hfe-llm-reliability-gap/

### 5. Analysis ranks $200 AI subscriptions by tasks delivered, with Google leading (Google, Anthropic, OpenAI)
An analysis using Agent Arena data and SemiAnalysis estimates compared $200 premium subscriptions from Anthropic, OpenAI and Google DeepMind. Gemini 4 Hydrogen led daily drivers at 6,750 tasks per month (Agent Index 1,263), ahead of Claude Opus 5.5 at 4,704 (1,278) and GPT-6.2 Sol at 3,732 (1,217). Gemini 4 Neon led frontier models at 3,529 tasks (1,313), ahead of GPT-6.2 Astra at 829 (1,248) and Claude Fable 5.2 at 135 (1,433). The analysis says OpenAI had no model on the frontier and that Fable 5.2's top index score comes at $18.29 per task.
Why it matters: It shifts competitive framing from benchmark scores to cost-per-task under real subscription caps, a metric that favors Google's tiers in this dataset.
Refs: https://www.bestblogs.dev/en/status/2128882879937835156?utm_source=rss&utm_medium=feed&utm_campaign=resources&entry=rss_article_item

### 6. GLM-5.4 emerges as Z.ai's shipping flagship as GLM-5.5 release reports conflict (GLM)
Multiple sources describe GLM-5.4 as Z.ai's current flagship, launched November 23 and available on the API from December 2, with a 1M-token input context, 128K output, native vision input and always-on reasoning. Listed pricing varies by source: $1.40/$4.40 per 1M input/output tokens with $0.26 cached input in one account, and $1.25/$4.00 in another. Artificial Analysis reportedly scored it 42 on its Intelligence Index, ranking 54th of 99. Reports about a GLM-5.5 release conflict, with no official model card, pricing page or API entry from Z.ai.
Why it matters: Z.ai's flagship is being positioned for long-running coding agents and repo-scale automation, but inconsistent pricing and an unconfirmed successor complicate procurement decisions.
Refs: https://www.orcarouter.ai/zh-TW/blog/subq-savant-vs-glm-5-5, https://www.orcarouter.ai/zh-CN/blog/subq-savant-vs-glm-5-5, https://cnaihot.com/ai-models/z-ai--glm-5.4/, https://aiapi-pro.com/blog/glm-5-4-vs-minimax-m4-vs-qwen4-max-2026

### 7. Moonshot's Kimi Code 2.9.0 adds OSC 7577 terminal recovery (Kimi)
Moonshot AI released Kimi Code 2.9.0 on December 3, implementing the OSC 7577 terminal recovery protocol so a restarted terminal returns to the original working directory and restores the prior conversation. The implementation adds more than 2,000 lines of code and tests, signs recovery commands, clears credentials at startup to prevent subprocess or MCP spoofing, and distinguishes deliberate exit from system shutdown. The report says Kimi Code is the only domestic AI coding agent in stable release supporting both OSC 7501 and OSC 7577, while MiniMax MCode and Alibaba Qwen Code have OSC 7501 only.
Why it matters: It is a narrow but concrete developer-experience and security advance in the coding-agent terminal layer, where Chinese labs are competing on protocol adoption.
Refs: https://www.gatenode.irish/zh/news/detail/kimi-code-290-implements-osc-7577-terminal-recovery-protocol-26080538

## Cross-Org Themes

- Cost and efficiency of running agents, rather than raw capability, dominate the day's concrete releases
- Open-weight and local-deployment options (Qwen4-35B-A3B, GLM-5.4) are being positioned against closed cloud APIs
- Coding agents are the shared competitive target across Qwen, GLM and Kimi

## Rumors and Unverified Claims

Reports about a GLM-5.5 release conflict and remain unconfirmed: Reuters (Nov 26) said Z.ai planned a November launch that did not happen, citing two unnamed sources and chip/distillation restrictions; a Zhipu executive called the leaked timeline fake; a community thread said Z.ai clarified the model was not delayed and was set for December; a secondary report described a three-trillion-parameter model delayed to 2027. Z.ai has issued no model card, pricing page, API entry or release notes. Separately, a Wall Street Journal-cited report said OpenAI's Q4 revenue lagged internal targets, with annualized revenue around $50B at end-November, attributed partly to a muted reception for GPT-6.2; this was not selected as an event.

## Takeaway

The competitive axis is moving from benchmark headlines to cost-per-task, deployment flexibility and repeat reliability. The next evidence to watch is whether Google's deferred-tier pricing and Qwen's open weights actually shift enterprise procurement, and whether DeepMind's HFE leaderboard survives its December 15 community submissions.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
