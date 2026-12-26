# arXiv Trending AI — weekly snapshot, 2026-12-25 announcement batch

Headline — AI, weekly window 2026-12-17 through 2026-12-24; 10 ranked papers. The strongest pattern is methods for making AI systems more reliable and productive: better hierarchy embeddings, standardized RL evaluation, and agentic self-improvement for research and systems work. Spoken agenda: start with the standout embedding result, then compare benchmark and self-improvement work, and close on agent organizations, markets, and neuroscience. Global caveat: arXiv has no official trending chart; this order is inferred from available attention and breadth signals, while citation evidence is limited/unavailable for this recent window.

## Top papers (ranked)

### 1. [Small Hyperbolic Blocks, Direction-and-Magnitude Optimization, and Brier Scores for Embedding Hierarchies](https://arxiv.org/abs/2612.32595)
- **Abstract:** The paper combines small product hyperbolic spaces, separate direction/magnitude optimization, and Brier-score training, reporting improved compact WordNet hierarchy embeddings.
- **Authors:** Bram Cohen
- **arXiv:** `2612.32595v1` (published 2026-12-19T21:23:00Z; categories: `cs.LG`)
- **Evidence for ranking:** Collector score 9.015; Hacker News recorded 66 points and 14 comments (weighted components 6.307 and 2.708); zero cross-lists. This is the clearest attention lead in the collected pool. [HN discussion](https://news.ycombinator.com/item?id=51013783)
- **Claimed contribution:** The paper reports that its three training/representation changes improve WordNet reconstruction at equal parameter counts; at 10 values per noun, average true-ancestor rank falls from 1.46 to 1.05.
- **Caveat:** The authors note the benchmark mostly rewards storing a known hierarchy, results concern the small-model regime, and Brier training was not better in all tested tasks.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Training & adaptation; Retrieval & knowledge

### 2. [GMAtari: An Atari Benchmark With Standardized Interface and Evaluation](https://arxiv.org/abs/2612.29626)
- **Abstract:** GMAtari standardizes online Atari reinforcement-learning evaluation through a harness-driven interface, reward-per-minute scoring, and a geometric-mean aggregate across 32 games.
- **Authors:** Shibhansh Dohare, Gloria Kennickell, Rex Asabor, Joseph Modayil, John Carmack
- **arXiv:** `2612.29626v2` (first published 2026-12-17T20:21:58Z; revised 2026-12-22T14:08:30Z; categories: `cs.LG`)
- **Evidence for ranking:** Collector score 3.513; Hacker News recorded 4 points and 2 comments (weighted components 2.414 and 1.099); zero cross-lists. [HN discussion](https://news.ycombinator.com/item?id=51007086)
- **Claimed contribution:** The paper introduces a low-dependency evaluation harness and reports comparisons of six open-source RL agents at 400k and 2M frames.
- **Caveat:** The authors limit the benchmark to early learning and explicitly leave hard exploration (including Pitfall and Montezuma’s Revenge) and continual learning unaddressed; they recommend at least 10 seeds per game for peer-reviewed work.
- **Announcement type:** revision (v2, 2026-12-22), announcement batch 2026-12-25
- **Themes:** Evaluation & benchmarks; Agents & reasoning

### 3. [Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization](https://arxiv.org/abs/2612.33075)
- **Abstract:** RSI-Kernel uses execution-guided inner-loop kernel search and an outer loop that distills reusable rules and initializes successor search policies, with reported gains on accelerator kernels.
- **Authors:** Chenxu Zhang, Jianchao Tan, Jiayu Qin, Pingwei Sun, Zixu Jiang et al.
- **arXiv:** `2612.33075v1` (published 2026-12-20T09:51:21Z; categories: `cs.LG`, `cs.AI`)
- **Evidence for ranking:** Collector score 3.022; Hacker News recorded 3 points and 1 comment (weighted components 2.079 and 0.693), plus 1 cross-list (0.25). [HN discussion](https://news.ycombinator.com/item?id=51021362)
- **Claimed contribution:** The authors report matched-budget improvements over coding-agent baselines, later structural promotions in a 500-version search, and faster kernels on a real-workload attention case study.
- **Caveat:** The paper says high-budget search is costly and its controlled evaluations use one accelerator family with only one or two independent policy-construction replicates per held-out task.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Agents & reasoning; Efficient inference & systems; Training & adaptation

### 4. [Massively Collaborative Mathematics in the AI Era: Open Communities as a Path to the Frontier](https://arxiv.org/abs/2612.38135)
- **Abstract:** The paper describes an open, proof-checker-mediated mathematics community using participants’ AI systems and shared formal libraries, and reports results from its first 27 days.
- **Authors:** Our Goldbach
- **arXiv:** `2612.38135v1` (published 2026-12-23T01:23:26Z; categories: `cs.AI`, `cs.LO`)
- **Evidence for ranking:** Collector score 2.591; Hacker News recorded 2 points and 1 comment (weighted components 1.648 and 0.693), plus 1 cross-list (0.25). [HN discussion](https://news.ycombinator.com/item?id=51037008)
- **Claimed contribution:** The authors attribute several formalized mathematics results and improved bounds to the community’s collaborative process, including work built on a released formal proof of the generalized Riemann hypothesis.
- **Caveat:** These are author-reported outcomes from the community’s first 27 days; the abstract says two cited number-theory results rely on the generalized Riemann hypothesis.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Agents & reasoning

### 5. [Organizational AGI: From Autonomous Agents to Self-Evolving Organizations](https://arxiv.org/abs/2612.31967)
- **Abstract:** The paper frames general intelligence as persistent, self-evolving agent organizations with adaptive roles, shared memory, coordination, and safety governance rather than static agent pipelines.
- **Authors:** Cheng Yang, Youjin Wang, Kun Liu, Haiyuan Wan, Xiang Liu et al.
- **arXiv:** `2612.31967v2` (first published 2026-12-19T05:36:15Z; revised 2026-12-24T08:58:13Z; categories: `cs.AI`)
- **Evidence for ranking:** Collector score 2.341; Hacker News recorded 2 points and 1 comment (weighted components 1.648 and 0.693); zero cross-lists. [HN discussion](https://news.ycombinator.com/item?id=51047906)
- **Claimed contribution:** The authors propose a five-level organizational framework, maturity axes, and reference architecture, and report quantitative analysis across 210 agent architectures and benchmarks.
- **Caveat:** The paper itself reports sharp accuracy drops on complex enterprise tasks and multi-year simulations, identifying long-lived reliability as unresolved.
- **Announcement type:** revision (v2, 2026-12-24), announcement batch 2026-12-25
- **Themes:** Agents & reasoning; Safety & alignment

### 6. [Benchmarking Frontier Models as Post-Training Researchers](https://arxiv.org/abs/2612.32598)
- **Abstract:** Surge-RSI measures whether agents can post-train a production model within a time and compute budget, using expert-written tasks and held-out pass-rate lift as the score.
- **Authors:** Sushant Mehta, Suhaas Garre, Edwin Chen
- **arXiv:** `2612.32598v2` (first published 2026-12-19T21:39:01Z; revised 2026-12-22T05:40:00Z; categories: `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Collector score 2.148; Hacker News recorded 2 points and 0 comments (weighted component 1.648), plus 2 cross-lists (0.5). [HN discussion](https://news.ycombinator.com/item?id=51007373)
- **Claimed contribution:** The authors introduce a benchmark with five agents and 20 runs; four runs showed a 95% interval above zero on held-out tasks.
- **Caveat:** In seven runs where agents estimated their own gain at five points or more, the measured lift was lower in every case and its interval included zero in four; the evaluation is limited to the described model and four work benchmarks.
- **Announcement type:** revision (v2, 2026-12-22), announcement batch 2026-12-25
- **Themes:** Evaluation & benchmarks; Agents & reasoning; Training & adaptation

### 7. [Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](https://arxiv.org/abs/2612.37726)
- **Abstract:** The paper analyzes research ideas in ICLR submissions from 2017–2027 and reports a rise in statistical tools, some of which are not traceable to recently popularizing papers.
- **Authors:** Mona Schirmer, Edward Eichhorn, Metod Jazbec, Eric Nalisnick, Michael Muthukrishna
- **arXiv:** `2612.37726v1` (published 2026-12-22T18:55:53Z; categories: `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Collector score 1.898; Hacker News recorded 2 points and 0 comments (weighted component 1.648), plus 1 cross-list (0.25). [HN discussion](https://news.ycombinator.com/item?id=51029222)
- **Claimed contribution:** The authors report that 30% of tools that spiked in 2027 could not be traced to a recent paper that popularized them, and suggest LLMs may be influencing evaluation and method choices.
- **Caveat:** The proposed LLM influence is suggestive rather than a direct causal attribution; the study’s signal is tool provenance within the ICLR submission corpus.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Evaluation & benchmarks

### 8. [General Intelligence versus Market Data in Agentic Commerce: Evidence from Bargaining on eBay](https://arxiv.org/abs/2612.31168)
- **Abstract:** Using millions of eBay Best Offer sessions, the authors compare frontier LLMs with a small market-trained bargaining agent and report an advantage for the latter in their tested setting.
- **Authors:** Matt Backus, Dirk Bergemann, Soheil Ghili, Jianliang He, Xinyang Hu et al.
- **arXiv:** `2612.31168v2` (first published 2026-12-18T17:11:48Z; revised 2026-12-23T22:35:16Z; categories: `econ.GN`, `cs.AI`, `cs.GT`, `cs.MA`)
- **Evidence for ranking:** Collector score 1.790; Hacker News recorded 1 point and 0 comments (weighted component 1.040), plus 3 cross-lists (0.750). This ties the next paper’s score and signal values; the later v2 update is the recency tie-breaker. [HN discussion](https://news.ycombinator.com/item?id=50987762)
- **Claimed contribution:** The paper reports that market-specific training data, rather than greater general model capability, explains the small agent’s performance in this bargaining task.
- **Caveat:** Evidence comes from a specific eBay bargaining platform and a market-trained clone; the authors’ conclusions should not be generalized to other commercial decisions without further tests.
- **Announcement type:** revision (v2, 2026-12-23), announcement batch 2026-12-25
- **Themes:** Agents & reasoning; Training & adaptation

### 9. [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731)
- **Abstract:** FARM coordinates LLM-authored compiler tests with CPU execution using validity-gated scheduling and deduplication, reporting lower cost and more distinct valid bug groups in paired GCC tests.
- **Authors:** Zhiyang Chen, Fan Long, Zhendong Su
- **arXiv:** `2612.37731v2` (first published 2026-12-22T18:56:53Z; revised 2026-12-23T17:11:23Z; categories: `cs.PL`, `cs.AI`, `cs.CR`, `cs.SE`)
- **Evidence for ranking:** Collector score 1.790; Hacker News recorded 1 point and 0 comments (weighted component 1.040), plus 3 cross-lists (0.750). [HN discussion](https://news.ycombinator.com/item?id=51022936)
- **Claimed contribution:** Across 53 paired dual-rater GCC runs, the authors report 42–49% lower per-run LLM cost than standalone Claude Code and 2.3× more distinct valid bug groups in eight paired blocks under their hybrid deduplication setting.
- **Caveat:** The quantified paired comparison is for this compiler-testing setup, especially GCC; it is not a general evaluation of coding-agent capability.
- **Announcement type:** revision (v2, 2026-12-23), announcement batch 2026-12-25
- **Themes:** Agents & reasoning; Efficient inference & systems; Evaluation & benchmarks

### 10. [Universal Brain Model: scaling a single architecture across recording devices](https://arxiv.org/abs/2612.34411)
- **Abstract:** The authors train one foundation model on five brain-recording modalities and report comparisons against 60 models across 74 cognitive, physiological, and clinical tasks.
- **Authors:** Hubert Banville, Stéphane d'Ascoli, Simon Dahan, Julien Gadonneix, Bruno Aristimunha et al.
- **arXiv:** `2612.34411v1` (published 2026-12-21T09:48:46Z; categories: `cs.LG`, `q-bio.NC`)
- **Evidence for ranking:** Collector score 1.290; Hacker News recorded 1 point and 0 comments (weighted component 1.040), plus 1 cross-list (0.250). [HN discussion](https://news.ycombinator.com/item?id=51042050)
- **Claimed contribution:** The authors report the highest overall NeuralBench score on each of five recording devices and top-three results on 73% of task-device pairs.
- **Caveat:** The reported comparisons are on the authors’ 74-task NeuralBench extension; the abstract describes benchmark performance, not clinical deployment outcomes.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Multimodal & vision-language; Training & adaptation; Evaluation & benchmarks

## Trending Research Themes
- **Agent systems are becoming persistent and self-improving, not just prompted workflows.** RSI-Kernel (2612.33075) learns reusable search policies from execution, Organizational AGI (2612.31967) proposes persistent organizations, and Surge-RSI (2612.32598) tests model post-training. FARM (2612.37731) adds a concrete tool-and-compute orchestration case. These are related directions, not evidence of a single established architecture.
- **Evaluation design is itself a research target.** GMAtari (2612.29626) standardizes the interaction and score protocol; Surge-RSI (2612.32598) separates agents’ self-estimates from held-out lift; the ICLR study (2612.37726) tracks how research tools and evaluation choices shift. Together they emphasize measurement reliability, but the papers study different levels of evaluation.
- **Task structure and domain data can matter as much as model scale.** The compact embedding changes in 2612.32595 target geometric structure, while the eBay agent in 2612.31168 gains from market-specific data. This is a shared design intuition across different problems, not a directly comparable result.
- **The strongest momentum is concentrated in the selected cs.LG/cs.AI papers.** Four of the top ten have primary category cs.LG and four cs.AI; two have other primary categories but are cross-listed to cs.AI. A single isolated signal in this selection is AI-supported open mathematical collaboration (2612.38135), which should not be read as a broad field shift.

## Open Problems and Research Directions
- **Author-stated — hierarchy transfer and objective choice:** 2612.32595 says its main reconstruction/evaluation setups largely reward storing known hierarchies and that Brier loss is not uniformly better. **Direction:** test on unseen taxonomies and retrieval tasks, and pre-register conditions predicting when Brier training helps.
- **Author-stated — accelerator and replication scope:** 2612.33075 reports one accelerator family and sparse policy-construction replicates; GMAtari (2612.29626) excludes hard exploration and continual learning. **Direction:** run multi-vendor, repeated RSI-Kernel studies and extend standardized Atari evaluation to exploration and continual-learning settings.
- **Author-stated — noisy measurement of self-improvement:** Surge-RSI (2612.32598) reports overestimation in seven high-self-estimated runs. **Direction:** compare agent-predicted gains with blinded held-out scores over more tasks and independent runs.
- **Synthesis — causal attribution of AI-shaped research practice:** 2612.37726 finds tools whose provenance is not tied to recent papers, but describes LLM influence as suggested rather than established. **Direction:** use controlled researcher studies or timestamped workflow records to test which choices are actually LLM-originated.

## Takeaway
The clearest attention outlier is a compact hyperbolic-embedding paper, while the broader set points toward better evaluation and agents that use accumulated experience to improve future work. That pattern is promising but provisional: only 14 of 3,974 records had attention in the signal collector, and this pull had no usable citation or Hugging Face voting data.

## Method and sources
- Window: first submissions or material revisions from 2026-12-17T19:00:00Z through 2026-12-24T19:00:00Z; the corresponding arXiv announcement batch was 2026-12-25T01:00:00Z (announcement date 2026-12-25). Snapshot: 2026-12-26T02:11:13Z; the supplied signals file was generated at 2026-12-26T02:10:02Z.
- Core category query: `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`, sorted by submission date. The supplied pool reports 3,974 arXiv records, 150 stored candidate rows, and 14 candidates with external attention.
- Ranking: started from the supplied candidate scores and used the collector’s HN points/comments, relevant-category cross-list breadth, and recency as a tie-breaker. Scores and their weighted components are reported per entry; eBay and FARM tie at 1.790, with eBay’s later v2 update breaking the tie. The top three papers’ arXiv source files were checked for introductions, results/discussion, and stated limitations; all ten selected arXiv abstract pages were verified. Citation totals were not used.
- Signal availability: Hacker News was available. Hugging Face votes and Semantic Scholar citation data were unavailable in the supplied collection; their absence is not evidence of no attention or no citations. The ranking therefore reflects the signals that were available, not a complete popularity measure.
- Continuity: the 2026-12-26 rollup covers five daily editions and 45 distinct papers. None of these ten ranked papers appeared in that rollup; every one of the 45 rollup entries appeared once, so none kept recurring across those editions. Other papers in the weekly candidate pool did appear in daily editions, including Code as Policies via Geometry-Conditioned Evolution (2612.30258; best daily rank 1 on 2026-12-21), Fully Online Decentralized Learning in Markov α-Potential Games (2612.40623; rank 1 on 2026-12-25), and DogmaBench (2612.40388; rank 2 on 2026-12-25); they are continuity evidence, not additions to this signal-based top ten.
- Sources: [arXiv category query](https://export.arxiv.org/api/query?search_query=cat:cs.AI+OR+cat:cs.LG+OR+cat:stat.ML+OR+cat:cs.CL+OR+cat:cs.CV+OR+cat:cs.RO+OR+cat:cs.NE+OR+cat:cs.MA&sortBy=submittedDate&sortOrder=descending&start=0&max_results=200); all ten individual arXiv abstract links are in the paper headings. Attention discussions are linked per paper. Supplied evidence files: `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2026-12-24.signals.json` and `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2026-12-26.rollup.json`.
