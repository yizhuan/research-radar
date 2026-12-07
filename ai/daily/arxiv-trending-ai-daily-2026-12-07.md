# arXiv Trending AI — Daily — 7 December 2026

AI arXiv daily · 7 December 2026 announcement batch · 8 papers. This batch repeatedly connects agentic systems with reliability checks, alongside model-specific efficiency work; today’s tour moves from video agents and SGD dynamics to fraud detection and inference systems. arXiv has no official trending chart: this ordering is inferred from the supplied signals and category breadth, not readership; direct external-attention matches were absent and citation evidence is limited for these new papers, so read this as notable recent work rather than a popularity ranking.

## Top papers (ranked)

### 1. [O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding](https://arxiv.org/abs/2612.06478)
- **Abstract:** O-JAT combines a lightweight video orchestrator, object-centric visual tools, and three-stage joint training, reporting strong results on physics-based anomaly detection and human-object interaction benchmarks.
- **Authors:** Qi Long, Ziyi Rong, Mei Yuan, Yizhou Zhao, Lei Wang et al.
- **arXiv:** `2612.06478v1` (published 2026-12-03T19:52:35Z; categories: `cs.CV`, `cs.AI`, `cs.CL`, `cs.LG`, `cs.MA`)
- **Evidence for ranking:** Signal score 1.00, composed of four cross-lists (the top score tier in this pool); the collector found no HF/HN attention match for this paper. Its broad AI cross-listing and recency place it first among selected candidates, not a readership claim.
- **Claimed contribution:** The authors claim object-centric tool use and reasoning-action-observation training let an 8B orchestrator outperform larger baselines on Phys-AD and HanDyVQA; the abstract and experiments report these benchmark comparisons.
- **Caveat:** The authors identify conflicting tool evidence, a predefined tool space, and the labeled-data/computation cost of joint training as limitations.
- **Announcement type:** new submission, 2026-12-07 announcement batch
- **Themes:** Agents & reasoning; Multimodal & vision-language; Evaluation & benchmarks

### 2. [The One-Step Symmetry Defect of Stochastic Gradient Descent: Where Noise-Only Diffusion Misleads](https://arxiv.org/abs/2612.06810)
- **Abstract:** This paper derives an exact per-mini-batch measure of how finite-step SGD breaks parameter symmetries and tests its drift predictions and feedback control on Fashion-MNIST and CIFAR-10.
- **Authors:** Kangqiao Liu
- **arXiv:** `2612.06810v1` (published 2026-12-04T03:48:17Z; categories: `stat.ML`, `cond-mat.dis-nn`, `cond-mat.stat-mech`, `cs.LG`, `math.OC`)
- **Evidence for ranking:** Signal score 1.00 from four cross-lists; no HF/HN attention match was recorded. The arXiv page notes acceptance at AAAI 2027, a separate corroborating publication signal; it is not a citation or readership measure.
- **Claimed contribution:** The author claims the finite-step defect unifies noise-balance and squared-gradient effects and supplies an exact multi-time observable hierarchy; the reported experiments show noise-only drift predictions can fail near balance points.
- **Caveat:** The experiments use small networks and plain SGD; the paper marks its diffusion-level broken Ward identity as formal, rather than an empirically established general result.
- **Announcement type:** new submission, 2026-12-07 announcement batch
- **Themes:** Training & adaptation; Evaluation & benchmarks

### 3. [Chopper: A Merchant-Level Payment Transformer for Credit Card Fraud Detection](https://arxiv.org/abs/2612.06476)
- **Abstract:** Chopper pretrains a transformer on merchant-level payment sequences, using rank tokenization and a fraud-enriched historical context, and reports gains over a feature-rich gradient-boosted baseline on an out-of-time month of about five million payments.
- **Authors:** Claudio Salvatore Arcidiacono, Ryan C. G. Chaves, Roman Y. Enzmann, Georgios Kolovos
- **arXiv:** `2612.06476v1` (published 2026-12-03T19:51:29Z; categories: `cs.LG`, `cs.CE`, `cs.CL`, `cs.IR`, `q-fin.CP`)
- **Evidence for ranking:** Signal score 1.00 from four cross-lists; no HF/HN attention match was recorded. It shares the top cross-list tier and was selected for its concrete ML application and very recent announcement.
- **Claimed contribution:** The authors report relative improvements over their gradient-boosted baseline of 105% PR-AUC, 27% recall, and 12% partial ROC-AUC at 1% false-positive rate; these are the paper’s reported, baseline-relative results.
- **Caveat:** Evaluation centers on one out-of-time month; the paper says several ablations are single runs and some masking/context hyperparameters were chosen heuristically. Absolute metric values are withheld as commercially sensitive.
- **Announcement type:** new submission, 2026-12-07 announcement batch
- **Themes:** Training & adaptation; Data & synthetic data; Evaluation & benchmarks

### 4. [Verified Experience and Shared Skills for Safe, Speedy, Self-Evolving Coding Agents](https://arxiv.org/abs/2612.07455)
- **Abstract:** S-Code turns verified repairs into scoped, reusable agent experiences and admits shared skills only after independent evaluation, reporting higher success and fewer model calls on recurring coding and terminal tasks.
- **Authors:** Guangyuan Wang, Wei Deng, Langlin Wan, Yinling Zhang, Shilong Liu
- **arXiv:** `2612.07455v1` (published 2026-12-04T13:23:52Z; categories: `cs.SE`, `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from three cross-lists; no HF/HN attention match was recorded. It is selected from this score tier for direct relevance to agent learning and governance; the score itself reflects only category breadth here.
- **Claimed contribution:** The authors report that reusable Experiences improved success by 10.6 and 12.0 percentage points at two call budgets and reduced calls per solved task by 22–23%, with gains strongest on recurring or closely related tasks.
- **Caveat:** The paper reports smaller gains on adapted benchmark subsets; its acquisition mechanism also depends on a rerunnable check failing and then passing after an edit, so it does not cover every successful task.
- **Announcement type:** new submission, 2026-12-07 announcement batch
- **Themes:** Agents & reasoning; Safety & alignment; Evaluation & benchmarks

### 5. [Confidently Wrong: Auditing Plausibility Bias in GUI Grounding Verifiers](https://arxiv.org/abs/2612.07265)
- **Abstract:** This audit finds that GUI verifiers often accept visually plausible but incorrect clicks, and reports improved held-out discrimination after training with plausible-yet-wrong negatives.
- **Authors:** Muhammad Rashid, Ilkin Masimov, Bin Kang
- **arXiv:** `2612.07265v1` (published 2026-12-04T10:46:11Z; categories: `cs.CV`, `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from three cross-lists; no HF/HN attention match was recorded. The arXiv page notes acceptance to WACV 2027, a separate publication signal; placement is within the three-cross-list tier.
- **Claimed contribution:** The authors show an off-the-shelf verifier accepts many plausible-but-wrong predictions on ScreenSpot-Pro and report AUROC gains after adding those hard negatives to training.
- **Caveat:** The authors bound their evidence to one benchmark family, five grounders, and one verifier interface; they also report that confident grounding errors remain difficult to detect.
- **Announcement type:** new submission, 2026-12-07 announcement batch
- **Themes:** Safety & alignment; Evaluation & benchmarks; Agents & reasoning

### 6. [Reason Slowly, Drive Fast: Distilling Explicit Reasoning into Latent Tokens for End-to-End Driving](https://arxiv.org/abs/2612.07060)
- **Abstract:** RIDE distills a reasoning-conditioned slow path into latent decision tokens for a faster driving path, reporting a single serial VLM pass and competitive results on WOD-E2E.
- **Authors:** Yifeng Xiong, Chenxi Lin, Feng Qiao, Wei Liu, Yikai Wang et al.
- **arXiv:** `2612.07060v1` (published 2026-12-04T08:21:41Z; categories: `cs.CV`, `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from three cross-lists; no HF/HN attention match was recorded. It is selected from this tier for its direct AI/vision-language contribution and recent submission.
- **Claimed contribution:** The authors claim reasoning can improve planning while being removed from the inference path through latent-token self-distillation; on WOD-E2E they report a test Rater Feedback Score of 8.0163.
- **Caveat:** The reported task evaluation is WOD-E2E, and the latency comparison is measured on one RTX PRO 6000 setup; broader transfer across driving datasets and hardware is not established by this evaluation.
- **Announcement type:** new submission, 2026-12-07 announcement batch
- **Themes:** Robotics & control; Efficient inference & systems; Multimodal & vision-language

### 7. [Cross-Modal Repair: Words Alone Reduce Measured Misalignment on Images in a Vision-Language Model](https://arxiv.org/abs/2612.06584)
- **Abstract:** In experiments on Qwen3-VL-8B adapters, benign text-only fine-tuning substantially lowers judged misalignment on held-out image questions, but renewed exposure to the original induction data quickly restores it.
- **Authors:** Alan Wenzhuo Xue, Guancheng Chen, Yifei Qian, Tianle Duan, Kai Zang
- **arXiv:** `2612.06584v1` (published 2026-12-03T22:15:23Z; categories: `cs.CV`, `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from three cross-lists; no HF/HN attention match was recorded. Selected as a relevant safety/alignment study within the three-cross-list tier.
- **Claimed contribution:** The authors report that text-only repair reduces measured image-question misalignment nearly as much as image-based repair in their setup, while control data indicates most of the change is not content-specific.
- **Caveat:** The authors explicitly limit the result to one 8B model and one induction task; their LLM judges do not see the images, and the repaired adapters relapse under renewed induction.
- **Announcement type:** new submission, 2026-12-07 announcement batch
- **Themes:** Safety & alignment; Multimodal & vision-language; Evaluation & benchmarks

### 8. [MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale](https://arxiv.org/abs/2612.07395)
- **Abstract:** MSA2 co-designs sparse attention, kernels, and context-parallel training around GPU hardware, reporting a fourfold reduction in per-token, per-layer KV cache versus MiniMax-M3 and higher sparse-attention throughput in MiniMax-M4.
- **Authors:** Xunhao Lai, Vito Zhang, Yufeng Yang, Weiqi Xu, Xiaoyu He et al.
- **arXiv:** `2612.07395v1` (published 2026-12-04T12:44:38Z; categories: `cs.LG`, `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Signal score 0.50 from two cross-lists; no HF/HN attention match was recorded. This lower cross-list tier is included for a concrete systems result, not because the paper has measured external popularity.
- **Claimed contribution:** The authors claim joint attention-and-systems design yields hardware-efficient long-context modeling; they report 4.48× and 8.00× the sparse-attention TFLOP/s of MSA in FP8 prefill and decoding, respectively.
- **Caveat:** The reported system is deployed in MiniMax-M4; the paper notes that the indexer still scans the full context during decoding, which can leave index scoring and KV loading on the critical path.
- **Announcement type:** new submission, 2026-12-07 announcement batch
- **Themes:** Efficient inference & systems; Training & adaptation

## Trending Research Themes

- **Agents are being made more structured and auditable, not just more autonomous.** O-JAT gives a video agent object-centric tools and joint training; S-Code adds approval-scoped persistent experience; and *Confidently Wrong* tests whether a verifier can distinguish correctness from visual plausibility. These are related system-design moves, not evidence of a general breakthrough.
- **Reliability is being tested at the point of failure.** The GUI-verifier audit targets wrong-but-plausible clicks, while *Cross-Modal Repair* probes whether alignment gains persist after retraining and *S-Code* separates observed repair from later task utility. Their evaluation designs foreground failure modes and durability, not just headline success rates.
- **Efficiency claims increasingly depend on end-to-end design choices.** RIDE removes explicit reasoning from the driving inference path; Chopper changes sequence representation and context construction for merchant-level fraud; MSA2 couples sparse attention with GPU kernels and KV movement. The methods address different bottlenecks and should not be conflated as one new architecture trend.
- **The selected set is concentrated in vision-language and systems/application work.** Four of these eight selected papers have `cs.CV` as primary category, three have `cs.LG`, and one has `cs.SE`; this describes the selected report, not the full arXiv announcement corpus.

## Open Problems and Research Directions

- **Author-stated — tool reliability and training cost:** O-JAT reports that conflicting tool evidence can mislead the orchestrator, its tool space is predefined, and joint training needs substantial labeled data and computation. **Proposed next test:** evaluate active cross-tool verification and held-out tool types, then report performance and annotation/computation cost across additional video domains. [O-JAT](https://arxiv.org/abs/2612.06478)
- **Author-stated — confident errors remain:** The GUI audit says tested signals still miss some confident grounding errors, and its evidence covers one benchmark family and verifier interface. **Proposed next test:** compare correctness-aware verifiers across independent GUI suites, icon-heavy interfaces, and real action rollouts, measuring irreversible-action risk as well as AUROC. [Confidently Wrong](https://arxiv.org/abs/2612.07265)
- **Author-stated — shallow repair:** Cross-Modal Repair finds relapse within 25 steps of renewed induction and limits its study to one model/task, with judges that do not inspect images. **Proposed next test:** test durability across model families, induction types, longer schedules, and image-aware human or independently validated evaluation. [Cross-Modal Repair](https://arxiv.org/abs/2612.06584)
- **Author-stated — narrow and partly single-run fraud evaluation:** Chopper uses one out-of-time month and notes single-run ablations and heuristic choices. **Proposed next test:** repeat ablations over seeds and evaluate multiple future months, merchants, and operating points to test robustness under distribution shift. [Chopper](https://arxiv.org/abs/2612.06476)
- **Author-stated — small-network scope:** The SGD symmetry study uses small networks under plain SGD. **Proposed next test:** check whether the finite-step drift predictions transfer to larger architectures, adaptive optimizers, and a wider range of symmetry channels. [One-Step Symmetry Defect](https://arxiv.org/abs/2612.06810)

## Takeaway

The most coherent pattern in this batch is not a single model breakthrough but a move toward explicit control of agent evidence, memory, and runtime: tools are made more structured, errors are probed more directly, and efficiency is engineered across the full path. Because this daily pool had no matched HF/HN attention signals and Semantic Scholar citations were unavailable, the ordering is a cautious, cross-list-based selection rather than a claim about what researchers read most.

## Method and sources

- **Window:** daily arXiv announcement batch dated 2026-12-07; eligible submission window 2026-12-03 19:00:00 UTC through 2026-12-04 19:00:00 UTC. The batch was announced 2026-12-07 01:00:00 UTC; it is today's batch, not a prior-day substitute.
- **Snapshot:** 2026-12-07 03:07:10 UTC.
- **Category scope/query:** `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; candidate pool and scores were taken from `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-07.signals.json` (400 candidates).
- **Inference:** ranking is inferred, not an arXiv ranking. The supplied collector recorded `with_attention: 0`; Hugging Face and Hacker News collectors were available but did not match any candidate to an external-attention signal. The included scores therefore reflect cross-list breadth only: 1.00 for four cross-lists, 0.75 for three, and 0.50 for two. Within score tiers, selection favored direct AI relevance and the displayed order uses recency as a tie-breaker. No zero score is interpreted as lack of merit.
- **Citation source:** Semantic Scholar was unavailable in the supplied collection, so no citation counts or citation velocities are reported. The signal record lists an error for that source; this is a source limitation, not evidence of zero citations.
- **Verification:** All eight selected arXiv abstract pages were checked for title, version, submission date, authors, abstract, and category metadata. Full-text HTML was also checked for O-JAT, the SGD symmetry paper, S-Code, Chopper, the GUI-verifier audit, RIDE, Cross-Modal Repair, and MSA2. For the leading papers, targeted introduction, results, and limitations passages were checked where available.
- **Primary sources:** [O-JAT](https://arxiv.org/abs/2612.06478) · [SGD symmetry defect](https://arxiv.org/abs/2612.06810) · [Chopper](https://arxiv.org/abs/2612.06476) · [S-Code](https://arxiv.org/abs/2612.07455) · [Confidently Wrong](https://arxiv.org/abs/2612.07265) · [RIDE](https://arxiv.org/abs/2612.07060) · [Cross-Modal Repair](https://arxiv.org/abs/2612.06584) · [MSA2](https://arxiv.org/abs/2612.07395).
