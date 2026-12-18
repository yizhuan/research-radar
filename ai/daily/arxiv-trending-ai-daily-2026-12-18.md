# AI | arXiv announcement batch 2026-12-18 — 5 notable recent papers

The strongest shared thread is better auditing of agent decisions and behavior over time, alongside work on audio-based decisions and compute-aware inference. We’ll start with evaluation, then look at fairness, privacy-aware learning, and agent efficiency. Global caveat: arXiv has no official trending chart, so this ordering is inferred from sparse signals—only cross-list breadth distinguished these candidates, with no matched external-attention signals and limited citation evidence for very recent papers.

## Top papers (ranked)

### 1. [Do LLM Judges Agree With Experts? An LLM-as-a-Judge Audit of Medical AI Agent Benchmarks](https://arxiv.org/abs/2612.27710)
- **Abstract:** The authors audit 44 clinical-agent benchmarks with two LLM coders and find that coder-to-coder agreement exceeds agreement with published expert labels, while agent-specific checklist items lack expert labels.
- **Authors:** Rohith Reddy Bellibatlu, Manpreet Singh, Rahul Joshi
- **arXiv:** `2612.27710v1` (published 2026-12-17T01:06:13Z; categories: `cs.CL`, `cs.AI`, `cs.CY`, `cs.DL`, `cs.LG`)
- **Evidence for ranking:** Signal score 1.00; its only score component was cross-list breadth 1.00 (four cross-lists), the largest in the candidate pool.
- **Claimed contribution:** The authors present MedAgentCheck and compare two LLM coders’ scores with published expert labels on identical benchmark-item cells; they recommend external-reference checks for LLM-assisted benchmark audits.
- **Caveat:** The authors call MedAgentCheck exploratory, say its screening utility is unestablished, and note that agent-specific items have no expert labels.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Evaluation & benchmarks; Safety & alignment

### 2. [FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems](https://arxiv.org/abs/2612.28372)
- **Abstract:** FAIR-ALLOC tracks resource-allocation decisions across feedback-driven trajectories and reports that stable total transfers can conceal recipient-level redistribution, while no tested agent configuration guarantees that prompted fairness priorities persist.
- **Authors:** Mingjie Bi, Haiyan Feng, Yuqiao Du, Huacong Tang, Junjie Liao et al.
- **arXiv:** `2612.28372v1` (published 2026-12-17T10:45:54Z; categories: `cs.MA`, `cs.AI`, `cs.CL`, `cs.CY`)
- **Evidence for ranking:** Signal score 0.75, entirely from cross-list breadth (three cross-lists); newest submission among papers tied at this score.
- **Claimed contribution:** The authors introduce a paired-game, trajectory-level audit that separates allocation plans, recipient acceptance, redistribution, and moral-profile fidelity across five backbones and four agent architectures.
- **Caveat:** The authors state that the two games are controlled abstractions, LLM-generated stakeholder scores do not represent affected populations, and the results support diagnostics rather than real-world moral ranking.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Agents & reasoning; Safety & alignment; Evaluation & benchmarks

### 3. [A Few Experts Suffice: Near-Optimal (Private) Online Learning with Limited Subscriptions](https://arxiv.org/abs/2612.28113)
- **Abstract:** The paper gives an online expert-advice algorithm that achieves near-optimal regret with only polylogarithmically many expert subscriptions against oblivious adversaries, and derives related differential-privacy guarantees.
- **Authors:** Hilal Asi, Vitaly Feldman, Satyen Kale, Tomer Koren, Mihir Singhal, Kunal Talwar
- **arXiv:** `2612.28113v1` (published 2026-12-17T07:47:07Z; categories: `cs.LG`, `cs.CR`, `cs.DS`, `math.OC`)
- **Evidence for ranking:** Signal score 0.75, entirely from cross-list breadth (three cross-lists); second-newest submission among the papers tied at this score.
- **Claimed contribution:** The authors prove polylogarithmically many subscriptions suffice for near-optimal regret against oblivious adversaries, give a lower bound, and apply the result to private online prediction and fixed-dimensional online convex optimization.
- **Caveat:** The guarantees assume an oblivious adversary; the authors show adaptive adversaries can require linearly many subscriptions, and their convex-optimization reduction has a large polynomial dependence on dimension and running time.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Training & adaptation; Safety & alignment

### 4. [DECIDE Benchmark: Decision Evaluation in Calls](https://arxiv.org/abs/2612.28106)
- **Abstract:** DECIDE uses 570 production AI-human call recordings to build 4,867 questions for audio-based decisions such as intent, routing, tool choice, turn-taking, and voice properties, then evaluates 25 audio and transcript models on accuracy, latency, and cost.
- **Authors:** Harsh Pare, Naman Jain, Jayakrishna Sahit Patnala, Sachin Kumar Singh, Siddharth Batra
- **arXiv:** `2612.28106v1` (published 2026-12-17T07:40:36Z; categories: `cs.AI`, `cs.CL`, `cs.LG`, `cs.SD`)
- **Evidence for ranking:** Signal score 0.75, entirely from cross-list breadth (three cross-lists); third-newest submission among the papers tied at this score.
- **Claimed contribution:** The authors introduce an audio-decision benchmark and DECIDE Balance Score (DBS), combining accuracy, latency, and run cost for voice-agent decisions.
- **Caveat:** The full dataset and original recordings remain private under deployment agreements; reproducibility is limited to a public sample and hosted evaluation.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Multimodal & vision-language; Evaluation & benchmarks; Agents & reasoning

### 5. [Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents](https://arxiv.org/abs/2612.28038)
- **Abstract:** The authors model context eviction as a cache-aware rent-or-buy problem and propose LazySweep, which stays within 6.8% of the hindsight-optimal schedule across 7,215 sessions and seven price ratios, with five preregistered live SWE-bench runs.
- **Authors:** Haoxuan Jia, Yingguang Yang, Yang Liu, Shang Luo, Chenhao Wu et al.
- **arXiv:** `2612.28038v1` (published 2026-12-17T06:49:19Z; categories: `cs.CL`, `cs.AI`, `cs.DS`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75, entirely from cross-list breadth (three cross-lists); oldest submission among the papers tied at this score.
- **Claimed contribution:** The authors separate identifying dead context from deciding when to remove it, prove a competitive bound for LazySweep, and report near-optimal schedules across replayed sessions and a small live-agent evaluation.
- **Caveat:** The live-agent result comprises five preregistered runs; the reported performance evidence is bounded to the tested sessions, price ratios, and SWE-bench setup.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Efficient inference & systems; Agents & reasoning

## Trending Research Themes

- **Evaluation is moving from endpoint scores toward evidence and trajectories.** The medical-benchmark audit checks coder scores against expert labels and documentary evidence (#1); FAIR-ALLOC tracks who receives resources as feedback changes decisions (#2); DECIDE evaluates decisions inside audio calls rather than only text transcripts (#4). This is a recurring methodological emphasis in this selected set, not evidence of a field-wide breakthrough.
- **Agent performance is being treated as a system property.** FAIR-ALLOC varies backbone, architecture, memory, and feedback (#2); DECIDE includes audio, conversation state, latency, and cost (#4); Mark Now, Sweep Later studies how cache behavior changes agent context-management costs (#5).
- **Resource budgets are explicit at both algorithm and runtime levels.** A Few Experts Suffice reduces the number of distinct experts used while retaining regret guarantees under stated assumptions (#3); LazySweep balances cache-read rent against recomputation cost (#5). These are distinct theoretical and systems methods, not one unified approach.
- **The selected five span cs.CL (two primary categories), cs.MA, cs.AI, and cs.LG; the full candidate pool was larger in cs.AI and cs.LG.** In the 352-candidate pool, category memberships overlap: cs.AI 78, cs.LG 73, cs.CV 39, cs.CL 34, cs.RO 18, stat.ML 12, cs.MA 7, and cs.NE 1.

## Open Problems and Research Directions

- **LLM-based benchmark coders may agree with each other without matching expert judgments.** The audit's agent-specific checklist items lack expert labels, and the authors say the screening utility is unestablished (#1). A useful follow-up is a preregistered, independently scored set of clinical-agent benchmarks with shared evidence packets and expert labels for agent-specific items.
- **Fairness signals can be incomplete or proxy-based.** FAIR-ALLOC's controlled games omit institutions and affected populations; its LLM-generated stakeholder scores are not population judgments (#2). Extend the tests with domain-specific allocation rules, affected-party participation, and real institutional review before using such measures in consequential settings.
- **Voice-agent evaluation faces a reproducibility boundary.** DECIDE's full call dataset is private (#4). A privacy-preserving, independently reproducible evaluation set—or secure multi-party benchmark access—could test whether reported accuracy/latency trade-offs generalize across languages, domains, and deployment conditions.
- **Online-learning guarantees leave quantitative gaps.** The authors leave open whether the subscription bound can avoid dependence on the horizon and whether polylogarithmic regret overhead can be removed; their adaptive-adversary result is substantially harder (#3). Follow-up theory could sharpen these bounds and test intermediate adversary models.
- **Cache-aware context eviction needs broader live-system evidence.** LazySweep's live result is based on five runs (#5). Replicate over more agents and tasks, vary cache prices and tool-result lifetimes, and compare against adaptive baselines to test whether replay gains transfer to deployed workloads.

## Takeaway

Today's evidence favors a cautious read: the most salient common thread in this set is measuring how agent decisions are formed, supported, revised, and paid for—not a single new model architecture. Because the available ranking signal is cross-list breadth rather than observed external attention, treat the ordering as a way to prioritize reading, not as a popularity chart.

## Method and sources

- **Window:** 2026-12-16 19:00:00 UTC through 2026-12-17 19:00:00 UTC; arXiv announcement batch issued 2026-12-18 01:00:00 UTC. Snapshot time: 2026-12-18 03:12:46 UTC. This is today's batch, not a prior batch.
- **Corpus:** `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; candidate pool 352 records spanning all eight categories. Category membership counts overlap for cross-listed papers.
- **Signals:** `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-18.signals.json`. The collector's refreshed run found 0 candidates with external attention signals. Hugging Face (88 records) and Hacker News (15) collection completed, but no candidate matched an attention signal; scores for the ranked entries came only from cross-list breadth (weight 0.25 per cross-list in the collector, with log-damped scoring). A zero score means no external attention was found, not that a paper is unimportant. Semantic Scholar was unavailable in the refreshed run (HTTP 429), so citation counts were not available. The originally supplied snapshot had an arXiv 429 and an empty pool; refreshing succeeded for arXiv (352 records).
- **Ranking:** inferred, not official; score descending, then first-submission timestamp for ties. No social signal or citation count is presented as popularity. The five selected papers' arXiv abstract pages are linked above; full text was also checked for the top three where available.
- **arXiv query:** `cat:cs.AI OR cat:cs.LG OR cat:stat.ML OR cat:cs.CL OR cat:cs.CV OR cat:cs.RO OR cat:cs.NE OR cat:cs.MA`, sorted by submitted date descending.
- **Core category pages:** [cs.AI](https://arxiv.org/list/cs.AI/recent), [cs.LG](https://arxiv.org/list/cs.LG/recent), [stat.ML](https://arxiv.org/list/stat.ML/recent), [cs.CL](https://arxiv.org/list/cs.CL/recent), [cs.CV](https://arxiv.org/list/cs.CV/recent), [cs.RO](https://arxiv.org/list/cs.RO/recent), [cs.NE](https://arxiv.org/list/cs.NE/recent), [cs.MA](https://arxiv.org/list/cs.MA/recent).
