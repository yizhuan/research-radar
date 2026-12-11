# arXiv Trending AI — 2026-12-11 announcement batch

Eight notable papers from the configured AI corpus, led by efficient diffusion-language conversion and a second cluster on grounded multimodal and embodied systems. The agenda moves from generative modeling and bandit theory to video evidence, robot manipulation, and long-horizon editing. This is an inferred ranking: arXiv has no official trending chart, and very recent papers have limited citation evidence.

## Top papers (ranked)

### 1. [Into the Continuum: Efficient Semi-Continuous Diffusion LLMs](https://arxiv.org/abs/2612.16310)
- **Abstract:** SC-dLLM converts pretrained autoregressive language models to blockwise semi-continuous diffusion generation and reports improvements over its initializers and comparison systems on seven benchmarks.
- **Authors:** Xinyang Zhou, Zigeng Chen, Qi Li, Xinchao Wang
- **arXiv:** `2612.16310v1` (published 2026-12-10T08:07:35Z; categories: `cs.CL`)
- **Evidence for ranking:** Collector score 3.296, entirely from its Hugging Face upvote component; the Hugging Face Papers page recorded 2 upvotes and 1 comment on 2026-12-11. This is the strongest attention signal in this pool.
- **Claimed contribution:** The authors introduce low-data conversion to semi-continuous blockwise generation, reporting a 7B conversion using about 1.1B additional tokens and benchmark gains; source: arXiv abstract.
- **Caveat:** The abstract reports results for 1.5B and 7B models on seven benchmarks; it does not establish performance across other model families, sizes, or tasks.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Training & adaptation, Efficient inference & systems

### 2. [Asymptotically optimal regret in stochastic bandits via log-optimal asymptotic e-values](https://arxiv.org/abs/2612.15875)
- **Abstract:** The paper characterizes when an anytime stochastic-bandit policy can attain the Burnetas–Katehakis asymptotic regret lower bound through the existence and growth rates of asymptotic e-processes.
- **Authors:** Aaditya Ramdas
- **arXiv:** `2612.15875v1` (published 2026-12-09T22:45:09Z; categories: `stat.ML`, `cs.GT`, `cs.IT`, `cs.LG`, `eess.SP`, `math.ST`)
- **Evidence for ranking:** Collector score 1.0, entirely from 5 cross-list categories at 0.25 each; no Hugging Face or Hacker News engagement was recorded for this candidate. Placement reflects breadth across the configured ML corpus, not observed popularity.
- **Claimed contribution:** The author proves an if-and-only-if connection between optimal anytime bandit regret and a two-arm asymptotic e-process, and characterizes attainable growth rates for known and unknown alternatives; source: arXiv abstract.
- **Caveat:** The result concerns stochastic bandits under the stated consistency and nonzero-information assumptions; the abstract notes that a supremal asymptotic growth rate need not be attainable.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Statistical decision theory

### 3. [Spectral Bias in Diffusion Models for 2-D Turbulence: A Signal-to-Noise Analysis of High-Wavenumber Reconstruction](https://arxiv.org/abs/2612.16505)
- **Abstract:** For 2-D Navier–Stokes turbulence, the authors derive a wavenumber- and time-dependent signal-to-noise crossover that predicts the order in which diffusion models reconstruct spectral bands, and test it across 28 DDPMs.
- **Authors:** Leonard Lupin-Jimenez, Tao Sato-Perry, Anish Sambamurthy, Ashesh Chattopadhyay
- **arXiv:** `2612.16505v1` (published 2026-12-10T10:30:48Z; categories: `physics.comp-ph`, `cs.LG`, `physics.flu-dyn`, `physics.geo-ph`, `stat.ML`)
- **Evidence for ranking:** Collector score 1.0 from 4 cross-list categories at 0.25 each; no external HF/HN engagement was recorded for this candidate. It ranks on cross-category relevance and a reported 28-model test, not citation momentum.
- **Claimed contribution:** The authors define a crossover wavenumber from the noised spectrum and show that its trajectory predicts spectral reconstruction order, while proposing a scheduler construction to match per-band budgets; source: arXiv abstract.
- **Caveat:** The study is specific to 2-D turbulence and the abstract cautions that spectral accuracy need not extend to fourth-order statistics; within-schedule error dependence on step count is also described as weak.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Training & adaptation

### 4. [Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards](https://arxiv.org/abs/2612.16076)
- **Abstract:** Video-CER trains video question-answering policies to cite supporting temporal segments using sufficiency and necessity counterfactual rewards, without temporal annotations, and reports gains on grounded VideoQA benchmarks.
- **Authors:** Yeyao Tao, Liaoyaqi Wang, Elias Stengel-Eskin, Hong Xu
- **arXiv:** `2612.16076v1` (published 2026-12-10T04:03:17Z; categories: `cs.CV`, `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-list categories at 0.25 each; no HF/HN engagement was recorded for this candidate. The ranking signal is cross-field relevance rather than attention evidence.
- **Claimed contribution:** The authors apply GRPO with a frozen evidence scorer and report grounded-answer accuracy gains of 7.6 points on NExT-GQA and 7.2 points on ReXTime over the base model; source: arXiv abstract.
- **Caveat:** The reward depends on a frozen evidence scorer, and the reported gains are benchmark results; the abstract does not establish robustness beyond those evaluation settings.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Evaluation & benchmarks, Multimodal & vision-language

### 5. [REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation](https://arxiv.org/abs/2612.16579)
- **Abstract:** REUSE combines vision-language grasp-affordance judgments, reinforcement-learning teachers, and a distilled VLA policy to decide whether and how to regrasp a tool for its instructed use, evaluated in simulation on three tools.
- **Authors:** Wolin Liang, Yirui Yuan, Chenxu Zhang, Zhoutou Liu, Yang Gao
- **arXiv:** `2612.16579v1` (published 2026-12-10T11:38:35Z; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories at 0.25 each; no HF/HN engagement was recorded. Ranking reflects overlap across robotics, vision, and ML and an evaluated task-conditioned manipulation setup.
- **Claimed contribution:** The authors report that judging before regrasping improves simulated hammer and pencil use success to 99.7% and 89.7%, respectively, while the learned VLA step succeeds at 97.0% and 75.9%; source: arXiv abstract.
- **Caveat:** The benchmark covers three simulated tools; pencil performance is sensitive to the wrist view, and self-executed VLA results are below the planner-assisted figures.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Robotics & control, Multimodal & vision-language

### 6. [STARFlow Policy: Learning Robot Actions with Normalizing Flows](https://arxiv.org/abs/2612.16334)
- **Abstract:** STARFlow Policy uses autoregressive normalizing flows to model chunks of continuous robot actions, combining exact chunk likelihoods with language-conditioned subtasks and a joint policy ratio for reinforcement learning.
- **Authors:** Ruichen Deng, Mutian Tong, Qinyu Zhao, Wanxi Dong, Yong-Hyun Park, et al.
- **arXiv:** `2612.16334v1` (published 2026-12-10T08:23:51Z; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories at 0.25 each; no HF/HN engagement was recorded. Placement reflects robotics/AI/vision/ML breadth and evaluation on handover, drawer manipulation, and humanoid control.
- **Claimed contribution:** The authors report reward fine-tuning gains on bimanual block handover and demonstrations on a physical arm and simulated humanoid; source: arXiv abstract.
- **Caveat:** The abstract names a small set of task demonstrations and does not establish generalization across robot platforms or manipulation settings.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Robotics & control, Training & adaptation

### 7. [FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions](https://arxiv.org/abs/2612.15683)
- **Abstract:** FORM-HOI contributes 43.6 hours of markerless multiview recordings of 50 people using 96 objects, an automated 4D annotation pipeline, and evaluations for reconstruction, forecasting, and simulated humanoid policy learning.
- **Authors:** Daniel Zou, Shalin Jain, Xianghui Xie, Ziqiang Huang, Hang Qiu, et al.
- **arXiv:** `2612.15683v1` (published 2026-12-09T19:01:28Z; categories: `cs.CV`, `cs.AI`, `cs.GR`, `cs.RO`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories at 0.25 each. Its HF Papers listing was featured on 2026-12-11 with 0 upvotes and 1 comment; zero votes are not evidence of low research value. The ranking is also supported by broad AI/vision/robotics coverage.
- **Claimed contribution:** The authors report centimeter-level agreement with marker-based motion capture and improvements to cross-domain reconstruction/forecasting and simulated humanoid policy learning; source: arXiv abstract.
- **Caveat:** The described robot policies are learned and evaluated in physics simulation; real-world robot validation is not reported in the abstract.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Data & synthetic data, Robotics & control, Multimodal & vision-language

### 8. [ForceEdit: Scaling Multi-Turn Image Editing to 1,000 Turns](https://arxiv.org/abs/2612.16323)
- **Abstract:** ForceEdit combines a debiased self-forcing update with constant-memory progressive anchor blending to reduce drift in multi-turn rectified-flow image editing, reporting tests across 11 open-weight editors and extension to video editing.
- **Authors:** Chia-Ming Lee, Ming-Ching Chang, Xin Li, Yu-Lun Liu, Chih-Chung Hsu
- **arXiv:** `2612.16323v1` (published 2026-12-10T08:17:32Z; categories: `cs.CV`, `cs.GR`, `cs.LG`, `cs.MM`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories at 0.25 each; no HF/HN engagement was recorded. Placement is based on the multi-category signal and the scale of its reported 11-editor evaluation, not demonstrated popularity.
- **Claimed contribution:** The authors report stable preserve-heavy and consecutive active editing up to 1,000 turns, with zero-shot transfer to 3D video editing up to 100 active turns; source: arXiv abstract.
- **Caveat:** The 1,000-turn claim concerns image editing; the abstract reports video transfer for 100 active turns, not 1,000, and evaluation is on 11 open-weight editors.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Multimodal & vision-language, Efficient inference & systems, Training & adaptation

## Trending Research Themes

- **Diffusion as a controllable generator, not just a scale-up path.** SC-dLLM explores semi-continuous token refinement; the turbulence paper relates scheduler trajectories to spectral reconstruction; ForceEdit targets stability across repeated image edits. These are different problem settings, so the shared pattern is control over iterative generation rather than one unified method.
- **Grounding and embodied action are strongly represented.** Video-CER trains temporal evidence selection; REUSE decides when an in-hand grasp supports an instructed use; STARFlow couples language plans with continuous action chunks; FORM-HOI adds human-object interaction data and simulated robot learning.
- **Category concentration in this selected slice:** 6 of 8 entries carry `cs.LG`, 5 carry `cs.CV`, 4 carry `cs.AI`, and 3 carry `cs.RO` (overlapping tags, not exclusive bins). Cross-list breadth is a ranking signal, not evidence of readership.
- **Methodological shift vs recurring topic:** counterfactual evidence rewards (Video-CER) and semi-continuous conversion (SC-dLLM) are specific methods. They signal experimentation with supervision and generation mechanics, but this single batch is not evidence of field-wide breakthroughs.

## Open Problems and Research Directions

- **Open problem (reported):** The turbulence study finds that spectral accuracy need not imply accurate fourth-order statistics, and describes only weak within-schedule dependence on step count. **Research direction (proposed):** test the crossover/scheduler account against higher-order statistics, additional flow regimes, and 3-D settings. [Spectral Bias in Diffusion Models](https://arxiv.org/abs/2612.16505)
- **Open problem (reported):** The bandit paper notes that the supremal asymptotic e-process growth rate may be unattainable. **Research direction (proposed):** identify distribution classes where the optimum is attained and quantify finite-horizon regret for implementable near-optimal processes. [Asymptotically optimal regret in stochastic bandits](https://arxiv.org/abs/2612.15875)
- **Open problem (methodological boundary):** Video-CER relies on a frozen evidence scorer. **Research direction (proposed):** audit scorer disagreement and reward hacking against human-labeled temporal evidence, especially under distribution shift. [Video-CER](https://arxiv.org/abs/2612.16076)
- **Open problem (reported evaluation boundary):** REUSE tests three tools in simulation, while FORM-HOI reports simulated humanoid policies. **Research direction (proposed):** evaluate task-conditioned regrasping and dataset-trained policies on real robots, varying viewpoint, tool geometry, and contact uncertainty. [REUSE](https://arxiv.org/abs/2612.16579); [FORM-HOI](https://arxiv.org/abs/2612.15683)
- **Open problem (evaluation boundary):** SC-dLLM reports seven benchmarks for 1.5B/7B conversions. **Research direction (proposed):** compare conversion cost, inference throughput, and quality across base-model families, longer contexts, and task distributions beyond those benchmarks. [Into the Continuum](https://arxiv.org/abs/2612.16310)

## Takeaway

The clearest observable momentum is modest but concrete: one diffusion-LLM paper has the batch’s only notable HF upvote signal, while several other candidates rank through cross-list breadth rather than direct engagement. The research mix emphasizes controllable generative processes, grounded evidence, and embodied action; whether these methods generalize beyond their reported benchmarks remains open.

## Method and sources

- **Window:** 2026-12-09 19:00:00 UTC through 2026-12-10 19:00:00 UTC. Latest announcement batch was posted 2026-12-11 01:00:00 UTC; this is not a prior-batch fallback. Snapshot: 2026-12-11 03:05:21 UTC.
- **Corpus:** `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, `cs.MA`; candidate pool contains 337 papers. Selection begins from the supplied deterministic signals file. Collector sources: arXiv (337), Hugging Face (130), Hacker News (10), arXiv lookup (137); these source counts are collector coverage, not paper counts.
- **Inference:** the collector score weights HF upvotes (3.0), HN points (1.5), HN comments (1.0), citations (2.0), influential citations (1.0), code stars (0.5), and cross-lists (0.25). The top entry scores 3.296 from HF upvotes (2 votes, 1 comment); the next two score 1.0 from 5 and 4 cross-lists; the remaining selected entries score 0.75 from 3 cross-lists. Ties are ordered by AI-corpus relevance and reported evaluation scope, not a finer popularity estimate. A zero or absent engagement value is not treated as evidence of low importance.
- **Source availability:** Semantic Scholar was unavailable in the supplied signals run (HTTP 400), so citation and influential-citation evidence could not be used; no citation totals are inferred. Individual HN attention was not present for the selected entries. A full-PDF text extraction attempt was not practical in this environment; caveats are bounded to abstract-level statements and evaluation scope.
- **Primary-page verification:** each selected arXiv abstract page was checked: [2612.16310](https://arxiv.org/abs/2612.16310), [2612.15875](https://arxiv.org/abs/2612.15875), [2612.16505](https://arxiv.org/abs/2612.16505), [2612.16076](https://arxiv.org/abs/2612.16076), [2612.16579](https://arxiv.org/abs/2612.16579), [2612.16334](https://arxiv.org/abs/2612.16334), [2612.15683](https://arxiv.org/abs/2612.15683), [2612.16323](https://arxiv.org/abs/2612.16323). HF corroboration: [2612.16310](https://huggingface.co/papers/2612.16310), [2612.15683](https://huggingface.co/papers/2612.15683).
- **Signal file:** `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-11.signals.json`.
