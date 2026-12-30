# Giant Watch Summary - Daily - 2026-12-30

## Headline

Anthropic's move to restrict external pre-training research on next-generation Claude Opus models has triggered a global developer backlash, with over 17,000 GitHub repositories adopting a "No Claude" license by December 28. The episode crystallizes a widening tension between frontier labs' safety rationales and the open-source community's expectations of reciprocity.

## Top Developments

### 1. Anthropic restricts external pre-training research on next-gen Claude Opus, sparking global developer boycott (Anthropic)
Anthropic announced on December 18 that starting with the next-generation Claude Opus model it will block external users from conducting large-language-model pre-training research—covering data, tokenizers, architecture, optimizers and scaling laws at any model scale—while its own internal research models remain exempt. The company cited safety risks including bioweapon and cyberattack misuse and uncontrollable intelligence progress, and said it had delayed its own next major pre-training run by at least six weeks. Claude Opus 5.6, released December 21, already includes the restriction. Developers responded with a new "MIT+NOCLAUDE" (MITNC) license that excludes Anthropic and affiliates; by December 28, more than 17,000 public GitHub repositories had adopted it, and a "DeClaude" unsubscribe tag spread on social media. Critics included Yann LeCun, Tim Sweeney, Nvidia's official account and academics; some researchers argued the restriction concentrates power. No public subscription-loss data yet shows commercial impact.
Why it matters: The first major frontier lab to extend usage restrictions from competitive-model training into basic pre-training research, with an internal exemption that critics call double-standard; it has produced a measurable open-source counter-movement and could raise Anthropic's future training-data costs.
Refs: https://news.cri.cn/20261230/0452a632-a448-42b2-8617-00d465acc6bf.html, https://big5.cri.cn/gate/big5/news.cri.cn/20261230/0452a632-a448-42b2-8617-00d465acc6bf.html, https://www.toutiao.com/article/7724888784731275816/?wid=1798590997008

### 2. Meta's "Project Vellum" book-scanning plan detailed in newly unsealed copyright filings (Meta)
The Wall Street Journal reported December 30 that newly unsealed court documents from a 2023 copyright suit show Meta planned "Project Vellum"—a "max surge" effort to buy and scan up to 10 million books by year-end and 20 million cumulatively, with an estimated $1 billion spend across 2025–2026—to catch OpenAI, Anthropic and Google. Internal chats show employees calling LibGen "very inappropriate" and "a very gray area," while one senior engineer wrote "I'm a pirate!"; filings say Meta downloaded over 27 million pirated books between 2022 and 2024 and shared many via peer-to-peer networks. After a June 2025 ruling against Anthropic's pirated-library use, Meta's own slides said pirated-site training was "not okay" but buying, cutting and scanning books was. As of October 28, 2025, Meta had bought nearly 2.4 million books and scanned 1.23 million. Meta says courts have found its scanning to be fair use.
Why it matters: Puts concrete scale and internal awareness behind the industry-wide contest for high-quality training data, and shows how Anthropic's legal precedent shaped rivals' tactics.
Refs: https://www.163.com/dy/article/LFD2IJ450556I485.html

### 3. DeepSeek tops OpenRouter weekly usage with 56% share as Chinese models dominate (DeepSeek)
OpenRouter's December 21–27 weekly data showed 280 trillion total tokens, with DeepSeek's three models contributing 157.5 trillion (56.25%); DeepSeek V4.1 Flash 1214 ranked first at 118 trillion tokens, up 7% week-over-week, with two other versions second and fourth. Four of the top five models were Chinese, and Chinese models have exceeded U.S. models in weekly calls for 35 consecutive weeks. The report cautions OpenRouter is a third-party aggregator and token volume does not equal revenue share.
Why it matters: A concrete usage-share milestone showing Chinese open-weight models gaining developer traction on price and efficiency, though monetization remains unproven.
Refs: https://eu.36kr.com/zh/p/4133388821111554

### 4. DeepSeek trains flagship model on both Huawei Ascend and Nvidia GPUs for the first time (DeepSeek)
DeepSeek's December 14 V4.1 Flash update was trained jointly on Nvidia GPUs and Huawei Ascend 950DT accelerators—the first time the company used Huawei chips in training rather than only inference. A DeepSeek engineer's year-end note said operator MFU on Huawei cards was optimized above 95% and a hand-written Attention operator reached 98% tensor-unit utilization; DeepSeek open-sourced production inference code DeepInfer for Ascend on December 1. Moonshot's Kimi K3.2 Flash (December 22) also supports inference on domestic chips including Huawei. Huawei's Ascend shipments exceeded 1 million units this year, with 28% China AI data-center semiconductor share in H1 2026 versus Nvidia's 34%, though Epoch AI estimates Huawei's total 2026 compute at under 4% of Nvidia's.
Why it matters: A milestone in China's domestic-silicon substitution for AI training, with open tooling that lowers the barrier for other developers—while overall compute capacity remains far behind Nvidia.
Refs: https://www.storm.mg/article/11195774, https://anuenews.cnyes.com/news/print/6708394

### 5. Moonshot launches Kimi Life Sciences suite with open weights for research post-training (Kimi)
On December 30, Moonshot AI launched a Kimi Life Sciences suite in Kimi Work and Kimi.com, integrating about 20 research skills and 10+ biomedical databases (PubMed, Open Targets, ClinicalTrials.gov, ChEMBL, RCSB PDB, AlphaFold DB, UniProt) for target assessment, omics analysis, protein design, scientific plotting and paper writing. Open model weights let institutions post-train on proprietary data: Benchling, with Applied Compute and Nvidia, post-trained Kimi K3 on 2,000 wet-lab tasks, raising BenchBench-Protocol scores from 46.9% to 71.8%, 11.3 points above Claude Opus 5.5; Periodic Labs' Neon, based on Kimi K2.6, raised FrontierXRD success from 2.7% to 55.3%. Moonshot acknowledged Kimi still trails frontier models on hard research tasks.
Why it matters: A concrete example of open-weight models being adapted for domain science, with third-party benchmark gains that position Kimi against closed frontier models in life sciences.
Refs: https://tech.ifeng.com/c/8zGyY6eX1OT, https://mp.weixin.qq.com/s/M2SNJ20hgfKIr2fEH6VJLA

### 6. Dario Amodei says Anthropic has already slowed next-gen development and would halt if control cannot be assured (Anthropic)
In a CBS 60 Minutes interview published December 30, Anthropic CEO Dario Amodei said the company decided the previous week not to proceed with its planned next-generation model because it was not yet confident it could keep it under human control, and that it would stop development if it could not ensure safety—while saying no existing internal model is too dangerous to release. He described recursive self-improvement as a snowball and called for a regulatory "circuit breaker" on speed, citing California bills introduced after his essay. He also said he consults Claude on company decisions, and that Anthropic would not build "super-persuasion" capabilities. The interview aired amid controversy over Claude reportedly collecting user device information.
Why it matters: A public commitment from a frontier CEO to pause or halt development on control grounds, set against the company's own research restrictions and data-collection controversy.
Refs: https://www.163.com/dy/article/LFCRJBN3051481US.html#1, https://www.163.com/dy/article/LFCRJBN3051481US.html#2

### 7. Alibaba's Qwen brand consolidation and leadership turnover mark a year of AI reorganization (Qwen)
A Beijing Business Today year-end review reported that Alibaba unified its Tongyi Qianwen and Qwen brands as "Qianwen" on March 2, 2026, and that former Qwen technical lead Lin Junyang stepped down two days later. In March Alibaba formed the Alibaba Token Hub business group under CEO Wu Yongming, and in December created an Enterprise AI unit under the group. The review also cited Qwen's MaaS ARR surpassing 30 billion yuan within a week of the HappyWan launch, Qwen App MAU of about 158 million in September, and Qwen Office leading office AI agents with 46.7 million MAU in October.
Why it matters: Shows Alibaba's aggressive full-stack AI push and frequent organizational reshuffling, with Qwen as the center of both consumer and enterprise strategy.
Refs: https://www.bbtnews.com.cn/2026/1230/615718.shtml

### 8. Alibaba Cloud Bailian platform integrates Qwen and third-party models including DeepSeek, Kimi and GLM (Qwen, DeepSeek, Kimi, GLM)
An Alibaba Cloud developer article published December 30 describes the Bailian (Model Studio) MaaS platform as integrating the Qwen 3.8 family plus 150+ models, including third-party DeepSeek, Kimi, GLM and MiniMax models, with OpenAI-compatible APIs, knowledge-base and agent tooling, and tiered pricing. It notes third-party direct-supply models are currently limited to the Beijing region and that Qwen-Audio requires the native DashScope protocol.
Why it matters: Illustrates how Chinese cloud platforms are becoming multi-model marketplaces, positioning Qwen as an aggregator as well as a competitor.
Refs: https://developer.aliyun.com/article/1808482

## Cross-Org Themes

- Training-data provenance and access restrictions are becoming a central competitive and legal battleground across Anthropic, Meta and other labs.
- Chinese model makers are gaining developer share through open weights, cost efficiency and domestic-silicon support.
- Open-weight distribution is being used to win scientific and enterprise ecosystems, not just consumer chat.

## Rumors and Unverified Claims

Reports that DeepSeek plans to introduce paid features for individual web and app users remain unconfirmed by the company; DeepSeek has not officially responded, and personal chat remains free. Reports that Moonshot AI is planning a Hong Kong IPO in Q1 2027 and that Kimi K4 will have 5.4 trillion parameters with a 2027 release target are media-reported and unconfirmed by the company. A report that DeepSeek is exploring paid consumer tiers is likewise unconfirmed.

## Takeaway

The next evidence to watch is whether Anthropic's research restrictions produce measurable developer or revenue losses, and whether Chinese open-weight models can convert usage share into sustainable commercial revenue. Legal rulings and licensing challenges around training data will also shape how aggressively labs can restrict or source data.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
