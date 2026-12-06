# arXiv AI daily — 4 December 2026: 10 papers on agentic perception, grounded world models, and evaluation

Ten papers from the 4 December announcement batch, led by agentic systems that compose tools and evidence for perception, simulation, and action. The spoken agenda: adaptive agents first, then world models, safety and systems, and finally the evaluation gaps. arXiv has no official trending chart, so this ordering is inferred; citation evidence is limited for this very recent batch.

## Top papers (ranked)

### 1. [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)
- **Abstract:** Seoul World Model 2 (SWM2) uses geospatially grounded agent planning and a video world model to simulate a real city from street-level and aerial viewpoints.
- **Authors:** Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon, et al.
- **arXiv:** `2612.05086v1` (published 2026-12-03T06:39:10Z; categories: `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Supplied signal score 16.084; 97 Hugging Face Papers upvotes, 63 project GitHub stars, and 1 cross-list into the configured AI corpus. [Hugging Face Papers](https://huggingface.co/papers/2612.05086).
- **Claimed contribution:** The authors report 27.3% lower street-level FVD and 65.9% lower aerial camera error than SWM1, and best simulation performance among the video world models and editors they evaluated.
- **Caveat:** The authors say their benchmarks do not establish that simulated outcomes would occur in physical reality; urban dynamics depend on unobserved factors, and city images and records can become outdated.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Agents & reasoning; Multimodal & vision-language; Data & synthetic data

### 2. [Agentic Geometric Perception](https://arxiv.org/abs/2612.06322)
- **Abstract:** Agentic Geometric Perception lets a coding agent choose and execute per-input programs that combine existing vision tools to recover 3D structure and motion.
- **Authors:** Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, et al.
- **arXiv:** `2612.06322v1` (published 2026-12-03T18:59:57Z; categories: `cs.CV`, `cs.AI`)
- **Evidence for ranking:** Supplied signal score 13.320; 77 Hugging Face Papers upvotes and 1 cross-list into the configured AI corpus. [Hugging Face Papers](https://huggingface.co/papers/2612.06322).
- **Claimed contribution:** Across 12 tasks and 16 benchmark settings, the authors report that a minimal coding-agent implementation beats the strongest existing method in 15 settings, with accuracy gains up to 5.8×.
- **Caveat:** The authors use shuffled, fixed-seed subsets for large benchmarks because each agent run is costly; they also note that few independent signals make search less effective on single-view metric depth.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Agents & reasoning; Multimodal & vision-language; Evaluation & benchmarks

### 3. [TensorLean: Formal Verification of Production GPU Kernels](https://arxiv.org/abs/2612.05654)
- **Abstract:** TensorLean formally checks compiled PTX for production GPU kernels against tensor-level specifications, covering concurrency, functional correctness, and floating-point error.
- **Authors:** Wei Qiang, Ganxiang Yang, Yi Rong, Ronghui Gu
- **arXiv:** `2612.05654v1` (published 2026-12-03T13:13:12Z; categories: `cs.PL`, `cs.DC`, `cs.LG`)
- **Evidence for ranking:** Supplied signal score 12.774; 11 Hugging Face Papers upvotes, 239 project GitHub stars, 3 Hacker News points (0 comments), and 2 cross-lists, including `cs.LG`. [Hugging Face Papers](https://huggingface.co/papers/2612.05654); [Hacker News](https://news.ycombinator.com/item?id=50766254).
- **Claimed contribution:** The authors mechanize PTX semantics and soundness in Lean 4; on 2,078 instances from 143 kernels, they report 1,180 verified correct and 66 unique previously unknown bugs among the remaining instances.
- **Caveat:** The authors limit the current system to deterministic single-GPU kernels with uniform group control flow and static barriers; they describe it as sound but incomplete, with conservative round-off bounds and some proofs requiring developer assertions.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Efficient inference & systems; Evaluation & benchmarks

### 4. [From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](https://arxiv.org/abs/2612.05163)
- **Abstract:** EviPilot trains a vision-language model to acquire visual evidence, compose tools, inspect execution feedback, and revise computations for embodied tasks.
- **Authors:** Zhe Hu, Rui Jiang, Ying Chen, Zhifeng Gu, Chunyu Sun, et al.
- **arXiv:** `2612.05163v1` (published 2026-12-03T07:41:55Z; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Supplied signal score 11.817; 39 Hugging Face Papers upvotes and 3 cross-lists spanning the configured AI corpus. [Hugging Face Papers](https://huggingface.co/papers/2612.05163).
- **Claimed contribution:** The authors report gains over the base VLM using the same harness across 12 visual benchmarks, with transfer to VIGIL and EmbodiedBench without simulator rollouts during the main post-training.
- **Caveat:** Visual inputs stay fixed during the main training; transfer is shown on selected benchmarks, and additional VIGIL-specific reinforcement learning is evaluated separately.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Agents & reasoning; Robotics & control; Training & adaptation

### 5. [AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524)
- **Abstract:** AnyFlow 2.0 distills diffusion models by applying trajectory and distribution supervision to the same on-policy student states through distributional trajectory regression.
- **Authors:** Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, et al.
- **arXiv:** `2612.05524v1` (published 2026-12-03T11:44:42Z; categories: `cs.CV`)
- **Evidence for ranking:** Supplied signal score 11.736; 49 Hugging Face Papers upvotes. [Hugging Face Papers](https://huggingface.co/papers/2612.05524).
- **Claimed contribution:** The authors report that the single-stage method outperforms trajectory-only, distribution-only, and prior joint-distillation baselines on evaluated data-free text-to-image, text-to-video, and omnimodal models from 5.6B to 33B parameters.
- **Caveat:** The abstract reports benchmark results on the tested model families and tasks; it does not establish the same quality or deployment-cost tradeoff for all diffusion architectures.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Training & adaptation; Multimodal & vision-language; Efficient inference & systems

### 6. [Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents](https://arxiv.org/abs/2612.06137)
- **Abstract:** PrismGuard protects tool-using agents by tracking task intent and execution state, then scoring structured safety questions to support configurable runtime blocking.
- **Authors:** Tiancheng Zhu, Mingjie Chen, Mingxue Zhang, Tian Gao, Rui Yang, et al.
- **arXiv:** `2612.06137v1` (published 2026-12-03T17:38:23Z; categories: `cs.CR`, `cs.AI`)
- **Evidence for ranking:** Supplied signal score 11.163; 37 Hugging Face Papers upvotes and 1 cross-list into `cs.AI`. [Hugging Face Papers](https://huggingface.co/papers/2612.06137).
- **Claimed contribution:** The authors report up to 91.02% F1 on four offline safety benchmarks; in closed-loop tests the Guard lowers Qwen3.6 attack success from 36.58% to 8.26% on AgentDojo while retaining 89.41% benign utility.
- **Caveat:** Results cover the named offline benchmarks and AgentDojo/AgentDyn deployments; they do not demonstrate coverage for arbitrary tool protocols or threat models.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Safety & alignment; Agents & reasoning; Evaluation & benchmarks

### 7. [WBench-Long: Benchmarking Interactive World Models from Minute to Hour](https://arxiv.org/abs/2612.05396)
- **Abstract:** WBench-Long benchmarks hour-scale interactive world models using 840 first-person navigation sessions across 120 environments, lasting from one minute to one hour.
- **Authors:** Kaining Ying, Hengrui Hu, Siyu Ren, Fengjiao Chen, Xuezhi Cao, Henghui Ding
- **arXiv:** `2612.05396v1` (published 2026-12-03T10:08:36Z; categories: `cs.CV`)
- **Evidence for ranking:** Supplied signal score 11.039; 32 Hugging Face Papers upvotes and 2 project GitHub stars. [Hugging Face Papers](https://huggingface.co/papers/2612.05396).
- **Claimed contribution:** Evaluating 17 open-weight models, the authors find generation-limit, rotation-drift, and revisit-memory failures; even the strongest model's revisit success falls from 82.52% within two minutes to 19.39% after ten minutes.
- **Caveat:** The results are bounded to the benchmark's first-person navigation tasks, its 120 environments, and 17 tested open-weight models.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Evaluation & benchmarks; Agents & reasoning

### 8. [Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?](https://arxiv.org/abs/2612.05675)
- **Abstract:** Dream-Folding-Bench measures whether coding agents predict all-atom protein structures under fixed time budgets, with and without sequence and structure databases.
- **Authors:** Tong Zheng, Yanshuo Chen, Xidong Wu, Zheng Zhang, Ruoqiao Wei, et al.
- **arXiv:** `2612.05675v1` (published 2026-12-03T13:26:12Z; categories: `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Supplied signal score 10.947; 24 Hugging Face Papers upvotes, 7 project GitHub stars, and 1 cross-list. [Hugging Face Papers](https://huggingface.co/papers/2612.05675).
- **Claimed contribution:** Across 12 coding agents on CASP16 targets, the authors report mean GDT_TS of 56.9 for the best agent in the open-book setting and 24.1 closed-book; scores fall below half of AlphaFold 3 on targets with no close template match.
- **Caveat:** The comparison is limited to selected CASP16 targets, 12 agents, fixed time budgets, and the specified database/no-database settings without auxiliary neural networks.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 9. [Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310)
- **Abstract:** DnA exploits greater redundancy in source-video features than target features to allocate caching and temporal token reduction separately for faster video editing.
- **Authors:** Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor
- **arXiv:** `2612.06310v1` (published 2026-12-03T18:59:11Z; categories: `cs.CV`)
- **Evidence for ranking:** Supplied signal score 10.666; 34 Hugging Face Papers upvotes and 5 comments on its Hugging Face Papers entry. [Hugging Face Papers](https://huggingface.co/papers/2612.06310).
- **Claimed contribution:** The authors report that this training-free framework improves quality-compute tradeoffs across their tested editors, tasks, and acceleration methods, preserving fidelity at up to 10× fewer FLOPs.
- **Caveat:** The up-to-10× result is reported for the evaluated combinations; the abstract does not claim that this acceleration applies to arbitrary video editing pipelines.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Efficient inference & systems; Multimodal & vision-language

### 10. [Compatible Multimodal Continual Learning Across Model Upgrades](https://arxiv.org/abs/2612.05233)
- **Abstract:** CoBe records task-level bequests of retrieved images, generated questions, and model answers so multimodal systems can transfer learned skills to upgraded base models without original task data.
- **Authors:** Marco Garosi, Niccolò Biondi, Tatiana Tommasi, Massimiliano Mancini, Elisa Ricci
- **arXiv:** `2612.05233v1` (published 2026-12-03T08:28:07Z; categories: `cs.CV`)
- **Evidence for ranking:** Supplied signal score 10.219; 18 Hugging Face Papers upvotes and 15 project GitHub stars. [Hugging Face Papers](https://huggingface.co/papers/2612.05233).
- **Claimed contribution:** Across 72 configurations (3 benchmarks, 8 model upgrades, 3 continual-learning methods), the authors report 38 compatible replacements versus at most 10 for baselines.
- **Caveat:** The evidence covers those three benchmarks and eight upgrade configurations; it does not establish the same outcome across all multimodal model migrations.
- **Announcement type:** new submission, announcement-batch date 2026-12-04
- **Themes:** Training & adaptation; Multimodal & vision-language

## Trending Research Themes

- **Agents are being used to change the inference procedure, not just generate an answer.** Agentic Geometric Perception searches over per-sample programs; EviPilot acquires visual evidence and revises actions after feedback; PrismGuard tracks state and applies configurable safety questions. This shared pattern is adaptive tool use, not evidence that general-purpose agents are solved.
- **World models are being evaluated for grounding and persistence.** SWM2 grounds city simulation in geospatial records and camera routes, while WBench-Long stresses revisit memory and rotation control over hour-long sessions. The methodological shift is toward testing consistency over time, not merely visual plausibility in short clips.
- **Reliability spans model behavior and implementation.** TensorLean applies formal reasoning to GPU kernel correctness; PrismGuard tests multi-step agent safety. Both target failures that can undermine a successful-looking model run, but with distinct methods and evaluation boundaries.
- **Diffusion work couples quality objectives with computational efficiency.** AnyFlow 2.0 aligns trajectory and distribution supervision; DnA allocates computation asymmetrically across source and target video tokens. These are complementary techniques, not one demonstrated general solution to generation cost.
- **Category concentration:** 6 of the 10 selected papers have primary category `cs.CV`. This describes the score-ranked shortlist, not the full arXiv AI corpus.

## Open Problems and Research Directions

- **Reported open problem:** SWM2's metrics do not establish physical validity, and retrieved urban records may be outdated. **Research direction (synthesis):** test generated scenarios against observed historical events or validated simulators, and measure sensitivity to source-data age. ([SWM2](https://arxiv.org/abs/2612.05086))
- **Reported open problem:** Agentic geometric search depends on error-identifying evidence and is costly enough that large benchmarks use subsets. **Research direction (synthesis):** evaluate calibrated uncertainty and adaptive compute on held-out, harder geometric tasks while reporting success, wall-clock time, and inference cost. ([Agentic Geometric Perception](https://arxiv.org/abs/2612.06322))
- **Reported open problem:** TensorLean excludes multi-GPU and randomized kernels, some divergent control flow, and runtime-dependent barrier indices; its soundness is not completeness. **Research direction (authors' future work):** generate tensor layout specifications from compiler metadata and extend verification to host-side preconditions; separately test broader kernel classes. ([TensorLean](https://arxiv.org/abs/2612.05654))
- **Reported open problem:** WBench-Long finds revisit success degrades sharply with delay, while EviPilot holds visual inputs fixed during its main training. **Research direction (synthesis):** test recovery and evidence use under changing observations, long pauses, and environment shifts, using repeatable closed-loop protocols. ([WBench-Long](https://arxiv.org/abs/2612.05396); [EviPilot](https://arxiv.org/abs/2612.05163))
- **Reported open problem:** Dream-Folding-Bench shows a substantial gap between database-assisted and closed-book folding, particularly without close structural templates. **Research direction (synthesis):** evaluate leakage-resistant held-out targets stratified by template availability and compare methods at equal time and compute budgets. ([Dream-Folding-Bench](https://arxiv.org/abs/2612.05675))
- **Reported open problem:** PrismGuard's evidence comes from four offline benchmarks and two named closed-loop environments; DnA's acceleration is measured on tested video editors and tasks. **Research direction (synthesis):** extend tests to unseen tool protocols and editing architectures, reporting false negatives, utility, and quality at matched compute. ([PrismGuard](https://arxiv.org/abs/2612.06137); [DnA](https://arxiv.org/abs/2612.06310))

## Takeaway

The strongest attention signals cluster around agents that dynamically gather evidence, alongside grounded and long-horizon world models. The practical question is whether their benchmark gains survive physical validation, unseen tasks, and realistic operating costs; this batch provides promising demonstrations but not settled answers.

## Method and sources

- **Window:** Latest available daily announcement batch: 2026-12-02 19:00:00 UTC through 2026-12-03 19:00:00 UTC; announced 2026-12-04 01:00:00 UTC. It is a prior announcement batch relative to the 2026-12-06 report snapshot. Signal-file snapshot: 2026-12-06T03:05:02Z.
- **Categories queried:** `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`. The supplied collector reports 744 arXiv candidates and 39 with external attention; arXiv, Hugging Face, Hacker News, and arXiv lookup were available.
- **Inference method:** Started with the supplied daily signal file and ranked the selected candidates by its deterministic composite score, corroborated with observed attention values such as Hugging Face upvotes, GitHub stars, Hacker News points/comments, and AI-corpus cross-lists. These are attention signals, not quality measures. No zero score is interpreted as lack of importance. Semantic Scholar citation and influential-citation signals were unavailable, so no citation-based ranking claims are made.
- **Verification:** All ten canonical arXiv abstract pages were opened and checked for title, authors, version, publication date, categories, and abstract. A batched arXiv API query corroborated full abstract metadata; the full arXiv HTML for the top three was inspected for method, evaluation, and limitations. All selected entries are new submissions in the 2026-12-04 batch. The configured `web_extract` wrapper was unavailable (search-only backend), so primary pages were verified directly in the browser.
- **Sources:** The primary arXiv abstract links appear with each paper. Attention links are in the corresponding evidence fields. Candidate and signal data: `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-04.signals.json`. Semantic Scholar was unavailable in the supplied signals capture; citation evidence is therefore missing, not evidence of zero citations.
