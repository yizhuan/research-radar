# Daily AI arXiv | 2026-12-09 announcement batch | 8 papers

The strongest attention pattern is interactive systems: two full-duplex voice agents, alongside work on research agents and reinforcement-learning supervision; computer vision contributes three of the eight selected papers. We’ll start with voice, move to agent evaluation and learning, then cover visual generation/memory and RNA models. This is an inferred ordering, not an official arXiv trending chart; the papers are very recent, and citation evidence for this batch is limited.

## Top papers (ranked)

### 1. [Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model](https://arxiv.org/abs/2612.12517)
- **Abstract:** The paper introduces a full-duplex voice model that speaks while reasoning and delays verdicts or numbers until its private reasoning supports them.
- **Authors:** Jie Jin, Ziyin Ma, Min Yin, Jinyu Chen, Haigang Song, et al.
- **arXiv:** `2612.12517v1` (published 2026-12-08T05:43:01Z; categories: `cs.CL`, `cs.AI`, `cs.SD`)
- **Evidence for ranking:** Highest stored signal score (15.429): Hugging Face 47 upvotes (11.614 component points), GitHub 757 stars (3.315), and 2 cross-lists (0.500); featured on Hugging Face Papers on 2026-12-09. [Hugging Face](https://huggingface.co/papers/2612.12517)
- **Claimed contribution:** The authors report that, on the same weights and 1,000 Big Bench Audio questions, the commitment policy raises spoken-answer accuracy from 83.1% to 97.6% and reduces retractions from 11.6% to 2.2%, adding 0.34 seconds to first sound.
- **Caveat:** The authors say gains were measured on public English benchmarks, no listening study was run, and corrected pacing was evaluated on only 200 questions.
- **Announcement type:** new submission, 2026-12-09 batch
- **Themes:** Agents & reasoning; Multimodal & vision-language; Evaluation & benchmarks

### 2. [RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838)
- **Abstract:** RSI-Exam evaluates whether research agents can improve existing methods in ways that generalize from visible development inputs to hidden test inputs.
- **Authors:** Xinyu Ye, Kaiwen Xiong, Haoqin Tu, Siwei Han, Haonian Ji, et al.
- **arXiv:** `2612.12838v1` (published 2026-12-08T09:56:35Z; categories: `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Stored score 13.855: Hugging Face 37 upvotes (10.913 component points), GitHub 217 stars (2.692), and 1 cross-list (0.250); featured on Hugging Face Papers on 2026-12-09. [Hugging Face](https://huggingface.co/papers/2612.12838)
- **Claimed contribution:** The authors introduce 80 research tasks across six domains and report evaluation of 19 model-harness systems; the top system scores 48.7/100, with every system scoring lower on hidden than visible inputs.
- **Caveat:** The authors cap each run at 12 hours and evaluate each model with one harness; they note the result therefore reflects a model-harness pairing, not the model alone.
- **Announcement type:** new submission, 2026-12-09 batch
- **Themes:** Evaluation & benchmarks; Agents & reasoning

### 3. [MetroMesh: City Mesh Generation from Sparse Aerial Views via Geometry-Anchored Masked Voxel Completion](https://arxiv.org/abs/2612.13005)
- **Abstract:** MetroMesh uses masked voxel completion and geometry/semantic conditioning to generate metric-scale city meshes from sparse aerial imagery.
- **Authors:** Minkyung Kwon, Youngjin Shin, Jooho Son, Sangoh Kim, Seungryong Kim, Jin-Hwa Kim
- **arXiv:** `2612.13005v1` (published 2026-12-08T11:48:11Z; categories: `cs.CV`)
- **Evidence for ranking:** Stored score 11.817: Hugging Face 34 upvotes (10.666 component points) and GitHub 9 stars (1.151); featured on Hugging Face Papers on 2026-12-09. [Hugging Face](https://huggingface.co/papers/2612.13005)
- **Claimed contribution:** The authors report 26–66% lower Chamfer distance than the best per-city baseline in an extremely sparse setting across three unseen cities; a distilled version runs 1.2–2.0× faster than 2DGS.
- **Caveat:** The authors say the method depends on camera poses and estimated metric depth; unobserved surfaces remain ambiguous, and fine details can vary across samples.
- **Announcement type:** new submission, 2026-12-09 batch
- **Themes:** Multimodal & vision-language; Training & adaptation

### 4. [WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://arxiv.org/abs/2612.13700)
- **Abstract:** WearAct combines streaming video try-on with event-guided reinforcement learning so generated garments respond to user actions such as opening a jacket or lifting a hood.
- **Authors:** Mengting Chen, Zuan Gao, Taihang Hu, Yefeng Shen, Xingjian Wang, et al.
- **arXiv:** `2612.13700v1` (published 2026-12-08T18:59:55Z; categories: `cs.CV`)
- **Evidence for ranking:** Stored score 9.883: Hugging Face 19 upvotes (8.987 component points) and GitHub 5 stars (0.896); featured on Hugging Face Papers on 2026-12-09. [Hugging Face](https://huggingface.co/papers/2612.13700)
- **Claimed contribution:** The authors introduce an interaction-focused data pipeline, event-guided streaming RL, and WearAct-Bench, and report state-of-the-art results on public and proposed benchmarks.
- **Caveat:** The evidence described is benchmark-based, including the authors’ own benchmark; that does not by itself establish robustness to open-world user motion.
- **Announcement type:** new submission, 2026-12-09 batch
- **Themes:** Multimodal & vision-language; Training & adaptation; Evaluation & benchmarks

### 5. [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684)
- **Abstract:** AmphionLive pairs an always-on speech frontend with an asynchronous LLM agent for tool use, interruption, and concurrent listening and speaking.
- **Authors:** Jiaqi Li, Yutong Bian, Yanglin Zhang, Zihao Wang, Wancheng Niu, et al.
- **arXiv:** `2612.13684v1` (published 2026-12-08T18:56:50Z; categories: `cs.CL`, `cs.AI`, `cs.SD`)
- **Evidence for ranking:** Stored score 9.650: Hugging Face 10 upvotes (7.194 component points), GitHub 49 stars (1.956), and 2 cross-lists (0.500); featured on Hugging Face Papers on 2026-12-09. [Hugging Face](https://huggingface.co/papers/2612.13684)
- **Claimed contribution:** The authors release the data, models, and agent harness, including 55.8k generated hours of multilingual two-channel dialogue; they report low-latency turn-taking and leading tool-use results among evaluated open full-duplex models.
- **Caveat:** The authors report remaining gaps in handling real human pauses and irrelevant overlapping speech, and lower complex standalone tool-use performance than some closed systems.
- **Announcement type:** new submission, 2026-12-09 batch
- **Themes:** Agents & reasoning; Multimodal & vision-language; Data & synthetic data

### 6. [RiboLoop: A parameter-efficient and interpretable RNA foundation Model](https://arxiv.org/abs/2612.12434)
- **Abstract:** RiboLoop repeatedly reuses shared Transformer layers to build parameter-efficient RNA representations and analyzes how functional and structural information emerges across computation.
- **Authors:** Jiahao Zhang, Shiyu Jiang, Xinyue Xu, Jiayuan Ding, Hao Wang, et al.
- **arXiv:** `2612.12434v1` (published 2026-12-08T03:55:40Z; categories: `q-bio.BM`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Stored score 8.760: Hugging Face 11 upvotes (7.455 component points), GitHub 4 stars (0.805), and 2 cross-lists (0.500); featured on Hugging Face Papers on 2026-12-09. [Hugging Face](https://huggingface.co/papers/2612.12434)
- **Claimed contribution:** The authors report strong results across 31 non-coding RNA assays, including first/second overall zero-shot mutation-effect prediction and competitive results on structure, binding, classification, and splicing tasks.
- **Caveat:** The evaluation is on RNA property-prediction assays; the abstract does not establish downstream experimental or clinical utility.
- **Announcement type:** new submission, 2026-12-09 batch
- **Themes:** Training & adaptation; Interpretability

### 7. [OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](https://arxiv.org/abs/2612.13675)
- **Abstract:** OSCP trains agents to predict ordered, task-relevant state changes from successful trajectories as an auxiliary signal alongside reinforcement learning.
- **Authors:** Yaoyin Zhang, Chongjun Tu, Zhibo Wang, Wei Cheng, Shuang Li, et al.
- **arXiv:** `2612.13675v1` (published 2026-12-08T18:54:25Z; categories: `cs.AI`)
- **Evidence for ranking:** Stored score 8.090: Hugging Face 10 upvotes (7.194 component points) and GitHub 5 stars (0.896); featured on Hugging Face Papers on 2026-12-09. [Hugging Face](https://huggingface.co/papers/2612.13675)
- **Claimed contribution:** With Qwen2.5-7B-Instruct, the authors report higher success than GRPO and PaW on ALFWorld and WebShop, and 40.6% fewer rollouts than GRPO to reach a target training success on ScienceWorld.
- **Caveat:** The authors’ method depends on hand-written environment-specific projections from structured state and does not directly apply when an environment exposes no such state.
- **Announcement type:** new submission, 2026-12-09 batch
- **Themes:** Agents & reasoning; Training & adaptation

### 8. [What Memory Do World Models Need?](https://arxiv.org/abs/2612.13504)
- **Abstract:** AptMem assigns video-world-model attention heads selective access to compressed long-range summaries, retained visual exemplars, or both.
- **Authors:** Mingxuan Cui, Shihua Zhang, Haiquan Lu, Xinchao Wang
- **arXiv:** `2612.13504v1` (published 2026-12-08T16:59:29Z; categories: `cs.CV`, `cs.AI`)
- **Evidence for ranking:** Stored score 8.052: Hugging Face 11 upvotes (7.455 component points), GitHub 1 star (0.347), and 1 cross-list (0.250); featured on Hugging Face Papers on 2026-12-09. [Hugging Face](https://huggingface.co/papers/2612.13504)
- **Claimed contribution:** The authors report that AptMem achieves higher aggregate quality than evaluated memory-reduction baselines and quality comparable to full-history KV on WBench, with lower latency and peak GPU memory in separate profiling.
- **Caveat:** The reported quality comparison is on WBench; the abstract does not establish transfer across other world-model backbones or environments.
- **Announcement type:** new submission, 2026-12-09 batch
- **Themes:** Multimodal & vision-language; Efficient inference & systems

## Trending Research Themes

- **Voice agents shift from turn-taking alone toward coordinated, asynchronous work.** Speak Early, Commit Late separates a speaking anchor from a reasoning producer and gates answer commitments; AmphionLive keeps an always-on frontend active while a backend agent works, receives interruptions, and handles tools. Both report latency/interaction trade-offs, but their benchmarks and architectures differ.
- **Agent progress is increasingly tested on whether improvements generalize or reduce interaction costs.** RSI-Exam hides the final evaluation inputs after an agent improves a working method; OSCP uses successful trajectory state changes as additional learning targets and reports fewer rollouts to a target success level. These are different interventions, not evidence of a single general solution to agent learning.
- **Visual generation is being evaluated for usable temporal/spatial structure, not only a single output frame.** WearAct tests garment interaction over a stream; AptMem addresses scene consistency on revisits; MetroMesh reconstructs metric-scale city geometry from sparse views. Together they highlight persistence, controllability, and missing-view completion as distinct challenges.
- **Category mix in this signal-led shortlist is broad but uneven:** three papers are primarily `cs.CV`, two `cs.CL`, two `cs.AI`, and one is primarily `q-bio.BM` but cross-listed to `cs.AI` and `cs.LG`. This describes the eight selected papers, not the full 693-paper corpus.

## Open Problems and Research Directions

- **Author-stated — voice-agent generalization and user experience:** Speak Early, Commit Late reports public English benchmark results, no listening study, and a 200-question pacing evaluation; AmphionLive reports a gap between synthetic and recorded human pauses and difficulty rejecting side-talk. A useful next study would evaluate both systems on held-out, multilingual spontaneous conversations with human judgments of interruption quality, perceived dead air, factual correctness, and recovery after interruptions.
- **Author-stated — reliable agent improvement under hidden inputs:** RSI-Exam finds every evaluated system loses score on hidden inputs and caps runs at 12 hours; OSCP requires access to structured state through environment-specific projections. Follow-up work could test whether learned state extraction preserves OSCP's rollout savings in environments without structured state, then measure improvement on private or post-run hidden tasks.
- **Author-stated — missing geometry and physical detail:** MetroMesh notes uncertainty in unobserved facades/courtyards, sensitivity to camera poses and depth, and loss of structures thinner than a voxel. An informative extension would vary view coverage and depth quality systematically, report uncertainty on unseen surfaces, and evaluate whether joint pose/geometry estimation recovers thin structures.
- **Author-stated — coverage and transfer:** RiboLoop evaluates RNA prediction assays, while AptMem reports WBench results; neither abstract establishes application-level or broad cross-backbone transfer. Test frozen representations on independent RNA experiments and AptMem on additional backbones and revisit-heavy environments before treating either result as broadly transferable.

## Takeaway

Today’s strongest visible signal clusters around interactive AI: voice agents that can keep a conversation moving while delegating or reasoning, and methods that make agent improvement more measurable. The practical gains are promising but remain benchmark-bound; hidden-input generalization, spontaneous human interaction, and transfer beyond the evaluated visual and RNA settings are still open.

## Method and sources

- **Window:** daily arXiv announcement batch announced 2026-12-09 at 01:00 UTC; eligible submissions/revisions from 2026-12-07 19:00 UTC through 2026-12-08 19:00 UTC. This uses the current batch, not a prior-batch fallback. Snapshot: 2026-12-09T08:36:57Z.
- **Corpus query:** `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`. The supplied signal file reports 693 arXiv candidates, 14 with attention, and successful collection for arXiv, Hugging Face, Hacker News, and arXiv lookups.
- **Ranking:** inferred from the supplied candidate scores and score components, ordered by stored composite score. For transparency, the collector’s raw weights are Hugging Face upvotes 3.0, Hacker News points 1.5, Hacker News comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, GitHub stars 0.5, and cross-lists 0.25. Each selected entry reports the raw attention signals and its component contributions. The eight selected entries’ stored components use Hugging Face, GitHub stars, and cross-list breadth; no selected entry’s score includes Hacker News or citation components. A zero score would mean no attention signal was found, not unimportance.
- **Verification:** all eight arXiv abstract pages were checked directly for title, author order, version/date, categories, and abstract. Full arXiv HTML was also inspected for the first three papers and relevant limitation sections for others where available. All eight are v1 new submissions, not revisions.
- **Unavailable source:** Semantic Scholar collection was unavailable for this run, so current citation counts and influential-citation signals could not corroborate ranking; they are not treated as zero. arXiv has no official trending chart, so this is a transparent, inferred attention ranking, not an official popularity list.
- **Selected primary pages:** [2612.12517](https://arxiv.org/abs/2612.12517), [2612.12838](https://arxiv.org/abs/2612.12838), [2612.13005](https://arxiv.org/abs/2612.13005), [2612.13700](https://arxiv.org/abs/2612.13700), [2612.13684](https://arxiv.org/abs/2612.13684), [2612.12434](https://arxiv.org/abs/2612.12434), [2612.13675](https://arxiv.org/abs/2612.13675), [2612.13504](https://arxiv.org/abs/2612.13504).
- **Attention source pages:** Hugging Face Papers pages linked under each paper’s ranking evidence; project/code references appear on the arXiv records where available.
