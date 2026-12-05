# arXiv AI daily — 4 December 2026: 10 papers on agentic perception, grounded world models, and evaluation

The selected ten papers are dominated by agentic systems that use tools or evidence to act, simulate, or evaluate; the agenda here moves from embodied and geometric agents through world models, safety, and systems verification. This is an inferred ranking: arXiv publishes no official trending chart, and very recent papers have limited citation evidence.

## Top papers (ranked)

### 1. [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)
- **Abstract:** Seoul World Model 2 (SWM2) uses geospatially grounded agent planning and a video world model to simulate a real city from street-level and aerial viewpoints.
- **Authors:** Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon, et al.
- **arXiv:** `2612.05086v1` (published 2026-12-03T06:39:10Z; categories: `cs.CV`, `cs.LG`)
- **Evidence for ranking:** The supplied candidate score is 15.383 (score components: hf_upvotes 13.432, code_stars 1.701, cross_lists 0.250); underlying observed signals: 87 Hugging Face Papers upvotes, 29 GitHub stars, 1 core-category cross-list(s). Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.05086).
- **Claimed contribution:** The authors report 27.3% lower street-level FVD and 65.9% lower aerial camera error than SWM1; on their simulation benchmark, success rises from 31.8% to 83.3% when the agent supplies both a simulation draft and caption.
- **Caveat:** The authors state that their benchmarks do not establish whether simulated outcomes would occur in physical reality; urban dynamics depend on unobserved factors, and retrieved imagery and city records can become outdated.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Agents & reasoning; Multimodal & vision-language; Data & synthetic data

### 2. [Agentic Geometric Perception](https://arxiv.org/abs/2612.06322)
- **Abstract:** Agentic Geometric Perception lets a coding agent choose and execute per-input programs that combine existing vision tools to recover 3D structure and motion.
- **Authors:** Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, et al.
- **arXiv:** `2612.06322v1` (published 2026-12-03T18:59:57Z; categories: `cs.CV`, `cs.AI`)
- **Evidence for ranking:** The supplied candidate score is 12.995 (score components: hf_upvotes 12.745, cross_lists 0.250); underlying observed signals: 69 Hugging Face Papers upvotes, 1 core-category cross-list(s). Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.06322).
- **Claimed contribution:** Across 12 tasks and 16 reported benchmark settings, the authors report that the minimal agent outperforms the strongest existing method in 15 settings, with gains up to 5.8×.
- **Caveat:** Large benchmarks use shuffled-seed subsets because each agent run is costly; the authors also report that search is less effective on single-view metric depth, where few independent signals verify a hypothesis.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Agents & reasoning; Multimodal & vision-language; Evaluation & benchmarks

### 3. [From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](https://arxiv.org/abs/2612.05163)
- **Abstract:** EviPilot trains a vision-language model to acquire visual evidence, compose tools, inspect execution feedback, and revise computations for embodied tasks.
- **Authors:** Zhe Hu, Rui Jiang, Ying Chen, Zhifeng Gu, Chunyu Sun, et al.
- **arXiv:** `2612.05163v1` (published 2026-12-03T07:41:55Z; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** The supplied candidate score is 11.741 (score components: hf_upvotes 10.991, cross_lists 0.750); underlying observed signals: 38 Hugging Face Papers upvotes, 3 core-category cross-list(s). Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.05163).
- **Claimed contribution:** The authors report improvements over the base VLM using the same harness across 12 visual benchmarks and transfer to VIGIL and EmbodiedBench without simulator rollouts during the main post-training.
- **Caveat:** Visual inputs remain fixed during the main training; transfer evidence is reported on VIGIL and EmbodiedBench, while additional VIGIL-specific reinforcement learning is evaluated separately.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Agents & reasoning; Robotics & control; Training & adaptation

### 4. [TensorLean: Formal Verification of Production GPU Kernels](https://arxiv.org/abs/2612.05654)
- **Abstract:** TensorLean formally checks compiled PTX for production GPU kernels against tensor-level specifications, covering concurrency, functional correctness, and floating-point error.
- **Authors:** Wei Qiang, Ganxiang Yang, Yi Rong, Ronghui Gu
- **arXiv:** `2612.05654v1` (published 2026-12-03T13:13:12Z; categories: `cs.PL`, `cs.DC`, `cs.LG`)
- **Evidence for ranking:** The supplied candidate score is 11.710 (score components: hf_upvotes 6.908, hn_points 1.648, code_stars 2.654, cross_lists 0.500); underlying observed signals: 9 Hugging Face Papers upvotes, 2 Hacker News points (0 comments), 201 GitHub stars, 2 core-category cross-list(s). Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.05654), [Hacker News](https://news.ycombinator.com/item?id=50766254).
- **Claimed contribution:** The authors mechanize PTX semantics and soundness in Lean 4 and report 1,180 verified-correct kernel instances plus 66 previously unknown correctness bugs in their evaluation.
- **Caveat:** The evaluation covers 2,078 instances from 143 kernels in the named FlashAttention, DeepSeek DeepGEMM, and LinkedIn Liger projects; this does not establish coverage for all production kernels or specifications.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Formal methods & verification; Efficient inference & systems

### 5. [AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524)
- **Abstract:** AnyFlow 2.0 distills diffusion models by applying trajectory and distribution supervision to the same on-policy student states through distributional trajectory regression.
- **Authors:** Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, et al.
- **arXiv:** `2612.05524v1` (published 2026-12-03T11:44:42Z; categories: `cs.CV`)
- **Evidence for ranking:** The supplied candidate score is 11.141 (score components: hf_upvotes 11.141); underlying observed signals: 40 Hugging Face Papers upvotes. Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.05524).
- **Claimed contribution:** The authors report that this single-stage method outperforms prior trajectory, distribution, and joint-distillation baselines across data-free text-to-image, text-to-video, and omnimodal diffusion models from 5.6B to 33B parameters.
- **Caveat:** The reported evidence concerns the paper’s evaluated distillation and post-training tasks and model families; the abstract does not establish a universal quality or deployment-cost guarantee.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Training & adaptation; Multimodal & vision-language

### 6. [WBench-Long: Benchmarking Interactive World Models from Minute to Hour](https://arxiv.org/abs/2612.05396)
- **Abstract:** WBench-Long benchmarks hour-scale interactive world models using 840 first-person navigation sessions across 120 environments, lasting from one minute to one hour.
- **Authors:** Kaining Ying, Hengrui Hu, Siyu Ren, Fengjiao Chen, Xuezhi Cao, Henghui Ding
- **arXiv:** `2612.05396v1` (published 2026-12-03T10:08:36Z; categories: `cs.CV`)
- **Evidence for ranking:** The supplied candidate score is 10.851 (score components: hf_upvotes 10.302, code_stars 0.549); underlying observed signals: 30 Hugging Face Papers upvotes, 2 GitHub stars. Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.05396).
- **Claimed contribution:** In evaluations of 17 open-weight models, the authors report generation-limit, rotation-drift, and revisit-memory failures; even the strongest model’s revisit success falls from 82.52% within two minutes to 19.39% after more than ten minutes.
- **Caveat:** The evidence is bounded to the benchmark’s first-person navigation tasks, 120 environments, and 17 tested open-weight models; it is not a general evaluation of every interactive world model capability.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Evaluation & benchmarks; Agents & reasoning; Multimodal & vision-language

### 7. [Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?](https://arxiv.org/abs/2612.05675)
- **Abstract:** Dream-Folding-Bench measures whether coding agents can predict all-atom protein structures under fixed time budgets, with and without sequence and structure databases.
- **Authors:** Tong Zheng, Yanshuo Chen, Xidong Wu, Zheng Zhang, Ruoqiao Wei, et al.
- **arXiv:** `2612.05675v1` (published 2026-12-03T13:26:12Z; categories: `cs.AI`, `cs.CL`)
- **Evidence for ranking:** The supplied candidate score is 10.757 (score components: hf_upvotes 9.534, code_stars 0.973, cross_lists 0.250); underlying observed signals: 23 Hugging Face Papers upvotes, 6 GitHub stars, 1 core-category cross-list(s). Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.05675).
- **Claimed contribution:** Across 12 coding agents on CASP16 targets, the authors report mean GDT_TS of 56.9 for the best agent in the open-book setting and 24.1 closed-book; performance is much weaker when template search finds no close match.
- **Caveat:** The evaluation is limited to the selected CASP16 targets, 12 agents, fixed time budgets, and the specified open-book/closed-book settings without auxiliary neural networks.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 8. [Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents](https://arxiv.org/abs/2612.06137)
- **Abstract:** PrismGuard protects tool-using agents by tracking task intent and execution state, then scoring structured safety questions to support configurable runtime blocking.
- **Authors:** Tiancheng Zhu, Mingjie Chen, Mingxue Zhang, Tian Gao, Rui Yang, et al.
- **arXiv:** `2612.06137v1` (published 2026-12-03T17:38:23Z; categories: `cs.CR`, `cs.AI`)
- **Evidence for ranking:** The supplied candidate score is 10.454 (score components: hf_upvotes 10.204, cross_lists 0.250); underlying observed signals: 29 Hugging Face Papers upvotes, 1 core-category cross-list(s). Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.06137).
- **Claimed contribution:** The authors report up to 91.02% F1 on offline action-safety benchmarks and, in closed-loop tests, reducing Qwen3.6 attack success from 36.58% to 8.26% on AgentDojo while retaining 89.41% benign utility.
- **Caveat:** The reported performance is measured on four offline safety benchmarks and the named AgentDojo and AgentDyn closed-loop settings; it does not demonstrate coverage of arbitrary tool protocols or threat models.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Safety & alignment; Agents & reasoning; Evaluation & benchmarks

### 9. [RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine](https://arxiv.org/abs/2612.05501)
- **Abstract:** RadGB jointly generates camera and radar driving sequences from scene descriptions, enabling scenarios to be specified without relying on camera-visible evidence alone.
- **Authors:** Merav Keidar, Tzofi Klinghoffer, Tomer Borreda, Or Litany
- **arXiv:** `2612.05501v1` (published 2026-12-03T11:23:07Z; categories: `cs.CV`)
- **Evidence for ranking:** The supplied candidate score is 9.630 (score components: hf_upvotes 7.695, citations 1.386, code_stars 0.549); underlying observed signals: 12 Hugging Face Papers upvotes, 2 GitHub stars, 1 current Semantic Scholar citation(s). Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.05501).
- **Claimed contribution:** On MAN TruckScenes and nuScenes, the authors report that camera-radar detectors trained on real data retain 70% and 84% of real-data mAP, respectively, on RadGB scenes, compared with 29% and 52% for the cited generator cascade.
- **Caveat:** The reported comparisons use two datasets and detector evaluations on generated scenes; the paper does not establish real-world sensor performance from synthetic data alone.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Data & synthetic data; Multimodal & vision-language; Robotics & control

### 10. [ABot-World-0.5: Reliable Physical Intelligence via Scaling](https://arxiv.org/abs/2612.05986)
- **Abstract:** ABot-World-0.5 studies how interaction-data scale and model capacity affect physical reliability in action-conditioned audiovisual world models.
- **Authors:** Fan Jiang, Zhaoxu Sun, Mengchao Wang, Ziyu Zhu, Chiyu Wang, et al.
- **arXiv:** `2612.05986v1` (published 2026-12-03T16:04:50Z; categories: `cs.CV`, `cs.AI`)
- **Evidence for ranking:** The supplied candidate score is 9.523 (score components: hf_upvotes 9.273, cross_lists 0.250); underlying observed signals: 21 Hugging Face Papers upvotes, 1 core-category cross-list(s). Sources: [Hugging Face Papers](https://huggingface.co/papers/2612.05986).
- **Claimed contribution:** The authors report that scaling data from 150K to 1.2M samples more than doubles physical reliability for Iris-5B and Halo-30B, while multi-agent response and long-term memory require the larger model in their experiments.
- **Caveat:** The scaling evidence is reported for the paper’s two model configurations and interaction-data pipeline; it does not establish the same scaling behavior across other architectures or deployment settings.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Multimodal & vision-language; Robotics & control; Training & adaptation

## Trending Research Themes

- **Agentic tool use is moving from text to perception and action.** Agentic Geometric Perception searches over per-sample inference programs; EviPilot trains a model to gather visual evidence and respond to feedback; PrismGuard monitors multi-step tool workflows. These papers show a shared method—adaptive tool composition and state tracking—not evidence that general agents have been solved.
- **World models are being pushed toward grounded, longer-horizon interaction.** Seoul World Model 2 plans scenes from geospatial records and street/aerial imagery; WBench-Long exposes hour-scale drift and memory failures; ABot-World-0.5 studies scaling of physical interaction and audiovisual generation.
- **Evaluation is becoming more adversarial to shortcut or short-horizon success.** WBench-Long tests long sessions and revisits; Dream-Folding-Bench separates database-assisted from closed-book protein folding; Agentic Geometric Perception reports that search gains depend on having verifiable evidence.
- **Generation and systems reliability form two complementary tracks.** AnyFlow 2.0 targets diversity and teacher alignment in few-step diffusion; RadGB adds radar to driving-scene synthesis; TensorLean applies formal proof to GPU kernels. Together these are distinct methods for generation fidelity and implementation correctness, not a single common breakthrough.
- **Category mix:** 6 of these 10 ranked papers have primary category `cs.CV`; the shortlist is therefore visually heavy. This is a property of the selected top-score papers, not a claim that the full 744-paper pool has the same distribution.

## Open Problems and Research Directions

- **Open problem (reported):** SWM2’s visual and temporal benchmarks do not establish physical validity, while city records may be stale. **Research direction (synthesis):** test scenarios against observed historical events and validated physical simulators, and quantify sensitivity to record age. ([SWM2](https://arxiv.org/abs/2612.05086))
- **Open problem (reported):** Agentic geometric search is costly and loses leverage when evidence cannot distinguish competing hypotheses; WBench-Long finds large revisit-memory and rotation failures over time. **Research direction (synthesis):** evaluate adaptive compute with calibrated uncertainty and verification on long-duration tasks, measuring both task success and wall-clock/token cost. ([Agentic Geometric Perception](https://arxiv.org/abs/2612.06322); [WBench-Long](https://arxiv.org/abs/2612.05396))
- **Open problem (reported):** EviPilot’s main training holds visual inputs fixed, while its transfer tests cover only selected embodied benchmarks; Dream-Folding-Bench finds a sharp drop without database access or close templates. **Research direction (synthesis):** run controlled transfer tests with changing observations and unseen environments, and evaluate protein agents on held-out targets stratified by template availability and equalized compute. ([EviPilot](https://arxiv.org/abs/2612.05163); [Dream-Folding-Bench](https://arxiv.org/abs/2612.05675))
- **Open problem (reported):** PrismGuard’s safety results are benchmark-bounded, and TensorLean’s proof coverage is limited to its specified PTX kernels and contracts. **Research direction (synthesis):** test safety-question coverage on unseen tool protocols and extend proof automation to larger, independently specified kernel suites, reporting false negatives and proof failures. ([PrismGuard](https://arxiv.org/abs/2612.06137); [TensorLean](https://arxiv.org/abs/2612.05654))
- **Open problem (reported):** RadGB evaluates generated radar-camera scenes with downstream detectors, but that does not establish real-world sensor fidelity; ABot-World-0.5’s scaling evidence uses two model configurations. **Research direction (synthesis):** validate synthetic sensor distributions against real adverse-weather data and replicate interaction-data scaling across independent architectures. ([RadGB](https://arxiv.org/abs/2612.05501); [ABot-World-0.5](https://arxiv.org/abs/2612.05986))

## Takeaway

The strongest attention signals cluster around agents that use evidence and tools, alongside grounded world models and benchmarks designed to expose long-horizon or shortcut failures. The most consequential uncertainty is whether these benchmark gains persist under physical validation, unseen environments, and realistic inference costs.

## Method and sources

- **Window:** daily arXiv announcement batch submitted 2026-12-02 19:00:00 UTC through 2026-12-03 19:00:00 UTC; announced 2026-12-04 01:00:00 UTC. Snapshot time: 2026-12-05 03:05:34 UTC. This uses the prior batch relative to the report date (2026-12-05).
- **Categories queried:** `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`. The signal collector reported 744 arXiv candidates, 51 with external attention, and status `ok` for arXiv, Hugging Face, Hacker News, arXiv lookup, and Semantic Scholar.
- **Inference method:** candidates and deterministic scores from the supplied signal file were the primary ranking evidence. The collector describes scores as log1p-damped weighted sums using weights: Hugging Face upvotes 3.0, Hacker News points 1.5, Hacker News comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and core-category cross-lists 0.25. The list follows the supplied scores; values are transparent heuristics, not official rankings. Citation totals are current totals, not citations gained during this window. A zero score means no external attention was found, not that a paper is unimportant.
- **Verification:** all ten canonical arXiv abstract pages returned HTTP 200 and their titles matched the batched arXiv API records. The top three papers’ full arXiv HTML was inspected for methods, evaluation results, and author-stated limitations. The configured `web_extract` wrapper was unavailable because its backend was search-only; direct arXiv HTML and the arXiv API were used instead. No signal provider was reported unavailable.
- **Sources:** arXiv abstract pages for every selected paper are linked above. Corroborating attention sources are linked in each evidence field where available; the supplied signal file is `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-04.signals.json`.
