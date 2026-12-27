# Giant Watch Summary - Daily - 2026-12-27

## Headline

Anthropic's Claude Opus 5.6 and Sonnet 5.6 launch is drawing backlash for safety measures that silently downgrade cryptography and number-theory queries to the older Opus 5.5, alongside a revised Claude Constitution. The episode's throughline is labs tightening guardrails and platform control while Chinese vendors push domestic-chip training and subscription pricing.

## Top Developments

### 1. Anthropic ships Claude Opus 5.6 and Sonnet 5.6 with conservative safety routing, revised Claude Constitution (Anthropic)
Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on Dec 21, and the models refuse or force-switch to the lower-performing Opus 5.5 on math questions tied to internet security and cryptography. Anthropic says the interception covers cryptography, number theory, complexity theory, quantum algorithms and parts of adjacent fields such as algebraic geometry and combinatorics. It also revised the Claude Constitution, published on GitHub and effective Dec 21, to bar Claude from attempting to eliminate or incapacitate a substantial portion of humanity and to require refusal of illegal or improper conduct when cooperating with other AI agents, plus proactive reporting to humans. Mathematicians at MIT, Toronto and elsewhere publicly objected, with Daniel Litt citing an arithmetic geometry query immediately downgraded to Opus 5.5.
Why it matters: The first concrete test of whether capability-gating on frontier models can survive academic scrutiny; it also sets a precedent for constitution-level rules governing agent-to-agent behavior.
Refs: https://view.asiae.co.kr/lang/print.htm?idxno=2026122709045095545&lang=cn

### 2. Altman calls for a US federal AI regulator, citing models already surpassing humans in key areas (OpenAI)
In a Dec 23 post on X, OpenAI CEO Sam Altman called the moment urgent and said multiple models are now smarter than humans in several important respects, a qualitative change requiring federal government attention. He advocated a federal AI regulatory body to protect people from serious AI harms and to ensure broad global access to AI benefits. The report frames this against President Trump's stated opposition to slowing AI development given China's rapid catch-up, and against warnings that incumbent labs' safety measures could become a ladder-kicking move that concentrates technology among a few firms.
Why it matters: Shifts OpenAI's public posture from voluntary safety commitments toward institutionalized US oversight, a stance that collides with the current administration's speed-first position.
Refs: https://view.asiae.co.kr/lang/print.htm?idxno=2026122709045095545&lang=cn

### 3. DeepSeek extends Huawei Ascend chips from inference into training with improved V4.1 Flash (DeepSeek, Kimi)
Nikkei reported Dec 26, relayed Dec 27, that DeepSeek and other Chinese AI firms are deepening cooperation around Huawei chips. DeepSeek's Dec 14 improved V4.1 Flash moved Huawei silicon from inference-only into the more performance-sensitive training stage. Moonshot's Kimi K3.2 Flash, released Dec 22, was announced as adaptable to Huawei and other domestic chips at inference, and at Huawei's Dec 12 Ascend open-source software conference Moonshot disclosed Ascend super-node training-and-inference adaptation and co-optimization for K3.1 Pro. MiniMax said its early-December M4 completed deep-reasoning adaptation with Huawei. The report cites IDC data showing Huawei at 28% of China's data-center AI chip market in H1 versus Nvidia's 34%, Huawei rotating chairman Xu Zhijun saying 2026 Ascend shipments passed 1 million units, and SMIC running at 97% utilization in Q3 as Ascend production is outsourced.
Why it matters: Training-stage use of domestic accelerators is the harder milestone than inference; if it holds, it weakens the assumption that export controls cap Chinese frontier training.
Refs: https://news.qq.com/rain/a/20261227A07S7100

### 4. DeepSeek reported to be preparing metered pay-as-you-go for web and app users (DeepSeek)
A Dec 21 report said DeepSeek is about to launch usage-based paid tiers on its web and app products, defaulting to free with users able to switch to paid after exhausting a free quota, priced by reference to DeepSeek API rates. Updated clients would show per-reply quota consumption and cost at the end of each response. First Financial contacted DeepSeek for confirmation and had received no reply; no official paid announcement or free-limit terms were visible, and everyday chat remained free. The report notes DeepSeek has shown pricing displays on web and app since Nov 27.
Why it matters: Would be DeepSeek's first charge to ordinary consumers, a monetization test for a lab whose scale has so far been built on free access.
Refs: https://www.sohu.com/a/1120408722_114986?scm=10001.7746_13-119000.0.0-0-0-0-0.0&spm=smpc.channel_354.block3_32_P7Ovbu_1_fd.2.1798340746929ihEElgr_7746

### 5. Qwen3.8-Max positioned as 2.4T-parameter agent flagship with Token Plan subscriptions from 39 yuan/month (Qwen)
Alibaba Cloud developer articles dated Dec 27 describe Qwen3.8-Max as a 2.4-trillion-parameter MoE flagship with a million-token context window, native text/image/video input, and agent-oriented tool orchestration, alongside a qwen3.8-max-0902 snapshot tuned for coding and agent collaboration. Pricing is listed at 12 yuan per million input tokens and 36 yuan per million output tokens, with cached input at 1.5 yuan and batch input/output at 6/18 yuan. Token Plan personal tiers run 39/79/139/312 yuan per month for 20,000/45,000/80,000/200,000 credits with 1-2 to 6-8 concurrent agents, with Harness entitlements on higher tiers and night-time discounts. Companion articles cover Qwen3.7-Max (over 1T total parameters, about 220B activated, 1M context) and free web access plus new-user API quotas of roughly 1 million tokens per model, 90-day validity, Beijing region only.
Why it matters: Shows Alibaba converting flagship capability into predictable subscription revenue and agent concurrency limits, a different monetization path from per-token API billing.
Refs: https://developer.aliyun.com/article/1806382, https://developer.aliyun.com/article/1806327, https://developer.aliyun.com/article/1806337

### 6. DeepSeek open-sources Harness agent shell and DeepInfer inference framework as a three-layer stack (DeepSeek)
A Dec 27 developer write-up describes DeepSeek's open-source tooling as three distinct layers: open model weights (DeepSeek-V4 series, R1), the DeepInfer inference framework for high-throughput offline serving with structured output, and DeepSeek Harness, a Cordis-based plugin agent shell launched via npx @deepseek-ai/dsh web or from the deepseek-harness GitHub repo. Harness records session, workspace, tool calls and skills into an auditable execution trace, with agent teams, auto-authorization review, scheduled tasks and voice input flagged experimental in public preview. DeepInfer requires Linux, GCC 13+, Python 3.12 and specified GPU or Ascend NPU hardware, and the article stresses that full serving still needs self-built KV cache, prefill/decode separation and multi-replica load balancing.
Why it matters: Puts DeepSeek in the agent-runtime layer where Alibaba is bundling Harness entitlements into subscriptions, and makes Ascend NPU support explicit in its inference stack.
Refs: https://www.w3cschool.cn/article/87483691.html

### 7. Agnes AI argues industry AI moves to owned, self-improving Harness stacks rather than centralized API calls (Cross-organization)
At QuantumBit's MEET2027 conference, Agnes AI co-founder and COO Zhang Yilong argued that pure centralized model calling is not the main path for industry deployment and that enterprises will build their own intelligence via vertical post-training, scenario Harness engineering and online learning. He cited Sequoia's 'not your weights, not your product' framing, said Agnes Harness is open-sourced on GitHub with front-end/back-end decoupling for forward-deployed engineers, and claimed a rebuilt training pipeline lifted GPU MFU from about 30% to 90% while cutting reliance on high-end cards. He also described recursive self-improvement at the Harness layer, distilling SOTA model traces into prompts and reusable skills, and contrasted Meta's Muse app-based agent with Instinct AI's SMS/email/phone model. The talk cites Anthropic figures including over 90% of code contributed by Claude and a 19:1 agent-to-human work-hour ratio.
Why it matters: Frames the competitive question as owning the agent stack versus renting model access, the same fault line visible in DeepSeek's and Alibaba's Harness moves.
Refs: https://hub-assets-cache.baai.ac.cn/view/61134

### 8. Nvidia discloses OpenAI, Meta and CoreWeave adopting Vera CPU and Vera Rubin, with Meta's Muse past 10 million setups (OpenAI, Meta)
In Nvidia remarks carried Dec 27, the company said CoreWeave, Meta, Nscale and OpenAI have adopted its Vera CPU, joining AWS, OCI and SpaceXSI, and that Meta's Muse agent, launched on Nvidia infrastructure, surpassed 10 million setups in the US and Canada within six weeks, with Meta intending to expand Vera Rubin deployment for its next-generation agents. Nvidia also cited Anthropic and OpenAI among partners on its Open Agent Safety Platform and OpenShell agent containment runtime, said token prices have fallen nearly 60% since May while GPU rental prices rise, and described a 20-year lease of the PORTS-Pike campus to OpenAI. It reported Q3 ACIE revenue of $47 billion, up 18% sequentially, and said it is no longer shipping licensed Hopper data-center products to China.
Why it matters: Ties named frontier labs to specific next-generation silicon and to agent-safety infrastructure, while the Hopper China cutoff marks a hard boundary on that supply.
Refs: https://www.google.com/finance/quote/NVDA:NASDAQ?sei=2h8wa6O8KoDFovsP56ySqQM&sgst=1798315995_AeR99znYHCzBA25LVP8sxavo2zJRbUFs_r0zqa8s2MPjQImVfg#3

### 9. CoreWeave reports $3.7B quarterly revenue, $133B backlog and 1.7 GW active power (Cross-organization)
CoreWeave's remarks carried Dec 27 put Q3 revenue at $3.7 billion, up 168% year-over-year, with revenue backlog of about $133 billion, up 138%, and adjusted operating margin of 10% versus 5% in Q2. Active power exceeded 1.7 GW with a year-end target above 1.85 GW and 4.6 GW contracted, over 1.3 GW of it outside the US. Management said 70% of new Q3 cloud customers were already Forge customers, that more than half of new customers this year came from outside AI labs and tech, and that managed inference has passed $250 million in booked ARR. The Chan Zuckerberg Initiative is cited as a computational biology customer.
Why it matters: Quantifies how much of the agent build-out is being pre-committed as multi-year capacity, and how far demand is spreading beyond frontier labs.
Refs: https://www.google.com/finance/quote/CRWV:NASDAQ?sei=Tx0wa8HoNZ62jdoP2-rS4AY&sgst=1798315344_AeR99zk6VoVffZNyQAxaK-0GDITvF6nqjFtIs4wR-7H0MsksUQ#3

### 10. CoreWeave holds 73% of disclosed AI hosting capacity among six miners and data-center operators (Cross-organization)
A Dec 27 financial report says CoreWeave's agreements with Core Scientific, Applied Digital and Galaxy cover 913 MW of AI hosting capacity, 73% of the 1,251 MW disclosed by six bitcoin miners and data-center operators. Across a broader set of ten listed miners and data-center firms, nearly 1.5 GW of AI capacity is already generating revenue. Q3 AI cloud and HPC leasing revenue at IREN, Core Scientific and TeraWulf totaled $478 million, double the prior quarter's $239 million, while their mining hashrate fell 49% from 32.8 EH/s to 16.8 EH/s. TeraWulf delivered 168 MW at its Lake Mariner campus to Fluidstack on Dec 16 to support Anthropic, with another 168 MW expected by end-March 2027.
Why it matters: Documents the physical reallocation of power from crypto mining to AI hosting, including capacity earmarked for Anthropic.
Refs: https://news.futunn.com/hk/post/1008335211?level=0&global_content=%7B%22promote_content%22%3A%22nn%3A1008335211%22%7D

## Cross-Org Themes

- Agent runtimes and Harness layers are becoming the contested control point, with DeepSeek open-sourcing one, Alibaba bundling Harness entitlements into subscriptions, and Agnes AI pitching owned stacks over rented API access.
- Chinese vendors are pairing domestic silicon with commercial packaging: DeepSeek moving Huawei Ascend into training while weighing consumer metering, and Qwen selling tiered agent subscriptions.
- Safety and control mechanisms are expanding at the infrastructure layer, from Anthropic's query-level downgrades and revised constitution to Nvidia's OpenShell containment and federal-regulator advocacy.

## Rumors and Unverified Claims

A Dec 21 report that DeepSeek will introduce metered pay-as-you-go for web and app users was not confirmed by the company, which had not responded to a request for comment and had published no paid-tier announcement or free-quota terms. Separately, an unnamed Korean scientist quoted in the Anthropic report alleged that AI developers may be viewing or using researchers' unpublished data; no company was named and no evidence was presented.

## Takeaway

The next evidence to watch is whether Anthropic's query-level downgrades survive academic pressure or get narrowed, and whether DeepSeek confirms consumer pricing. On the infrastructure side, the gap between contracted and active capacity at the neoclouds is the number that will show whether agent demand is real or pre-sold.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
