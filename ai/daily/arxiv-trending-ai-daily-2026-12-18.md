# AI | arXiv announcement batch 2026-12-18 — 12 inferred-trending papers

The strongest pattern today is embodied AI moving toward tougher evaluations of persistent worlds and real interaction, alongside practical work on agents that act more cheaply or locally. We’ll look at world and robot benchmarks, then agent systems, on-device inference, and faster visual/action generation. Global caveat: arXiv has no official trending chart; this is an inferred ordering from corroborated attention signals, with limited citation evidence for very recent papers.

## Top papers (ranked)

### 1. [WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238)
- **Abstract:** WorldAtlas unifies evaluation of persistent world-generation systems across image, video, 3D/4D, and interactive paradigms using 5,000 world specifications and tests for quality, consistency, physical plausibility, control, and memory.
- **Authors:** Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang et al.
- **arXiv:** `2612.29238v1` (published 2026-12-17T17:43:42Z; categories: `cs.CV`)
- **Evidence for ranking:** Hugging Face Papers lists 56 upvotes and 1 comment; the associated code repository lists 175 GitHub stars. Collector score 14.714 (weighted components: HF upvotes 12.129 + code stars 2.585), highest among candidates with attention in this batch. [HF Papers](https://huggingface.co/papers/2612.29238) · [code](https://github.com/OpenEnvision/WorldAtlas)
- **Claimed contribution:** The authors introduce a shared next-state protocol and audited metrics for comparing 44 models/variants across world-generation interfaces (arXiv abstract and paper, Sections 1 and 5).
- **Caveat:** The authors warn that proxy inputs for unsupported native controls can constrain what a system can express, so results under those substitutions reflect interface limits as well as generation capability (paper, benchmark protocol).
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Evaluation & benchmarks; Multimodal & vision-language

### 2. [ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices](https://arxiv.org/abs/2612.29160)
- **Abstract:** ESPA combines hierarchical expert caching, incremental context reuse, bounded search, and sandboxed authorization to run very large models locally, reporting a 1.6T-parameter model on a 24-GB-GPU laptop and a 748B model on a 12-GB phone.
- **Authors:** Zhixuan Liu, Ziyue Xu, Yixing Zhang, Zhuoyu Wu, Yufan Deng et al.
- **arXiv:** `2612.29160v1` (published 2026-12-17T17:08:15Z; categories: `cs.AI`)
- **Evidence for ranking:** Hugging Face Papers lists 63 upvotes and 1 comment; the collector records 20 GitHub stars. Collector score 13.999 (weighted components: HF upvotes 12.477 + code stars 1.522). [HF Papers](https://huggingface.co/papers/2612.29160)
- **Claimed contribution:** The authors propose an on-device assistant stack that reduces redundant model, context, and retrieval data movement while restricting sensitive-data access to user-authorized operations (arXiv abstract and paper, Sections 1 and 5).
- **Caveat:** The authors state that the evaluation does not measure answer correctness from retrieved passages, subsequent full-page fetches, or end-to-end model-in-the-loop latency; passage selection is lexical and search latency depends on external engines (paper, Limitations).
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Efficient inference & systems; Agents & reasoning

### 3. [ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](https://arxiv.org/abs/2612.28817)
- **Abstract:** ARC-AGI-3D benchmarks abstract-goal task execution across 12 scenes and 48 tasks, reporting a top-agent solve rate of 45.8% versus 88.1% for human participants and only 4/240 emergency successes.
- **Authors:** Haoyuan Chen, Shuo Liang, Hexin Wang, Yixing Ma, Zhongjie Lao et al.
- **arXiv:** `2612.28817v1` (published 2026-12-17T14:40:56Z; categories: `cs.RO`, `cs.AI`)
- **Evidence for ranking:** Hugging Face Papers lists 71 upvotes and 1 comment; the candidate is cross-listed in cs.AI and the collector records 4 GitHub stars. Collector score 13.885 (weighted components: HF upvotes 12.830 + code stars 0.805 + cross-list 0.250). [HF Papers](https://huggingface.co/papers/2612.28817) · [benchmark](https://www.cardinal-agi.com/benchmark/arc-agi-3d)
- **Claimed contribution:** The authors provide matched standard/abstract prompts and high-level/native control tracks to test rule discovery, planning, memory, transfer, and emergency response in simulated 3D environments (arXiv abstract and paper, Sections 1 and 5).
- **Caveat:** The authors used one public seed for the costly High-Level evaluation; the Native track currently demonstrates privileged-state replay rather than autonomous observation-only visuomotor benchmarking (paper, Limitations and outlook).
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Evaluation & benchmarks; Robotics & control

### 4. [Recurva: Explicit Recursive Self-Improvement via Nested Loops](https://arxiv.org/abs/2612.29132)
- **Abstract:** Recurva formalizes recursive self-improvement as nested, auditable improvement loops with separated visible feedback and sealed evaluation, and its Harness² case study improves CyberGym reproduction from 28.47% to 42.87% but shows no significant gain on Harvey LAB.
- **Authors:** Yilong Xu, Zilin Wang, Hangyu Ran, Shuangjie Fan, Zhuang Yu et al.
- **arXiv:** `2612.29132v1` (published 2026-12-17T16:56:37Z; categories: `cs.CL`)
- **Evidence for ranking:** Hugging Face Papers lists 47 upvotes and 1 comment; the collector records 32 GitHub stars. Collector score 13.362 (weighted components: HF upvotes 11.614 + code stars 1.748). [HF Papers](https://huggingface.co/papers/2612.29132)
- **Claimed contribution:** The authors contribute an algorithm-independent protocol with modular loop layers, held-out evaluation, hierarchical resource accounting, immutable snapshots, and persistent logs for testing whether an improver itself improves (arXiv abstract).
- **Caveat:** In the reported Harvey LAB case, objective online feedback is absent and baseline headroom is scarce; the authors also observe that inner-loop updates can overfit visible feedback without held-out generalization (arXiv abstract).
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 5. [PEAR-Go: Learning to Use Robots Efficiently](https://arxiv.org/abs/2612.29072)
- **Abstract:** PEAR-Go trains robot-use agents with verifiable atomic tasks and a thinking-allowance reward, then drops completed subtask context; the authors report lower training and inference costs with higher LIBERO and zero-shot RoboLab success.
- **Authors:** Zigeng Chen, Zhenxiong Tan, Ruonan Yu, Xinchao Wang
- **arXiv:** `2612.29072v1` (published 2026-12-17T16:26:37Z; categories: `cs.RO`)
- **Evidence for ranking:** Hugging Face Papers lists 40 upvotes and 2 comments; the collector records 50 GitHub stars. Collector score 13.107 (weighted components: HF upvotes 11.141 + code stars 1.966). [HF Papers](https://huggingface.co/papers/2612.29072) · [code](https://github.com/czg1225/PEAR-Go)
- **Claimed contribution:** The authors propose Atomic-Task Training, Thinking Allowance Reward, and Action-aware Context Dropping to reduce robot-agent training and inference costs (arXiv abstract).
- **Caveat:** The reported evidence is limited to LIBERO and zero-shot RoboLab; the abstract does not report deployment on physical robots, and the arXiv comment labels the work in progress.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Robotics & control; Training & adaptation; Efficient inference & systems

### 6. [COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks](https://arxiv.org/abs/2612.27404)
- **Abstract:** COOK-E evaluates long-horizon human–robot kitchen collaboration and reports that robot-human teams underperform humans working alone on average, with manipulation errors, planning gaps, and inference latency compounding.
- **Authors:** Jin Hyeon Kim, Seonghu Jeon, Hyunkoo Lee, Tongmin Kim, Junsu Kim et al.
- **arXiv:** `2612.27404v1` (published 2026-12-16T19:04:53Z; categories: `cs.RO`)
- **Evidence for ranking:** Hugging Face Papers lists 47 upvotes and 2 comments; the collector records 17 GitHub stars. Collector score 13.059 (weighted components: HF upvotes 11.614 + code stars 1.445). [HF Papers](https://huggingface.co/papers/2612.27404) · [project](https://worv-ai.github.io/COOK-E/)
- **Claimed contribution:** The authors introduce five collaborative kitchen tasks and an adaptive VLM-based partner, measuring completion, team efficiency, human burden, delayed time, robot contribution, and response (arXiv abstract).
- **Caveat:** The benchmark covers five kitchen tasks and uses an adaptive VLM/state-engine partner; the results do not establish performance across the broader range of human-robot collaboration settings.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Robotics & control; Evaluation & benchmarks

### 7. [AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?](https://arxiv.org/abs/2612.29408)
- **Abstract:** AutoCV-Bench tests whether frontier models can build deployable vision systems across 46 application problems; results reach human references on average but vary by agent setup, and hidden shifts, noisy labels, and multi-model pipelines remain difficult.
- **Authors:** Hanoona Rasheed, Mohammed Irfan Kurpath, Mohamed Atef Abouelhadid, Ankan Deria, Diaa Addeen Abuhani et al.
- **arXiv:** `2612.29408v1` (published 2026-12-17T18:54:49Z; categories: `cs.CV`)
- **Evidence for ranking:** Hugging Face Papers lists 39 upvotes and 2 comments; the collector records 32 GitHub stars. Collector score 12.815 (weighted components: HF upvotes 11.067 + code stars 1.748). [HF Papers](https://huggingface.co/papers/2612.29408)
- **Claimed contribution:** The authors compare end-to-end Independent CV Agents with models guiding a fixed coding agent, using six domains, expert references, and compute budgets (arXiv abstract).
- **Caveat:** The authors report that performance depends on problem formulation, visual representation, spatial decomposition, and adaptation; the benchmark results do not imply reliable autonomous vision engineering under hidden shifts or noisy labels.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Multimodal & vision-language

### 8. [Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction](https://arxiv.org/abs/2612.29005)
- **Abstract:** Agentic Behavioral Perception frames dyadic nonverbal analysis as active investigation and reports that co-evolved concise guidelines and tools improve discovery and attribution on held-out dialogues, while broad shift discovery and tight-budget salience ranking remain unresolved.
- **Authors:** Junjie Chen, Yanbin Hao, Pengyu Liu, Meng Wang
- **arXiv:** `2612.29005v1` (published 2026-12-17T15:58:28Z; categories: `cs.CL`, `cs.CV`)
- **Evidence for ranking:** Hugging Face Papers lists 39 upvotes and 1 comment; the paper is cross-listed in cs.CV and the collector records 5 GitHub stars. Collector score 12.213 (weighted components: HF upvotes 11.067 + code stars 0.896 + cross-list 0.250). [HF Papers](https://huggingface.co/papers/2612.29005) · [project](https://junjie-chen.info/agentic-behavioral-perception)
- **Claimed contribution:** The authors release DyadKit and SubtleLens and study cross-family transfer of evolved multimodal extraction and query harnesses (arXiv abstract).
- **Caveat:** The authors explicitly leave broad shift discovery and salience ranking under tight budgets unresolved; their evidence is based on held-out dialogues and tested model families.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Agents & reasoning; Multimodal & vision-language; Evaluation & benchmarks

### 9. [What Should Students of Machine Learning Still Learn?](https://arxiv.org/abs/2612.28743)
- **Abstract:** The author argues that machine-learning education should shift emphasis from producing analyses toward judging them, drawing on a census of 224 introductory AI/ML modules at 134 German public institutions.
- **Authors:** Jörg Frochte
- **arXiv:** `2612.28743v1` (published 2026-12-17T14:12:56Z; categories: `cs.CY`, `cs.LG`)
- **Evidence for ranking:** Hacker News listed the paper at 60 points and 60 comments; it is cross-listed in cs.LG. Collector score 10.527 (weighted components: HN points 6.166 + HN comments 4.111 + cross-list 0.250). This is the strongest discussion-based signal among the selected entries. [Hacker News](https://news.ycombinator.com/item?id=50948271)
- **Claimed contribution:** The author documents how pre-agent course handbooks assess interpretation, baselines, and practical work, and proposes principles for practical assessment when students can use agents (arXiv abstract).
- **Caveat:** The census is a snapshot of publicly documented introductory modules at German public institutions before agents became available; it is not a representative survey of all countries, institutions, or current curricula.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Evaluation & benchmarks; Training & adaptation

### 10. [StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130)
- **Abstract:** StereoGraft converts frozen text-to-video generators into stereo video generators by depth-guided branching and periodic view alignment, reporting improved stereo quality on Wan 2.1 and faster generation than the closest training-free baseline.
- **Authors:** Israel Ben David, Noam Issachar, Matan Levy, Dani Lischinski
- **arXiv:** `2612.29130v1` (published 2026-12-17T16:53:57Z; categories: `cs.CV`)
- **Evidence for ranking:** Hugging Face Papers lists 19 upvotes and 1 comment; the collector records 16 GitHub stars. Collector score 10.404 (weighted components: HF upvotes 8.987 + code stars 1.417). [HF Papers](https://huggingface.co/papers/2612.29130) · [project](https://www.ibendavid.com/stereograft/)
- **Claimed contribution:** The authors introduce a donor-chain sampling mechanism for shared surfaces and disoccluded regions and also apply it to video-to-stereo conversion (arXiv abstract).
- **Caveat:** Evaluation spans two video backbones, Wan 2.1 and LTX-2.3; the abstract does not establish generality across a wider range of generators or stereo displays.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Multimodal & vision-language; Efficient inference & systems

### 11. [DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising](https://arxiv.org/abs/2612.29037)
- **Abstract:** DirectAct replaces iterative denoising with direct single-pass action-chunk prediction and reports near-baseline control success across two model settings, including four real-world Franka tasks, while accelerating the action expert 7.74–9.47×.
- **Authors:** Yuanhao Guo, Junhao Tan, Hejun Zhang, Boxuan Dong, Bin Xiao et al.
- **arXiv:** `2612.29037v1` (published 2026-12-17T16:11:43Z; categories: `cs.RO`, `cs.LG`)
- **Evidence for ranking:** Hugging Face Papers lists 18 upvotes and 1 comment; the paper is cross-listed in cs.LG and the collector records 12 GitHub stars. Collector score 10.365 (weighted components: HF upvotes 8.833 + code stars 1.282 + cross-list 0.250). [HF Papers](https://huggingface.co/papers/2612.29037) · [code](https://github.com/iPPLab/DirectAct)
- **Claimed contribution:** The authors directly supervise full action chunks while preserving the conditioning backbone and action-expert architecture, avoiding noise sampling, velocity integration, and teacher distillation (arXiv abstract).
- **Caveat:** Results cover two model architectures and a bounded set of simulated benchmarks plus four Franka tasks; broader robot and task generality remains to be tested.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Robotics & control; Efficient inference & systems

### 12. [EMCoP: Efficient Multi-Task Cooperative Perception](https://arxiv.org/abs/2612.29142)
- **Abstract:** EMCoP uses one reinforcement-learning policy to coordinate feature sharing across cooperative-perception tasks, reporting up to 73% less communication than full sharing in V2X-Sim cooperative driving.
- **Authors:** Advait Gupta, Hasin Us Sami, Basak Guler, Hang Qiu, Srikanth Krishnamurthy
- **arXiv:** `2612.29142v1` (published 2026-12-17T17:01:25Z; categories: `cs.CV`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** Hugging Face Papers lists 15 upvotes and 1 comment; the paper is cross-listed in cs.LG and cs.RO and the collector records 8 GitHub stars. Collector score 9.917 (weighted components: HF upvotes 8.318 + code stars 1.099 + cross-lists 0.500). [HF Papers](https://huggingface.co/papers/2612.29142)
- **Claimed contribution:** The authors optimize communication jointly across tasks according to downstream path errors and collisions, reusing recently received information when it remains sufficient (arXiv abstract).
- **Caveat:** The abstract reports cooperative-driving experiments on V2X-Sim; it does not establish performance in real-world deployments or other cooperative-perception domains.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Robotics & control; Efficient inference & systems

## Trending Research Themes

- **Embodied evaluation is expanding beyond success-at-one-task.** WorldAtlas tests consistency and controllability over time; ARC-AGI-3D tests abstract goals, transfer, and emergencies; COOK-E measures collaboration and human burden. These works expose different gaps rather than establishing one shared benchmark standard.
- **Agents are increasingly treated as complete, inspectable systems.** Recurva isolates whether an improvement loop generalizes; AutoCV-Bench tests agents building vision pipelines; Agentic Behavioral Perception evolves the tools and guidelines used to inspect dyadic behavior. The methodological shift is toward auditing the harness and evidence path, not just final answer accuracy.
- **Efficiency is being optimized at multiple layers.** ESPA targets memory movement, context reuse, and retrieval; PEAR-Go cuts robot-agent training and context costs; DirectAct removes iterative action denoising; StereoGraft branches stereo views during generation; EMCoP budgets inter-agent communication. These are distinct approaches with task-specific evidence.
- **Category concentration is visible in this inferred top 12:** four papers have primary category `cs.RO`, four `cs.CV`, two `cs.CL`, one `cs.AI`, and one `cs.CY` (cross-listed in `cs.LG`). This is the selected ranking, not the category distribution of all 679 candidates. The ML-education paper is an isolated but strongly discussed cross-listed contribution, not evidence of a general curriculum trend.

## Open Problems and Research Directions

- **Open problem — robust, comparable embodied evaluation:** WorldAtlas finds persistent mismatches between visual quality and world consistency, while proxy controls can confound generation ability with interface limits; ARC-AGI-3D reports a single public seed and lacks autonomous observation-only Native-track evaluation. **Research direction —** test multi-seed, held-out control tasks across native and proxy interfaces, reporting both interface coverage and long-horizon physical/causal consistency (WorldAtlas; ARC-AGI-3D).
- **Open problem — system-level evidence for personal agents:** ESPA’s evaluation does not establish retrieved-answer correctness or model-in-the-loop latency. **Research direction —** measure end-to-end task success, tool calls, network delay, authorization behavior, and recovery under realistic user-approved workflows (ESPA).
- **Open problem — self-improvement can overfit visible feedback:** Recurva reports no significant gain in a setting without objective online feedback and observes inner-loop overfitting; Agentic Behavioral Perception leaves broad shift discovery and tight-budget salience ranking open. **Research direction —** build held-out task suites with calibrated feedback and test transfer across model families, tasks, budgets, and changing environments (Recurva; Agentic Behavioral Perception).
- **Open problem — robot efficiency results remain task-bounded:** PEAR-Go, DirectAct, and EMCoP report gains on specific simulation suites, model architectures, or a small physical-robot evaluation. **Research direction —** replicate with more robot embodiments and tasks, physical deployment, and matched compute/communication budgets (PEAR-Go; DirectAct; EMCoP).
- **Open problem — autonomous specialist construction remains brittle:** AutoCV-Bench identifies hidden distribution shifts, noisy labels, and trained multi-model pipelines as difficult; COOK-E finds that manipulation, planning, and latency failures compound in collaboration. **Research direction —** test joint robustness and recovery protocols under distribution shift, human interruptions, and time pressure rather than scoring only completed tasks (AutoCV-Bench; COOK-E).

## Takeaway

The strongest signal today is not a single new model family but a cluster of work making agentic and embodied systems measurable, controllable, and more efficient. The attention evidence favors this reading, but the ranking is a short-window proxy: benchmark results, system claims, and cross-domain transfer still need independent replication.

## Method and sources

- **Window:** 2026-12-16 19:00:00 UTC through 2026-12-17 19:00:00 UTC; announcement batch issued 2026-12-18 01:00:00 UTC. The report snapshot is 2026-12-19 03:08:53 UTC. Since the current date is Saturday, 2026-12-19, this daily report uses the prior announcement batch dated 2026-12-18.
- **Corpus:** `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; the supplied collector covered 679 candidates, with 38 carrying detected attention signals.
- **Signals:** Primary ranking evidence is `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-18.signals.json`. Candidates are ordered by its transparent score, with HF upvotes weighted 3.0, Hacker News points 1.5, HN comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. Each entry reports the actual attention values and score used; a zero score would mean no detected external attention, not that a paper is unimportant. Hugging Face collection (143 records), Hacker News collection (29), arXiv lookup (129), and the arXiv pool (679) were available. Semantic Scholar was unavailable in this snapshot (HTTP 429), so no citation totals or velocity were used.
- **Ranking interpretation:** The order is inferred, not official; arXiv has no official trending chart. It is not a most-read or most-downloaded ranking. Signal values are snapshot totals, not gains during the announcement window.
- **arXiv category query:** `cat:cs.AI OR cat:cs.LG OR cat:stat.ML OR cat:cs.CL OR cat:cs.CV OR cat:cs.RO OR cat:cs.NE OR cat:cs.MA`, sorted by submitted date descending.
- **Verification:** Each of the 12 selected entries was checked against its arXiv abstract page. The introductions/results/limitations of the top three PDFs were also read. Cross-listing and new-submission dates are taken from their arXiv pages and the supplied collector metadata.
- **Core category pages:** [cs.AI](https://arxiv.org/list/cs.AI/recent), [cs.LG](https://arxiv.org/list/cs.LG/recent), [stat.ML](https://arxiv.org/list/stat.ML/recent), [cs.CL](https://arxiv.org/list/cs.CL/recent), [cs.CV](https://arxiv.org/list/cs.CV/recent), [cs.RO](https://arxiv.org/list/cs.RO/recent), [cs.NE](https://arxiv.org/list/cs.NE/recent), [cs.MA](https://arxiv.org/list/cs.MA/recent).
