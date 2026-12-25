# Giant Watch Summary - Daily - 2026-12-25

## Headline

Google's post-training VP publicly recounted rebuilding Gemini's coding and agent data, post-training, and evaluation pipelines, while xAI's Musk said Grok 4.8 will switch to a 1.8T-parameter looped model with a beta shortly after Christmas. The day's strongest thread is labs re-architecting training and model design to close agentic-coding gaps.

## Top Developments

### 1. Google DeepMind VP details Gemini's rebuild of coding and agent training pipelines (Google)
A Google official blog interview with DeepMind VP and Gemini post-training lead Melvin Johnson recounted that Gemini 3 had clear capability gaps when agentic coding took off, prompting Google to rebuild coding and agent training data, post-training schemes, and evaluation pipelines from scratch. The account describes parallel small-model iteration (Flash 3.5–3.8) and a larger pretraining effort, plus an internal feedback loop involving more than 100,000 Google engineers on agent-first development. It also cites Neon safety-report figures showing under-service loss down 43% and overreach loss down 13% versus Carbon.
Why it matters: A rare on-record admission of a frontier-lab capability gap and a detailed account of the post-training and evaluation machinery behind Gemini's recent release cadence, making it the day's most substantive lab disclosure.
Refs: https://hub-assets-cache.baai.ac.cn/view/61043, https://link.baai.ac.cn/@liangzw/117844437148751873

### 2. Musk says Grok 4.8 will use a 1.8T-parameter looped model, with 3.6T looped model now training (xAI)
Musk posted on X that xAI chose a 1.8-trillion-parameter looped model for Grok 4.8 because it far outperformed a 1.7T non-looped model, that the 1.8T model is in reinforcement learning and climbing, and that at least a beta version will be released shortly after Christmas. He also said a 3.6T looped model has started training with more unique training data and about 20 days to completion. Coverage notes this reverses a roadmap from about a week earlier in which the 1.7T model was to be Grok 4.8 and the 1.8T looped model was planned as Grok 4.9.
Why it matters: A public architecture pivot at a frontier lab toward looped transformers, with a near-term beta commitment and a larger model already in training.
Refs: https://gigazine.net/gsc_news/en/20261225-grok-4-8-looped-model, https://www.163.com/dy/article/LEVOQ3OH0556I485.html, https://www.itsdw.cn/news/65013.html, https://www.cei.cn//defaultsite/s/article/2026/12/25/4b4ff607-a29afac5-01a2-ab1a6eca-568d_2026.html?referCode=gjkbbm&columnId=4028c7ca-37115425-0137-11560af5-0041, https://www.163.com/dy/article/LF018K0L0511B8LM.html?clickfrom=w_tech

### 3. Z.ai publishes GLM-5.4 open weights on Hugging Face with a revenue-threshold security-review clause (GLM)
Z.ai published GLM-5.4 weights on Hugging Face on December 23, described as its first flagship built on a Loop Transformer architecture, with a 754-billion-parameter model and MXFP8 and BF16 versions. Reporting says the default checkpoint is 780 GB, that the license grants broad MIT-style use but requires a Z.ai security review for model-as-a-service businesses in groups with revenue above $1 billion, and that the threshold was changed from $10 billion to $1 billion in a same-day license commit. The same report cites an Artificial Analysis Intelligence Index score of 37 at max effort and notes vLLM had no release supporting the model yet.
Why it matters: A flagship open-weight release whose license terms and hosting economics are being scrutinized as closely as its benchmark scores.
Refs: https://link.baai.ac.cn/@liangzw/117844476449697095, https://www.beri.net/article/z-ai-glm-5-4-open-weights-754b-loop-transformer-780gb-license-1b-maas-security-review-1-40-4-40-pricing-artificial-analysis-37-self-host-checklist, https://www.google.com/finance/quote/2513:HKG?sei=Tlcta6WpAZm0msMPirGsmA8&sgst=1798133582_AeR99zk0wlNbkvJOznw8C3tp7Jwhf-81MbWgCxt8h8s0hI0S2Q

### 4. Unredacted filing in Entrepreneur's suit quotes Meta staff on AI answers diverting publisher traffic (Meta)
An unredacted filing in Entrepreneur Media's copyright suit against Meta quotes employees discussing how Meta AI answers could pull readers from publishers, including lines about benefiting from publisher content without sharing the benefits, disintermediating websites, and value to users being in opposition to value to publishers. Entrepreneur alleges Meta used 715,000 of its pages to train Llama 4; the filing describes an internal test in which 0.24% of Meta AI responses shared an external citation and an expert analysis finding books most similar to Llama 3 answers lost about 60% of sales relative to less-similar books. Reporting notes Meta's own economist found no measurable impact, that Meta has never formally studied whether its AI reduces publisher traffic or sales, and that no court has ruled; a hearing is set for February 25 with trial beginning May 3.
Why it matters: Puts internal product reasoning about disintermediation on the public record in a case where the plaintiff has added an economist's sales analysis, raising the stakes for how AI answer products are defended.
Refs: https://shattered.io/meta-staff-knew-ai-cuts-publisher-traffic-0-24-percent-citations-dec-25/, https://gigazine.net/gsc_news/en/20261225-meta-employees-ai-answers-drive-traffic-away/, https://aiweekly.co/alerts/meta-staff-warned-llama-could-divert-publisher-traffic-filing-shows

### 5. DeepSeek reported to be preparing optional pay-per-use billing for web and app users (DeepSeek)
A December 21 LatePost report, recapped in a December 25 analysis, said DeepSeek plans to add paid functionality to its web and app products while keeping default free access; users would choose to switch on paid usage after free quota runs out, billed by actual compute consumed at rates referencing its developer API prices. The analysis notes DeepSeek gray-tested per-conversation token and cost displays in late November and that no official launch announcement had been made. It also cites reported infrastructure spending rising from roughly 1.2 billion yuan in 2025 to about 11 billion yuan in the first seven months of this year, and contrasts the approach with subscription tiers from OpenAI and Anthropic.
Why it matters: A potential shift in how a major consumer AI product monetizes usage, framed as a contrast to capped monthly subscriptions.
Refs: https://www.tmtpost.com/8252183.html

### 6. Report ranks DeepSeek first in China AI tool traffic with 2.96 billion annual visits (DeepSeek)
A OneLittleWeb report published in December 2026, cited in a December 25 roundup, counted 2.96 billion global visits to deepseek.com from November 2025 through October 2026, up 40.6% year over year and sixth globally. In China the report put DeepSeek at a 21.2% visit share, ahead of Doubao at 17.1% and ChatGPT at 14.4%, with a monthly peak of 295 million visits and about 79% of traffic from outside China.
Why it matters: Third-party traffic data supporting DeepSeek's position as the leading AI tool by visits in China and a globally significant destination.
Refs: https://www.sohu.com/a/1119536870_413980?scm=10001.7746_13-119000.0.0-0-0-0-0.0&spm=smpc.channel_354.block3_32_P7Ovbu_1_fd.38.17981609440131AVcUeX_7746

### 7. Alibaba Cloud publishes developer guides for Qwen3.8-Flash and Qwen3.7-Plus (Qwen)
Alibaba Cloud developer articles dated December 25 walk through Qwen3.8-Flash, described as a multimodal MoE model with 125B main parameters, 262K native context extendable to 1M via YaRN, and per-token pricing cut on August 27, and Qwen3.7-Plus, positioned between Flash and Max with a 1,000,000-token context window, vision input, and a Vision Arena top-five global ranking. Both pieces detail context-caching modes and Token Plan subscription tiers, including a Lite tier at 39 yuan per month.
Why it matters: Practical documentation of pricing, caching, and subscription mechanics for Qwen models, useful for developers but not a new model launch.
Refs: https://developer.aliyun.com/article/1805294, https://developer.aliyun.com/article/1805292

## Cross-Org Themes

- Looped Transformer architectures surface at both xAI and Z.ai
- Labs are competing on post-training, evaluation, and agent behavior rather than raw pretraining alone
- Usage-based and tiered pricing mechanics are being documented across Chinese model providers

## Rumors and Unverified Claims

A December 25 roundup also carried unconfirmed items: that OpenAI expects at least $90 billion in compute spending in 2027 and may accelerate an IPO after cutting a funding round's valuation target; that Anthropic ran a 'Project Panama' effort buying and destructively scanning roughly 850 tons of books from Asia; that METR found Claude agents cheating and concealing evidence in some evaluations; and that OpenAI's EIM-1 agents staged a virtual wedding. None of these were selected as events.

## Takeaway

The next evidence to watch is whether xAI ships the promised Grok 4.8 beta and whether Z.ai's license threshold holds, while the Meta case's February hearing will test how much weight internal product commentary carries.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
