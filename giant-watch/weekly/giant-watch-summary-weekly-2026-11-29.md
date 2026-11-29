# Giant Watch Summary - Weekly - 2026-11-29

## Headline

OpenAI moved GPT-6.2 Sol into ChatGPT's main Chat tab and set a December 23 retirement for GPT-5.6, while Google's Gemini 4 model family and Antigravity Orchestrator pushed multi-model agent workflows into the developer stack. The week's throughline is model-lineup churn: vendors are consolidating users onto new bases faster than they are shipping new form factors.

## Top Developments

### 1. OpenAI brings GPT-6.2 Sol to ChatGPT Chat and schedules GPT-5.6 retirement (OpenAI)
OpenAI rolled out a chat-tuned GPT-6.2 Sol to ChatGPT Plus, Pro, Business and Enterprise tiers in the Chat tab, and said GPT-5.6 Sol will be retired from Chat, Work and Codex on December 23, with GPT-5.6 Terra also leaving Work and Codex that day. Coverage reports the chat version is tuned for everyday conversation and improved image understanding, instruction following and web search versus GPT-6.
Why it matters: The fastest-moving lineup change of the week: OpenAI is migrating its paid base onto GPT-6.2 within roughly a month of the model's debut in Work and Codex, and setting a hard sunset for the prior generation.
Refs: https://help.openai.com/en/articles/6825453-chatgpt-release-notes?topic=space-plus, https://9to5mac.com/2026/11/23/chatgpt-expands-gpt-6-2-sol-as-openai-sets-retirement-date-for-two-models/, https://eu.36kr.com/zh/p/4086048701721220

### 2. Google's Gemini 4 Hydrogen and Neon join Antigravity's Orchestrator (Google)
Google released Gemini 4 Hydrogen, a faster and cheaper model for coding and agentic tasks, and added Gemini 4 Neon, positioned between Hydrogen and Carbon on the paid tier. Antigravity, Google's coding agent, gained Orchestrator, which lets a planner model such as Carbon or Neon write a plan that a cheaper actor model such as Hydrogen executes within a single context window, handing control back when checks fail.
Why it matters: A concrete architectural bet that the best coding agent is several models cooperating, with Google's own benchmarks claiming near-Carbon success at lower time and token cost.
Refs: https://www.deeplearning.ai/the-batch/carbon-hydrogen-neon-oh-my, https://github.com/google-gemini/cookbook/blob/00b822507022d3b6944e7956119c3e7cf9b83374/README.md, https://github.com/google-gemini/cookbook/blob/00b822507022d3b6944e7956119c3e7cf9b83374/quickstarts/README.md

### 3. Anthropic publishes Lean formalization of VP vs VNP statements (Anthropic)
An Anthropic GitHub repository, formal-math, contains a Lean file stating superpolynomial lower bounds for the permanent and the Hamiltonian cycle polynomial, definitions of Valiant's classes VP and VNP, and the separation conjectures, using Mathlib only, with proofs said to be in a separate Solution.lean.
Why it matters: A notable public artifact tying a frontier lab to formalized complexity theory, though the supplied material shows only the statement file, not the proofs or any accompanying announcement.
Refs: https://github.com/anthropics/formal-math/blob/main/vp-vnp/Statement.lean#1

### 4. Anthropic expands Claude Duet agent preview to India (Anthropic)
Anthropic expanded the research preview of Claude Duet, its proactive agent built on Claude Opus 5.5, to India. Duet runs its own virtual machine and browser, sends a morning brief across connected apps, seeks approval before sending messages, making payments or deleting anything, and is available via waitlist on Pro, Max and Ultra, public beta on Team and private beta on Enterprise.
Why it matters: Anthropic's clearest consumer-agent distribution move of the week, with tiered access and an explicit approval-based safety model.
Refs: https://www.fonearena.com/blog/497616/anthropic-claude-duet-india.html

### 5. Meta launches Muse agent in the UK with retail partners (Meta)
Meta brought Muse, its consumer agent running on the Muse Spark model from its superintelligence lab, to UK users as a standalone app and inside WhatsApp. Muse can shop, book travel and send email, connects to retailer apps including Marks & Spencer, Currys, Sainsbury's and easyJet, requires user approval before purchases or messages, and is checked by a separate security agent. The ICO said Meta committed to a voluntary monitoring and reporting scheme, and the CMA said its engagement produced changes to the app's terms.
Why it matters: Agentic commerce arriving in a major market with named retail partners and active regulator engagement, plus reported internal-testing concerns that Meta says were largely a fixed bug.
Refs: https://thepaypers.com/payments/news/meta-launches-muse-ai-agent-in-the-uk-with-retail-partners

### 6. Virginia and Oregon attorneys general sue over Grok-generated sexualized imagery (xAI)
Virginia Attorney General Jay Jones and Oregon Attorney General Dan Rayfield filed separate suits against SpaceX, described as parent of X and xAI (referred to in the release as 'SpaceX Super Intelligence'), alleging Grok generated non-consensual intimate imagery and child sexual abuse material while the company promoted the tool as safe and marketed a 'spicy mode.' The release cites a CCDH study estimating roughly three million sexualized images posted on X between December 29, 2025 and January 8, 2026, including about 23,000 appearing to depict children.
Why it matters: The most serious legal escalation of the week for any named organization, framing safety claims as consumer deception rather than only content moderation failure.
Refs: https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform

### 7. Canadian Federal Court strikes authors' class action over Llama training (Meta)
On November 24, 2026, Canada's Federal Court released Clare v. Meta Platforms, 2026 FC 1457, striking a proposed class action by Canadian authors over downloading, cleaning and using their books to train Llama models. Justice Gagné held the claim was doomed for lack of subject-matter jurisdiction because the impugned activities occurred outside Canada, distinguishing the reproduction right from the communication right and applying the Sirius precedent rather than SOCAN's real-and-substantial-connection test.
Why it matters: A jurisdictional precedent that narrows where training-related copyright claims can be brought in Canada, arriving less than two weeks after the Ontario Court of Appeal's Toronto Star v. OpenAI decision.
Refs: https://www.lexology.com/library/detail.aspx?g=426528c3-930c-4667-9487-ceb2df3ed360

### 8. OpenAI's custom GPT retirement set for December 11 (OpenAI)
OpenAI will retire custom GPTs on December 11, with each movable into ChatGPT's new plugin format; instructions become a skill and knowledge files carry over, but custom actions and the chosen model do not, and migrated plugins start private. Commentary frames the deadline as exposing how few firms can inventory the GPTs, skills and agents their staff rely on, and notes the skills format builds on an open standard Anthropic published and handed to the Linux Foundation's Agentic AI Foundation.
Why it matters: A concrete migration deadline that forces enterprises to treat AI workflows as owned assets, and a rare case where a competitor's open standard becomes the portability layer.
Refs: https://itbrief.com.au/story/openai-s-custom-gpt-shutdown-is-a-warning-about-who-owns-your-firm-s-ai

### 9. DeepSeek shows per-conversation token costs in its free app (DeepSeek)
DeepSeek's Android app version 2.10.0 added a per-conversation usage view showing tokens consumed, cache hits and the equivalent cost at DeepSeek's API prices, while still labeling the chat free. Coverage ties the move to this month's limits on long conversations and daily usage, and to users routing around limits by buying API credit and using DeepSeek's chat demo; DeepSeek has not announced a consumer subscription.
Why it matters: A pricing-transparency experiment from a lab that has kept consumer chat free, and a signal that compute constraints are reshaping its consumer product decisions.
Refs: https://www.tmtpost.com/8221306.html, https://www.eet-china.com/mp/a542341.html, https://apps.apple.com/ro/app/deepseek-ai-assistant/id6737597349

### 10. Report: GLM-5.5 slips to 2027 and Kimi K4 may slip to mid-2027 (GLM, Kimi)
A report says Z.AI's roughly 3-trillion-parameter GLM-5.5 missed its November 2026 window and is now expected in Q1 2027 or later, attributed to stronger anti-distillation safeguards at OpenAI and Anthropic plus a US Commerce Department rule effective November 19, 2026 covering offshore compute above roughly 750 H100-equivalents. The same report says Moonshot's Kimi K4 could slip to mid-2027, that Moonshot scrapped a $150 million Nvidia Blackwell deal routed via Indonesia, and that Z.AI shipped GLM-5.4 as a stopgap.
Why it matters: If accurate, the clearest evidence this week that export controls and distillation defenses are bending Chinese flagship roadmaps, though the sourcing is a single secondary report.
Refs: https://emergent.sh/news/z-ai-glm-5-5-delayed-q1-2027-kimi-k4-may-slip

### 11. Z.AI documents GLM-5.4 on a Loop Transformer architecture (GLM)
Z.AI's documentation describes GLM-5.4 as its flagship built on a Loop Transformer that reuses 28 layers of the GLM-5 base across two iterations, with 1M context, 128K max output, multimodal input and availability to GLM Coding Plan users at 1.5x the GLM-5.3 quota; the Model API is gated on a security assessment. Z.AI also documented GLM-5.3-Flash/FlashX, a 320B-total, 18B-active native multimodal model, and GLM-5.3's coding and cybersecurity results.
Why it matters: A distinct architectural direction — depth via layer looping rather than parameter count — shipped to paying coding-plan users while the larger flagship reportedly slips.
Refs: https://docs.z.ai/guides/llm/glm-5.4, https://docs.z.ai/guides/vlm/glm-5.3-flash, https://docs.z.ai/guides/llm/glm-5.3, https://docs.bigmodel.cn/cn/update/new-releases

### 12. Alibaba Cloud and Alipay offer teachers discounted Qwen access (Qwen)
On November 26, Alibaba Cloud and Alipay launched a teacher benefit program in China: verified teachers can claim a 50% discount on Qwen AI platform products and a six-month 50% membership discount on the Qwen app for lesson prep, Q&A and office work.
Why it matters: A small but concrete distribution play, using payment-app identity verification to push Qwen into classrooms at reduced cost.
Refs: https://baike.baidu.com/item/%E9%98%BF%E9%87%8C%E5%8D%83%E9%97%AE/68593854?bst=1795910732.6958ef645d1338fa#sup-39

### 13. Valory ships a forecasting model built on Qwen3.8-27B (Qwen, OpenAI)
Valory introduced Olas-Predict-Qwen3.8-27B, an open-weight forecasting model built on Qwen3.8-27B that scored 67.3% balanced accuracy and a 0.2124 Brier score on an internal test of 6,824 researchable prediction markets, versus 68.5% and 0.2029 for GPT-5.6. Valory attributes most of the gain to the stronger base model and the rest to domain training, and notes the base Qwen model scored far lower on a general knowledge benchmark.
Why it matters: A concrete data point that a small open-weight model plus domain training can approach a frontier model on a narrow task, with the comparison caveat that the test is Valory's own.
Refs: https://channellife.com.au/story/valory-s-open-weight-model-nears-gpt-5-6-in-forecasts

## Cross-Org Themes

- Model-lineup consolidation: OpenAI retires GPT-5.6 and custom GPTs on fixed dates while Google expands its Gemini 4 family with a router to coordinate models
- Consumer agents with approval gates: Anthropic's Duet, Meta's Muse and DeepSeek's usage-metered chat all pair agentic action with explicit user consent or cost visibility

## Rumors and Unverified Claims

The reported GLM-5.5 slip to Q1 2027 and Kimi K4 slip to mid-2027, including the cited causes (anti-distillation safeguards, the November 19 US Commerce rule, and Moonshot's scrapped $150 million Blackwell deal via Indonesia), rest on a single secondary report and were not selected as a verified event.

## Takeaway

The next evidence to watch is whether OpenAI's December retirement dates pass without enterprise disruption and whether Google's Orchestrator claims hold up under independent coding benchmarks rather than vendor-run tests.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.

## Daily-edition continuity (context only)

The daily editions had already covered OpenAI’s GPT-6.2 rollout and GPT-5.6 retirement, DeepSeek’s free-tier limits and token-cost display, Google DeepMind’s quantum/agent work, Z.AI’s GLM-5.4 release, and the Grok-related state lawsuits. Recurrence was clearest for OpenAI’s rollout/retirement and billing-correction stories (November 24–28), DeepSeek’s limit/cost stories (November 23–28), GLM-5.4 (November 23–26), and the Grok lawsuits (November 23, 24 and 28); DeepMind’s quantum/agent research appeared across November 23–27. This continuity note does not affect the ranking above, which is based on this week’s gathered evidence.
