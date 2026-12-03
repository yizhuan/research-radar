# arXiv Trending AI — Daily — 2026-12-03

AI | arXiv announcement batch: 2026-12-03 | 10 notable recent papers. The clearest pattern is embodied/VLA systems, alongside coding-agent training and evaluation; this report covers those methods, their reported evidence, and remaining gaps. arXiv publishes no official trending chart: this is an inferred ordering, and the available attention/citation evidence is limited (no selected-paper HF/HN activity was recorded, and Semantic Scholar was unavailable).

## Top papers (ranked)

### 1. [KPG: Kalman Policy Gradient](https://arxiv.org/abs/2612.03626)
- **Abstract:** KPG uses Kalman-filter recursion to estimate a policy-gradient preconditioner, with the authors reporting equivalence to the Natural Policy Gradient direction, convergence guarantees, and MuJoCo results against established baselines.
- **Authors:** Hossein Abdi, Parsa Ghezelbash, Angelo Cangelosi, Mingfei Sun
- **arXiv:** `2612.03626v1` (published 2026-12-02 11:10:33 UTC; categories: `cs.LG`, `cs.AI`, `cs.RO`, `eess.SY`, `stat.ML`)
- **Evidence for ranking:** The collected signal score is 1.00, entirely from 4 cross-lists (weight 0.25 each). No HF-upvote or HN point/comment value was recorded for this paper; the placement therefore reflects cross-list breadth, not measured readership.
- **Claimed contribution:** The authors claim the recursive update is mathematically equivalent to the Natural Policy Gradient direction and prove stationary and, under stated regularity assumptions, global convergence bounds; the abstract reports MuJoCo comparisons with TRPO, PPO, K-FAC, and Diagonal Fisher.
- **Caveat:** The empirical evidence described in the abstract is on MuJoCo benchmarks; generalization to other environments is not established there.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Training & adaptation; Robotics & control

### 2. [SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models](https://arxiv.org/abs/2612.03522)
- **Abstract:** SnapAct compresses visual anchors and intervening robot actions into visual-action tokens so a VLA policy can use its interaction history with less memory overhead.
- **Authors:** Lufang Chiang, Yu-Cheng Lin, Kang-Shuo Li, Chi-Pin Huang, Fu-En Yang, Yu-Chiang Frank Wang
- **arXiv:** `2612.03522v1` (published 2026-12-02 09:50:04 UTC; categories: `cs.CV`, `cs.AI`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each); no HF/HN activity value was recorded. This is a cross-list/relevance signal, not independent popularity evidence.
- **Claimed contribution:** The authors report two long-horizon memory-benchmark experiments, claiming up to 12.8× lower computation and 49× lower storage than state-of-the-art memory methods, with action tokens that can be decoded back into actions.
- **Caveat:** The abstract reports results on two memory benchmarks; performance outside those settings remains unestablished by the reported evidence.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Robotics & control; Multimodal & vision-language; Efficient inference & systems

### 3. [ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents](https://arxiv.org/abs/2612.03336)
- **Abstract:** ProgramGen converts real repositories into validated forward- and reverse-engineering tasks and trajectories for training and evaluating long-horizon coding agents.
- **Authors:** Conghao Xiong, Chaofan Tao, Jierun Chen, Yuxin Jiang, Ruoyu Wang et al.
- **arXiv:** `2612.03336v1` (published 2026-12-02 07:43:06 UTC; categories: `cs.SE`, `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each); no HF/HN activity value was recorded. The paper is cross-listed across AI, language, and software engineering; attention/popularity was not measured for it in the pool.
- **Claimed contribution:** The authors report that training with 2,585 trajectories improved Qwen3.8-27B pass rates on NL2Repo and ProgramBench, with additional gains on SWE-related benchmarks.
- **Caveat:** The abstract quantifies training gains for one model family; it does not establish comparable effects across other agent/model configurations.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Data & synthetic data

### 4. [EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents](https://arxiv.org/abs/2612.03276)
- **Abstract:** EmbodiEvo represents experiences and their relations in a graph, then uses execution feedback to compose and jointly revise them as embodied tasks and environments change.
- **Authors:** Zhifeng Gu, Ying Chen, Zhe Hu, Rui Jiang, Zhengjie Zhang et al.
- **arXiv:** `2612.03276v1` (published 2026-12-02 06:51:26 UTC; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each); no HF/HN activity value was recorded. Its cross-list breadth spans robotics, AI, vision, and machine learning.
- **Claimed contribution:** The authors report higher held-out task success than their strongest baselines by 9.0%, 5.7%, and 10.0% on EB-Habitat, EB-ALFRED, and EmbodiedCLBench, respectively.
- **Caveat:** The abstract's evidence is benchmark-based; it does not describe validation on physical robots or establish transfer beyond those benchmarks.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Agents & reasoning; Robotics & control

### 5. [Not Where You Think: Which Steps Matter to Robot Policies](https://arxiv.org/abs/2612.03212)
- **Abstract:** Across closed-loop robot-policy task suites, the authors find that perturbations during approach can reduce success more than perturbations at contact, while corrections are hardest to learn near grasping.
- **Authors:** Haoyun Yang, Ziheng Huang, Ruixi Zhou, Junhao Wu, Xueyang Zhou et al.
- **arXiv:** `2612.03212v1` (published 2026-12-02 05:48:59 UTC; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each); no HF/HN activity value was recorded. Cross-list breadth and direct relevance to robot-policy reliability support inclusion, not a claim of demonstrated popularity.
- **Claimed contribution:** The authors report intervention tests across eight task suites and four benchmarks, finding larger success losses from approach-phase pushes than from contact-phase pushes in six suites, and link this to slow closed-loop recovery and gripper timing.
- **Caveat:** The causal perturbation evidence is generated through simulator-state branches and policy correction windows; transfer of the measured phase effects to physical deployments is not established by the abstract.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Robotics & control; Evaluation & benchmarks

### 6. [Actions Without Reasons: Filling the Reasoning Gap in a Large-Scale Public Dataset of Real Coding-Agent Trajectories](https://arxiv.org/abs/2612.02919)
- **Abstract:** The paper synthesizes action-grounded rationales for coding-agent trajectories and tests whether adding them improves language-model measures on held-out real-thinking data.
- **Authors:** Qin Wang, Afsoun Owji, Hang Yin, Guangyi Liu
- **arXiv:** `2612.02919v1` (published 2026-12-02 00:20:14 UTC; categories: `cs.AI`, `cs.CL`, `cs.LG`, `cs.SE`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each); no HF/HN activity value was recorded. Its placement uses the collected cross-list breadth only.
- **Claimed contribution:** The authors report a 20,000-session dataset and an action-grounded rationale synthesis method; on a matched-budget 7B student, synthesized rationales improved held-out action log-probability by 3.9% on average across seed pairs.
- **Caveat:** The authors explicitly state that the reported metrics are proxies, no downstream benchmark was run, and the rationale-selection step was not tested in isolation.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Agents & reasoning; Data & synthetic data; Evaluation & benchmarks

### 7. [Imagine Before You Answer: Inference-Time Planning for Multi-Turn Dialogue](https://arxiv.org/abs/2612.02814)
- **Abstract:** The method uses simulated future turns, a user simulator, and a conversation-level value function to select a response based on its expected effect on the dialogue rather than its isolated quality.
- **Authors:** Fatemeh Fardno, Vishesh Prasad, Arindam Banerjee
- **arXiv:** `2612.02814v1` (published 2026-12-01 21:46:51 UTC; categories: `cs.CL`, `cs.AI`, `cs.LG`, `eess.SY`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each); no HF/HN activity value was recorded. Cross-list breadth is the only per-paper ranking signal available.
- **Claimed contribution:** The authors evaluate imagined-conversation planning on PRISM and ColBench against direct sampling and Best-of-K, reporting preliminary evidence that lookahead can improve response selection and that outcomes depend on the planning objective.
- **Caveat:** Results are described as preliminary and use LLM-based evaluators; effectiveness depends on the selected planning objective and simulated conversational outcomes.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 8. [Auditing VideoQA Benchmarks](https://arxiv.org/abs/2612.02628)
- **Abstract:** The authors audit VideoQA items for answer correctness and whether video evidence is actually needed, reporting that 20% to over 50% of audited samples fail at least one check and that clean subsets can change model rankings.
- **Authors:** Hao-Tang Tsui, Zhiqiu Lin, Isaac Li, Jean de Dieu Nyandwi, Siyuan Cen et al.
- **arXiv:** `2612.02628v1` (published 2026-12-01 19:08:37 UTC; categories: `cs.CV`, `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each); no HF/HN activity value was recorded. Its placement is supported by cross-category relevance to vision, language, and AI evaluation.
- **Claimed contribution:** The authors introduce a multi-check audit protocol, report that benchmark leaderboards can change on cleaned subsets, and say their VidCheck model detects problematic samples at 0.77–0.91 AUROC across checks.
- **Caveat:** The reported failure rates concern the audited benchmark samples; they should not be read as prevalence estimates for all VideoQA data or deployments.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Evaluation & benchmarks; Multimodal & vision-language

### 9. [Rethinking Active Perception with Passive VLMs](https://arxiv.org/abs/2612.03306)
- **Abstract:** A frozen VLM is prompted to identify missing evidence, predict what camera or interaction actions will reveal, and decide when to answer, without separate active-perception training.
- **Authors:** Sangoh Lee, Sangwoo Mo, Wook-Shin Han
- **arXiv:** `2612.03306v1` (published 2026-12-02 07:19:59 UTC; categories: `cs.CV`, `cs.AI`, `cs.RO`)
- **Evidence for ranking:** Signal score 0.50 from 2 cross-lists (0.25 each); no HF/HN activity value was recorded. This is a lower cross-list tier than ranks 1–8; it is included for its direct relevance to embodied multimodal interaction, not because popularity was demonstrated.
- **Claimed contribution:** The authors report results on 17 tasks and 2,420 ESI-Bench questions and a physical mobile manipulator; Qwen reaches 66.9% accuracy on 160 physical questions, compared with 24.4% from the initial view and 71.9% using human-captured oracle views.
- **Caveat:** The abstract reports a single physical platform and 160 physical questions; it also says many remaining errors occur despite sufficient evidence or because the model stops too early.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Multimodal & vision-language; Robotics & control; Agents & reasoning

### 10. [DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring](https://arxiv.org/abs/2612.03206)
- **Abstract:** DoG restructures an agent's linear execution trace as a dependency graph linking its answer to intermediate reasoning and tool outputs, then uses that graph to estimate confidence.
- **Authors:** Hyunjun Jeon, Dongha Lim, Kunwoong Kim, Daewon Choi, Jinwoo Shin
- **arXiv:** `2612.03206v1` (published 2026-12-02 05:39:32 UTC; categories: `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.50 from 2 cross-lists (0.25 each); no HF/HN activity value was recorded. It ranks below the three-cross-list group and is included for agent-reliability relevance, not a popularity claim.
- **Claimed contribution:** The authors evaluate on GAIA, GPQA, and HLE, reporting calibration competitive with or better than prior methods when the calibrator is fit for each model/tool setting; they also report that trajectory ranking transfers without refitting.
- **Caveat:** The abstract conditions calibration across backbones and tool settings on fitting the calibrator in each setting; the stated no-refit transfer result concerns ranking trajectories, not calibration.
- **Announcement type:** new submission, 2026-12-03 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Safety & alignment

## Trending Research Themes

- Embodied policies are being developed as history-aware, adaptive systems rather than one-shot mappings: SnapAct stores visual-action history; EmbodiEvo revises reusable experience graphs; Not Where You Think measures phase-specific failure and correction; Rethinking Active Perception uses interaction to acquire missing evidence. This cluster is a clear recurring topic in the selected set, not evidence of a field-wide breakthrough.
- Coding-agent work is shifting toward the training/evaluation substrate: ProgramGen constructs executable repository tasks, while Actions Without Reasons examines missing rationale supervision in real-world trajectories. Their claims differ—benchmark pass rates versus proxy language-model measures—and should not be conflated.
- Evaluation and reliability recur across modalities. Auditing VideoQA questions benchmark validity; DoG evaluates confidence over tool-using agent traces; Not Where You Think probes the causal timing of robot errors. The methodological shift is toward auditing intermediate evidence and failure mechanisms, not just comparing final scores.
- Policy learning appears at two levels: KPG contributes a recursive preconditioner with theoretical guarantees, while Imagine Before You Answer moves optimization to inference-time multi-turn choice. These are related by sequential decision-making, but address different objectives and are not directly comparable.
- The 150-record candidate subset is concentrated in `cs.CV` (31) and `cs.LG` (29), followed by `cs.RO` (17), `cs.AI` (14), and `cs.CL` (12); these counts describe the collector's candidate subset, not the full arXiv corpus or a popularity ranking.

## Open Problems and Research Directions

- Open problem (author-stated): Actions Without Reasons notes that its perplexity and action-log-probability measures are proxies, with no downstream benchmark and no isolated test of rationale selection. Follow-up: run matched-budget agent tasks with rationale ablations, blinded rationale quality checks, and outcome measures such as task completion and error recovery. [Actions Without Reasons](https://arxiv.org/abs/2612.02919)
- Open problem (author-reported): Imagine Before You Answer finds that planning effectiveness depends on its objective and uses LLM-based evaluation. Follow-up: compare simulated-user objectives against consented human multi-turn studies, measuring clarification quality, task completion, and turn cost under controlled ambiguity. [Imagine Before You Answer](https://arxiv.org/abs/2612.02814)
- Open problem (author-reported failure modes): Rethinking Active Perception reports errors despite sufficient evidence and premature stopping; Not Where You Think finds approach-phase perturbations can persist until grasp. Follow-up: test policies that explicitly check evidence sufficiency and alignment before acting, with matched simulator and physical-robot perturbations. [Rethinking Active Perception](https://arxiv.org/abs/2612.03306); [Not Where You Think](https://arxiv.org/abs/2612.03212)
- Open problem (author-stated boundary): DoG reports calibration after per-setting fitting, while only trajectory ranking is described as transferring without refitting. Follow-up: evaluate probability calibration under held-out model backbones and tool interfaces, reporting both calibration error and ranking transfer separately. [DoG](https://arxiv.org/abs/2612.03206)
- Open problem (synthesis from author-reported scope): SnapAct and EmbodiEvo report benchmark results, while the abstracts do not establish broad physical-robot transfer. Follow-up: evaluate long-horizon memory and continual experience revision on the same physical tasks, measuring success, compute, storage, recovery after distribution shift, and stale-memory failure. [SnapAct](https://arxiv.org/abs/2612.03522); [EmbodiEvo](https://arxiv.org/abs/2612.03276)
- Open problem (author-reported): Auditing VideoQA finds substantial item-level validity issues and changed rankings on clean subsets. Follow-up: replicate its audits across additional benchmarks and annotator populations, then report uncertainty in both error prevalence and leaderboard changes. [Auditing VideoQA Benchmarks](https://arxiv.org/abs/2612.02628)

## Takeaway

This batch's most coherent research pattern is embodied AI that closes the loop between what a model sees, remembers, and does, with coding-agent data and evaluation as another substantial thread. The ordering is weakly evidenced: cross-list breadth is available, but the collector recorded no selected-paper HF/HN attention and citation data could not be retrieved, so this is a notable-paper digest rather than a defensible popularity chart.

## Method and sources

- Window: daily arXiv announcement batch covering 2026-12-01 19:00:00 UTC through 2026-12-02 19:00:00 UTC; announced 2026-12-03 01:00:00 UTC. This is the latest batch available in the supplied signals file; it is not a prior-batch fallback.
- Snapshot: 2026-12-03 03:05:26 UTC.
- Scope/query categories: `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, `cs.MA`; papers outside those primary categories are included only when cross-listed into this core set. Candidate pool: 390 arXiv records, with 150 retained candidates in the supplied signals file.
- Inference/ranking: arXiv publishes no official trending chart. The collector found `with_attention: 0`; selected candidate records carried cross-list counts only. The displayed score is the collector's weighted score; for these entries it is entirely 0.25 × cross-lists (KPG: 4, score 1.00; ranks 2–8: 3, score 0.75; ranks 9–10: 2, score 0.50). Within equal-score groups, ordering is editorial by relevance and coverage, not a measured attention tie-break. A missing external-attention value is not evidence that a paper is unimportant.
- Signals file: `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-03.signals.json`. Hugging Face and Hacker News collectors completed (188 HF and 17 HN records in the signal run), but no attention values were recorded for the selected papers. Semantic Scholar citation and influential-citation data were unavailable for this run; citation counts are therefore not treated as zero. arXiv lookup completed for 204 records.
- Every selected primary abstract page was checked: https://arxiv.org/abs/2612.03626, https://arxiv.org/abs/2612.03522, https://arxiv.org/abs/2612.03336, https://arxiv.org/abs/2612.03276, https://arxiv.org/abs/2612.03212, https://arxiv.org/abs/2612.02919, https://arxiv.org/abs/2612.02814, https://arxiv.org/abs/2612.02628, https://arxiv.org/abs/2612.03306, https://arxiv.org/abs/2612.03206. Abstract-page version, published date, and subject metadata were checked against the collector's versioned timestamps and categories. Full-PDF extraction was not completed; the selected abstracts contained concrete methods, results, and methodological boundaries, so claims and caveats are limited to what those abstracts report.
- No prior-window evidence was supplied, so no shift-over-time comparison is made.
