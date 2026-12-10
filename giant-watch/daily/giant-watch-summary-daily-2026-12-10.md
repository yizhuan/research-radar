# Giant Watch Summary - Daily - 2026-12-10

## Headline

Google Cloud opened its Gemini agent to all businesses worldwide and, unusually, let enterprises route work to Anthropic's Claude models with OpenAI models to follow — a platform play that treats rival frontier models as interchangeable plug-ins. The day's throughline is the enterprise agent land-grab, with Google building the orchestration layer while OpenAI teases what comes next.

## Top Developments

### 1. Google Cloud takes Gemini agent global, adds team 'minis' and rival-model access (Google, Anthropic, OpenAI)
Google Cloud made its universal Gemini agent generally available to organizations of every size, optimized for Gemini 4 Neon and embedded in Google Workspace, alongside specialized coworker agents called 'minis' (personal and team variants, in preview and rolling out over roughly ten days). Team minis get their own verified Workspace identity and email address with zero default access to private data, and both mini types carry auditable actions and human approval checkpoints. The platform connects to Microsoft 365, Jira, Salesforce, ServiceNow and Slack via MCP, and administrators can invoke Anthropic's Claude Opus 5.5 and Sonnet 5.5, with OpenAI models slated to arrive in preview the following week.
Why it matters: The most consequential move of the day: Google positions its agent as an orchestration layer over multiple frontier model families rather than a Gemini-only silo, which reframes enterprise competition around the runtime, memory and governance layer instead of the model itself.
Refs: https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent, https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace?hl=en, https://www.dqindia.com/news/google-gemini-agent-global-claude-openai-ai-coworkers-12882087, https://36kr.com/p/4105323706451462, https://inews.hket.com/article/4238562/?mtc=40001&srkw=AI, https://www.digitaltoday.co.kr/en/view/137273/google-launches-gemini-agent-globally-allows-use-of-openai-and-anthropic-models

### 2. Google Cloud ships agent governance, provenance and cost controls to GA (Google)
Alongside the agent launch, Google Cloud moved several enterprise capabilities to general availability: Semantic Governance Policy (intent-based guardrails), a Verify AI API that detects AI-generated images and reads C2PA credentials with a five-level confidence score, Skills in Agent Registry, and Agent Anomaly Detection for behavioral drift and prompt injection. It also introduced deferred scheduling for background agent workloads at up to a 50% discount, near-real-time user-level spend analytics, fine-tuned serving of Gemini 3.8 Flash at base-model rates, and a coming Decisions API for bounded choices such as tool selection and model routing. Agent Sandbox reached GA, with BYOC and computer-use capabilities added.
Why it matters: Shows Google treating agent governance and predictable economics as the gating factors for enterprise adoption, and gives concrete mechanisms (provenance scoring, anomaly detection, off-peak pricing) that competitors will be measured against.
Refs: https://cloud.google.com/blog/products/ai-machine-learning/sharing-the-latest-updates-in-gemini-this-month

### 3. OpenAI surfaces a 'mystery internal model' and Orbit agent code as GPT-6.3 speculation builds (OpenAI)
A 36Kr/新智元 report says OpenAI published a chart in a December 9 Mazda collaboration post comparing GPT-6 Astra, GPT-6.2 Astra and an unnamed internal model on engineering simulation tasks, with the internal model's average score rising from 0.26 to 0.52 and peaking at roughly 1.8x the current flagship. The same report describes 16 agents in four teams optimizing a Mazda CX-5 body for an estimated 9.3% drag reduction in simulation (not wind-tunnel verified), and cites code identifiers pointing to a cross-platform agent system called 'Orbit' plus unconfirmed claims that GPT-6.3 could ship within days.
Why it matters: The strongest signal of OpenAI's next-generation trajectory, but the model's identity is undisclosed and the release timing is speculation — the verifiable core is the published benchmark chart and the agent-based engineering demo.
Refs: https://36kr.com/p/4105755272709890

### 4. OpenAI's ChatGPT pricing page lists GPT-6.2 and GPT-6 Astra across paid tiers (OpenAI)
OpenAI's ChatGPT pricing page enumerates a model lineup including GPT-6.2 Sol, GPT-6 Astra, GPT-6 Luna, GPT-5.6 Sol and GPT-5.6 Sol Pro, with advanced reasoning models including GPT-6.2 available on Plus and Pro-tier reasoning powered by GPT-6 Astra. The page also describes a 'dot' proactive assistant, Codex usage allowances, and a promotional doubling of Codex usage at the SGD 138/month tier through May 31, 2026. A companion enterprise page cites more than 5 million business users and positions ChatGPT Work and Codex for enterprise deployment.
Why it matters: Confirms the commercial tiering around the GPT-6 family and the positioning of agentic 'work' features as paid differentiators, though the page is product marketing rather than a launch announcement.
Refs: https://chatgpt.com/zh-Hant-HK/pricing/?openaicom_referred=true, https://chatgpt.com/zh-Hant/business/enterprise/?openaicom_referred=true

### 5. DeepSeek's embodied-AI buildout comes into focus via robotics stakes and hiring (DeepSeek)
A First Financial (第一财经) report says DeepSeek's operating entity became a shareholder in Shanghai-based WenYu Wali (温宇瓦力), a robotics company founded in August 2026, and participated in the angel round of Lige Wanwu (理格万物) alongside Sequoia China and Monolith. The report also cites DeepSeek's earlier 141 million yuan strategic placement in Unitree Robotics' IPO with a cooperation memorandum, and notes DeepSeek posted embodied-AI roles including a multimodal understanding researcher covering robot control and simulation.
Why it matters: Signals that a leading Chinese model lab is moving from pure software toward embodied intelligence through capital and talent, a strategic direction with long-horizon competitive implications.
Refs: https://h5.drcnet.com.cn/docview.aspx?version=emerging&docid=8421813&leafid=29201&chnid=7331

## Cross-Org Themes

- Enterprise agent platforms are converging on persistent cloud execution, verified agent identities and human approval gates
- Model choice is being decoupled from the agent runtime, with multi-model routing becoming a platform selling point

## Rumors and Unverified Claims

OpenAI is reportedly preparing GPT-6.3 for release within days, with Polymarket odds cited at 59% for a next-generation GPT Astra launch; internal code identifiers for an 'Orbit' cross-platform agent (web, desktop, mobile, remote control) have circulated; and Sam Altman is quoted describing an unreleased internal model as capable of 'inventing and discovering' beyond human reach with a hinted embodied-AI breakthrough. None of these are confirmed by OpenAI.

## Takeaway

The decisive contest is shifting from benchmark scores to who owns the enterprise agent runtime, memory and governance layer — watch whether Google's rival-model routing works in practice and whether OpenAI's teased next model arrives with a real launch rather than a chart.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
