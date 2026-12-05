# Giant Watch Summary - Weekly - 2026-12-05

## Headline

AWS began running Anthropic's Claude models on-premises in customer data centres via AI Factories, the first time Claude has been offered on site. The week's through-line is vendors pushing frontier capability closer to where data and work already sit — on-premises, in coding tools, and on domestic silicon.

## Top Developments

### 1. AWS to run Claude on-premises in customers' data centres via AI Factories (Anthropic)
At re:Invent in Las Vegas, Amazon said AWS will install and operate dedicated AI infrastructure — Trainium chips and Nvidia GPUs — inside customer data centres to run Claude Opus, Sonnet, Haiku and Fable, reached through the same Amazon Bedrock APIs used in the cloud. The piece calls it the first time Claude has been available on-premises; Akbank, Forlex and Petrobras were named as companies looking at the offering. The same announcement introduced Claude Managed Agents for Amazon Bedrock as a preview/beta, with AWS operating and billing the service.
Why it matters: Moves a frontier model inside the customer's security perimeter, addressing data-residency and regulated-industry constraints that cloud-only access could not.
Refs: https://thenextweb.com/news/claude-on-premises-aws-ai-factories

### 2. DeepSeek open-sources production-grade DeepInfer inference code for Huawei Ascend (DeepSeek)
DeepSeek released the production inference code for its DeepInfer engine on Huawei's Ascend platform, saying it optimises core operators, communication, memory management, scheduling and the inference pipeline. DeepSeek reported that on Ascend it serves large-scale traffic for DeepSeek V4.1 Flash, with disclosed online figures including a 277 ms median first-token latency at roughly 98K-token average input, about 138 tokens/s single-stream output, and a 97.2% input cache hit rate. A cited expert noted that distributed KV cache, prefill/decode disaggregation and cross-replica load balancing were not all published.
Why it matters: A production-validated software stack for domestic accelerators, framed by cited analysts as shifting the benchmark for Chinese chips from offline scores to real token throughput.
Refs: https://jnzstatic.cs.com.cn/zzb/htmlInfo/139719.html, https://www.ncsti.gov.cn/kjdt/kjrd/202612/t20261203_267136.html, https://finance.sina.com.cn/wm/2026-12-03/doc-inkavunh8977184.shtml, https://www.163.com/dy/article/LD86R5NA0514CQIE.html

### 3. Alibaba open-sources Qwen4-35B-A3B under Apache 2.0 (Qwen)
Alibaba's Qwen team released Qwen4-35B-A3B, the first open-weight model in the Qwen4 series, with 35B total parameters and about 3B activated per step in a sparse MoE design, native text/image/video input and a context window of roughly one million tokens. Weights went up on ModelScope and Hugging Face under Apache 2.0; the report says mainstream inference frameworks including vLLM, SGLang, llama.cpp, Ollama and MLX adapted on day one, and that a 3-bit quantised version runs in about 18GB of memory. The article also notes the model is served on Qwen's AI platform using T-Head Zhenwu chips, and cautions that benchmark figures were not all disclosed under identical conditions.
Why it matters: Puts a million-token, multimodal model into the freely downloadable tier, lowering the deployment floor for small teams and local hardware.
Refs: https://www.aitop100.cn/infomation/details/35103.html, https://www.alibabacloud.com/help/zh/model-studio/qwen4-35b-a3b

### 4. Z.ai ships GLM-5.4 on a Loop Transformer architecture and opens the API at GLM-5.3 prices (GLM)
Z.ai introduced GLM-5.4, its first flagship built on a Loop Transformer that reuses 28 layers of the GLM-5 base across two iterations, which the company says reaches intelligence comparable to 2T–3T parameter models while keeping 1M-context deployment costs controlled. The model is available to GLM Coding Plan users with 1.5× the GLM-5.3 quota, and a separate report says API pricing matches GLM-5.3 with no increase. Z.ai also flagged a known limitation: the model can get caught in overly long 'marathon thinking' loops.
Why it matters: A parameter-efficient route to deeper reasoning, paired with flat pricing — a direct challenge to the assumption that capability gains must come with cost increases.
Refs: https://docs.z.ai/guides/llm/glm-5.4, https://4sysops.com/archives/z-ai-opens-glm-5-4-api-at-glm-5-3-prices/, https://docs.z.ai/guides/overview/overview

### 5. Moonshot releases Kimi K3.1 Pro, a 3T-class open-weight model with 1M context (Kimi)
Kimi launched K3.1 Pro, described as the first model in its K3.1 series and its most capable 3T-class open-weight model, with a 1M-token context window and a Highspeed variant claimed at 2–3× the speed. It is a post-trained version of Kimi K3 with substantially larger post-training compute; Moonshot reports 65.7% on Terminal-Bench 4.0, ahead of GPT-6 Astra (58.2%) and narrowly behind Claude Opus 5.5 (66.4%), plus 92.7% on BenchCAD with tools. The company also reports its internal hallucination stress-test claim-level rate falling from 23.4% for K3 to 8.3%.
Why it matters: An open-weight model claiming parity with the strongest proprietary models on coding-agent benchmarks, with vendor-run numbers that invite independent replication.
Refs: https://platform.kimi.ai/docs/guide/kimi-k3-1-pro-quickstart, https://platform.kimi.ai/docs/features

### 6. Google DeepMind releases Gemini 4 Live and Gemini 4 Live Translate (Google)
Google released two audio models: Gemini 4 Live, which starts speaking in 0.39 seconds versus more than a second for its predecessor, and Gemini 4 Live Translate, which begins translating in under two seconds across more than 70 languages while aiming to preserve the speaker's tone and rhythm. Both roll out in Google AI Studio and the Gemini Live API with over 2,000 preset voices; Live Translate reaches the Google Translate apps on Android and iOS and Google Meet for eligible subscribers, and Google's smart glasses will use both models, launching first in the US and South Korea on December 10.
Why it matters: Latency, not benchmark scores, is the product here — real-time speech translation is the kind of capability that changes how a consumer feature feels.
Refs: https://qazinform.com/news/google-speeds-up-gemini-voice-and-live-translation-1abca5, https://gigazine.net/gsc_news/en/20261203-gemini-4-live-translate/, https://blockchain.news/ainews/google-deepmind-unveils-gemini-4-live-and-live-translate

### 7. OpenAI widens dots agent access to Plus, enterprise and European users, redesigns mobile app (OpenAI)
OpenAI's dots agents, introduced at September DevDay on GPT-6 Astra, are coming to ChatGPT Plus subscribers, businesses on enterprise plans and users in Europe for the first time, with the iOS and Android apps redesigned around a dedicated dot tab and an activity view. Eligible US Plus and Pro subscribers can approve agent purchases via ChatGPT Wallet. OpenAI said it plans future updates giving dots their own email address and meeting attendance, without a timeline, and did not say when free users get access; the report notes agents consume more tokens and can hit usage limits sooner.
Why it matters: Turns the agent from a demo into a paid-tier differentiator, and makes the free/paid gap in ChatGPT a product decision rather than a usage cap.
Refs: https://www.cnet.com/tech/services-and-software/openai-dots-agents-expanded-access-news/, https://tech.yahoo.com/ai/chatgpt/articles/openai-giving-more-chatgpt-subscribers-143000501.html

### 8. OpenAI and SpaceX settle standoff, restoring GPT-6 models in Grok Build (OpenAI, xAI)
More than three months after OpenAI said it would withdraw direct model access from Cursor following SpaceX's $60 billion acquisition of the coding company, the two reached an agreement to make OpenAI's latest models, including Astra, available through the rebranded Grok Build. Grok Build confirmed support for the entire GPT-6 family and showed GPT-6.2 Sol and Astra in its model picker. Third-party models now require paying standard API rates even on the $200-per-month tier, drawing developer criticism; neither company elaborated on the technical terms, and speculation about a SpaceX compute arrangement was not confirmed.
Why it matters: Ends a public rupture between two of the largest AI players and restores model choice in a widely used coding tool, while leaving the commercial terms opaque.
Refs: https://thenewstack.io/openai-spacex-grok-build/

### 9. Cursor's rebrand to Grok Build draws developer skepticism (xAI)
After SpaceX's $60 billion acquisition of Cursor, the coding tool was folded into the Grok Build brand, prompting pushback from developers and at least one xAI alum. Critics argued the Grok name carries a low-guardrails, NSFW reputation unsuited to an enterprise product, and Linear CEO Karri Saarinen said the company should have kept the Cursor name and rebranded the Grok products instead. The article notes Grok Bot has its own advocates and that some called the new name a good move.
Why it matters: A brand decision with commercial stakes: the tool's enterprise credibility was built on the Cursor name, and the reaction shows how much of that equity was tied to it.
Refs: https://www.businessinsider.com/elon-musk-cursor-rebrand-grok-build-skepticism-2026-12

### 10. OpenAI's math repository adds six manuscripts on exotic four-spheres with a Lean formalization target (OpenAI)
A merged pull request in the openai/math repository added a family of six manuscripts, LaTeX sources and PDFs on exotic four-spheres, including one arguing a disproof of the smooth four-dimensional Poincaré conjecture via Khovanov homology. The PR states a new Comparator target is the negation of the smooth Poincaré conjecture in dimension four, and that the exact Yamabe invariant, infinitude and other manuscript claims fall outside that target. The PR author noted Lean and Comparator were not run as part of preparing the PR.
Why it matters: A concrete, checkable artifact — a formalization target with a stated scope — is a more falsifiable claim than a benchmark table, and the scope limits are disclosed alongside it.
Refs: https://github.com/openai/math/pull/7, https://github.com/openai/math/blob/main/lean/ComparatorChallenges/SmoothPoincare.json, https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/build/X-head.tex

## Cross-Org Themes

- Efficiency over scale: Qwen's 3B-activated MoE, Z.ai's looped layers and DeepSeek's inference-stack optimisation all sell capability per unit of compute rather than raw parameter counts.
- Deployment location as a product feature: Anthropic on-premises via AWS, DeepSeek on Huawei Ascend, and Qwen on T-Head silicon each answer data-residency or supply-chain concerns with where the model runs.
- Agents move from demo to distribution: OpenAI's dots expansion, Google's proactive camera/screen input for Gemini 4 Live, and the coding-agent framing across the Kimi and GLM releases.

## Rumors and Unverified Claims

Google DeepMind is reportedly suspending suspicious accounts and preparing additional countermeasures after Chinese AI companies allegedly shifted to distilling Gemini 4 Carbon and Neon outputs, per The Information as relayed by a Hong Kong outlet; the companies and account counts were not independently verified, and a cited developer described the gains as limited. Separately, speculation that OpenAI might rent compute from SpaceX as part of the Grok Build agreement was floated by observers but disclosed by neither company.

## Takeaway

The competitive axis this week was less about who has the best model than about where a model can legally and economically run — inside a customer's building, on a domestic accelerator, or on a laptop. The next evidence to watch is independent replication: third-party benchmark runs for the Kimi and GLM claims, and whether the Lean formalization target in OpenAI's math repository actually compiles.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
