# arXiv Giant Watch - Daily - 2026-12-13

## Headline

Today's notable arXiv papers cluster around auditable, evidence-grounded multimodal reasoning and efficient agentic/robotic deployment, with several industrial-scale systems from Alibaba, Meta, and Google. The strongest signals are explicit evidence bottlenecks, capability-aware tool use, and lightweight multi-view integration for vision-language-action models.

## Notable Papers

### 1. SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering

- arXiv: `2612.17180`
- Organizations: Qwen
- Attribution: verified - Alibaba-NTU Global e-Sustainability CorpLab (ANGEL) , Nanyang Technological University , Singapore
- Problem: Surgical video QA methods map video-question pairs directly to answers through a single black-box pass, hiding evidence selection, auditing, and reasoning.
- Method: SEAL decomposes video-to-answer into three auditable stages: structured semantic evidence and task-specialized feature groups, a question-aware evidence auditing module producing an inspectable structure cue, and VLM answer generation guided by the clip and audited cue.
- Key result: On CataractVQA and PSI-AVA, SEAL outperforms the strongest fine-tuned baselines by up to 7.74 percentage points in Overall Accuracy and 11.48 percentage points in Overall F1, and remains effective across answer models and input modalities.
- Caveat: Results are reported on two surgical datasets; generalization beyond these benchmarks and question taxonomies is not established in the abstract.
- Why it matters: It makes evidence selection explicit and auditable before answer generation, a template for trustworthy multimodal clinical QA.

### 2. CARTER: Capability-Aware Reinforcement for Tool-Efficient visual Reasoning

- arXiv: `2612.16930`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Qwen Business Unit of Alibaba
- Problem: Agentic visual reasoning with external tools suffers from unnecessary tool invocation and redundant low-yield tool interactions that inflate cost.
- Method: CARTER is a reinforcement learning framework using a lightweight internal probe on pre-generation hidden states to guide direct reasoning, a correctness-conditioned adherence advantage, and a relative efficiency advantage favoring lower-cost correct trajectories.
- Key result: Across 12 benchmarks, CARTER improves average task accuracy by 2.21–2.31 percentage points and reduces average tool calls per query by 76.38%–90.89% versus baselines.
- Caveat: Efficiency gains are measured against the paper's chosen baselines; the abstract does not detail failure cases or benchmark-specific variance.
- Why it matters: It targets the cost side of tool-augmented multimodal agents, showing accuracy can improve while tool usage drops sharply.

### 3. RRL-HOI: Reflective Reinforcement Learning for Open-Vocabulary HOI Detection

- arXiv: `2612.16593`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group
- Problem: Applying MLLMs directly to open-vocabulary HOI detection is destabilized by language-prior hallucinations and coupled localization-semantic errors.
- Method: RRL-HOI trains MLLMs with a verify-and-revise self-correction policy using structured edits over localization, human-object pairing, and interaction semantics, optimized with GRPO under a composite reward.
- Key result: Experiments on two standard open-vocabulary HOI detection benchmarks demonstrate effectiveness; code is publicly available.
- Caveat: The abstract reports effectiveness qualitatively without numeric margins, and evaluation is limited to two benchmarks.
- Why it matters: It reframes open-vocabulary interaction detection as an explicit reflective decision process rather than single-step generation.

### 4. Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning

- arXiv: `2612.16144`
- Organizations: Google
- Attribution: verified - Google (United States), Google
- Problem: Film editing breaks continuous camera motion, visual overlap, and scene coverage, making conventional 3D reconstruction difficult.
- Method: Film2World couples semantic world modeling by a VLM with geometric reconstruction, using object-based and setting-based paths to align shots, constrain camera orientation, and fill gaps via incremental video inpainting.
- Key result: Evaluation against film observations and real filming locations demonstrates coherent recovery of geometry and spatial relationships.
- Caveat: The abstract reports qualitative coherence without quantitative metrics or baseline comparisons.
- Why it matters: It shows semantic and geometric reasoning can jointly reconstruct spaces from deliberately discontinuous edited footage.

### 5. Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models

- arXiv: `2612.15996`
- Organizations: Meta
- Attribution: verified - Meta (United States)
- Problem: Conventional multi-view processing in VLA models increases visual encoding costs and floods the VLM with visual tokens.
- Method: EE-VLA assigns lightweight visual experts to additional cameras, each extracting one compact token that conditions action generation while bypassing the large VLM; experts can run in parallel or near cameras.
- Key result: On RoboCasa-GR1-Tabletop-Tasks, five-camera EE-VLA reaches 66.3% success with GR00T N1.7 versus 66.1% conventional and 51.2% single-camera; with π0.5 it reaches 59.2% versus 45.2%. Scaling one to five cameras raises inference FLOPs by only 25.0% versus 214.5% conventionally.
- Caveat: Results span three manipulation benchmarks with two host models; broader robot embodiments and real-world deployment are not established in the abstract.
- Why it matters: It offers a scalable way to exploit multi-view perception in robotics without the usual compute blowup.

### 6. Surrogate Choice Shapes Black-Box Optimization Benchmarking Conclusions: An Industrial Case Study

- arXiv: `2612.15966`
- Organizations: Meta
- Attribution: verified - Meta (United States), Meta Platforms, Inc. ,
- Problem: Surrogate-based benchmarking of black-box optimization is only useful if conclusions transfer to the replaced objective.
- Method: Using 585 industrial Ads-ranking tuning datasets, the authors fit nine surrogate models and compare Bayesian Optimization against Random Search on induced objectives, using the documented BO advantage under direct evaluation as a diagnostic anchor.
- Key result: Predictive and ranking fidelity are dissociable: tree-based surrogates generalize best under cross-validation but recover the anchor ordering less reliably than linear surrogates; with fewer than 30 samples no surrogate class recovers the anchor consistently.
- Caveat: Findings come from one industrial Ads-ranking domain; transfer to other BBO settings is not demonstrated.
- Why it matters: It warns that cross-validated surrogate accuracy alone cannot certify a benchmark, a methodological caution for applied optimization research.

### 7. From Stable Semantics to Fine-grained Signals: Hierarchical Semantic Residual Learning for Scalable, Robust and Predictable Recommendation

- arXiv: `2612.15929`
- Organizations: Meta
- Attribution: verified - Meta (United States)
- Problem: Industrial multi-stage recommendation faces compounding scalability, sparsity, and predictability challenges as candidate corpora expand.
- Method: Hierarchical Semantic Residual Learning allocates model capacity across coarse-to-fine semantic tiers: coarse tiers produce stable baseline predictions on shared semantic units, while finer tiers apply regularized lightweight residual refinements.
- Key result: HSRL was tested in Meta's recommender system at retrieval and ranking stages, showing gains across offline and online A/B experiments plus improved scalability, stability, and predictability under incremental updates.
- Caveat: Evaluation is confined to Meta's ads stack; the abstract gives no numeric effect sizes.
- Why it matters: It proposes a general capacity-allocation pattern for large-scale retrieval and ranking under growth and sparsity.

### 8. Auditing Evidence Use in LLM Judges: An Evidence-Contract Pilot

- arXiv: `2612.15729`
- Organizations: Google
- Attribution: verified - Google (United States), Google LLC Mountain View , USA
- Problem: Dialogue judges can identify a factual error yet miss what the user reported about the answer, and their evidence use is poorly audited.
- Method: A pilot testing whether judges follow explicit rules for four observable outcomes in scripted dialogues about Earth's seasons and IPv6 address length, manipulating fact cards and abstention warnings.
- Key result: On the evaluation wording of a 2,304-response pilot, GPT-4.1 mini judged factual correctness accurately in 1,126 of 1,152 responses but the outcome in only 496; unnecessary abstentions accounted for 554 of its 656 outcome errors.
- Caveat: This is a small scripted pilot with specific models and topics; the abstract does not claim broad generalization.
- Why it matters: It exposes a gap between factual correctness and outcome judgment in LLM judges, motivating explicit evidence contracts.

## Research Themes

- Explicit evidence auditing and grounding before generation (SEAL, Auditing Evidence Use in LLM Judges)
- Efficient tool and compute use in multimodal agents (CARTER, Edge-Expert VLA)
- Reinforcement learning for structured visual reasoning and self-correction (CARTER, RRL-HOI)
- Industrial-scale deployment and benchmarking caution (HSRL, Surrogate Choice Shapes BBO Benchmarking)

## Takeaway

Today's set emphasizes making multimodal systems more inspectable and more economical: evidence bottlenecks, capability-aware tool use, and lightweight multi-view experts. Industrial labs contribute most of the deployment-oriented work, while the methodological caution on surrogate benchmarking is a useful counterweight to headline gains.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
