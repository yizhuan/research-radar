# AI | arXiv announcement batch 2026-12-18 — 12 inferred-trending papers

The strongest pattern is embodied AI moving toward tougher tests of persistent worlds, task execution, and human collaboration, alongside work on more efficient agents and inference. We’ll look at world and robot benchmarks, self-improving and multimodal agents, then local and faster systems. Global caveat: arXiv has no official trending chart; this ordering is inferred from available attention signals, while citation evidence is limited for these very recent papers.

## Top papers (ranked)

### 1. [WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238)
- **Abstract:** WorldAtlas unifies evaluation of persistent world-generation systems with thousands of world specifications and tests for visual quality, temporal consistency, physical plausibility, controllability, and memory across 44 models/variants.
- **Authors:** Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang et al.
- **arXiv:** `2612.29238v1` (published 2026-12-17T17:43:42Z; categories: `cs.CV`)
- **Evidence for ranking:** Collector score 14.824 (highest in the candidate pool); Hugging Face Papers showed 58 upvotes and 3 comments, and the linked code repository had 177 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.29238) · [code](https://github.com/OpenEnvision/WorldAtlas)
- **Claimed contribution:** The authors introduce a shared next-state protocol and audited measures for comparing world-generation paradigms, including long-horizon revisitation tests (arXiv abstract).
- **Caveat:** Across 19 systems tested at 30 and 60 seconds, strict action accuracy fell for 18 and rendering recovery for 17, indicating substantial long-rollout degradation in the authors’ evaluation (arXiv abstract).
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Evaluation & benchmarks; Robotics & control

### 2. [ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](https://arxiv.org/abs/2612.28817)
- **Abstract:** ARC-AGI-3D evaluates abstract-goal task execution in simulated 3D environments; the top agent solved 45.8% of independent variants compared with 88.1% for human participants, and agents solved only 4 of 240 emergency cases.
- **Authors:** Haoyuan Chen, Shuo Liang, Hexin Wang, Yixing Ma, Zhongjie Lao et al.
- **arXiv:** `2612.28817v1` (published 2026-12-17T14:40:56Z; categories: `cs.RO`, `cs.AI`)
- **Evidence for ranking:** Collector score 14.438; Hugging Face Papers showed 83 upvotes and 3 comments, the candidate is cross-listed in `cs.AI`, and its project repository had 5 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.28817) · [benchmark](https://www.cardinal-agi.com/benchmark/arc-agi-3d)
- **Claimed contribution:** The authors provide matched standard and abstract prompts, plus high-level and native-control tracks, to probe rule discovery, planning, memory, transfer, and emergency response (arXiv abstract).
- **Caveat:** Emergency handling remains weak in the reported test, and autonomous visuomotor benchmarking on the Native track remains open; the reported Native results use privileged-state replay (arXiv abstract).
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Robotics & control

### 3. [ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices](https://arxiv.org/abs/2612.29160)
- **Abstract:** ESPA combines expert caching, incremental context reuse, bounded retrieval, and sandboxed permissions to run very large models locally, reporting a 1.6-trillion-parameter model on a laptop and a 748-billion-parameter model on a phone.
- **Authors:** Zhixuan Liu, Ziyue Xu, Yixing Zhang, Zhuoyu Wu, Yufan Deng et al.
- **arXiv:** `2612.29160v1` (published 2026-12-17T17:08:15Z; categories: `cs.AI`)
- **Evidence for ranking:** Collector score 14.268; Hugging Face Papers showed 67 upvotes and 3 comments, and the linked code repository had 24 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.29160)
- **Claimed contribution:** The authors propose LUMI expert caching, Log-Structured Context, and FusedSearch to reduce redundant model, context, and retrieval data movement while limiting access to sensitive data (arXiv abstract).
- **Caveat:** The headline performance claims in the abstract are tied to the specified laptop and phone configurations; broader device coverage is not established there.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Efficient inference & systems; Safety & alignment; Retrieval & knowledge

### 4. [Recurva: Explicit Recursive Self-Improvement via Nested Loops](https://arxiv.org/abs/2612.29132)
- **Abstract:** Recurva makes recursive self-improvement auditable through nested loops that separate visible feedback from held-out evaluation; its Harness² case study improves CyberGym reproduction from 28.47% to 42.87% but shows no significant gain on Harvey LAB.
- **Authors:** Yilong Xu, Zilin Wang, Hangyu Ran, Shuangjie Fan, Zhuang Yu et al.
- **arXiv:** `2612.29132v1` (published 2026-12-17T16:56:37Z; categories: `cs.CL`)
- **Evidence for ranking:** Collector score 13.687; Hugging Face Papers showed 50 upvotes and 2 comments, and the linked code repository had 43 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.29132)
- **Claimed contribution:** The authors contribute an algorithm-independent nested-loop protocol with sealed evaluation, resource accounting, immutable snapshots, and event logs for testing whether an improvement mechanism itself improves (arXiv abstract).
- **Caveat:** The authors report that inner-loop updates can overfit visible feedback without generalizing to held-out tasks; their Harvey LAB result also had no objective online feedback and little baseline headroom (arXiv abstract).
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Training & adaptation

### 5. [PEAR-Go: Learning to Use Robots Efficiently](https://arxiv.org/abs/2612.29072)
- **Abstract:** PEAR-Go trains robot-use agents with verifiable atomic tasks and a thinking-allowance reward, then drops completed-subtask context; the authors report lower training and inference costs alongside higher success on LIBERO and zero-shot RoboLab.
- **Authors:** Zigeng Chen, Zhenxiong Tan, Ruonan Yu, Xinchao Wang
- **arXiv:** `2612.29072v1` (published 2026-12-17T16:26:37Z; categories: `cs.RO`)
- **Evidence for ranking:** Collector score 13.589; Hugging Face Papers showed 46 upvotes and 3 comments, and the linked code repository had 58 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.29072) · [code](https://github.com/czg1225/PEAR-Go)
- **Claimed contribution:** The authors propose Atomic-Task Training, Thinking Allowance Reward, and Action-aware Context Dropping to reduce robot-agent training and inference costs (arXiv abstract).
- **Caveat:** The abstract reports results on LIBERO and RoboLab, not physical-robot deployment; the arXiv comment describes the work as in progress.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Robotics & control; Training & adaptation; Efficient inference & systems

### 6. [AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?](https://arxiv.org/abs/2612.29408)
- **Abstract:** AutoCV-Bench tests frontier models building deployable vision systems across 46 application problems; the authors report average performance reaching human references, while results vary with the agent setup and hidden shifts, noisy labels, and multi-model pipelines remain difficult.
- **Authors:** Hanoona Rasheed, Mohammed Irfan Kurpath, Mohamed Atef Abouelhadid, Ankan Deria, Diaa Addeen Abuhani et al.
- **arXiv:** `2612.29408v1` (published 2026-12-17T18:54:49Z; categories: `cs.CV`)
- **Evidence for ranking:** Collector score 13.495; Hugging Face Papers showed 47 upvotes and 4 comments, and the linked code repository had 42 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.29408)
- **Claimed contribution:** The authors compare end-to-end Independent CV Agents with models guiding a fixed coding agent across six domains, using expert references and compute budgets (arXiv abstract).
- **Caveat:** The authors identify hidden shifts, noisy labels, and trained multi-model pipelines as hard cases; scores also depend on problem formulation, visual representations, spatial decomposition, and adaptation (arXiv abstract).
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Multimodal & vision-language

### 7. [COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks](https://arxiv.org/abs/2612.27404)
- **Abstract:** COOK-E evaluates long-horizon human–robot kitchen collaboration and reports that robot-human teams underperform humans working alone on average, with manipulation errors, planning gaps, and inference latency compounding.
- **Authors:** Jin Hyeon Kim, Seonghu Jeon, Hyunkoo Lee, Tongmin Kim, Junsu Kim et al.
- **arXiv:** `2612.27404v1` (published 2026-12-16T19:04:53Z; categories: `cs.RO`)
- **Evidence for ranking:** Collector score 13.267; Hugging Face Papers showed 50 upvotes and 3 comments, and the linked project repository had 18 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.27404) · [project](https://worv-ai.github.io/COOK-E/)
- **Claimed contribution:** The authors introduce five collaborative kitchen tasks and an adaptive VLM-based partner, measuring task completion, team efficiency, human burden, delayed time, robot contribution, and response (arXiv abstract).
- **Caveat:** The evaluation centers on five kitchen tasks and an adaptive VLM/state-engine partner; it does not establish performance across the wider range of human–robot collaboration settings.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Robotics & control; Evaluation & benchmarks

### 8. [Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction](https://arxiv.org/abs/2612.29005)
- **Abstract:** This work frames nonverbal analysis in dyadic conversation as active investigation and reports that co-evolved guidelines and tools improve discovery and attribution on held-out dialogues, while broad shift discovery and tight-budget salience ranking remain unresolved.
- **Authors:** Junjie Chen, Yanbin Hao, Pengyu Liu, Meng Wang
- **arXiv:** `2612.29005v1` (published 2026-12-17T15:58:28Z; categories: `cs.CL`, `cs.CV`)
- **Evidence for ranking:** Collector score 12.776; Hugging Face Papers showed 42 upvotes and 2 comments, the paper is cross-listed in `cs.CV`, and its project repository had 11 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.29005) · [project](https://junjie-chen.info/agentic-behavioral-perception)
- **Claimed contribution:** The authors build DyadKit and SubtleLens and study transfer of evolved multimodal extraction and query workflows across held-out model families (arXiv abstract).
- **Caveat:** The authors explicitly leave broad shift discovery and salience ranking under tight budgets unresolved; the reported evidence is based on held-out dialogues and tested model families.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Agents & reasoning; Multimodal & vision-language; Evaluation & benchmarks

### 9. [StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130)
- **Abstract:** StereoGraft turns frozen text-to-video models into stereo generators through depth-guided branching and periodic view alignment, reporting improved stereo quality on Wan 2.1 and faster text-to-stereo generation than the closest training-free baseline.
- **Authors:** Israel Ben David, Noam Issachar, Matan Levy, Dani Lischinski
- **arXiv:** `2612.29130v1` (published 2026-12-17T16:53:57Z; categories: `cs.CV`)
- **Evidence for ranking:** Collector score 10.878; Hugging Face Papers showed 22 upvotes and 2 comments, and the linked project repository had 18 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.29130) · [project](https://www.ibendavid.com/stereograft/)
- **Claimed contribution:** The authors introduce a donor-chain sampling mechanism to align shared surfaces while retaining the right view’s predictions in disoccluded regions, and also apply it to video-to-stereo conversion (arXiv abstract).
- **Caveat:** The abstract reports experiments on Wan 2.1 and LTX-2.3; generality across other video generators is not established by those tests.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Multimodal & vision-language; Efficient inference & systems

### 10. [What Should Students of Machine Learning Still Learn?](https://arxiv.org/abs/2612.28743)
- **Abstract:** The author argues that machine-learning education should shift emphasis from producing analyses toward judging them, drawing on a census of 224 introductory AI/ML modules at 134 German public institutions.
- **Authors:** Jörg Frochte
- **arXiv:** `2612.28743v1` (published 2026-12-17T14:12:56Z; categories: `cs.CY`, `cs.LG`)
- **Evidence for ranking:** Collector score 10.677; Hacker News showed 65 points and 62 comments, and the paper is cross-listed in `cs.LG`. This is the strongest Hacker News signal among the selected papers. [Hacker News discussion](https://news.ycombinator.com/item?id=50948271)
- **Claimed contribution:** The author surveys how pre-agent course handbooks assess interpretation, baselines, and practical work, then proposes principles for practical assessment when students can use agents (arXiv abstract).
- **Caveat:** The census concerns publicly documented introductory modules at German public institutions before agents became available; it is not a survey of all countries, institutions, or current curricula.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Evaluation & benchmarks; Agents & reasoning

### 11. [DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising](https://arxiv.org/abs/2612.29037)
- **Abstract:** DirectAct replaces iterative denoising with direct single-pass action-chunk prediction and reports near-baseline control success across two model settings, including four real-world Franka tasks, while accelerating the action expert by 7.74–9.47×.
- **Authors:** Yuanhao Guo, Junhao Tan, Hejun Zhang, Boxuan Dong, Bin Xiao et al.
- **arXiv:** `2612.29037v1` (published 2026-12-17T16:11:43Z; categories: `cs.RO`, `cs.LG`)
- **Evidence for ranking:** Collector score 10.557; Hugging Face Papers showed 19 upvotes and 2 comments, the paper is cross-listed in `cs.LG`, and its code repository had 13 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.29037) · [code](https://github.com/iPPLab/DirectAct)
- **Claimed contribution:** The authors directly supervise full action chunks while retaining the backbone and action-expert architecture, avoiding iterative noise sampling and denoising (arXiv abstract).
- **Caveat:** Results cover two model architectures, several simulation benchmarks, and four Franka tasks; broader robot and task generality remains to be tested.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Robotics & control; Efficient inference & systems; Training & adaptation

### 12. [EMCoP: Efficient Multi-Task Cooperative Perception](https://arxiv.org/abs/2612.29142)
- **Abstract:** EMCoP uses one reinforcement-learning policy to coordinate information sharing across cooperative-perception tasks, reporting up to 73% lower communication volume than full sharing in V2X-Sim cooperative driving.
- **Authors:** Advait Gupta, Hasin Us Sami, Basak Guler, Hang Qiu, Srikanth Krishnamurthy, Amit Roy-Chowdhury
- **arXiv:** `2612.29142v1` (published 2026-12-17T17:01:25Z; categories: `cs.CV`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** Collector score 10.322; Hugging Face Papers showed 17 upvotes and 2 comments, the paper is cross-listed in `cs.LG` and `cs.RO`, and its code repository had 9 stars. [Hugging Face Papers](https://huggingface.co/papers/2612.29142)
- **Claimed contribution:** The authors optimize communication jointly across tasks according to downstream path errors and collisions, reusing recent information when it remains sufficient (arXiv abstract).
- **Caveat:** The abstract reports cooperative-driving experiments on V2X-Sim; performance in physical deployments or other cooperative-perception domains is not established there.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Robotics & control; Efficient inference & systems

## Trending Research Themes

- **Embodied evaluation is expanding beyond single-task success.** WorldAtlas probes persistence, control, and recovery over time; ARC-AGI-3D tests abstract goals, transfer, and emergencies; COOK-E evaluates collaboration and human burden. These are complementary tests, not one converged benchmark standard.
- **Agent research is becoming more system- and process-aware.** Recurva isolates whether an improvement loop generalizes; AutoCV-Bench tests agents building vision pipelines; SubtleLens evolves the tools and guidelines used in multimodal behavioral analysis. The methodological emphasis is on auditing the harness and evidence path, not only scoring final answers.
- **Efficiency is being attacked at different layers.** ESPA targets memory movement and context reuse; PEAR-Go cuts robot-agent training and context costs; DirectAct removes iterative action denoising; StereoGraft branches stereo views during generation; EMCoP budgets inter-agent communication. These methods solve distinct bottlenecks and have task-specific evidence.
- **Selected-paper category concentration:** four entries have primary category `cs.RO`, four `cs.CV`, two `cs.CL`, one `cs.AI`, and one `cs.CY` (cross-listed in `cs.LG`). This is the composition of the selected 12, not the full 679-paper pool. The ML-education paper is a strongly discussed but isolated cross-listed result, not evidence of a general curriculum trend.

## Open Problems and Research Directions

- **Open problem — robust, comparable embodied evaluation:** WorldAtlas reports divergence between visual quality and world consistency, with action fidelity and scene recovery degrading over longer rollouts; ARC-AGI-3D reports very weak emergency performance and leaves autonomous visuomotor evaluation open. **Research direction —** test multi-seed, held-out tasks across native and proxy interfaces, measuring interface coverage and long-horizon physical consistency (WorldAtlas; ARC-AGI-3D).
- **Open problem — self-improvement can overfit visible feedback:** Recurva reports that inner-loop updates may fail to generalize, while SubtleLens leaves broad shift discovery and tight-budget salience ranking unresolved. **Research direction —** evaluate on sealed task suites with calibrated feedback and measure transfer across model families, tasks, and budgets (Recurva; SubtleLens).
- **Open problem — robot efficiency evidence remains task-bounded:** PEAR-Go, DirectAct, and EMCoP report gains on specific simulation suites, model architectures, or limited physical-robot tasks. **Research direction —** replicate across additional embodiments and tasks with matched compute and communication budgets, including sustained physical deployment (PEAR-Go; DirectAct; EMCoP).
- **Open problem — autonomous specialist construction remains brittle:** AutoCV-Bench identifies hidden shifts, noisy labels, and trained multi-model pipelines as difficult; COOK-E finds that manipulation, planning, and latency failures compound in collaboration. **Research direction —** test recovery under distribution shift, human interruptions, and time pressure rather than relying only on completed-task scores (AutoCV-Bench; COOK-E).
- **Open problem — local assistant performance is configuration-specific in the reported abstract:** ESPA gives results for a particular laptop GPU and phone memory setup. **Research direction —** reproduce performance across consumer devices and measure end-to-end answer quality, latency, and permission handling under realistic user-authorized workflows (ESPA).

## Takeaway

The strongest signal is not one new model family but a cluster of efforts to make embodied and agentic systems measurable, controllable, and cheaper to run. Attention evidence is strongest for those systems and benchmarks, but the ranking is short-window and citation-light; claims about transfer and deployment remain uncertain without independent replication.

## Method and sources

- **Window:** 2026-12-16 19:00:00 UTC through 2026-12-17 19:00:00 UTC; announcement issued 2026-12-18 01:00:00 UTC. Snapshot: 2026-12-20 03:06:38 UTC; the supplied signals file was generated at 2026-12-20 03:05:01 UTC. This daily report uses the latest supplied prior announcement batch, dated 2026-12-18.
- **Corpus:** `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; the supplied collector covered 679 candidates, of which 38 had detected external attention. The top 12 eligible candidates are ordered by the supplied collector score, deduplicated by arXiv ID; all selected entries are new submissions, not revisions.
- **Ranking evidence:** The supplied file is `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-18.signals.json`. Its disclosed component weights are HF upvotes 3.0, Hacker News points 1.5, HN comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. Each entry gives its collector score and the actual attention signals used. A zero score means no detected external attention, not that a paper is unimportant. The ranking is inferred; arXiv has no official trending chart, and this is not a most-read or most-downloaded list. Signal totals are a snapshot, not gains during this window.
- **Source availability:** The collector reported arXiv, Hugging Face, and Hacker News signals available. Semantic Scholar citation data was unavailable in the supplied signals (the collector recorded HTTP 429), so citation totals and velocity were not used. `web_extract` was unavailable because the configured extraction backend was search-only; all 12 selected arXiv abstract pages were instead fetched directly and checked for title, version, submission date, author metadata, and full abstract. PDF downloads for the top three succeeded, but PDF text extraction was not practical in this environment, so their body sections were not used; claims above rely on verified abstracts and the signal file.
- **arXiv query:** `cat:cs.AI OR cat:cs.LG OR cat:stat.ML OR cat:cs.CL OR cat:cs.CV OR cat:cs.RO OR cat:cs.NE OR cat:cs.MA`, sorted by submitted date descending.
- **Core recent pages:** [cs.AI](https://arxiv.org/list/cs.AI/recent), [cs.LG](https://arxiv.org/list/cs.LG/recent), [stat.ML](https://arxiv.org/list/stat.ML/recent), [cs.CL](https://arxiv.org/list/cs.CL/recent), [cs.CV](https://arxiv.org/list/cs.CV/recent), [cs.RO](https://arxiv.org/list/cs.RO/recent), [cs.NE](https://arxiv.org/list/cs.NE/recent), [cs.MA](https://arxiv.org/list/cs.MA/recent).
