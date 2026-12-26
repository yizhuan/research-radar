# arXiv Giant Watch - Weekly - 2026-12-26

## Headline

This week's notable verified-organization papers span agentic evaluation, mechanistic safety, and efficient model training, with several results showing that current agents still struggle on complete, multi-step requirements.

## Notable Papers

### 1. WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?

- arXiv: `2612.39766`
- Organizations: Google
- Attribution: verified - Google (United States), University of California , Santa Cruz 14 Google 15
- Problem: Can AI agents rebuild a full-stack website by exploring a reference site through a browser without source-code access?
- Method: WebsiteBench provides 70 expert-built full-stack websites and 46,916 hidden tests covering page responses, visual fidelity, multi-step interactions, and state persistence; agents have 16 hours to explore and build an offline replica.
- Key result: Across eight frontier models, overall test pass rates range from 7.3% to 26.1%; the best model passes 71.2% of individual page-response tests but only 21.8% of interactive-workflow tests, and agents fail to reproduce 89.7% of explored stateful workflows.
- Caveat: The benchmark is limited to 70 websites, and the human-trace experiment covers only 18 websites; the reported model names and scores are as supplied in the abstract.
- Why it matters: It exposes a large gap between discovering how a website behaves and translating that understanding into working code, with diagnostic failure modes for agent evaluation.

### 2. Capabilities of Gemini 4 in Medicine

- arXiv: `2612.38225`
- Organizations: Google
- Attribution: verified - Google (United States), Google Research ,, Google for Health , 4 Google ,
- Problem: Medical AI evaluation lags behind clinical deployment and needs to test real-world workflow performance, safety, and efficiency beyond static text benchmarks.
- Method: The authors evaluate four Gemini 4 models alongside Claude Opus 5.5 and GPT-6 Astra across 12 benchmark suites and 11,359 tasks spanning scanned charts, imaging, telehealth, clinical cases, and live software, plus six partner case studies.
- Key result: Gemini 4 formed the full empirical cost-accuracy frontier and led 10 of 12 benchmarks at peak effort; Neon achieved the highest overall average at 2.6-fold lower estimated API cost than Opus 5.5, and Helium matched Opus 5.5's accuracy at 6.1-fold lower cost.
- Caveat: The abstract reports post-run audits identifying factual and planning gaps and notes that source verification and clinician oversight remain necessary; the evaluation is not a clinical deployment study.
- Why it matters: It moves medical AI evaluation toward multimodal, agentic, and workflow-level tasks and explicitly surfaces safety and verification risks.

### 3. Towards Minimax Optimal Regret Bounds for Stochastic Contextual MDPs

- arXiv: `2612.39355`
- Organizations: Google
- Attribution: verified - Google (United States), Google Research
- Problem: Regret minimization in stochastic contextual MDPs with finite realizable function classes accessed through offline regression oracles has a gap between upper and lower bounds in the horizon H.
- Method: The authors present OVI-CMDP, an optimistic value-iteration algorithm with counterfactual occupancy bonuses, and analyze dynamics error via squared Hellinger distance between trajectory distributions with a trajectory-level confidence bound.
- Key result: They prove a regret bound of O~(H sqrt(T|S||A| log|P|) + sqrt(TH|S||A| log|F|)) and a matching lower bound up to logarithmic factors in the dynamics term, matching as a whole when |F| <= |P|^H; the same tools improve OPO-CMDP from H^4 to H^{3/2}.
- Caveat: The lower bound matches the upper bound only up to logarithmic factors in the dynamics term and as a whole under the stated condition on |F| and |P|; the result is theoretical.
- Why it matters: It narrows a long-standing horizon-factor gap in contextual MDP regret and introduces a trajectory-level confidence tool that may be useful beyond this setting.

### 4. SafeJev: Toward Scalable Monitoring through Question-Conditioned Activation Monitoring

- arXiv: `2612.37326`
- Organizations: Google
- Attribution: verified - Google (United States), Google
- Problem: Safety monitors need to check the same conversation for several behaviors, including ones hard to infer from the reply alone, without expensive repeated passes.
- Method: SafeJev-9B compresses a frozen language model's activations once and scores a batch of trained yes/no questions over the resulting vectors.
- Key result: Across six detection tasks on Llama-3.3-70B, it achieves mean AUROC 0.768 versus 0.692 for a prompted probe, driven by knowledge denial (0.873 versus 0.378); scoring five questions together takes 69.7 ms versus 320.9 ms in separate passes.
- Caveat: Without the knowledge-denial task the means are 0.748 versus 0.755, and SafeJev-9B performs near chance on the related forced-choice task (0.541); the gain is therefore task-dependent.
- Why it matters: It identifies when a shared activation reader helps and quantifies the cost of running several trained safety checks, which matters for scalable monitoring.

### 5. When Geographic Priors Become Bias: Causal Steering in Remote-Sensing VLMs

- arXiv: `2612.36839`
- Organizations: Google
- Attribution: verified - Google (United States), Google Research
- Problem: Geographic context can be a useful prior in remote sensing but becomes problematic when it overrides fixed visual evidence.
- Method: The authors use pixel-identical geographic counterfactuals, activation patching to localize causal representations, and bias-weighted steering directions for inference-time intervention.
- Key result: Geographic cues substantially shift predictions even when imagery is identical, and steering consistently reduces geographic counterfactual gaps on unseen images while preserving task-relevant utility.
- Caveat: The abstract reports results across socioeconomic assessment and disaster-damage estimation but does not provide a single aggregate metric; the claim of being the first such framework is the authors' own.
- Why it matters: It offers a controlled way to audit, causally localize, and mitigate geographic shortcuts in remote-sensing VLMs without retraining.

### 6. Learning a Spatial Memory Codec for Video World Models

- arXiv: `2612.36761`
- Organizations: Google
- Attribution: verified - Google DeepMind (United Kingdom), Google DeepMind
- Problem: Video world models need long-term memory to recover visual information when a place is revisited, but keeping all observations in context is not scalable.
- Method: A learned spatial memory codec compresses each video chunk into compact entries paired with landmark indices recording where and when they were observed; a hierarchical pose-indexed reader selects the most relevant landmarks and entries for each generated view.
- Key result: The codec balances compact storage, efficient retrieval, and consistent generation across challenging revisits including viewpoint changes and full U-turns, and demonstrates retrieval from nearly two hours of observations beyond the training horizon.
- Caveat: The abstract reports qualitative and retrieval demonstrations rather than a single standardized benchmark score, and the long-horizon result is described as beyond the training horizon rather than as a general guarantee.
- Why it matters: It addresses a core scalability bottleneck for long-horizon video world models by learning compact, pose-indexed spatial memory.

### 7. Search-ASR: Training Speech Agents to Search for Entity-Aware Speech Recognition

- arXiv: `2612.38649`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Token Hub , Alibaba Group ,
- Problem: ASR systems struggle with emerging and long-tail entities because of static parametric knowledge and limited coverage of prebuilt hotword retrieval resources.
- Method: Search-ASR trains speech agents to autonomously query web search engines using acoustic cues and utterance context, retrieve candidate names and semantic information, and combine that evidence with audio; it uses a multi-stage post-training framework and a multi-agent data synthesis system.
- Key result: Compared with its initialization model Qwen3-Omni, Search-ASR reduces English word error rate by 53.1% and Chinese character error rate by 25.5% while improving entity recall in both languages, and outperforms all evaluated open-source baselines while remaining competitive with evaluated closed-source systems.
- Caveat: Results are on English and Chinese entity-focused ASR benchmarks; the abstract does not report absolute error rates or the full set of closed-source comparisons.
- Why it matters: It shows that agentic web search can be integrated into speech recognition to handle long-tail entities, a persistent weakness of static ASR models.

### 8. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts

- arXiv: `2612.39741`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Token Hub , Alibaba Group
- Problem: Existing model-merging methods are largely developed for supervised fine-tuning and do not account for the distinctive structure of reinforcement learning with verifiable rewards (RLVR) updates.
- Method: DESA is a spectral merging method that explicitly reallocates expert-level delivered energy while preserving a shared spectral frame, using controlled budget equalization across experts and retention floors for sensitive experts.
- Key result: Across both language and vision-language RLVR expert pools, DESA consistently outperforms strong baselines in average accuracy and recovery.
- Caveat: The abstract reports consistent improvements but does not give specific numerical margins or the full baseline list; results are limited to the evaluated RLVR expert pools.
- Why it matters: It identifies explicit delivered-energy allocation as a key ingredient for merging RL-trained experts, extending model merging beyond supervised fine-tuning assumptions.

## Research Themes

- Workflow-level evaluation: WebsiteBench tests end-to-end interactive reconstruction, while Capabilities of Gemini 4 in Medicine evaluates multimodal clinical workflows beyond static text benchmarks.
- Mechanistic localization and intervention for safety: SafeJev and geographic-bias steering both use activation-level analysis to monitor or mitigate model behavior.
- Efficient training and merging for specialized models: DESA and Search-ASR both target practical post-training pipelines for RL-trained or speech-agent models.
- Long-horizon memory and retrieval: the spatial memory codec and Search-ASR both address retrieving relevant information beyond static parametric knowledge.

## Daily-Edition Continuity

Daily editions during this window had already featured these entries:
- Do Soft Prompts Reduce Capability Interference in Multi-Teacher On-Policy Distillation? (`2612.40580`) — 2026-12-25; best daily rank 1; 1 appearance.
- Imagining: Text-Only Training for Streaming Omni-Modal Interaction (`2612.38500`) — 2026-12-24; best daily rank 1; 1 appearance.
- Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis (`2612.28290`) — 2026-12-20; best daily rank 1; 1 appearance.

None recurred across daily editions: each appeared once. None is among this weekly report’s eight selected papers; the weekly ranking above is based on this window’s evidence.

## Takeaway

This week's verified-organization papers emphasize evaluation and control rather than raw capability claims: agents still fail on complete multi-step tasks, and activation-level monitoring and steering can address specific safety behaviors. At the same time, work on regret bounds, spatial memory, and RLVR expert merging shows continued progress on efficiency and theoretical grounding. The strongest caveats are task dependence in safety monitoring and the limited scope of benchmark and expert-pool evaluations.

## Sources and Method

Candidates were retrieved from the public arXiv API and enriched with OpenAlex affiliation searches and Hugging Face paper listings. Organization attribution is retained only when supported by arXiv affiliation, OpenAlex institution or affiliation evidence, a Hugging Face organization account, or an author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
