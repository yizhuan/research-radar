# Giant Watch Summary - Daily - 2026-12-06

## Headline

Google DeepMind is blocking suspicious accounts, including enterprise ones, as Chinese developers shift distillation attempts toward Gemini 4 Carbon and Neon after Anthropic and OpenAI tightened protections. The episode's throughline is frontier labs turning model access into a defended perimeter rather than an open tap.

## Top Developments

### 1. Google DeepMind blocks suspicious accounts as distillation attempts shift to Gemini 4 (Google, Anthropic, OpenAI, DeepSeek)
According to The Information, as relayed by The Decoder, Chinese AI developers are increasingly trying to copy Gemini 4 Carbon and Gemini 4 Neon through distillation after Anthropic and OpenAI cracked down on attempts targeting Claude and GPT-6 Astra. Google DeepMind reportedly spotted unusual access patterns, is blocking suspicious accounts including enterprise ones, and is preparing additional safeguards; a Google spokesperson said it monitors for distillation and will block even enterprise accounts. Chinese AI company employees told The Information their Gemini distillation efforts have yielded little so far. The same reporting says Anthropic cut extraction of internal reasoning tokens from Claude by 90 to 99 percent and banned tens of thousands of accounts, and that OpenAI's protections in GPT-6.2 Astra and GPT-6.2 Sol reduced protected-reasoning extraction from 54 percent to 0.2 percent in internal automated tests.
Why it matters: Marks the clearest in-window signal that anti-distillation enforcement is becoming a cross-lab operational practice, with Google now the pressure point after Anthropic and OpenAI closed their gaps.
Refs: https://dayaai.com/news/story/5237, https://hiw3c.com/article/6e047d4ebb477ab1e0b0b41c62182d8e, https://hot.atechcom.net/items/arjwks6b9l3j5cmnm123a6oge, https://www.ai345.info/ai-news/ai-news-local-d739b9e2-93fb-3a29-ab32-1d9ade790813

### 2. DeepMind posts AI-generated Lean formalizations of roughly 28,000 papers without announcement (Google)
Google DeepMind published Formal Papers, GitHub repositories holding Lean 4 formalizations of research papers that its README says were generated autonomously by AI, plus a shared library called PaperLib. The repositories appeared between December 2 and 4, with imports still landing December 5, and DeepMind published no blog post. i10X News counted 27,939 papers, of which 27,286 name Gemini 4 as the model; every entry is marked agent-reviewed and lists author endorsement as not-contacted. DeepMind warns that definitions and theorem statements can diverge from the papers and that discrepancy notes should not be read as claims of errors in the source papers. i10X also found 1,109 papers with a Refuted Key Results section.
Why it matters: A large-scale, unannounced release that tests how far autonomous formalization can go and how loosely the phrase machine-checked will be applied, since only the AI's translation is kernel-checked, not its fidelity to the paper.
Refs: https://timesof.ai/2026/12/deepmind-posts-ai-written-lean-versions-of-28000-papers-warns-to-expect-mistakes

### 3. GLM-5.4 scores 42 on Artificial Analysis Intelligence Index with video input (GLM)
Zhipu's GLM-5.4, a 750-billion-parameter looped Transformer with image and video input, scored 42 on the Artificial Analysis Intelligence Index, up from 32 for its predecessor, according to benchmarks published December 3-4. Its hallucination rate fell from 39 percent to 12 percent, though the report attributes part of that to a lower answer rate, which dropped from 60 percent to 36 percent. Zhipu lists API pricing at $1.40 per million input tokens and $4.40 per million output tokens; model weights remain closed. A separate TechPilot guide says GLM-5.4 was announced November 23 and is live in the GLM Coding Plan from $18 a month, with the pay-as-you-go API and open weights still pending.
Why it matters: Adds a third-party benchmark data point for a Chinese flagship and highlights an accuracy-versus-coverage tradeoff that complicates headline hallucination improvements.
Refs: https://www.gate.com/zh-tw/news/detail/glm-54-scores-42-on-aa-intelligence-index-with-video-input-26101578, https://techpilot.ai/glm-5-4/

### 4. Kimi K3.1 Pro positioned against SubQ Savant on context window, price and open weights (Kimi)
Coverage compares Moonshot's Kimi K3.1 Pro, released in late October 2026 with open weights on Hugging Face, a 1,048,576-token context window and text, image and video input, against Subquadratic's SubQ Savant, released December 2 with a 4,194,304-token window and API-only access. Kimi is listed at $2.00 per million input tokens and $10.00 per million output tokens versus $0.10 and $0.50 for Savant, a 20x gap within Kimi's window. Kimi's OrcaRouter-listed Intelligence Index score is 55.1; it scores 94.2 percent on GPQA Diamond, 78.2 percent on FrontierMath and 65.5 percent on APEX-Agents, while scoring 38.1 on Terminal-Bench-Science 0.1 against GPT-6 Astra's 68.1 and Claude Opus 5.5's 63. A separate SPOTech account says K3.1 Pro is a post-trained K3 with 2.8 trillion total and 104 billion activated parameters, scoring 65.7 percent on Terminal-Bench 4.0.
Why it matters: Frames the open-weights-versus-cheap-API tradeoff as a concrete procurement decision, and shows Kimi leading on some published benchmarks while trailing on agentic terminal tasks.
Refs: https://www.gatewebsite.com/zh-tw/news/detail/kimi-k31-pro-vs-subq-savant-1m-vs-4m-token-windows-26100769, https://www.gate.com/zh/news/detail/kimi-k31-pro-vs-subq-savant-1m-vs-4m-token-windows-26100769, https://www.spotech.online/en/news-cmvqd2wkf0006nlrw7zvnsdos-en/

### 5. DeepSeek introduces three-tier risk framework that could restrict public weight downloads (DeepSeek)
DeepSeek published a three-tier risk assessment framework on December 3 that could limit public access to its most advanced model weights. L1 models remain eligible for release, L2 models carry additional conditions, and L3 models may have public weight distribution suspended if capabilities reach or exceed leading systems in critical risk areas. The four risk categories cover cyberattacks, chemical and biological threats, harmful manipulation of people, and loss of human control. Existing open models remain available, and the company said it is not abandoning open-source development. A separate weekly roundup describes the same policy as a systemic risk management document with an AI ethics committee that must approve open-weight releases for models at L2 or above.
Why it matters: Signals that a leading Chinese open-weights developer is building a gate between capability and distribution, a notable shift for the open-release posture the company is known for.
Refs: https://techgig.com/news/ai/aws-introduces-greenlight-monitoring-tool-and-ergo-open-model-for-ai-agents/136491598?utm_source=category_news&utm_medium=news_dashboard, https://www.sohu.com/a/1110958218_114986?scm=10001.7746_13-119000.0.0-0-0-0-0.0&spm=smpc.channel_354.block3_32_P7Ovbu_1_fd.35.1796517920260NOlb2Nt_7746

### 6. OpenAI markets ChatGPT Edu with GPT-5 and data-privacy commitments (OpenAI)
OpenAI's ChatGPT Edu page, dated December 5, pitches institution-wide AI adoption for universities, describing higher message limits than free ChatGPT and calling GPT-5 its smartest, fastest and most useful flagship model. The page states that data and conversations are not used to train OpenAI models, and lists SAML SSO, domain verification, custom data retention, SOC 2 Type 2 and ISO 27001/27017/27018/27701 certifications, AES-256 encryption at rest and TLS 1.2+ in transit, plus admin controls including SCIM, group permissions and analytics dashboards.
Why it matters: A product and compliance positioning move aimed at education buyers, emphasizing data-handling guarantees rather than new model capability.
Refs: https://chatgpt.com/zh-Hant/business/education/?openaicom-did=8a9dc2d8-f8dd-43b5-ae2c-14060a1bc8f5&openaicom_referred=true

## Cross-Org Themes

- Frontier labs are converting model access into an enforced perimeter, via anti-distillation blocking and tiered release gating
- Chinese labs are competing on published benchmark scores and price-per-token positioning rather than only capability claims
- Open-weight releases increasingly arrive with conditions, delays or pending safety assessments rather than immediate downloads

## Rumors and Unverified Claims

A Sina Tech report claims OpenAI's developer account reposted and then deleted a video said to be generated by an unreleased GPT-6.3 Astra, and that the model is in quiet A/B testing in ChatGPT and Codex; OpenAI has not confirmed the model. A Grok Bot digest account claims Grok Build launched a Post-Quantum Upgrade Project with $1,000 in credits, that Grok for Builders offers free Grok Ultra subscriptions, and that Elon Musk publicly sought to rent Nvidia GB300 capacity for SpaceX; these are single-account claims without corroboration.

## Takeaway

The most consequential thread is enforcement: how effectively labs can keep their reasoning and outputs from being harvested will shape how fast rivals close the gap. Watch for Google to detail its additional safeguards and for any lab to publish distillation-blocking results it is willing to stand behind.

## Sources and Method

Web signal gathered via a bounded DeepSeek Search and Fetch query set (not the paid X API); DeepSeek was used only to synthesize the supplied search results and page content, not to recall live events from memory.
