# arXiv AI daily — 2026-12-15 announcement batch

Eight selected papers. The strongest repeated pattern is practical agent systems paired with verifiable evaluation or compute-saving methods; multimodal assessment and scientific ML provide additional signals. Spoken agenda: procurement-risk embeddings, improved PINN optimization, benchmarks, then agent tooling and efficient inference. Global caveat: arXiv publishes no official trending chart, so this ordering is inferred; no candidate had recorded external-attention evidence in the signal pool and citation evidence is limited for these new papers, so actual popularity cannot be established.

## Top papers (ranked)

### 1. [Open for All, Fit for One: LLM-Embeddings of Procurement Eligibility Requirements as Ex-Ante Corruption Risk Signal](https://arxiv.org/abs/2612.19432)
- **Abstract:** The authors test whether LLM embeddings of tender eligibility text improve ex-ante prediction of single bidding across 4,718 Estonian procurement procedures, reporting up to a 0.25 ROC-AUC increase for comparisons within the same sector.
- **Authors:** Andrea Longobucco, Federico Ravenda, Felix Alshut, Mihaly Fazekas, Javier Garcia-Bernardo et al.
- **arXiv:** `2612.19432v1` (published 2026-12-11T21:54:37Z; categories: `cs.AI`, cross-lists `cs.CL`, `cs.CY`, `cs.LG`, `econ.GN`)
- **Evidence for ranking:** Signal score 1.00, entirely from 4 cross-lists (0.25 each); this is the largest cross-list count in the candidate pool, and the paper spans three core AI categories (`cs.AI`, `cs.CL`, `cs.LG`).
- **Claimed contribution:** The paper reports that requirement-text embeddings improve the prediction of single bidding beyond structured features, particularly within sectors where structured data alone has little discriminatory power.
- **Caveat:** The authors emphasize that single bidding is a proxy for low competition, not proof of corruption; the data are from Estonia and include pandemic-era shocks, limiting transferability.
- **Announcement type:** new submission, 2026-12-15 announcement batch
- **Themes:** Retrieval & knowledge; Evaluation & benchmarks

### 2. [Robust and accurate physics-informed neural networks](https://arxiv.org/abs/2612.19408)
- **Abstract:** The authors modify the DSGNAR optimizer to use residual-curvature information in step correction and selection, and demonstrate high-accuracy PINN solutions on selected forward and inverse PDE problems.
- **Authors:** Joseph Webb, Coralia Cartis
- **arXiv:** `2612.19408v1` (published 2026-12-11T21:26:23Z; categories: `cs.LG`, cross-lists `math.NA`, `math.OC`, `physics.comp-ph`, `physics.flu-dyn`)
- **Evidence for ranking:** Signal score 1.00 from 4 cross-lists (0.25 each), tied for the largest cross-list count in the pool; it is a core `cs.LG` paper with cross-domain numerical-physics relevance.
- **Claimed contribution:** The paper attributes its PINN accuracy and reduced per-iteration cost to curvature-corrected trial steps, curvature-informed step lengths, and truncated factorizations in an updated DSGNAR framework.
- **Caveat:** The reported accuracy is demonstrated on a defined set of PDE and inverse-problem examples; it does not establish equivalent performance for arbitrary equations, boundary conditions, or problem scales.
- **Announcement type:** new submission, 2026-12-15 announcement batch
- **Themes:** Training & adaptation; Efficient inference & systems

### 3. [HighSchoolBench: Is Your Multimodal LLM Smarter Than a High Schooler?](https://arxiv.org/abs/2612.20086)
- **Abstract:** The authors introduce a 9,856-question, 11-subject benchmark drawn from 24 Grades 9–12 assessments and evaluate 22 language and vision-language models, finding persistent difficulty on open-ended, image-based, and worked-solution questions.
- **Authors:** Krishna Rani, Jennifer D'Souza
- **arXiv:** `2612.20086v1` (published 2026-12-12T16:11:09Z; categories: `cs.AI`, cross-lists `cs.CL`, `cs.CV`, `cs.IR`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each), covering three core categories: AI, language, and vision; selected among the highest-scoring benchmark papers in the pool.
- **Claimed contribution:** The paper contributes a reusable curation pipeline and a benchmark preserving passages, equations, diagrams, charts, maps, and tables, alongside zero- and few-shot results for 22 models.
- **Caveat:** The authors exclude 95 open-ended questions that require visual responses because dedicated evaluation protocols are needed; the benchmark is built from U.S.-based assessments and competitions.
- **Announcement type:** new submission, 2026-12-15 announcement batch
- **Themes:** Multimodal & vision-language; Evaluation & benchmarks

### 4. [Learning Libraries of Scheduling Heuristics with Verifiable Rewards](https://arxiv.org/abs/2612.20271)
- **Abstract:** RuleForge iteratively asks a language model to propose scheduling heuristics, scores them in a simulator, and retains complementary rules using a Shapley-value-style library-credit reward.
- **Authors:** Saif Punjwani, Zhiting Zhu, Wael Boukhobza, Jiang Yan Xu, Cong Ding et al.
- **arXiv:** `2612.20271v1` (published 2026-12-12T22:04:11Z; categories: `cs.LG`, cross-lists `cs.AI`, `cs.CL`, `cs.DC`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each), including `cs.AI` and `cs.CL` alongside its `cs.LG` primary category; the signal pool records no higher-scoring scheduling-agent paper.
- **Claimed contribution:** The authors report that RuleForge outperforms tested LLM-driven baselines on overloaded inference scheduling and four classical optimization problems for matched simulator budget or GPU time, and beats replays of documented schedulers on two public cluster traces.
- **Caveat:** The authors say RuleForge requires gradable goals, an exact verifier, and a seed library; they also did not validate some solver implementations against the production systems they emulate.
- **Announcement type:** new submission, 2026-12-15 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Efficient inference & systems

### 5. [KeyTree: Efficient RL Post-Training for Interactive Robot World Models with Adaptive Prefix Trees](https://arxiv.org/abs/2612.19717)
- **Abstract:** KeyTree shares rollout prefixes in physics-aware trees and branches at informative moments to reduce redundant RL post-training for robot world models; the authors report up to 9.0× faster updates and improved real-robot success in their test setting.
- **Authors:** Wenqi Jia, Sian Jin, Sheng Di, Miao Yin
- **arXiv:** `2612.19717v1` (published 2026-12-12T07:03:21Z; categories: `cs.RO`, cross-lists `cs.CV`, `cs.DC`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each), spanning three core AI categories (`cs.RO`, `cs.CV`, `cs.LG`) and landing among the pool's highest-scoring robotics candidates.
- **Claimed contribution:** The paper presents adaptive prefix-tree rollouts with shared KV-cache and shared-prefix gradients; on a 1B DROID world model it reports up to 9× faster updates and 65% versus 40% success for the compared real-robot policies.
- **Caveat:** The authors note that their SAM 3 mask rewards are 2D and miss depth; their experiments use a specific 1B world model and robot-task setup.
- **Announcement type:** new submission, 2026-12-15 announcement batch
- **Themes:** Robotics & control; Efficient inference & systems; Training & adaptation

### 6. [Xatu: Robust One-Turn Search and Two-Scale Adaptation for Best-of-Three Pokémon VGC](https://arxiv.org/abs/2612.20094)
- **Abstract:** Xatu combines a human-game-cloned policy with robust one-turn matrix-game search and adaptation across a best-of-three series, reporting strong results in controlled tests, a public Pokémon ladder, and matches against invited experts.
- **Authors:** Xin Li
- **arXiv:** `2612.20094v1` (published 2026-12-12T16:18:29Z; categories: `cs.AI`, cross-lists `cs.GT`, `cs.LG`, `cs.MA`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each), including `cs.LG` and `cs.MA` in addition to primary `cs.AI`; it is one of the highest-scoring multi-agent/game-agent candidates.
- **Claimed contribution:** The paper reports that a 1.4-GPU-hour cloned policy plus lightweight search and two-scale opponent adaptation beats the specified game-theoretic baselines and reaches the top 1% of the public ranked ladder in its preregistered runs.
- **Caveat:** Evidence is specific to Pokémon VGC; the public-ladder result covers 225 sets and the expert comparison covers 18 mirror sets, so it does not establish general performance across games or adversaries.
- **Announcement type:** new submission, 2026-12-15 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 7. [CG-DIS: Confidence-Gated Dynamic Inference for Energy-Efficient Large Language Models on Consumer Laptops](https://arxiv.org/abs/2612.19911)
- **Abstract:** CG-DIS lets a small language model answer first and escalates to a larger model when a calibrated confidence gate triggers, reporting lower measured energy use and latency on a consumer-laptop test.
- **Authors:** Sghir Abderrahman, Anouar Imel, Fuad Al-Yarimi, Muhammad Uzair, Muhammad Adil et al.
- **arXiv:** `2612.19911v1` (published 2026-12-12T12:25:19Z; categories: `cs.LG`, cross-lists `cs.AR`, `cs.CL`, `cs.PF`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each), including `cs.CL` alongside primary `cs.LG`; the title and abstract directly address adaptive LLM inference efficiency.
- **Claimed contribution:** In a prospective 4,000-question test using Qwen2.5-1.5B and -7B on an RTX 5060 laptop, the authors report 40.8% lower GPU energy and 45% faster answers for a 2.9-point accuracy cost versus always using the large model.
- **Caveat:** Evaluation is limited to one laptop GPU, one model-family pair, and the reported question set; the paper names joint battery evaluation and multi-agent assistants as future work.
- **Announcement type:** new submission, 2026-12-15 announcement batch
- **Themes:** Efficient inference & systems; Evaluation & benchmarks

### 8. [MCP-Web: Effortlessly Exposing Frontend State, Actions, and UIs as Tools to AI Agents at Scale](https://arxiv.org/abs/2612.19621)
- **Abstract:** MCP-Web exposes declarative web-app state and actions as agent tools and compares JSON and code interfaces across three visualization grammars and large schemas.
- **Authors:** Fritz Lekschas, Emily Reif
- **arXiv:** `2612.19621v1` (published 2026-12-12T04:05:49Z; categories: `cs.SE`, cross-lists `cs.AI`, `cs.CL`, `cs.HC`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists (0.25 each), including both `cs.AI` and `cs.CL`; selected as a high-scoring agent-tooling paper with direct primary-page verification.
- **Claimed contribution:** Across schemas of 42k–385k tokens, six model settings, and 4,320 generations, the authors find one JSON or code tool can match the tested many-small-tools quality while using substantially fewer tokens in the latter comparison.
- **Caveat:** The authors caution that models may have seen the three tested grammars during training, which may limit transfer to unfamiliar schemas; evaluation on a private large schema remains future work.
- **Announcement type:** new submission, 2026-12-15 announcement batch
- **Themes:** Agents & reasoning; Efficient inference & systems

## Trending Research Themes

- Agent systems are becoming more structured and testable in this sample: RuleForge uses simulator-verifiable rewards to build a diverse heuristic library, MCP-Web exposes frontend state through tools, and Xatu combines search with opponent adaptation. These are separate systems, not evidence of one settled agent architecture.
- Compute-aware methods recur across multiple settings. KeyTree reuses generated prefixes during RL post-training, CG-DIS escalates selectively between model sizes, and the PINN paper uses curvature-aware steps and truncated factorization. Their gains are reported on different tasks and hardware, so direct comparisons are not warranted.
- Evaluation is widening beyond multiple-choice text: HighSchoolBench preserves image and document context and includes open-ended answers; RuleForge and Xatu use task simulators or live-game outcomes; the procurement study evaluates temporal holdout performance. Their caveats show that benchmark scope and proxy labels still matter.
- The strongest multimodal signal is benchmark- and robotics-focused: HighSchoolBench finds image-based and worked-solution tasks difficult, while KeyTree studies visual world-model post-training. This is a small sample, not a claim of a field-wide shift.
- Isolated applied signal: the procurement paper uses multilingual embeddings to prioritize audit risk from tender requirements, but its single-bid target is a proxy and this is one application paper in the selected set.

## Open Problems and Research Directions

- **Author-stated open problem — corruption-risk validity:** Single bidding signals low competition rather than corruption, and Estonia's procurement context may not transfer. **Research direction (synthesis):** validate the model prospectively across several countries and procurement regimes, and compare risk flags with adjudicated audit outcomes, not only bidding counts. [Procurement study](https://arxiv.org/abs/2612.19432)
- **Author-stated open problem — missing visual answers:** HighSchoolBench excludes 95 open-ended questions requiring visual responses. **Research direction (synthesis):** define scoring protocols for generated diagrams and other visual outputs, then add them to the benchmark; separately test curriculum and assessment sources beyond the current U.S.-based collection. [HighSchoolBench](https://arxiv.org/abs/2612.20086)
- **Author-stated open problem — 3D physical feedback:** KeyTree's 2D SAM 3 mask rewards do not capture depth. **Research direction (synthesis):** compare 2D masks, 3D tracks, and physics-engine rewards under matched rollout budgets, and replicate the speed/robot-success results on additional world models and tasks. [KeyTree](https://arxiv.org/abs/2612.19717)
- **Author-stated open problem — production validity for learned schedulers:** RuleForge needs gradable goals, an exact verifier, and a seed library; some emulated solver implementations were not checked against their production counterparts. **Research direction (synthesis):** test in shadow or controlled production deployments and stress-test whether learned libraries remain useful when objectives and workload distributions shift. [RuleForge](https://arxiv.org/abs/2612.20271)
- **Author-stated open problem — tool-interface generalization:** MCP-Web's tested grammars may have appeared in model training, and private large schemas remain untested. **Research direction (synthesis):** evaluate on unseen, held-out application schemas and measure whether tool coverage preserves user/agent parity as applications evolve. [MCP-Web](https://arxiv.org/abs/2612.19621)
- **Author-stated open problem — device and interaction scope:** CG-DIS identifies joint battery evaluation and multi-agent assistants as future work; Xatu's strongest results are in one game. **Research direction (synthesis):** test energy/accuracy trade-offs across device types and model families, and measure whether opponent adaptation transfers to unrelated imperfect-information games. [CG-DIS](https://arxiv.org/abs/2612.19911); [Xatu](https://arxiv.org/abs/2612.20094)

## Takeaway

The most coherent research signal is a push toward AI systems whose decisions can be checked against simulators, interfaces, or physical outcomes, alongside explicit effort to reduce inference and training cost. The rankings here are weak popularity evidence: cross-list breadth is the only recorded score component, and transfer beyond each paper's tested setting remains uncertain.

## Method and sources

- **Window:** daily arXiv announcement batch dated 2026-12-15; announcement time 2026-12-15T01:00:00Z. Its submission window is 2026-12-11T19:00:00Z through 2026-12-14T19:00:00Z. This is the latest batch, not a prior-batch substitute. All eight selected papers are v1 submissions in the window; none is a revision.
- **Snapshot:** signal bundle generated at 2026-12-15T03:05:01Z; broad-query and page verification followed, with the API response updated at 2026-12-15T03:08:03Z.
- **Core categories queried:** `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`. Recent listings were checked for all eight categories. A broad arXiv API query over this scope yielded 401 new submissions in the timestamp window (no revisions among those results).
- **Candidate pool and attention:** primary ranking evidence was `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-15.signals.json`. It lists weights of 0.25 per cross-list, 3.0 per Hugging Face upvote, 1.5 per Hacker News point, 1.0 per comment, 2.0 per citation, 1.0 per influential citation, and 0.5 per code star. All selected scores came only from cross-list breadth: 4 cross-lists = 1.00; 3 = 0.75. The signal file reports 367 arXiv items and `pool_size` 367 but contains 150 candidate objects; the separate broad API query found 401 eligible submissions. This count mismatch means the rankings are comparative only within the available 150-object candidate array, not a completeness claim. The file reports `with_attention: 0`; its Hugging Face and Hacker News collectors were marked available but no candidates had recorded attention values. Semantic Scholar citation and influential-citation evidence was unavailable (the source status was an HTTP 429 response), so citations are not used. A zero score is not evidence of unimportance.
- **Ranking rule:** rank by recorded signal score, then by breadth across the configured core categories and direct AI relevance; use recency only as a tie-breaker. Scores are shown with their actual component and are not an independent popularity metric. The eight-paper selection includes 3 primary `cs.AI`, 3 `cs.LG`, 1 `cs.RO`, and 1 `cs.SE` paper; the broader API results had the most primary-category entries in `cs.CV` (100), followed by `cs.LG` (75) and `cs.AI` (69), so the selected sample is deliberately AI-relevant rather than proportional to category volume.
- **Verification:** every selected arXiv abstract page was checked against its arXiv ID, version, title, authors, dates, and category metadata. The introductions, results, and limitations/conclusions were also reviewed in the experimental HTML full text for the three highest-ranked papers where available. Abstract pages and PDFs: [2612.19432](https://arxiv.org/abs/2612.19432) / [PDF](https://arxiv.org/pdf/2612.19432), [2612.19408](https://arxiv.org/abs/2612.19408) / [PDF](https://arxiv.org/pdf/2612.19408), [2612.20086](https://arxiv.org/abs/2612.20086) / [PDF](https://arxiv.org/pdf/2612.20086), [2612.20271](https://arxiv.org/abs/2612.20271) / [PDF](https://arxiv.org/pdf/2612.20271), [2612.19717](https://arxiv.org/abs/2612.19717) / [PDF](https://arxiv.org/pdf/2612.19717), [2612.20094](https://arxiv.org/abs/2612.20094) / [PDF](https://arxiv.org/pdf/2612.20094), [2612.19911](https://arxiv.org/abs/2612.19911) / [PDF](https://arxiv.org/pdf/2612.19911), [2612.19621](https://arxiv.org/abs/2612.19621) / [PDF](https://arxiv.org/pdf/2612.19621). Recent category listings: [cs.AI](https://arxiv.org/list/cs.AI/recent), [cs.LG](https://arxiv.org/list/cs.LG/recent), [stat.ML](https://arxiv.org/list/stat.ML/recent), [cs.CL](https://arxiv.org/list/cs.CL/recent), [cs.CV](https://arxiv.org/list/cs.CV/recent), [cs.RO](https://arxiv.org/list/cs.RO/recent), [cs.NE](https://arxiv.org/list/cs.NE/recent), [cs.MA](https://arxiv.org/list/cs.MA/recent).
