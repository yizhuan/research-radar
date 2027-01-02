# arXiv AI weekly — 2027-01-01 announcement batch

10 ranked papers, led by agentic research/engineering and a parallel emphasis on testing whether agent outputs are actually reliable. First: the ranked papers; then recurring themes, open problems, and what the daily editions had already surfaced. arXiv has no official trending chart: this ordering is inferred from available signals, and citation evidence for such recent work is limited.

Signal window: 2026-12-24 19:00 UTC to 2026-12-31 19:00 UTC (seven days); latest announcement batch: 2027-01-01 01:00 UTC. Snapshot: 2027-01-02 02:11:39 UTC. The supplied daily-rollup interval is 2026-12-27 through 2027-01-02 and is used only for continuity, not ranking.

## Top papers (ranked)

### 1. [Automating Planning Research with AI Agents](https://arxiv.org/abs/2612.48240)
- **Abstract:** Three case studies show off-the-shelf agents building and verifying complete planners from scratch, with results surpassing published planner baselines across nearly 9,000 benchmark tasks.
- **Authors:** Augusto B. Corrêa, André G. Pereira, Jendrik Seipp
- **arXiv:** `2612.48240v1` (published 2026-12-30 11:13:05 UTC; categories: `cs.AI`)
- **Evidence for ranking:** Signal score 3.119, highest in the supplied pool; Hacker News 7 points, 0 comments; 0 additional categories. HN story: https://news.ycombinator.com/item?id=51140342.
- **Claimed contribution:** The authors report three agent-led planner projects (Hadar, Orion, Altair), each completed in 76–123 active hours and outperforming reference planners across nearly 9,000 tasks; their component audit says most gains came from synthesis rather than new algorithms (arXiv abstract and full text).
- **Caveat:** The authors characterize the work as observational case studies, not controlled comparisons; the benchmark suites are historical, and unseen IPC 2027 domains are a cleaner test of generalization. They also note that optimality and unsolvability are harder to verify independently than plan validity.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 2. [ScheduleBench: Evaluating LLM-Generated Real-Time Schedulers](https://arxiv.org/abs/2612.47509)
- **Abstract:** ScheduleBench evaluates LLM-written real-time schedulers against an exact oracle, finding that models often reproduce hidden assumptions in specifications and misclassify unschedulable tasks.
- **Authors:** Sanghyun Hong, Sibin Mohan, Thidapat Chantem
- **arXiv:** `2612.47509v1` (published 2026-12-30 00:24:44 UTC; categories: `cs.OS`, `cs.AI`)
- **Evidence for ranking:** Signal score 3.022; Hacker News 3 points and 1 comment; 1 additional arXiv category (`cs.AI`). HN story: https://news.ycombinator.com/item?id=51137318.
- **Claimed contribution:** The authors introduce a benchmark using five LLMs, three specification versions, 75 generated programs, and over 1.2 million runs; when missing preconditions are made explicit, 21 of 22 programs make no wrong decision (arXiv abstract and full text).
- **Caveat:** The authors use one course-level specification and five models; their exact oracle covers constrained deadlines, leaving broader policies and task types for future work.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Evaluation & benchmarks; Safety & alignment

### 3. [Noted, Not Checked: A Colleague's Answer Can End an LLM Agent's Search for Evidence](https://arxiv.org/abs/2612.43858)
- **Abstract:** Across seven models, a colleague's false note sharply reduces whether an agent fetches underlying evidence, and agents that skip the evidence usually repeat the error.
- **Authors:** Chuangtao Chen, Grace Li Zhang, Ulf Schlichtmann, Bing Li
- **arXiv:** `2612.43858v1` (published 2026-12-27 18:26:01 UTC; categories: `cs.AI`, `cs.CL`, `cs.MA`)
- **Evidence for ranking:** Signal score 2.579; Hacker News 3 points, 0 comments; 2 additional AI-core categories (`cs.CL`, `cs.MA`). HN story: https://news.ycombinator.com/item?id=51103261.
- **Claimed contribution:** The authors isolate evidence acquisition from evaluation with paired runs; with permission to quote archived results, a false note reduces checking from 97% to 27%, and without that permission from 97% to 51% (arXiv abstract and full text).
- **Caveat:** The authors say most experiments use generated data and one numeric-note template, rely on relatively few pairs or clusters, and have no human baseline; high reasoning effort was tested only in scientific data analysis.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Agents & reasoning; Safety & alignment; Evaluation & benchmarks

### 4. [Tikhonov Adapters: Backpropagation-Free Adaptation of Large Language Models via Self-Distillation](https://arxiv.org/abs/2612.49813)
- **Abstract:** Tikhonov adapters use closed-form residual branches trained from frozen-model forward passes, with the authors reporting lower memory use and competitive results for context internalization and speculative decoding.
- **Authors:** Yuan Peiwen, Zhu Changsheng, Wang Yuyi
- **arXiv:** `2612.49813v1` (published 2026-12-31 05:14:45 UTC; categories: `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Signal score 2.329 (tied); Hacker News 3 points, 0 comments; 1 additional AI-core category (`cs.CL`). HN story: https://news.ycombinator.com/item?id=51144473. Tied papers are ordered by recency.
- **Claimed contribution:** The authors propose a layer-wise, backpropagation-free solver and report up to 63% lower peak memory for context internalization; for speculative decoding, they report up to 3.4× lower memory and 5.6× less time than gradient descent (arXiv abstract).
- **Caveat:** The abstract's evidence is limited to context internalization and speculative decoding; it does not establish transfer to a broad range of adaptation tasks.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Training & adaptation; Efficient inference & systems

### 5. [Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers](https://arxiv.org/abs/2612.41896)
- **Abstract:** The authors identify a two-layer mechanism by which NoPE Transformers encode absolute position in attention to a shared beginning-of-sequence token, and test it in trained decoders.
- **Authors:** Matan Avitan, Ido Nachum, Yanai Elazar, Yoav Goldberg
- **arXiv:** `2612.41896v1` (published 2026-12-25 07:47:03 UTC; categories: `cs.LG`, `cs.CL`)
- **Evidence for ranking:** Signal score 2.329 (tied); Hacker News 3 points, 0 comments; 1 additional AI-core category (`cs.CL`). HN story: https://news.ycombinator.com/item?id=51135886.
- **Claimed contribution:** The authors explain how the BOS attention share falls predictably with position and report measurement and intervention evidence that the mechanism emerges in three trained models (arXiv abstract).
- **Caveat:** The empirical evidence is from three trained NoPE decoders; broader architecture and training-regime generality is not established by the abstract.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Interpretability; Training & adaptation

### 6. [Solo or Spawn: Do Coding Agents Delegate When It Pays Off?](https://arxiv.org/abs/2612.41716)
- **Abstract:** The authors introduce a 15-task CI-repair benchmark for measuring whether coding agents delegate, and whether delegation saves time or model cost without harming completion.
- **Authors:** Xingdi Yuan, Zhengyan Shi
- **arXiv:** `2612.41716v1` (published 2026-12-25 03:34:39 UTC; categories: `cs.CL`, `cs.SE`)
- **Evidence for ranking:** Signal score 2.329 (tied); Hacker News 3 points, 0 comments; 1 additional category (`cs.SE`; the primary category `cs.CL` is in the AI core). HN story: https://news.ycombinator.com/item?id=51122799.
- **Claimed contribution:** The authors report that for five of eight systems, an alternative strategy on at least one task retained perfect completion while halving either estimated time or cost; forced delegation did not consistently reduce waiting time (arXiv abstract).
- **Caveat:** The authors describe SoS as a small benchmark with only 15 CI-repair tasks, so its savings findings should not be generalized to other coding workloads without further tests.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Efficient inference & systems

### 7. [MXFP4-BP211: Zero-Overhead Progressive Bit-Plane Decomposition for Per-Request Precision Scaling on Unified-Memory Blackwell MoEs](https://arxiv.org/abs/2612.50342)
- **Abstract:** MXFP4-BP211 uses progressive bit planes to vary MoE expert precision per request, with the authors reporting faster Blackwell serving and lower prefill latency in their tested configurations.
- **Authors:** Eduardo Fonseca
- **arXiv:** `2612.50342v1` (published 2026-12-31 12:11:02 UTC; categories: `cs.LG`, `cs.AR`, `cs.DC`)
- **Evidence for ranking:** Signal score 2.233; Hacker News 1 point and 1 comment; 2 additional categories (`cs.AR`, `cs.DC`; neither is in the AI core list). HN story: https://news.ycombinator.com/item?id=51143359.
- **Claimed contribution:** The author proposes a 2/3/4-bit progressive layout and reports live-silicon measurements including up to 2.07× lower cold time-to-first-token for the evaluated dual-GB300 setup; the abstract also reports a decode case that is a wash (arXiv abstract).
- **Caveat:** The detailed expert-quality comparison uses 16 real experts, and the live serving result is specialized to Blackwell hardware and one large MoE deployment; it is not a general hardware-independent result.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Efficient inference & systems

### 8. [Tool Marks: Tracing Distilled Models Through Their Tool Calls](https://arxiv.org/abs/2612.43650)
- **Abstract:** The authors propose stylistic attribution of open-weight models using agentic tool calls, reporting teacher-company attribution on held-out students and a measured association in a selected set of later open-weight releases.
- **Authors:** Mithil Salunkhe, Shubeeksh Kumaran, Hunar Pasricha, Xinyun Zhang, Kevin Zhou, Volodymyr Kindratenko
- **arXiv:** `2612.43650v1` (published 2026-12-27 14:45:40 UTC; categories: `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 2.148; Hacker News 2 points, 0 comments; 2 additional AI-core categories (`cs.CL`, `cs.LG`). HN story: https://news.ycombinator.com/item?id=51111369.
- **Claimed contribution:** The authors report identifying the source company for 158 unseen students across four base models, with one false flag among 36 unrelated-model tests, and offer the method as a reproducible starting point for auditing (arXiv abstract).
- **Caveat:** A stylistic match in tool calls is evidence of resemblance, not by itself proof of causal distillation or misconduct; the authors' later-release analysis is a selected observational sample.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Evaluation & benchmarks; Safety & alignment

### 9. [Can We Catch Silent Handoff Failures in Agent Teams Before Code Exists? A Metamorphic Testing Approach](https://arxiv.org/abs/2612.51150)
- **Abstract:** GraphMeta tests whether agent outputs preserve their source under equivalent rewrites of intermediate handoffs, surfacing likely silent failures before downstream code is written.
- **Authors:** Ruiyang Huang, Chenxi Wang, Lei Wei, Fengrui Liu, Haoyu Wang, et al.
- **arXiv:** `2612.51150v1` (published 2026-12-31 18:51:02 UTC; categories: `cs.SE`, `cs.MA`)
- **Evidence for ranking:** Signal score 1.898 (tied); Hacker News 2 points, 0 comments; 1 additional AI-core category (`cs.MA`). HN story: https://news.ycombinator.com/item?id=51147458.
- **Claimed contribution:** The authors report GraphMeta predicted 51 of 152 later SQL failures on MaDI-Bench (versus 8 for repeat prompting), increased fixes at 10% inspection from 39.90 to 142.75, and found more faulty Python modules than direct link checks (arXiv abstract).
- **Caveat:** The abstract's evaluation focuses on MaDI-Bench SQL failures and Python modules; broader task families and agent pipelines remain to be tested.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Safety & alignment

### 10. [The Grand Challenge of NeuroAI: Human Understanding of the Brain, the Mind, and Thinking Machines](https://arxiv.org/abs/2612.42547)
- **Abstract:** This perspective argues that NeuroAI should connect neural computation and artificial intelligence to improve human understanding, and proposes probing emergence in biological and artificial neural systems.
- **Authors:** Gabriel A. Silva
- **arXiv:** `2612.42547v1` (published 2026-12-26 05:41:02 UTC; categories: `cs.AI`, `q-bio.NC`)
- **Evidence for ranking:** Signal score 1.898 (tied); Hacker News 2 points, 0 comments; 1 additional category (`q-bio.NC`, outside the AI core list). HN story: https://news.ycombinator.com/item?id=51101693.
- **Claimed contribution:** The author frames NeuroAI as a bidirectional program and sketches a functional-analytic proposal for probing emergence (arXiv abstract).
- **Caveat:** This is a conceptual proposal rather than a comparative empirical study; the arXiv page states that the version is under peer review.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Interpretability

## Trending Research Themes

- The selected set is concentrated in `cs.AI` (5 of 10 primary categories); `cs.LG` contributes 2, while `cs.CL`, `cs.OS`, and `cs.SE` contribute one each. This is the ranked sample, not a category-normalized census.
- Agentic systems are increasingly being assessed as research and software teams, not just answer generators: Automating Planning Research with AI Agents assembles complete planners; Solo or Spawn measures delegation economics; GraphMeta tests intermediate handoffs. These are separate feasibility/benchmark studies, not evidence of a single general agent capability.
- Verification is becoming part of the system design. ScheduleBench shows specification assumptions can become unsafe code; Noted, Not Checked finds agents may stop acquiring evidence after a peer's claim; GraphMeta uses metamorphic consistency checks. This points to a reliability/evaluation emphasis, not a demonstrated universal solution.
- Efficiency work spans both adaptation and deployment: Tikhonov Adapters remove backpropagation for selected tasks, while MXFP4-BP211 changes expert precision during memory-bound serving. They target different bottlenecks and hardware assumptions.
- Mechanistic and governance questions appear alongside engineering: NoPE offers a specific positional mechanism; Tool Marks proposes auditing model lineage from tool-call style; NeuroAI is a conceptual agenda. These are distinct signals rather than a single convergent method.

## Open Problems and Research Directions

- Author-stated: test agent-built planners on genuinely unseen domains and strengthen independent certificates for optimality and unsolvability; current case studies used historical benchmarks and agent-built verification for some claims. Proposed follow-up: enter held-out planning competitions and compare scratch-built agents with agents improving mature codebases. (Automating Planning Research with AI Agents)
- Author-stated: broaden scheduler evaluation beyond one course specification and constrained-deadline oracle cases. Proposed follow-up: include sporadic/self-suspending or event-triggered workloads and use sound formal analyses where exact simulation is unavailable. (ScheduleBench)
- Author-stated: evidence-acquisition behavior is measured mostly on generated tasks, with limited pairs and no human baseline. Proposed follow-up: test natural team artifacts and calibrated provenance/cost prompts, then measure both error propagation and unnecessary checking. (Noted, Not Checked)
- Synthesis: distinguish stylistic similarity from actual training lineage. Proposed follow-up: validate Tool Marks across independently sourced models, varied tool-call formats, and known-provenance training controls before using it for consequential attribution. (Tool Marks)
- Synthesis: evaluate efficiency claims at broader scales and on diverse hardware/tasks. Proposed follow-up: test Tikhonov adapters across more adaptation settings and MXFP4-BP211 on additional MoE models, expert samples, and accelerators, reporting quality/latency trade-offs together. (Tikhonov Adapters; MXFP4-BP211)

## Notable shifts

Daily-edition continuity is sparse: the supplied rollup has 33 entries, each appearing once, so no paper recurred across editions. None of these ten signal-ranked papers appears in that rollup. Related candidates did appear once: Verifiable State-Machine Plans for Small Language Model Agents (Jan 1, rank 1), $\mu$AP (Jan 1, rank 2), From Prompt to Impact (Dec 30, rank 2), What the Trading Desk Knows (Dec 31, rank 2), and Scalable photonic neural processing on networking chiplets (Dec 30, rank 3). The rollup interval extends through Jan 2, beyond the Dec 31 19:00 UTC signal cutoff; it informs continuity but does not alter this report's ranking.

## Takeaway

This week's strongest cross-paper pattern is not simply more capable agents: it is agent workflows paired with evaluation, verification, and explicit accounting for when delegation or evidence gathering is worthwhile. The best-supported results are still bounded by small or task-specific evaluations, and the supplied attention data are concentrated in Hacker News rather than a broad set of independent signals.

## Method and sources

- Window: supplied weekly arXiv window, 2026-12-24 19:00:00 UTC through 2026-12-31 19:00:00 UTC; latest batch announced 2027-01-01 01:00 UTC. Report snapshot: 2027-01-02 02:11:39 UTC. All ten selected papers are v1 new submissions in that window.
- Corpus categories: `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, `cs.MA`. Papers with a non-core primary category were included only when cross-listed into a core category.
- Primary evidence: `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2026-12-31.signals.json` (3,046 arXiv listings in the collector pool, 150 retained candidates, 15 with non-zero external attention). The transparent supplied score is a log1p-damped weighted sum; ordering follows score, with recency used to order ties. Each entry cites its actual Hacker News points/comments and core cross-lists; cross-list breadth is a relevance signal, not a popularity count. A zero score elsewhere in the pool was not treated as proof of unimportance.
- Source availability: Hacker News and arXiv metadata were available in the supplied collection. Hugging Face and Semantic Scholar signals were unavailable in that collection, so the ranking has no HF votes or current citation counts. The score values are used as collected, not recomputed.
- Verification: every selected arXiv abstract page was opened and checked for title, authors, version/date, categories, and abstract. Full arXiv HTML was also read for the top three papers to check reported results and limitations. `web_extract` was unavailable in this runtime; browser access to the primary arXiv pages and HTML was used instead.
- Continuity source: `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2027-01-02.rollup.json` (daily editions dated Dec 28–Jan 1; rollup coverage Dec 27–Jan 2). It is not used as ranking evidence.
- Sources: arXiv abstract and full-text HTML links embedded with each paper; linked Hacker News item pages in each ranking-evidence field.
