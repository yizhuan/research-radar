# Giant Watch Summary - Monthly - 2026-12-31

## Headline

Google DeepMind disclosed that an attacker copied the code of Gemini 4 Hydrogen and Gemini 4 Carbon from a testing environment over Christmas, while Anthropic's Claude Opus 5.6 and Sonnet 5.6 launch shows frontier labs pairing capability jumps with conservative, redirect-based safeguards. The month's episode is a shift from pure capability races toward security, misuse controls, and deployment risk management.

## Top Developments

### 1. Google DeepMind discloses theft of Gemini 4 Hydrogen and Carbon code from a testing environment (Google)
Google DeepMind revealed that an attacker broke into one of its testing environments over Christmas and copied the software code of two recently released models, Gemini 4 Hydrogen and Gemini 4 Carbon, exploiting a vulnerability involving an employee credential. Google has not confirmed whether model weights were also stolen; its own safety report had warned that Carbon, without out-of-model safeguards, could help low- to medium-resourced actors with biological weapons or high-impact cyber attacks.
Why it matters: The incident is described as the first publicly confirmed theft of AI model code from a major frontier lab, and the unresolved weights question turns a security breach into a test of how frontier labs disclose and contain dangerous-capability risk.
Refs: https://newsapp.abc.net.au/news/2026-12-30/stolen-google-gemini-ai-hydrogen-carbon-codes-warning/107545856

### 2. Google DeepMind tightens Gemini policy and rolls out safeguards against cryptographic misuse (Google)
Google DeepMind said it would update its Generative AI Prohibited Use Policy to more explicitly prohibit using Gemini models to undermine cryptographic security, and began rolling out safeguards on its latest Gemini models, Carbon and Neon. The company said it expects the restrictions to affect only a limited number of specific requests while continuing to support defensive cybersecurity, migration to quantum-resistant encryption, and academic research, and acknowledged the safeguards could occasionally block legitimate requests.
Why it matters: The policy change follows US government calls for an accelerated post-quantum cryptography transition and a joint OpenAI-Anthropic statement on tighter safeguards after independently finding weaknesses in widely used cryptographic systems, signaling coordinated industry action on AI-enabled cryptanalysis.
Refs: https://aa.com.tr/en/science-technology/google-tightens-restrictions-on-use-of-gemini-to-break-encryption/4172749, https://www.cna.com.tw/news/aopl/202612290022.aspx

### 3. Anthropic launches Claude Opus 5.6 and Sonnet 5.6 with conservative safeguards and a held-back Opus release (Anthropic)
Anthropic launched Claude Opus 5.6 and Claude Sonnet 5.6 at the same prices as their predecessors, citing improvements in coding, analysis, design, vision, and spatial awareness, and made Sonnet 5.6 the default model on the Free plan on claude.ai. Anthropic said it held back the general release of Opus 5.6 to strengthen safeguards covering biology, cybersecurity, a narrow slice of AI research (LLM pretraining), and cryptography, with most safeguards redirecting certain requests to an earlier model; it also updated Claude's constitution and reported that both models matched or improved on recent models in its automated behavioral audit.
Why it matters: A frontier lab delaying a flagship release for safety reasons, and accepting false positives to start strict, is a concrete test of whether capability gains can be shipped with conservative misuse controls.
Refs: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6#1, https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6#2

### 4. Anthropic merges Claude Cowork and chat into a single agentic entry point (Anthropic)
Anthropic's help center describes a new Claude experience that eliminates the distinction between Cowork and chat: users describe an outcome and Claude decides which tools to use, can run longer tasks in the cloud after the laptop is closed, and can deliver finished documents, spreadsheets, and presentations. The change is rolling out in stages to Pro, Max, and Ultra plans on web, desktop, and mobile, with Team and Enterprise availability when unification is enabled; an automatic permission setting that runs without asking at each step is rolling out as the default on Pro, Max, Ultra, and Team, while Enterprise defaults to manual.
Why it matters: Collapsing mode selection into a single agentic surface, with cloud-continued tasks and a more autonomous default permission posture, is a concrete shift in how consumer and team users delegate work to AI agents.
Refs: https://support.claude.com/zh-TW/articles/16761823-claude-cowork-%E5%92%8C-chat-%E5%90%88%E8%80%8C%E7%82%BA%E4%B8%80#1

### 5. OpenAI adds ChatGPT Slides and parallel agents to GPT-6 Pro (OpenAI)
OpenAI's release notes describe ChatGPT Slides, which lets users create presentations from a conversation, files, or an outline, edit text, images, shapes, and charts directly or by asking ChatGPT, collaborate in real time in Space, and present or export to PowerPoint, PDF, or Google Slides. The same update gives GPT-6 Pro in the chat tab faster responses, improved use of plugins and tools, and multiple agents that can work on different parts of a task in parallel with visible progress; Slides is rolling out to eligible Pro, Business, and Enterprise users with Space access.
Why it matters: The update pushes ChatGPT from answering toward producing and co-editing finished work products, with parallel agents as the mechanism for multi-part tasks.
Refs: https://help.openai.com/en/articles/6825453-chatgpt-release-notes?d=2026-12-08&silentLogin=done#3

### 6. OpenAI releases GPT-6 Astra with computer-use gains and a cybersecurity threshold warning (OpenAI)
OpenAI introduced GPT-6 Astra, rolling it out to some organizations and then to ChatGPT Plus, Pro, Business, and Enterprise users and via the OpenAI API, Microsoft Azure, and AWS Bedrock. OpenAI reported leading results in computer operation, browsing, software engineering, cybersecurity, science, and professional work, including 98% on FrontierMath Tier 4, 99.9% on ARC-AGI 3, and 100% on ExploitBench, and said Astra reached a critical threshold in cybersecurity under its Preparedness Framework, with production safeguards that may pause or stop tasks and a plan to expand less restrictive access through OpenAI Daybreak.
Why it matters: A flagship release that openly crosses a cybersecurity capability threshold, while shipping with safeguards that can interrupt legitimate work, makes the capability-versus-control tradeoff explicit at the top of the market.
Refs: https://openai.com/zh-Hans-CN/index/gpt-6-astra/?e-page-2c102e48=18#main

### 7. DeepSeek updates V4.1-Flash with joint NVIDIA and Ascend 950DT training and stronger computer use (DeepSeek)
DeepSeek released DeepSeek-V4.1-Flash-1214 across Web, App, and API at unchanged pricing, saying the model was jointly trained on NVIDIA and Ascend 950DT GPUs and delivers substantial benchmark gains over V4.1-Flash-1017, including Terminal Bench 4.1 at 61.1, Terminal Bench Science 0.1 at 46.5, SWE-sweep at 13.1, OSWorld V2.1 at 83.3 on the offline subset, and THU-ResearchMath at 65.7. DeepSeek said parallel tool calls shorten end-to-end task time, computer-use capability lets the model operate a computer in the background within agent frameworks, and the model strengthens capabilities needed for its own training, including kernel authoring and infrastructure design.
Why it matters: Moving Huawei Ascend chips from inference into training is a milestone for domestic Chinese compute, and the release pairs it with agentic and self-training capabilities at unchanged API pricing.
Refs: https://api-docs.deepseek.com/updates/?release=deepseek-v41-flash-1017-update#deepseek-v41-flash-1017-update#1, https://api-docs.deepseek.com/news/news261214/, https://api-docs.deepseek.com/zh-cn/news/news261214/#1

### 8. Chinese AI developers accelerate adoption of Huawei Ascend chips for training and inference (DeepSeek, Kimi)
A Central News Agency report citing Nikkei Asia says DeepSeek disclosed on December 14 that its updated V4.1 Flash flagship was trained using both NVIDIA and Huawei chips, moving Huawei silicon from inference into training for the first time, and that DeepSeek open-sourced software to improve V4.1 Flash inference efficiency on Ascend. The report also says Moonshot said on December 22 that its Kimi K3.2 Flash model supports inference on domestic semiconductors including Huawei chips, and that Huawei disclosed earlier Ascend inference support for Kimi K3.1 Pro and improved inference efficiency for MiniMax's M4.
Why it matters: The shift matters because US export tightening has made domestic compute a strategic dependency; the report notes Huawei's Ascend shipments exceeded one million chips this year while Epoch AI estimated Huawei's total 2026 compute capacity would be under 4% of NVIDIA's.
Refs: https://www.cna.com.tw/news/acn/202612280005.aspx

### 9. Moonshot positions Kimi K3.1 Pro as flagship and launches Kimi K3.2 Flash (Kimi)
Moonshot's API documentation presents Kimi K3.1 Pro and K3.1 Pro Highspeed as its most capable flagship to date, with a 1M-token context window, native visual understanding, and improvements in coding, 3D creation, financial research, and modeling, and directs high-volume or latency-sensitive work to Kimi K3.2 Flash. The docs also describe Kimi K3 as a 2.8-trillion-parameter open-weight model built on Kimi Delta Attention and Attention Residuals, and note that K3.1 Pro is a large-scale post-trained version of K3 with substantially increased post-training compute.
Why it matters: Moonshot is segmenting a 3-trillion-scale open-weight family into a flagship reasoning tier and a cheap Flash tier, while its models are being adopted on domestic chips.
Refs: https://platform.kimi.ai/docs/get-your-api-key, https://platform.kimi.ai/docs/guide/kimi-k3-quickstart#1, https://platform.kimi.ai/docs/guide/kimi-k3-quickstart

### 10. Alibaba Cloud lists Qwen4-Max flagship and open-source Qwen4-35B-A3B (Qwen)
Alibaba Cloud's model release page describes Qwen4-Max as a new-generation flagship multimodal model built on a mixture-of-experts architecture, integrating text generation, image and video understanding, and deep thinking for programming, office work, front-end design, and complex agent tasks, with web search, tool calls, structured output, and compatibility with OpenAI and Anthropic APIs. The same page lists Qwen4-35B-A3B as the open-source version of the latest flagship series, released in December 2026, using a sparse MoE architecture with 35 billion total parameters, about 3 billion activated per step, and a 1-million-token context window.
Why it matters: Pairing a closed multimodal flagship with a small open-weight sibling at a 1M context window is a direct bid for both enterprise agent workloads and the open-weight developer ecosystem.
Refs: https://www.alibabacloud.com/help/en/model-studio/newly-released-models#1, https://www.alibabacloud.com/help/en/model-studio/newly-released-models#17

### 11. Z.ai's GLM-5.4 brings a Loop Transformer architecture to a 750B flagship (GLM)
Z.ai's documentation describes GLM-5.4 as its first flagship built on a Loop Transformer architecture that reuses 28 layers of the GLM-5 base model across two iterations, reaching intelligence comparable to 2T-3T parameter models at roughly 750B parameters, with a 1M-token context window, up to 128K output tokens, and low, high, and max reasoning settings. Z.ai frames it as the start of Generalized Coding, extending code generation to video editing, game building, 3D modeling, and mechanical design, and says it validated the loop architecture progressively across 1B, 4B, 30B, and 750B base models.
Why it matters: Weight-shared looping is an alternative to parameter scaling for deeper reasoning, and Z.ai's claim of 2T-3T-class intelligence at 750B parameters is a testable challenge to the assumption that capability requires larger models.
Refs: https://docs.z.ai/guides/llm/glm-5.4?check=20261124#1, https://docs.z.ai/guides/overview/overview#1, https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-zai-glm-5-4.html#1

### 12. Google publishes Gemini Helium model card with unresolved biological and cybersecurity thresholds (Google)
Google DeepMind's model card for Gemini Helium, published December 18, describes a model adapted from Gemini 4 Hydrogen for high-volume workloads, parallel subagents, and complex everyday tasks, with a 1M-token context window and up to 128K default synchronous output tokens. The card says Helium showed a general capability increase over Gemini Argon that fell below the Material Capability Change threshold, but that Google could not rule out the Biological or Cybersecurity Critical Capability Levels and therefore conducted targeted critical capability assessments.
Why it matters: A model card that explicitly declines to rule out biological and cyber thresholds, while the same lab's Carbon model is at the center of a code theft, shows how capability assessments now shape release and disclosure decisions.
Refs: https://deepmind.google/models/model-cards/gemini-helium/#1

### 13. Google expands its Gemini agent for business globally with Workspace integration and coworker minis (Google)
Google said it is expanding the Gemini agent for business globally, bringing it into Google Workspace including Gmail's AI Inbox and connecting it to Jira, Microsoft 365, Salesforce, ServiceNow, and Slack, with direct connections to company data in BigQuery and preview queries to Databricks and Snowflake. The post introduces specialized coworker agents called minis for repeatable tasks, says administrators can opt to include Anthropic Claude Opus 5.5 and Sonnet 5.5 with OpenAI models rolling out in preview, and cites nearly 90% of the Fortune 100 using Gemini and more than 100 million seats sold for knowledge work.
Why it matters: Offering rival frontier models inside a single enterprise agent platform positions Google Cloud as a neutral distribution layer for competitors' models as well as its own.
Refs: https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/

### 14. Personal AI agent market becomes a big-tech and startup contest in South Korea (Meta, OpenAI)
A Digital Today report says the personal AI agent market for individual users is being reshaped into a contest among big tech and startups, noting that Meta introduced the AI agent Muse and OpenAI introduced Dots in South Korea, alongside Naver's Bird, Kakao's closed beta for Hearts, and startups including Pickle, ClickAI, and Vooy. The report says Pickle topped 2 million daily users and raised 100 billion won, and that Channel Corporation and Xenon are moving from B2B into consumer agents.
Why it matters: Consumer agents are being positioned as a potential next mass-market platform after portals and messengers, with Meta and OpenAI entering a market already crowded by local incumbents and funded startups.
Refs: https://www.digitaltoday.co.kr/en/view/145212/personal-ai-agent-platform-race-in-south-korea

### 15. Year-end review details 2026 compute alliances, including SpaceX leasing capacity to Anthropic and Google (Anthropic, Google, OpenAI, xAI)
A TrendForce year-end review says the race for AI computing forged unlikely alliances in 2026: Amazon invested US$50 billion in OpenAI with a commitment to about 2 GW of AWS Trainium capacity, OpenAI's GPT models and Codex became generally available on Amazon Bedrock in June, and Google Cloud began a private preview of OpenAI's GPT-6 series in October. It also says SpaceX, which acquired xAI earlier in the year, became a major infrastructure supplier to rivals, with Anthropic securing the entire capacity of SpaceX's Colossus 1 data center (more than 220,000 NVIDIA GPUs and over 300 MW) in May and Google signing a multiyear agreement worth US$920 million per month at full capacity in June.
Why it matters: Frontier labs increasingly buy capacity from competitors and cloud rivals distribute each other's models, blurring the line between competitor, supplier, and channel.
Refs: https://www.trendforce.com/news/2026/12/31/news-10-surprising-ai-deals-of-2026-from-nvidia-and-cerebras-to-google-cloud-and-openai/

### 16. Report links Anthropic to a $5.2 billion Cipher data center commitment as construction costs rise (Anthropic)
A report says Anthropic has reportedly agreed to lease Cipher Digital's Barber Lake data center in Texas directly after Fluidstack's existing 10-year lease expires, with Cipher confirming a binding commitment worth approximately $5.2 billion from an unidentified AI lab and total contracted revenue at the site of about $9.1 billion. The report says construction difficulties, missed deadlines, and rising costs have led several data center operators previously partnered with Fluidstack to exit joint ventures, and that Barber Lake's estimated development costs rose about 36%, with Cipher absorbing the first $359.3 million above budget and the tenant reimbursing 50% of further qualifying costs through additional rent.
Why it matters: The reported direct lease, and the cost-sharing mechanism behind it, show how frontier labs' infrastructure buildouts are being restructured as construction risk and financing pressure mount.
Refs: https://insight.tmcnet.com/insight/52b-data-center-deal-reportedly-links-anthropic-and-cipher-ac7493

## Cross-Org Themes

- Frontier labs are shipping capability jumps with conservative, redirect-based safeguards and explicit threshold disclosures
- Agentic products are consolidating into single entry points with parallel subagents and cloud-continued tasks
- Chinese open-weight developers are pairing flagship and cheap tiers while moving Huawei Ascend silicon into training
- Compute supply is being reorganized through rival-to-rival leasing and multi-cloud model distribution

## Continuity from Daily Editions

The supplied daily rollup covers 29 daily reports from 2026-12-02 through 2026-12-31. This is continuity evidence only: these entries were already covered by daily editions, and their recurrence did not determine the monthly ranking above.

- NYT: SpaceX secretly distilled Claude to train Grok; Anthropic cut access — 14 daily editions; best daily rank 1.
- Anthropic 2026: IPO, $900.9B compute commitments, and a safety lawsuit — 14 daily editions; best daily rank 2.
- OpenAI 2026: $40B ARR, IPO delayed to 2027, California safety suit — 14 daily editions; best daily rank 3.
- Google closes 2026 with Gemini Helium, Titanium, creative models and enterprise agents — 14 daily editions; best daily rank 4.
- Meta unsealed filings: 27M pirated books and planned $1B Project Vellum scanning — 13 daily editions; best daily rank 5.
- DeepSeek adds value-added telecom services amid 1GW Ulanqab buildout — 13 daily editions; best daily rank 6.
- Musk confirms Grok 5 beta is open to select users — 12 daily editions; best daily rank 7.
- Alibaba Cloud Bailian integrates Qwen and third-party models including DeepSeek, Kimi and GLM — 8 daily editions; best daily rank 8.
- Musk claims Grok 1.8T matches or beats public frontier models in chip design — 7 daily editions; best daily rank 8.
- CoreWeave holds 73% of disclosed AI hosting capacity among six miners and data-center operators — 5 daily editions; best daily rank 9.

The most persistent coverage clustered around the reported SpaceX/Grok–Claude distillation dispute, year-end company/financial recaps for Anthropic, OpenAI and Google, Meta copyright filings, DeepSeek compute expansion, and Grok 5. Alibaba model aggregation and chip-design claims recurred less often. The rollup records coverage frequency, not independent confirmation of those claims.

## Rumors and Unverified Claims

A Sina Finance report says DeepSeek plans to charge ordinary users by token consumption, with web and app free by default and paid usage optional after a free quota, referencing API pricing; the report frames this as a plan and cites a small per-turn consumption figure shown in the DeepSeek chat box. A BenchLM listing shows Meta models named Muse Wonder, Muse Ember 1.1, Muse Spark Open, and Muse Glimmer 30B as current with a December 2026 latest release, but the supplied material does not include a Meta announcement for these models. A BenchGecko listing shows Grok 4.7 as current with no public score and Grok 4.6 as the best ranked xAI model, which conflicts with other supplied xAI listings and is not corroborated by an xAI announcement.

## Takeaway

The next evidence to watch is whether Google confirms or denies that model weights were taken alongside the Gemini code, and whether Anthropic's held-back Opus 5.6 safeguards and OpenAI's cybersecurity-threshold controls hold up in production without blocking legitimate defensive work. If they do, conservative safeguards become a shipping norm rather than a launch delay; if they do not, the month's disclosures will look like a warning rather than a fix.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
