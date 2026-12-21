# Giant Watch Summary - Daily - 2026-12-21

## Headline

Anthropic's move to block pretraining research through next-gen Claude Opus has triggered a developer revolt, with a new "MIT + NO CLAUDE" license drawing over 13,000 GitHub stars and 5,200 repositories in under two days. The episode's thesis: frontier labs are increasingly using safety guardrails to shape who can build the next generation of models.

## Top Developments

### 1. Anthropic restricts LLM pretraining research via next-gen Claude Opus, sparking developer backlash (Anthropic)
Anthropic announced that starting with the next flagship Claude Opus, it will block user queries related to LLM pretraining research — covering pretraining data, tokenizers, model architecture, optimizers, and scaling — and automatically fall back to an older Claude model. Internal Anthropic research models are exempt. Critics including Elon Musk, Yann LeCun, and Hugging Face CEO Clément Delangue condemned the policy; a CMU professor canceled his lab's Claude subscriptions, and an IBM engineer's tally of 374 comments across X, Hacker News, and Reddit found 78% opposed.
Why it matters: The policy sets a precedent for frontier labs restricting external research access to their most capable models while exempting internal use, raising questions about safety guardrails doubling as competitive moats.
Refs: https://m.163.com/news/article/LELL31AC00097U7T.html#1, https://www.163.com/dy/article/LELTMV3L051180F7.html?clickfrom=w_dy

### 2. Developers launch "MIT + NO CLAUDE" license, adopted by 5,200+ repositories (Anthropic)
Croatian developer team The Shop released the "MIT + NO CLAUDE" (MITNC-1.0) license on GitHub, preserving standard MIT permissions for everyone except Anthropic and its affiliates, crawlers (ClaudeBot, Claude-SearchBot), and models. Within under two days the repo exceeded 13,000 stars, and third-party tracker MITNC Pulse counted over 5,200 active non-fork repositories switching to the license. Projects including 1CatRT and Operit adopted it.
Why it matters: The license is a direct, measurable developer-community response to Anthropic's research restrictions, and its explicit exclusion of one company departs from the Open Source Initiative's non-discrimination definition.
Refs: https://m.163.com/news/article/LELL31AC00097U7T.html#1, https://www.163.com/dy/article/LELTMV3L051180F7.html?clickfrom=w_dy

### 3. Anthropic to subsidize interest on TeraWulf's $5.25B data-center bond (Anthropic, Google)
Anthropic agreed to cover the portion of interest above 8.5625% on TeraWulf's $5.25 billion five-year bond, which carries a 10.25% coupon to finance a 400MW data center built for Anthropic. Google guarantees Anthropic's lease of the Justified site but is not a guarantor of the bond. Reports describe the arrangement as a first in AI compute financing and flag potential circular-financing concerns.
Why it matters: The deal shows AI infrastructure relationships extending into financial guarantees, with downstream customers effectively backstopping upstream developers' debt.
Refs: https://www.163.com/dy/article/LELOP3J50511B8LM.html, https://www.digitaltoday.co.kr/cn/view/141743/anthropic-pushes-to-secure-ai-data-centres-agrees-to-cover-part-of-developers-debt-interest, https://field.10jqka.com.cn/20261221/c683077710.shtml###

### 4. Google's internal compute reallocation: Brin prioritizes Gemini and RSI as senior researchers depart (Google)
A Financial Times report details how Sergey Brin centralized compute allocation toward Gemini training and recursive self-improvement (RSI) projects, slowing some DeepMind long-term research. Noam Shazeer left for OpenAI in June, and Jeff Dean, Sanjay Ghemawat, Quoc Le, and Oriol Vinyals departed in August; Dean and Vinyals founded Discovery Loop, also focused on RSI. Gemini release cadence accelerated from Flash models to four Gemini 4 variants in 36 days.
Why it matters: The report exposes the internal trade-offs behind Google's Gemini acceleration, with compute allocation becoming the decisive lever for research direction and talent retention.
Refs: https://eu.36kr.com/zh/p/4117828924575749

### 5. DeepSeek V4.1 Flash 1214 tops global weekly token usage at 110 trillion (DeepSeek)
According to OpenRouter data for Dec 14–20, global AI model token usage totaled 308 trillion, up 23.2% week-over-week. DeepSeek V4.1 Flash 1214, released Dec 14, ranked first with 110 trillion tokens — over one-third of the global total — while DeepSeek models swept the top three spots. Chinese models accounted for 192.63 trillion tokens, over seven times the U.S. total of 26.88 trillion.
Why it matters: The data underscores DeepSeek's dominant share of global inference traffic and the widening gap between Chinese and U.S. model usage on OpenRouter.
Refs: https://news.qq.com/rain/a/20261221A07LMK00, https://www.163.com/dy/article/LELTAQNF05568W0A.html?spss=dy_author, https://finance.sina.com.cn/jjxw/2026-12-21/doc-inkeweca3120636.shtml

### 6. DeepSeek CUA gains in professional software tasks; Harness enables CUA by default (DeepSeek)
A hands-on review found DeepSeek's computer-use agent (CUA) in V4.1-Flash-1214 and DeepSeek Harness could perform 3D modeling in Blender, poster design in Photoshop, and video editing in Jianying without MCP or scripts, though it frequently steals foreground focus. DeepSeek Harness enabled CUA by default two days after the model release.
Why it matters: The tests suggest DeepSeek is quietly closing the gap in desktop agent capabilities, though usability issues remain.
Refs: https://api.aitntnews.com/newDetail.html?newId=32368

### 7. Musk explains Grok Bot data-training rationale amid quota and privacy debate (xAI)
Elon Musk said on X that "training on your data" for Grok Bot means identifying and fixing cases where the agent fails, comparing it to Tesla FSD. He framed Grok Bot quotas as requiring either revenue to cover costs or user consent to data training, and announced a Dec 23 Q&A with the SpaceX team. X's help center still allows users to opt out of training data use.
Why it matters: The episode highlights the tension between agent operating costs and user data consent as xAI scales Grok Bot.
Refs: https://www.163.com/dy/article/LELKGKDI0511B8LM.html, https://en.kocpc.com.tw/archives/29593

### 8. Tesla holiday update makes Grok the default in-car voice interface (xAI)
Tesla's holiday software update sets xAI's Grok as the default in-car voice interface, removes the $9.99/month Premium Connectivity and Wi-Fi hotspot requirements, and extends support to older Intel-based Model 3 and Model Y vehicles. Premium Grok subscribers gain access to Grok Bots in-car.
Why it matters: The update expands Grok's distribution to a large installed base of Tesla vehicles and deepens xAI's integration with Tesla.
Refs: https://www.12365auto.com/news/20261221/581355.shtml

### 9. Grok's share inside Cursor (renamed Grok Build) halves from 39% to 19% (xAI, Anthropic, OpenAI)
Jellyfish data shows Grok's usage share in Cursor fell from 39% in August to 19% in November, despite Cursor renaming itself Grok Build on Nov 30 and defaulting to Grok. Claude Haiku 5.5 (+7.6 pp) and Claude Sonnet 5.5 (+3.9 pp) led model share gains in October–November. Third-party models are excluded from subscription quotas, and OpenAI nearly cut off model supply before a Dec 2 agreement.
Why it matters: The data suggests developers are willing to switch models even on a platform owned by the model vendor, undermining the value of default distribution.
Refs: https://eu.36kr.com/en/p/4121208966975744, https://eu.36kr.com/zh/p/4121208966975744

### 10. Zhipu shares rise 7.75% as GLM-5.4 Loop Transformer draws analyst attention (GLM)
Zhipu (02513) shares rose 7.75% to HK$548 after Zheshang Securities highlighted GLM-5.4, described as the first Loop Transformer flagship with ~750B base parameters and two loops over 28 GLM layers, claiming 2–3T-level intelligence with only ~10% more training compute in a 30B same-parameter experiment. The broker maintained a "buy" rating.
Why it matters: The report frames GLM-5.4's value as lowering compute per unit of intelligence rather than replacing blocked teacher signals.
Refs: https://hk.stockstar.com/IG2026122100006394.shtml

## Cross-Org Themes

- Frontier labs are tightening control over model access and research use, drawing developer backlash
- Compute allocation and infrastructure financing are becoming central competitive levers
- Agentic computer-use capabilities are expanding across vendors

## Rumors and Unverified Claims

A cross-cutting report mentions Google's Gemini Helium pricing, Meta's Muse Glimmer 1.5 open model, and OpenAI's GPT-Live-1.2 and Skydive, but these items lack dedicated in-window signals and were not selected as events.

## Takeaway

Watch whether Anthropic adjusts its pretraining restrictions in response to the license movement, and whether the TeraWulf financing model becomes a template for other AI infrastructure deals. The next evidence to track is adoption data for the MITNC license and any official Anthropic response.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
