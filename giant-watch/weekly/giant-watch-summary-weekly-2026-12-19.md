# Giant Watch Summary - Weekly - 2026-12-19

## Headline

Anthropic said it will block Claude from LLM pretraining research starting with its next Opus model, a voluntary capability limit that lands as the same week's releases push agents further into autonomous computer use and consumer task execution.

## Top Developments

### 1. Anthropic to block LLM pretraining research in next Opus model (Anthropic)
Anthropic said that starting with its next Opus model it will block work on LLM pretraining data, tokenizers, model architectures, optimizers and scaling at all model sizes, with visible blocks that fall back to an earlier Claude model; it also described training changes, first disclosed with Claude Fable 5.2, that limit how fast each new model improves at LLM R&D. The company said the measures aim to keep released models from advancing substantially beyond Claude Opus 5.5 in this area, that blocks apply to all users by default, and that internal research models do not carry the limits. It also said it delayed its next major pretraining run by at least six weeks to improve model-weight security and alignment and is testing a 14-day waiting period before using new frontier models on capabilities research.
Why it matters: A frontier lab is voluntarily capping a capability in its own shipped models and tying it to compute-multiplier proliferation and national-competition arguments, which sets a precedent other labs will be measured against.
Refs: https://www.anthropic.com/news/expanding-safeguards-ai-research

### 2. DeepSeek ships V4.1-Flash-1214 trained on Nvidia and Huawei Ascend chips (DeepSeek)
DeepSeek updated V4.1 Flash to V4.1-Flash-1214 across web, app and API with unchanged API pricing, emphasizing long-horizon agent work, parallel tool calls that cut end-to-end task time, computer-use capability, and internal benchmarks for self-training tasks such as kernel authoring and framework design. DeepSeek disclosed for the first time that the model was jointly trained on Nvidia GPUs and Huawei Ascend 950DT chips, and published the weights; it did not say what share of training each vendor handled or whether they ran in the same process. Reported scores include Terminal-Bench 4.1 at 61.1 (up from 39.2) and 65.7 on a 65-problem Tsinghua research-math set (up from 42.7).
Why it matters: A leading Chinese open-weight lab publicly mixing domestic and US accelerators in training, plus a self-improvement-oriented benchmark suite, sharpens both the hardware-diversification story and the capability-control debate Anthropic is responding to.
Refs: https://api-docs.deepseek.com/news/news261214/, https://api-docs.deepseek.com/updates/?path=change-log#1, http://www.chinadaily.com.cn/a/202612/15/WS6b21473ae4b03ebf851a26fb.html#1, https://api-docs.deepseek.com/zh-cn/news/news261214/#1

### 3. Mistral previews open-weight Mistral 5 Nano and Flash built with Nvidia (Mistral)
Mistral released open-weight previews of Mistral 5 Nano (95B parameters, 7B active, runnable on a single Nvidia H100) and Mistral 5 Flash (422B parameters, 24B active), pretrained with Nvidia's Nemotron team and post-trained by Mistral, under a modified-MIT open-weight licence. Mistral said Flash scores 40.4 on the Artificial Analysis Intelligence Index and matches recent DeepSeek, GLM and Qwen open models at smaller size, and pitched both models at on-premises cyber defense with refusal rates of 97.7% to 100% on several cyber benchmarks. Coverage framed the launch as a direct challenge to Chinese open-weight leadership, with Mistral's VP of Science saying Flash is on par with DeepSeek's V4.1 Flash but not yet with Kimi K3.1.
Why it matters: Positions a European lab as a smaller-footprint alternative at the open-weight frontier and makes safety lineage an explicit selling point against Chinese releases.
Refs: https://mistral.ai/news/mistral-5/?via=dailydev, https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/?utm_source=dlvr.it&utm_medium=threads, https://thenextweb.com/news/mistral-5-nano-flash-open-weight-nvidia

### 4. Google rolls out redesigned Gemini agent with calls, purchases and proactive briefings (Google)
Google began rolling out a redesigned Gemini agent as a dedicated Agent tab built around one continuous conversation, free in the U.S., Canada, Australia and South Korea (plus French in Canada and Korean in South Korea), with wider availability planned for early 2027. The agent can hand off multiple tasks at once, work with Gmail and Calendar once connected, show progress live and check with the user before acting; in the U.S. it can also call local businesses and check out with Google Pay. Google also introduced a next-generation Gemini Live that keeps working on tasks after the user hangs up, and coverage framed the launch as Google's third consumer agent iteration competing with Meta's Muse and OpenAI's Dots.
Why it matters: Consolidates Google's consumer agent efforts into one surface and pushes agentic commerce and phone-call delegation into a free tier, raising unresolved questions about purchase liability and site access for third-party agents.
Refs: https://gemini.google/gb/release-notes/?hl=en-GB&authuser=921975487#1, https://www.cnbc.com/2026/12/14/google-gemini-ai-agent-redesign.html?email_hash=91f6a76689363dd5b9e4ab65215abcc7, https://www.androidauthority.com/google-gemini-agent-launch-3746276/

### 5. Google DeepMind launches Gemini Live 1 and full-duplex Gemini Live Duplex 1 (Google)
Google DeepMind introduced Gemini Live 1, a production real-time dialogue model for voice agents across 70+ languages and 2000+ voices, and Gemini Live Duplex 1, its first full-duplex model that processes continuous audio and video while speaking, with active listening cues and bidirectional interruption. Both are available in Google AI Studio and via the Live Interactions API, and Gemini Live 1 is rolling out in the Gemini app; implicit context caching is supported with a 95% discount on cached input tokens. Google said Duplex 1 debuts at #1 on the Artificial Analysis Speech-to-Speech Index and leads Full-Duplex-Bench v1.5 at 88.4%, and it published a new LiveAV-Bench for real-time audio-visual evaluation.
Why it matters: Moves voice agents past turn-taking and adds a shared benchmark for audio-visual conversation, while the model card notes English optimization and a January 2025 knowledge cutoff.
Refs: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/?ref=producthunt&utm_source=producthunt, https://deepmind.google/models/model-cards/gemini-live-duplex-1/

### 6. Anthropic merges Claude Cowork and chat into a single entry point (Anthropic)
Anthropic introduced a unified Claude experience that removes the distinction between Cowork and chat, so users describe an outcome and Claude decides which tools to use, delivering finished documents, spreadsheets and presentations. Complex tasks continue in the cloud after the laptop is closed, scheduled recurring tasks run in the cloud, and connected apps such as Google Drive, Gmail, Microsoft 365 and Slack are available during tasks. The rollout is staged across Pro, Max, Ultra, Team and Enterprise plans, existing Cowork tasks and files migrate, and an automatic permission setting that runs safety checks before most actions is rolling out as the default on Pro, Max, Ultra and Team while Enterprise defaults to manual.
Why it matters: Removes the mode-selection step that has defined agentic products and shifts the default toward autonomous operation with automatic safety checks, a meaningful change in how much Claude does without asking.
Refs: https://support.claude.com/zh-TW/articles/16761823-claude-cowork-%E5%92%8C-chat-%E5%90%88%E8%80%8C%E7%82%BA%E4%B8%80

### 7. Anthropic reports 43,000 internal agents and a 'team scaling factor' (Anthropic)
In an eight-month retrospective, Anthropic said its most-used internal agent platform had about 43,000 agents running at any one time by October 2026 against about 5,300 employees, with the share of agents working in teams of 10 or more rising from 1% in March to 72% in October. Work that would take a person a workweek or more grew from 4% to about 70% of agents' output, and Claude led 26% of AI R&D in August, up from under 1% in February. Anthropic introduced a 'team scaling factor' to measure how much faster larger agent teams reach a performance level, and cautioned that message and code volume likely overstates productivity, citing a team that asked another agent for permission 61,435 times in one day.
Why it matters: The most detailed public accounting yet of agent teams inside a frontier lab, including the failure modes, and it is the empirical backdrop for Anthropic's own capability limits.
Refs: https://www.anthropic.com/institute/scaling-agents?utm_source=therundownai.beehiiv.com&utm_medium=newsletter&utm_campaign=rundown-1216&_bhlid=7bf6335c62ad8c3bfeef97fbc12edb58749e78db#1

### 8. Anthropic launches quick write and live translation in beta (Anthropic)
Anthropic launched quick write in beta in the Claude desktop app, letting users dictate into almost any app or website via a keyboard shortcut and have Claude tidy or draft text, plus live translation in beta on iPhone and Android for Pro, Max and Ultra plans. Dictation expanded to 60 languages from 23 and voice mode to 50 from 15, and voice mode can now take on tasks such as making a presentation or updating a spreadsheet while the user keeps talking. Quick write is available on Free, Pro, Max and Ultra but not Team or Enterprise, does not work in terminals or password fields, and does not store audio.
Why it matters: Extends Claude beyond its own window into the user's other applications, a distribution play that competes directly with OS-level assistants.
Refs: https://claude.com/resources/articles/talk-instead-of-type?utm_campaign=geek_click&utm_content=tech&utm_medium=click&utm_source=cyeam

### 9. xAI publishes Grok 4.7 developer documentation and API details (xAI)
xAI's developer docs describe Grok 4.7 as its frontier model for coding, agentic tasks and knowledge work, with a 500,000-token context window, a May 2026 knowledge cutoff, text and image input, configurable reasoning levels, and pricing of $2.00 per million input tokens and $6.00 per million output tokens. The docs list availability through the Grok API, a US regional endpoint at a 10% premium, Grok Build, and gateways including OpenRouter, Vercel and Cloudflare, and describe a faster Grok 4.7 Fast variant billed at 2x standard rates and not available on the public API.
Why it matters: Confirms xAI's current flagship configuration and pricing, but the supplied material documents an existing model rather than a new launch.
Refs: https://docs.grok.com/developers/grok-4-7, https://docs.grok.com/overview

### 10. Kimi K3.1 Pro documentation and API details surface (Kimi)
Moonshot's Kimi API platform documents Kimi K3.1 Pro as the first model in the K3.1 series, a 3-trillion-parameter model with a 1M-token context window, always-on thinking with low/high/max reasoning effort, vision input for images and video, and a Kimi K3.1 Pro Highspeed variant. The docs report Terminal-Bench 4.0 at 65.7%, above GPT-6 Astra at 58.2% and just behind Claude Opus 5.5 at 66.4%, and a reduction in per-claim factual error rate from 23.35% to 6.85% on a de-identified stress-test set. Alibaba Cloud's model list independently describes Kimi-K3.1-Pro as a 3T-scale open-weight model with a 1M context window and a claim-level hallucination rate cut from 23.4% to 8.3%.
Why it matters: Places a Chinese open-weight model within a point of a leading closed model on a widely cited agentic benchmark, which is the comparison Mistral's launch was measured against.
Refs: https://platform.kimi.com/docs/guide/kimi-k3-1-pro-quickstart#1, https://www.alibabacloud.com/help/en/model-studio/newly-released-models#1

### 11. Qwen4-Max pricing, access paths and Qwen4-35B-A3B open release detailed (Qwen)
Alibaba Cloud's model catalogue lists Qwen4-Max as the Qwen family's flagship multimodal model with a mixture-of-experts architecture, text, image and video understanding, deep thinking, web search, tool calling and structured output, compatible with OpenAI and Anthropic APIs; the same catalogue lists Qwen4-35B-A3B as the open-source version of the flagship series, released in December 2026 with 35 billion total parameters, about 3 billion activated per step and a 1M-token context window. A developer guide describes Qwen4-Max as a 2.4-trillion-parameter model with roughly 71B activated per token, a 1M-token context, three access protocols and per-token pricing of 10 yuan input and 30 yuan output per million tokens.
Why it matters: Shows Alibaba pairing a very large closed flagship with a small open-weight sibling and multi-protocol compatibility, the same efficiency-plus-openness pattern visible in DeepSeek and Mistral releases.
Refs: https://www.alibabacloud.com/help/en/model-studio/newly-released-models#1, https://developer.aliyun.com/article/1801666

### 12. GLM-5.4 catalogue entry and GLM-5.3 hardware support (GLM)
Alibaba Cloud's model catalogue describes GLM-5.4 as Z.ai's new flagship, the first built on a Loop Transformer architecture, achieving 2-3T-parameter-level intelligence with about 750B parameters, with vision returning to the flagship line, a 1M-token context window and 128K maximum output. Separately, Oracle's release notes said the FP8-quantized GLM-5.3 model now supports the H200_X8 unit shape in addition to H100_X16 and B200_X8, and a third-party provider documents GLM-5.4 with a 1M context, 128K output, image input and low/high/max reasoning effort.
Why it matters: Adds a second Chinese flagship to the 1M-context, vision-capable tier and shows third-party clouds broadening hardware support for GLM weights.
Refs: https://www.alibabacloud.com/help/en/model-studio/newly-released-models#1, https://docs.oracle.com/en-us/iaas/releasenotes/generative-ai/glm-5-3-fp8-h200.htm, https://docs.empiriolabs.ai/models/glm-5-4

### 13. Meta president discusses Uzbek-language Llama and startup program with Uzbekistan's president (Meta)
Uzbekistan's president Shavkat Mirziyoyev discussed plans to improve Meta's Llama model for Uzbek speakers and launch a joint program to help local startups reach international markets during a meeting with Meta president Dina Powell McCormick on the sidelines of the G20 summit in Miami. The sides also considered Meta's potential involvement in developing Uzbekistan's AI ecosystem and using data center capacity in the country. The report notes earlier ministerial-level cooperation, including a Llama-based chatbot presented to the Ministry of Justice in April 2025.
Why it matters: The only concrete Meta item in the window, and it is a government-relations discussion of language coverage and ecosystem support rather than a product release.
Refs: https://kun.uz/en/news/2026/12/16/shavkat-mirziyoyev-discusses-uzbek-language-llama-ai-model-and-startup-program-with-meta-president-65094

## Cross-Org Themes

- Frontier labs are converging on 1M-token context and long-horizon agent tasks across closed and open-weight releases
- Open-weight labs are competing on efficiency per parameter and per dollar rather than raw scale alone
- Agent products are removing mode selection and moving toward autonomous multi-step execution with permission controls
- Safety posture is becoming a differentiator, from Anthropic's capability blocks to Mistral's refusal-rate claims

## Rumors and Unverified Claims

A Google Play review thread for the Grok app contains user complaints about weekly quota resets, strict image moderation and lost conversation memory; these are individual user reports, not company statements, and were not selected as an event.

## Takeaway

The week's clearest signal is that capability limits and capability gains are now being announced by the same labs in the same cycle, so the next evidence to watch is whether Anthropic's blocks hold in practice and whether rival labs publish comparable policies. Watch also for independent evaluation of the open-weight efficiency claims from DeepSeek, Mistral and Alibaba, since most of the figures so far come from the releasing companies.

## Continuity from Daily Editions

The supplied daily-report rollup covers editions dated 2026-12-13, 2026-12-14, 2026-12-15, 2026-12-16, 2026-12-18. It records 26 prior entries: 9 recurred and 17 appeared once. This is continuity context only; the weekly ranking above is based on this window's gathered evidence.

Recurring entries:
- Google launches Gemini Live 1 and full-duplex Gemini Live Duplex 1 — 3 appearances (2026-12-15, 2026-12-16, 2026-12-18).
- Anthropic upgrades Claude voice mode and launches Quick Write dictation — 3 appearances (2026-12-15, 2026-12-16, 2026-12-18).
- Family sues xAI over Grok's alleged gambling advice and suicide instructions — 3 appearances (2026-12-15, 2026-12-16, 2026-12-18).
- DeepSeek releases V4.1-Flash-1214 with stronger computer-use agent capability — 3 appearances (2026-12-15, 2026-12-16, 2026-12-18).
- Kimi Code retires K3 and K3 256K, shifting users to K3.1 Pro — 3 appearances (2026-12-15, 2026-12-16, 2026-12-18).
- OpenAI launches second 'Make a Day Do Anything' film, 'Closing Day' — 3 appearances (2026-12-15, 2026-12-16, 2026-12-18).
- Zhipu executive presents GLM-5.4 for game development at Unity China forum — 3 appearances (2026-12-15, 2026-12-16, 2026-12-18).
- Zhipu shares rise on GLM-5.5 expectations; four US states sue AI firms including Zhipu — 2 appearances (2026-12-16, 2026-12-18).
- Mistral releases open-weight Mistral 5 Flash and Nano, benchmarked against DeepSeek, GLM and Kimi — 2 appearances (2026-12-16, 2026-12-18).

Single-edition coverage (one appearance each):
- OpenAI launches GPT-6.3 Astra with native audio and video understanding (2026-12-14).
- OpenAI 向付费 ChatGPT 层级推出 GPT-6.3 Astra，支持原生音频和视频 (2026-12-13).
- Amodei uses 60 Minutes interview to press for an AI safety 'circuit-breaker' (2026-12-14).
- Anthropic 披露未发布的 Model 7，并将自动化 AI 研发风险评级上调至“不确定” (2026-12-13).
- Reports say OpenAI missed Q4 internal revenue targets and faces valuation pressure (2026-12-14).
- 阿里云发布 Qwen3.8-Omni-Flash 原生全模态模型 (2026-12-13).
- Anthropic opens proactive work agent Claude Duet to paid users in 150+ countries (2026-12-14).
- DeepSeek 开源昇腾生产级推理代码；Kimi 和 MiniMax 详述昇腾合作 (2026-12-13).
- Meta launches personal AI agent Muse in South Korea and adds work-app integrations (2026-12-14).
- OpenAI 将在 Telangana 敲定 AI 与数据中心路线图 (2026-12-13).
- AI agents become the next platform battleground as launches and integrations multiply (2026-12-14).
- Nvidia 称 OpenAI、Meta、CoreWeave 和 Nscale 已采用 Vera CPU (2026-12-13).
- AI labs press into life sciences, from Claude disease research to AlphaFold Kinome (2026-12-14).
- DeepSeek's open-sourced Ascend inference code spotlights token-cost competition (2026-12-14).
- Samsung moves to invest about 3 trillion won in AI chip designer Rebellion (2026-12-14).
- Zhipu shares rise as brokers highlight GLM-5.4 Loop Transformer and open-source community (2026-12-16).
- US federal court consolidates 20 Grok image-abuse lawsuits for pretrial proceedings (2026-12-16).

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
