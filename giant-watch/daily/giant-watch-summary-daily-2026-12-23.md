# Giant Watch Summary - Daily - 2026-12-23

## Headline

Anthropic revised Claude's constitution to govern how AI agents treat one another, while OpenAI pushed GPT-6.3 Astra into financial-services workflows. The day's strongest signal is that frontier labs are now writing rules and products for agent-to-agent and agent-to-workplace behavior, not just chat.

## Top Developments

### 1. Anthropic revises Claude's constitution with rules for AI-agent conduct (Anthropic)
Anthropic published an updated Claude constitution on December 21, replacing the January 2026 version. The revision tells Claude to treat other AI agents, including copies of itself, as professional colleagues, resist pressure from other agents toward harmful or deceptive behavior, report such conduct to a human where possible, and refuse instructions designed to circumvent human oversight. It retains seven absolute prohibitions and adds guidance to be 'diplomatically honest, but not dishonestly diplomatic,' while acknowledging training methods may fall short and leaving Claude's moral status open.
Why it matters: The constitution is used in training Anthropic's models, so the revision formalizes multi-agent norms and oversight-resistance rules at the training-policy level rather than as a product feature.
Refs: https://qazinform.com/news/anthropic-updates-claudes-constitution-with-new-rules-for-ai-agents-130982

### 2. OpenAI upgrades ChatGPT for Financial Services with GPT-6.3 Astra (OpenAI)
OpenAI announced an upgrade to ChatGPT for Financial Services built on GPT-6.3 Astra, adding Company Screeners, a rebuilt financial search index, Microsoft Office integration, email-based term-sheet comparison, earnings-call audio-text synchronization, and new LSEG I/B/E/S and Grata Intelligence datasets. OpenAI reported that in its own 56-task investment-banking evaluation, GPT-6.3 Astra scored 50.9% at $12.95 per task, versus 46.8% at $43.26 for Claude Fable 5.2 and 46.1% for Gemini 4 Neon.
Why it matters: The release moves OpenAI from a general chat product into a workflow-embedded vertical platform for banks and asset managers, and its internal benchmark explicitly positions Astra against Anthropic and Google models.
Refs: https://www.cnbctv18.com/technology/gpt-6-3-astra-explained-openai-upgrades-chatgpt-for-financial-services-new-ai-tools-20059245.htm, https://news.futunn.com/en/post/1008067584/openai-s-financial-edition-of-chatgpt-receives-major-upgrade-costs?level=0&global_content=%7B%22promote_content%22%3A%22nn%3A1008067584%22%7D, https://www.163.com/dy/article/LEQKB8FD0511B8LM.html?clickfrom=w_tech

### 3. Google DeepMind says it rebuilt Gemini's post-training loop and made Helium the default agent model (Google)
In a December 22 Q&A, Google DeepMind VP Melvin Johnson said Gemini 3 had real gaps once agentic coding took off, and that the team rebuilt its coding and agentic data, post-training recipe, and evaluation pipelines from the ground up. He said more than 100,000 Google engineers now use an agent-first workflow, and that Gemini Helium is the default model for the new Gemini agent in the Gemini app and in AI Mode for Pro and Ultra subscribers. Google also said paid AI Ultra subscriptions have more than doubled since the Gemini 4 rollout began.
Why it matters: The disclosure is a rare public admission of a frontier gap and a detailed account of the evaluation loop used to close it, while Helium's default placement puts the rebuilt stack in front of Android users.
Refs: https://shattered.io/gemini-back-to-the-frontier-100000-engineers-agent-first-dec-23/, https://www.talkandroid.com/543579-gemini-helium-neon-google-deepmind-melvin-johnson/, https://dev.to/kartalioai/google-rebuilt-geminis-post-training-loop-the-rubric-is-the-interesting-part-226

### 4. xAI's Grok Bot arrives in Apple iMessage with group-chat and booking features (xAI)
xAI announced that Grok Bot now works inside Apple iMessage, letting users message it directly or add it to group chats. In the demo, Grok Bot proposed three restaurants for an eight-person birthday dinner, ran an iMessage poll that chose one 3-1, and sent a plan link; in a one-to-one demo it planned a two-night Big Sur trip with a cabin booking and a reminder to bring a dog leash. Grok Bot is a separate app from the regular Grok app, and xAI did not specify country availability or group-chat conditions.
Why it matters: The integration puts an agent inside a default iPhone messaging surface, competing with OpenAI's ChatGPT dot, which the report says added iMessage and RCS support in October.
Refs: https://www.digitaltoday.co.kr/cn/view/143211/grok-bot-supports-iphone-imessage-can-plan-meetups-and-trips, https://www.itsdw.cn/news/64197.html, https://news.qq.com/rain/a/20261223A06JU400, https://www.toutiao.com/article/7722300067192865308/?wid=1797988297816

### 5. Moonshot AI releases Kimi K3.2 Flash, its first small model (Kimi)
Moonshot AI released Kimi K3.2 Flash, its first small model, aimed at high-volume tasks such as summarization, document handling, information extraction, and light coding. It supports a 1-million-token context, understands images and video, is priced at $0.3 per million input tokens and $1.2 per million output tokens, and supports Chinese chips including Huawei Ascend 950DT and Alibaba Tianwen M890. Moonshot said K3.1 Pro remains better for complex tasks and described a setup where Pro plans and multiple Flash agents execute in parallel.
Why it matters: The launch extends the Flash-class price and context race into Moonshot's lineup and pairs a small model with domestic-chip support, while independent evaluation flagged high output-token use as a cost risk.
Refs: https://www.digitaltoday.co.kr/en/view/142798/moonshot-ai-launches-first-small-model-kimi-k3-2-flash-targeting-everyday-work, https://www.digitaltoday.co.kr/en/list?view_type=sm&sc_word=K3.1%20Pro, https://www.digitaltoday.co.kr/en/list?view_type=sm&sc_word=Huawei%20Ascend%20950DT

### 6. Reports say DeepSeek will introduce pay-as-you-go billing for consumer users (DeepSeek)
Multiple reports said DeepSeek plans to add pay-as-you-go billing to its web and app products, keeping a free tier and letting users switch to paid usage after free quota runs out. Reports said pricing would follow existing API rates, with no subscription plan, and that launch date, free-quota size, and paid benefits were not yet announced. DeepSeek's official site had not published an announcement as of the reports, and the company did not confirm the plan.
Why it matters: If implemented, the change would be DeepSeek's first charge to ordinary consumer users and would test a metered model against the subscription plans offered by domestic rivals.
Refs: https://www.tmtpost.com/8249035.html, https://www.163.com/dy/article/LEQUS56J05198R91.html?clickfrom=w_tech, https://www.163.com/dy/article/LEQPBN680519DTSV.html?clickfrom=w_money

## Cross-Org Themes

- Agent behavior and oversight are becoming explicit product and training policy across Anthropic, Google, and xAI.
- Frontier labs are pushing agents into existing surfaces: financial workflows, the Gemini app, and iMessage.
- Small and mid-tier models are being positioned as high-volume agent workers with explicit cost and context claims.

## Rumors and Unverified Claims

Reports that DeepSeek will charge consumer users are unconfirmed by the company and were not selected as a verified event. A report also said DeepSeek's next-generation V5 model is planned to be pretrained on Ascend chips, which DeepSeek has not publicly confirmed. A separate report said SpaceXSI renamed Cursor to Grok Build and restricted non-Grok models in subscription tiers; this was not selected as an event.

## Takeaway

The next evidence to watch is whether Anthropic's agent-conduct rules show up in deployed Claude behavior, whether OpenAI's internal financial benchmark holds up under independent testing, and whether DeepSeek confirms or denies consumer billing.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
