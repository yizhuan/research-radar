# arXiv Giant Watch - Weekly - 2026-12-12

## Headline

This week's notable work pairs large-scale evaluation with deployment evidence: benchmarks probe multimodal video retrieval, physical consequence prediction, and abstention, while systems papers report production-scale LLM scheduling and database governance.

## Notable Papers

### 1. ShadowSched: Optimizing LLM Scheduling Continually with In-Production Shadow Simulation

- arXiv: `2612.14428`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group
- Problem: Per-cluster LLM request scheduling policies must be customized and validated continuously at production scale, but manual development is slow and small testbeds do not reproduce online performance.
- Method: ShadowSched autotunes per-cluster policies on full-scale CPU-based simulated clusters, searching offline on recorded traces and validating top-K candidates via in-production shadow simulation that replicates gateway requests.
- Key result: Reported deployed for one month across multiple thousand-GPU clusters serving models up to 2.4T parameters; shadow simulation matched online mean latency within 8%, and policies showed 13% and 27% lower mean and P90 latency than human-tuned ones.
- Caveat: Results are from the authors' own deployment at Alibaba Bailian; no independent replication is reported in the supplied metadata.
- Why it matters: It offers a concrete pattern for closing the loop between offline policy search and live serving, where simulation fidelity is checked against production traffic.

### 2. On the science of autonomous research and discovery I

- arXiv: `2612.15488`
- Organizations: Meta
- Attribution: verified - Meta (United States)
- Problem: Multiagent autonomous research systems (MARS) lack a framework that decomposes performance into measurable quantities such as continual learning, idea diversity, and multiagent speedup.
- Method: The authors build a framework spanning synthetic physics-style theoretical models and realistic frontier-LLM hill-climbing of code optimization tasks, with diversity metrics and scaling analysis of agent count.
- Key result: Continual learning rises then saturates and switches to extremal-value behavior driven by novel ideas; compute efficiency and acceleration scale as power laws with agent count, and in the synthetic model a tuned single agent is almost always more compute efficient than a multiagent team.
- Caveat: This is the first installment of a series; the single-agent efficiency finding is stated for the synthetic model, and the abstract does not quantify realistic-task gains.
- Why it matters: It reframes agentic research evaluation around measurable components rather than headline task success, and cautions that more agents are not automatically more efficient.

### 3. EpisodicBench: Do Multimodal Embedding Models Really Understand Videos?

- arXiv: `2612.14662`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Cloud Computing
- Problem: Video retrieval benchmarks test literal description matching, but people retrieve videos from abstractive episodic memories, raising whether multimodal embedding models truly understand video semantics.
- Method: EpisodicBench evaluates MLLM-based embedding models under partially relevant video retrieval, pairing untrimmed multi-domain videos with episodic queries derived from temporally grounded dense captions.
- Key result: None of the evaluated state-of-the-art multimodal embedding models achieves R@1 above 50% on episodic queries; analyses examine audio modality and query/video properties.
- Caveat: The abstract reports only the R@1 ceiling and qualitative analyses; per-model numbers and benchmark size are not given in the supplied metadata.
- Why it matters: It identifies a gap between description matching and human-like episodic retrieval, and supplies a benchmark aimed at the latter.

### 4. Acting Without Knowing: Multimodal Models Do Not Yet Understand the Consequences of Their Actions

- arXiv: `2612.10187`
- Organizations: Google
- Attribution: verified - Google DeepMind (United Kingdom), Google DeepMind
- Problem: Evaluations of large multimodal models conflate behavioral task success with physical understanding, and planning, prediction, and transfer are typically tested in isolation.
- Method: A joint evaluation protocol uses virtual physics-based puzzles where models place a tool to alter scene dynamics and iteratively revise placements from visual feedback, testing the same models on planning, prediction, and transfer.
- Key result: Models can sometimes solve physical goals interactively, but their successful actions are often accompanied by inaccurate predictions of consequences, and predictive transfer to new actions is partial and inconsistent compared with humans.
- Caveat: The abstract reports qualitative patterns rather than numeric scores, and the correspondence between acting and knowing is described as uneven and model-dependent.
- Why it matters: It argues benchmarks should jointly measure planning, prediction, and transfer rather than task success alone.

### 5. EgoIDK: Benchmarking Abstention under Missing Visual Evidence in Egocentric Videos

- arXiv: `2612.11598`
- Organizations: Google
- Attribution: verified - Google (United States), Google
- Problem: Egocentric video question answering often involves naturally unanswerable questions, yet existing benchmarks construct unanswerability synthetically and overestimate abstention ability.
- Method: EgoIDK uses #unsure tags from Ego4D narrators to build 490 videos with human-verified questions balanced between answerable and unanswerable cases, annotated with reasons for unanswerability, and evaluates 18 multimodal models.
- Key result: The best open model abstains on fewer than half of unanswerable questions, and even the strongest proprietary model answers nearly one in four; models easily reject false premises, and neither scale, reasoning, nor larger input budget closes the gap.
- Caveat: The benchmark is built from Ego4D narrator tags, so coverage is tied to that source; the abstract gives no per-model table.
- Why it matters: It surfaces a safety-relevant failure mode—guessing instead of abstaining—that false-premise benchmarks miss.

### 6. LePallas: Lean-Assisted Formal Verification of TPU Pallas Kernels

- arXiv: `2612.14168`
- Organizations: Google
- Attribution: verified - Google (United States), Equal contributions , 1 Google , Mountain View , CA , USA
- Problem: Custom TPU Pallas kernels are widely deployed but vulnerable to subtle defects in block tiling, output-block revisits, asynchronous DMA synchronization, and divergence from JAX references.
- Method: LePallas is a Lean 4 framework that parses Mosaic MLIR into an AST and proves execution safety against a TPU execution model, and proves functional/numerical equivalence to JAX references via two independent translators.
- Key result: For execution safety across 202 supported kernels, 138 are certified and 26 of the 64 uncertified are confirmed violations; for JAX equivalence across 240 kernels, 155 are certified and 39 of the 85 uncertified are confirmed violations.
- Caveat: Counts are for open-source kernels supported by the framework; the abstract does not state coverage of proprietary kernels or false-positive rates.
- Why it matters: It brings formal verification to performance-critical accelerator kernels, where subtle bugs can silently corrupt large-scale ML workloads.

### 7. Reference-Free Skill-Based Self-Evolution for Professional Work

- arXiv: `2612.13587`
- Organizations: Google
- Attribution: verified - Google (United States), Google DeepMind (United Kingdom), Google Cloud AI Research, Google DeepMind
- Problem: Skill-based agent self-evolution relies on external verifiers to label successful and failed trajectories, an assumption that breaks for professional tasks where success is qualitative and implicit.
- Method: SkillOpt-GDP is a fully reference-free pipeline using LLMs to critique trajectories, generate skills, and validate proposed updates without ground-truth verifiers or rubrics; GDPJudgeBench diagnoses critique and validation quality.
- Key result: On GDPval, weighted rubric scores improve by up to 5.0 absolute points, with learned skills transferring to unseen JobBench tasks for gains up to 4.3 points; analysis identifies LLM self-verification as the key bottleneck.
- Caveat: Gains are reported on GDPval and JobBench only; the abstract does not report variance across seeds or independent human evaluation.
- Why it matters: It tests whether agents can improve without verifiers, and locates self-verification quality as the limiting factor for scalable self-evolution.

### 8. Alibaba Cloud DMS: An Agent-Native Gateway for Database Access Governance

- arXiv: `2612.10717`
- Organizations: Qwen
- Attribution: verified - Alibaba Cloud Computing The Hong Kong University of Science and Technology
- Problem: AI agents querying and modifying enterprise databases need governance across context retrieval, SQL verification, and execution, but existing tools rarely guide the agent's next step or recheck policies after approval.
- Method: An extension to Alibaba Cloud DMS governs four stages—agent authentication, safe generation, SQL verification cycle, and safe execution—returning Allow/Ask/Approve/Deny actions with structured Governance Signals and rechecking after confirmation.
- Key result: Governs more than 12,000 registered agents within Alibaba Group; across 3,000 production records and 3,000 controlled test statements it classifies immediate execution eligibility with 99.62% accuracy versus 95.28% for ProxySQL, and read-only throughput reaches 92.87% of direct MySQL at 128 threads.
- Caveat: Results come from Alibaba's own production and controlled test sets; the comparison baseline is ProxySQL only.
- Why it matters: It treats agent database access as a governance problem with structured feedback, a pattern likely to recur as agents gain write access to enterprise systems.

## Research Themes

- Benchmarks exposing gaps between task success and genuine understanding, including episodic video retrieval, physical consequence prediction, and abstention under missing evidence
- Agent self-improvement and skill evolution, with attention to verification quality and regression control
- Production-scale systems for governing and scheduling LLM workloads, from request scheduling to database access

## Takeaway

The strongest entries this week combine rigorous evaluation with deployment evidence: benchmarks show multimodal models still fail at episodic retrieval, consequence prediction, and abstention, while systems papers report live results for scheduling and database governance. Attribution is verified via OpenAlex affiliation matches for all selected papers, but several results are self-reported by the deploying organizations and lack independent replication.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
