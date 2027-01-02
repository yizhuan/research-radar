# arXiv Giant Watch - Weekly - 2027-01-02

## Headline

This week's strongest attributed papers focus on agent evaluation and the feedback loops that make it useful: OmniALE and BenchAudit test whether benchmarks capture production-ready work, while Meta-Rubrics and Privileged Critics turn task criteria into rewards and training signal. Other contributions target cheaper real-time computer use, long-term memory, and more statistically efficient LLM evaluation.

## Notable Papers

### 1. Omni Agents' Last Exam

- arXiv: `2612.48994`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Token Hub , Alibaba Group
- Problem: Existing benchmarks do not test whether multimodal agents can independently complete real-world professional audio-visual workflows where sound and vision are jointly essential.
- Method: OmniALE: 88 long-horizon professional audio-visual tasks across 8 domains in a unified GPU environment with professional media software and 24 local specialist models, graded by host-side verifiers (integrity checks, project re-rendering, deterministic metrics, multimodal judging).
- Key result: Across three rounds of 17 frontier model-harness configurations, top-ranked Claude Opus 5.6 averages only 62.34/100; 70.5% of zero scores come from missing deliverables or failed verification gates, with perception and understanding the leading error source.
- Caveat: Results are from the authors' own harness and verifier design; the abstract reports a single top score and error breakdown without per-model detail.
- Why it matters: It reframes agent evaluation around production-ready audio-visual deliverables rather than question answering, and shows that verification gates, not just perception, dominate failures.

### 2. Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation

- arXiv: `2612.49083`
- Organizations: Meta
- Attribution: verified - Meta (United States)
- Problem: In open-ended tasks there is no task-specific evaluator, so the verification-generation gap that powers RL and search in math and coding cannot be assumed.
- Method: A reward-discovery framework in which a rubric generator infers task-specific natural-language criteria and an LLM judge scores candidate trajectories with criterion-level feedback; generator and judge are jointly optimized with RL over branched rollouts so induced scores recover oracle reward orderings.
- Key result: The inferred reward can rank responses or drive lightweight policy optimization at deployment, and outperforms the highest non-oracle adaptation approaches (in-context learning, evolutionary search, rubric-based fine-tuning) in user simulation and unseen-task data curation.
- Caveat: Evaluation is limited to two settings (Human-LM user simulation and data curation for an unseen task); the abstract gives no numeric margins.
- Why it matters: It treats reward construction itself as a learnable deployment-time capability, a prerequisite for RL in domains without verifiable answers.

### 3. A Deep Dive into Privileged Critics for Agentic RL

- arXiv: `2612.46772`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Accio Team , Alibaba Group
- Problem: With only terminal rewards, PPO critics must judge progress across interdependent decisions, yet interaction histories alone may not reveal how tasks are evaluated.
- Method: Privileged PPO adds each task's existing evaluation criteria (grading rubrics, functional tests, verification scripts) to the critic's input while the actor sees only its interaction history, requiring no extra annotations, rollouts, or inference cost.
- Key result: Outperforms Standard PPO by 0.76-3.37 points across five benchmarks and reaches the same training reward targets with 10.4%-18.7% fewer rollouts; the privileged critic ranks same-task trajectories more accurately by final reward.
- Caveat: Gains are measured on Work General, Code, and Terminal-style environments where evaluation criteria already exist; the mechanism analysis is correlational (advantage shifts, gradient projection).
- Why it matters: It shows that evaluation artifacts already present in training environments are a free source of privileged information for long-horizon agent RL.

### 4. SkyCUA: Towards Real-Time Computer-Use Agents

- arXiv: `2612.48821`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Accio Team , Alibaba Group
- Problem: Generating a reasoning trace before every click delays computer-use agents, making real-time interaction impractical.
- Method: A dual-speed framework on a shared frozen backbone: learned thinking slots and structured heads let a fast policy predict clicks in one forward pass; a slow teacher's pre-action hidden state is distilled into the fast action slot; fast-slow collaboration routes difficult steps to the frozen model to act and leave a short plan.
- Key result: Consistently reduces inference time across desktop, web, and mobile web tasks and outperforms native reasoning on most multi-step benchmarks, with reduced response times on reactive tasks and real-time games.
- Caveat: The abstract reports directional improvements without specific latency or accuracy numbers, and the evaluation is on the authors' chosen task suites.
- Why it matters: It offers a concrete recipe for keeping explicit reasoning available while removing it from the critical path of every action.

### 5. LGMem: Lightweight Graph Memory for Long-Term Conversational Agents

- arXiv: `2612.48131`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Taobao & Tmall Group , Alibaba
- Problem: Structured memory for long-term agents must be built cost-effectively while preserving fine-grained evidence, and must reliably retrieve sufficient evidence from growing dialogue histories.
- Method: Lightweight entity and keyword extraction incrementally links original sentences through shared anchors into graph memory without LLM calls; at query time, local graph propagation retrieves candidate evidence across sessions and stateful reflection identifies gaps and refines queries iteratively.
- Key result: With GPT-5.6-Luna, improves LongMemEval-S QA accuracy by 2.5% relative to the strongest baseline while cutting generative token consumption for memory construction and access by 97.95%; on BEAM (100K-1M tokens) reports 8.4%-13.3% relative QA gains and 28.2%-84.5% token reductions.
- Caveat: Headline numbers are tied to a specific backbone (GPT-5.6-Luna) and benchmark set; the abstract does not report absolute accuracy or failure cases.
- Why it matters: It demonstrates that most of the cost of agent memory can be shifted from LLM calls to cheap graph construction and retrieval without losing QA quality.

### 6. Variance Reduction in LLM Evaluation via Unbiased Adaptive Allocation

- arXiv: `2612.43785`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group , China
- Problem: LLM evaluation faces response stochasticity and high repeated-sampling costs, and Neyman-style allocation relies on inaccurate initial variance estimates under tight budgets while unbiased weighting can create uneven within-item weights.
- Method: Multi-Model Neyman Allocation (MMNA), an IRT-based three-stage Neyman allocation method that jointly models items and models to improve variance estimation and uses a dynamic weighting strategy that preserves unbiasedness.
- Key result: Under a tight budget of 8 samples per item, MMNA reduces MSE on average by over 10% versus the strongest baseline and by about 20% versus uniform sampling in both warm-start and cold-start settings.
- Caveat: Reported gains are averaged across multiple models and benchmarks; the abstract does not specify which benchmarks or how sensitive results are to the IRT modeling assumptions.
- Why it matters: It makes fixed-budget model comparisons more statistically efficient, which matters as evaluation cost becomes a practical bottleneck.

### 7. BenchAudit: Auditing Construct Validity and Oracle Reliability in App-Generation Benchmarks

- arXiv: `2612.45996`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), AMAP , Alibaba Group , China ; Xuan Liu , AMAP , Alibaba Group , China
- Problem: Multi-dimensional app-generation benchmarks aggregate scores over success, quality, experience, stability, aesthetics, and backend completeness, but the measurement of each dimension is rarely verified.
- Method: A validity-audit protocol that reconstructs scoring formulas from source, audits construct alignment over the full production corpus, measures judge reliability via controlled re-scoring under byte-exact archived prompts, and recomputes rankings under ten aggregation rules.
- Key result: On 2,120 platform entries from 172 workspaces, the success-rate metric collapses to a generation-and-launch gate on all 2,119 checkable entries, and 98.6% of perfect-score entries still fail at least one business test case.
- Caveat: The supplied abstract is truncated after 'We further find that ...', so later findings and the five-rule calibration protocol are not fully described here.
- Why it matters: It shows that internally consistent agent benchmarks can measure the wrong construct, and offers a reusable protocol for auditing scoring pipelines.

### 8. Prediction Error Is Not Change: What Teaches a World Model to Notice That the World Changed

- arXiv: `2612.48619`
- Organizations: Google
- Attribution: verified - Google (United States), Google , USA
- Problem: World models are read through surprise, but a moved object and a change of daylight, dust, or exposure produce prediction error alike, so error does not distinguish world change from nuisance variation.
- Method: Interaction contrast (IC) adds one term to an action-conditioned patch JEPA, using the robot's own before/after views to push apart patches the robot changed and pull together those it did not, without manual annotations.
- Key result: In held-out simulated houses, IC raises AUC for 'did anything change while I was away?' from 0.54 to 0.77 and beats seven world-model baselines; gains carry to an unseen simulator under darkness and dust (+0.28 AUC over DINOv3), real kitchen videos (+0.17), and training on 3,753 real robot episodes (+0.09).
- Caveat: The abstract also reports that on a balanced test only models combining paired supervision with an action-conditioned world model rise above chance (IC 0.64), so the task remains far from solved.
- Why it matters: It identifies paired before/after supervision, which robots collect for free, as the signal that separates meaningful change from prediction noise.

## Research Themes

- Agentic RL can reuse or learn its own evaluators: Meta-Rubrics learns task-specific rubrics, while Privileged Critics feed existing evaluation criteria into the critic.
- Benchmark validity is a concern across long-horizon multimodal work and app generation: OmniALE checks completed audio-visual deliverables, while BenchAudit finds major construct-validity problems in app-generation scores.
- Measurement efficiency and benchmark reliability meet in MMNA and BenchAudit: one reduces sampling variance under fixed evaluation budgets, the other audits what benchmark scores actually measure.
- Several papers reduce the cost of agent operation or assessment: SkyCUA targets faster computer use, LGMem cuts memory-related token use, and MMNA allocates evaluation samples more efficiently.

## Takeaway

The week's strongest attributed contributions treat evaluation and reward construction as central to agent progress: OmniALE and BenchAudit expose limits in current benchmarks, while Meta-Rubrics and Privileged Critics show how evaluation criteria can become training signal. SkyCUA, LGMem, and MMNA target lower costs for computer use, long-term memory, and model evaluation. The common thread is making agents' feedback loops and measurements more useful while controlling cost.

## Daily-edition continuity

The supplied daily rollup covered these seven papers on 2026-12-27; each appeared once. The rollup contains only that one daily report, so no entry recurred across daily editions in this evidence. None is among this week's top-eight selections; these are continuity notes only, and the weekly ranking is based on the weekly window's own evidence.

- [RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450) — 1 appearance (2026-12-27), best daily rank 1.
- [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332) — 1 appearance (2026-12-27), best daily rank 2.
- [Plan Where You Can Predict: Continuous Visual Semantics for Video Generation](https://arxiv.org/abs/2612.41068) — 1 appearance (2026-12-27), best daily rank 3.
- [Do Soft Prompts Reduce Capability Interference in Multi-Teacher On-Policy Distillation?](https://arxiv.org/abs/2612.40580) — 1 appearance (2026-12-27), best daily rank 4.
- [Why Do So Few Tokens Suffice for On-Policy Distillation? A Gradient-Based Analysis](https://arxiv.org/abs/2612.40441) — 1 appearance (2026-12-27), best daily rank 5.
- [Beyond Consensus: Anchoring Self-Evolving Reasoning in Code Execution](https://arxiv.org/abs/2612.40227) — 1 appearance (2026-12-27), best daily rank 6.
- [Grid Optimization Foundational Models with Multi-Task Pre-Training](https://arxiv.org/abs/2612.39979) — 1 appearance (2026-12-27), best daily rank 7.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
