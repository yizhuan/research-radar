# AI on arXiv this week — 18 December 2026 announcement batch

Ten papers from the configured AI corpus are ranked by corroborated, supplied attention signals. The strongest pattern is AI systems becoming more explicit about memory, assumptions, verification, and evaluation, alongside practical inference-efficiency work. This report looks at agentic verification and context, evaluation under real constraints, and the remaining validation gaps. arXiv has no official trending chart: this ordering is inferred, and citation evidence is limited for such recent papers.

## Top papers (ranked)

### 1. [Formally Verifying Signal's Security at the Machine-Code Level](https://arxiv.org/abs/2612.26424)
- **Abstract:** AlphaProof Code combines human-reviewed Lean specifications with autonomous proof agents to verify security properties of the unmodified compiled libsignal implementation at machine-code level.
- **Authors:** Swarat Chaudhuri, Andrew Ferraiuolo, Anton Kovsharov, Tej Chajed, Sam Schlesinger et al.
- **arXiv:** `2612.26424v1` (published 2026-12-16T11:51:54Z; categories: `cs.AI`, `cs.SE`)
- **Evidence for ranking:** Supplied score 12.253: HN 194 points and 59 comments (components 7.909 and 4.094), plus one cross-list (0.250); one HN story ([item 50946331](https://news.ycombinator.com/item?id=50946331)). Highest supplied score in the pool.
- **Claimed contribution:** The authors say AlphaProof Code proves key security properties of Signal's compiled, unmodified code, with about 4.0 million lines of Lean proof checked by Lean's kernel (arXiv abstract and Discussion).
- **Caveat:** The proofs cover one-to-one sessions, not group or multi-device use; they do not establish post-quantum post-compromise security or rule out timing leaks, and assume the hardware and OS behave as specified (authors' Discussion).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Safety & alignment; Agents & reasoning

### 2. [What Should Students of Machine Learning Still Learn?](https://arxiv.org/abs/2612.28743)
- **Abstract:** A census of German public-university ML/AI course modules motivates the author's position that understanding should remain while students' production work shrinks and judgment of goals and results grows as agents take on more analysis work.
- **Authors:** Jörg Frochte
- **arXiv:** `2612.28743v1` (published 2026-12-17T14:12:56Z; categories: `cs.CY`, `cs.LG`)
- **Evidence for ranking:** Supplied score 10.527: HN 60 points and 60 comments (6.166 and 4.111), plus one cross-list (0.250); one HN story ([item 50948271](https://news.ycombinator.com/item?id=50948271)). Second-highest supplied score.
- **Claimed contribution:** The author argues that curricula should retain conceptual understanding while emphasizing goal-setting, checking results, and accountability; the census found that 59% of modules naming a product did not require evaluating or interpreting results (arXiv abstract and paper).
- **Caveat:** The census covers one country and handbook descriptions rather than classroom practice; the author also says a key assumption—that judgment depends on understanding methods—has not been tested for ML education (paper, Limitations and Section 3).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Training & adaptation; Evaluation & benchmarks

### 3. [HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering](https://arxiv.org/abs/2612.19018)
- **Abstract:** HarnessKG searches over external knowledge-hypergraph memories using a frozen LLM's validation performance, reporting accuracy gains on medical, chemical, and legal tasks and transfer of selected memories to another frozen model.
- **Authors:** João Viterbo Vieira, José P. Carvalho, A. Pedro Aguiar
- **arXiv:** `2612.19018v1` (published 2026-12-11T18:56:09Z; categories: `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Supplied score 7.727: HN 57 points and 3 comments (6.091 and 1.386), plus one cross-list (0.250); one HN story ([item 50906326](https://news.ycombinator.com/item?id=50906326)). Third-highest supplied score.
- **Claimed contribution:** The authors present an evolutionary memory-construction and selection procedure, reporting gains over no-memory prompting and transfer of selected graphs without rebuilding (arXiv abstract and paper, Sections 1 and 8).
- **Caveat:** The paper describes a study of single-call prediction tasks across three benchmark regimes, with one primary executor and a proprietary builder; it explicitly says the systems are not validated for clinical or legal use (paper, conclusion and ethical statement).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Agents & reasoning; Retrieval & knowledge

### 4. [Accuracy within a Millisecond: Hybrid Memory-Based and Neural Next-Token Prediction on One CPU Core](https://arxiv.org/abs/2612.28930)
- **Abstract:** A small neural model paired with a four-token decision tree and nearest-neighbor memory over a frozen transformer's hidden states reaches next-token accuracy 0.333 at 0.76 ms per token on one CPU core, while the authors report that its gains do not transfer to grammatical-knowledge or text-inference benchmarks.
- **Authors:** Antal van den Bosch
- **arXiv:** `2612.28930v1` (published 2026-12-17T15:31:15Z; categories: `cs.CL`)
- **Evidence for ranking:** Supplied score 6.188: HN 38 points and 1 comment (5.495 and 0.693); one HN story ([item 50958326](https://news.ycombinator.com/item?id=50958326)). Fourth-highest supplied score.
- **Claimed contribution:** The author proposes combining token-context and hidden-state memories with a small output layer to meet a strict single-core latency budget (arXiv abstract).
- **Caveat:** The reported advantage concerns next-token prediction; the paper says it follows its encoder on grammatical-knowledge and text-inference tests (arXiv abstract).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Efficient inference & systems; Evaluation & benchmarks

### 5. [Self-Awareness in Frontier Language Models](https://arxiv.org/abs/2612.18003)
- **Abstract:** The Self-Awareness Index measures how well a model predicts its own observed behavior, and the authors evaluate 18 frontier models across five behavioral categories and 12 datasets.
- **Authors:** Pengrui Han, Peiyang Song, Xueqiang Xu, Ge Liu, Jiaxuan You
- **arXiv:** `2612.18003v1` (published 2026-12-11T05:39:14Z; categories: `cs.CL`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Supplied score 4.013: HN 4 points and 2 comments (2.414 and 1.099), plus two cross-lists (0.500); one HN story ([item 50901219](https://news.ycombinator.com/item?id=50901219)).
- **Claimed contribution:** The authors introduce a reference-answer-free framework for evaluating predictions against observed model behavior and report that task-level variability gives way to a more stable model ordering when behaviors and tasks are combined (arXiv abstract).
- **Caveat:** The abstract reports that models often predict the direction of behavioral differences while their numerical predictions remain inaccurate (arXiv abstract).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Evaluation & benchmarks; Safety & alignment

### 6. [DECIDE Benchmark: Decision Evaluation in Calls](https://arxiv.org/abs/2612.28106)
- **Abstract:** DECIDE is a benchmark of 4,867 questions from 570 production AI-human call recordings, designed to test audio decision models on business intent, routing, tool selection, turn-taking, and voice properties.
- **Authors:** Harsh Pare, Naman Jain, Jayakrishna Sahit Patnala, Sachin Kumar Singh, Siddharth Batra
- **arXiv:** `2612.28106v1` (published 2026-12-17T07:40:36Z; categories: `cs.AI`, `cs.CL`, `cs.LG`, `cs.SD`)
- **Evidence for ranking:** Supplied score 3.091: HN 2 points and 1 comment (1.648 and 0.693), plus three cross-lists (0.750); one HN story ([item 50949823](https://news.ycombinator.com/item?id=50949823)). It also appeared in the 18 Dec daily edition at rank 4; that continuity signal did not determine this weekly placement.
- **Claimed contribution:** The authors provide a benchmark for grounded audio decisions in voice-AI calls, with clips ranging from 3 to 25 seconds (arXiv abstract).
- **Caveat:** The reported contribution is a benchmark built from the specified production-call corpus; the abstract does not establish that performance generalizes to other call domains or recording conditions (arXiv abstract scope).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Multimodal & vision-language; Evaluation & benchmarks

### 7. [No More Engine Support Required: Turning Any PyTorch Model into Fast LLM Inference](https://arxiv.org/abs/2612.18018)
- **Abstract:** InferGen compiles a PyTorch model's forward computation into incremental, model-agnostic inference execution and reports generation of implementations for nine models in under 30 seconds.
- **Authors:** Ting Sun, Yixuan Qiu, Yanru Li, Quzhe Huang, Miaolei Zhang et al.
- **arXiv:** `2612.18018v1` (published 2026-12-11T06:04:05Z; categories: `cs.DC`, `cs.LG`, `cs.PL`)
- **Evidence for ranking:** Supplied score 2.579: HN 3 points and 0 comments (2.079), plus two cross-lists (0.500); one HN story ([item 50944667](https://news.ycombinator.com/item?id=50944667)).
- **Claimed contribution:** The authors say InferGen emits inference implementations without changing the original model and reports up to 789.1x throughput over compiled full-prefix execution for models lacking native engine support (arXiv abstract).
- **Caveat:** That maximum is for models without native engine support; for models already supported by vLLM, the paper reports parity on geometric-average throughput (arXiv abstract).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Efficient inference & systems

### 8. [ACES: Specializing Query Engines with AI Agents under Assumption Contracts](https://arxiv.org/abs/2612.26905)
- **Abstract:** ACES makes user-permitted assumptions explicit as machine-checkable contracts for AI agents specializing query engines, reporting improved assumption use and speedups on TPC-H across five frontier LLMs.
- **Authors:** Chenyang Zhang, Baotong Lu, Ruize Tang, Tianzheng Wang, Chen Xu et al.
- **arXiv:** `2612.26905v1` (published 2026-12-16T16:30:46Z; categories: `cs.DB`, `cs.AI`, `cs.MA`, `cs.SE`)
- **Evidence for ranking:** Supplied score 2.398: HN 2 points and 0 comments (1.648), plus three cross-lists (0.750); one HN story ([item 50941350](https://news.ycombinator.com/item?id=50941350)). Tied with OLM on score and components; placed ahead by the newer submission date as a tie-break.
- **Claimed contribution:** The authors propose an assumptions-as-specification approach with refinement verification and witness-guided optimization; on TPC-H they report correctly exploiting 67.9–85.8% of assumptions and 2.1–5.9x geometric-mean speedups over prior approaches (arXiv abstract).
- **Caveat:** The reported evaluation is on TPC-H; the abstract does not establish performance across other query workloads or data distributions (arXiv abstract scope).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Agents & reasoning; Efficient inference & systems

### 9. [Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806)
- **Abstract:** The operator language model maps descriptions, sparse measurements, or examples to PDE solutions across 30 equation families, then uses a classical solver to correct its predictions, with the authors reporting errors as low as 10^-11.
- **Authors:** Juan Diego Toscano, Qile Jiang, George Em Karniadakis
- **arXiv:** `2612.22806v1` (published 2026-12-14T17:57:26Z; categories: `cs.LG`, `cs.AI`, `math.NA`, `physics.comp-ph`)
- **Evidence for ranking:** Supplied score 2.398: HN 2 points and 0 comments (1.648), plus three cross-lists (0.750); one HN story ([item 50909635](https://news.ycombinator.com/item?id=50909635)). Same score and components as ACES, but older submission date.
- **Claimed contribution:** The authors combine an unlabeled JEPA-trained operator latent space with a predictor-corrector that uses a classical numerical solver (arXiv abstract).
- **Caveat:** The highest precision relies on correction by a classical solver, and the reported scope is 30 PDE families plus the examples described by the authors (arXiv abstract).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Training & adaptation; Evaluation & benchmarks

### 10. [Fundamentals of Topological Deep Learning: Domains, Operators, and Architectures](https://arxiv.org/abs/2612.26624)
- **Abstract:** This book-length work frames topological deep learning through three coupled elements: structured computational domains, signals on their cells, and operators that propagate those signals across incidences.
- **Authors:** Mustafa Hajij, Vincent P. Grande, Theodore Papamarkou, Tolga Birdal, Michael T. Schaub
- **arXiv:** `2612.26624v1` (published 2026-12-16T14:14:58Z; categories: `cs.LG`, `cs.CV`, `cs.SI`, `math.AT`, `stat.ML`)
- **Evidence for ranking:** Supplied score 2.040: HN 1 point and 0 comments (1.040), plus four cross-lists (1.000); one HN story ([item 50954196](https://news.ycombinator.com/item?id=50954196)).
- **Claimed contribution:** The authors organize the foundations of topological deep learning around domains, cochain signals, and structural operators (arXiv abstract).
- **Caveat:** The abstract presents a foundational synthesis rather than a new empirical benchmark result; it also notes that a precursor appeared as arXiv:2206.00606 (arXiv abstract and comment).
- **Announcement type:** new submission, 2026-12-18 announcement batch
- **Themes:** Training & adaptation

## Trending Research Themes

- **Agentic systems with explicit correctness controls:** AlphaProof Code requires human-approved specifications and kernel-checked machine-code proofs; ACES makes specialization assumptions machine-checkable; HarnessKG selects external memory using validation evidence. These papers shift some attention from agent output quality to auditable constraints and artifacts, not to a single shared method.
- **Evaluation is moving closer to operational use:** DECIDE tests audio decisions in realistic call recordings, while the Self-Awareness Index evaluates predicted versus observed model behavior. The ML-education paper similarly argues that students must be able to set goals and interrogate results. This is a recurring evaluation concern, not evidence of a field-wide breakthrough.
- **Inference efficiency remains a systems problem:** the one-core next-token hybrid, InferGen's model-agnostic compilation, and ACES's specialized query engines each target a different bottleneck—token latency, missing engine support, and workload-specific database execution.
- **Structure as a useful prior appears in two distinct settings:** HarnessKG searches structured hypergraph memory for task knowledge, while the Operator Language Model organizes PDEs in an operator latent space and corrects predictions with numerical solvers. The connection is methodological, not a claim that the approaches are equivalent.

The ten selected papers span six primary categories: cs.AI (3), cs.CL (2), cs.LG (2), cs.CY (1), cs.DC (1), and cs.DB (1). The list therefore does not reduce the configured corpus to cs.LG alone.

## Open Problems and Research Directions

- **Author-stated open problem — machine-code assurance:** AlphaProof Code excludes group and multi-device sessions, post-quantum post-compromise security, timing leakage, and proof of hardware/OS behavior. A follow-up could extend the specifications to those cases and validate the hardware/OS semantic assumptions against independent implementations (2612.26424).
- **Author-stated open problem — what students learn with agents:** the education paper's census is limited to German public-university module descriptions, and the authors say the understanding-to-judgment assumption is untested. A useful next study would compare agent-supported and non-agent-supported course designs across countries, measuring whether students can detect leakage, justify baselines, and transfer judgment to new tasks (2612.28743).
- **Synthesis — memory generalization:** HarnessKG reports results across three task regimes but describes single-call prediction, one primary executor, and a proprietary builder. Test whether its gains persist across open builders, multiple executors, more task types, and repeated seeds while separately measuring validation-selection effects (2612.19018).
- **Synthesis — calibrated self-prediction and audio decisions:** the Self-Awareness Index finds that direction predictions can be more reliable than numerical estimates; DECIDE supplies a real-call benchmark but its abstract does not establish cross-domain generalization. Follow-up evaluations could measure calibration and failure under distribution shift, and compare direct-audio decisions against transcript-based cascades on independently collected calls (2612.18003, 2612.28106).
- **Synthesis — systems portability and physical-model mismatch:** InferGen's evaluation covers nine models, ACES uses TPC-H, and the OLM relies on a classical solver for correction. Broaden tests across model architectures, query distributions, hardware and energy budgets, and PDE cases where the assumed governing equation or solver is uncertain (2612.18018, 2612.26905, 2612.22806).

## Notable shifts

The supplied daily roll-up covers editions dated 14, 15, 16, and 18 December. Of the ten papers ranked here, DECIDE was already featured on 18 December at daily rank 4. ColorGUI appeared in the 14 December edition at rank 1, but falls below this weekly report's score cutoff. Every entry in the roll-up has one appearance, so no paper is shown as recurring across the daily editions; daily visibility is continuity evidence, not this week's ranking basis.

## Takeaway

This week's strongest attention signals favor work that makes agent behavior or system performance more inspectable: formal proofs, structured memory, explicit assumptions, and measurable latency or audio decisions. These are promising directions, but the evidence is still uneven—single benchmarks, limited scopes, and untested generalization remain common.

## Method and sources

- **Window:** 2026-12-10T19:00:00Z through 2026-12-17T19:00:00Z; weekly arXiv announcement batch announced 2026-12-18T01:00:00Z. Snapshot: 2026-12-19T02:10:47Z. All ten selected papers are new v1 submissions in the window, not revisions.
- **Scope/query:** core categories cs.AI, cs.LG, stat.ML, cs.CL, cs.CV, cs.RO, cs.NE, and cs.MA (query: `cat:cs.AI OR cat:cs.LG OR cat:stat.ML OR cat:cs.CL OR cat:cs.CV OR cat:cs.RO OR cat:cs.NE OR cat:cs.MA`). The supplied collector covered 3,920 arXiv records, 150 candidate entries, and 17 with external-attention signals; every selected paper's arXiv abstract page was checked for title, authors, version, submission timestamp, categories, and abstract. Full arXiv HTML was also read for the top three papers, including their introductions, results/discussion, and stated boundaries.
- **Inference:** ranking starts from the supplied signal scores, with recency used only to break the ACES/OLM tie. The collector's disclosed weights are HF upvotes 3.0, HN points 1.5, HN comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25; the per-paper evidence above cites the HN and cross-list component values used. A zero score would indicate no external attention signal found, not lack of merit.
- **Unavailable sources:** the supplied collector reported Hugging Face and Semantic Scholar unavailable for this window. Their signals were not treated as zero; ranking therefore relies on available Hacker News discussion and cross-list breadth. Citation totals and citation velocity are not used. The supplied collector reported arXiv and Hacker News signal collection as available.
- **Continuity:** daily-edition appearances are summarized from `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2026-12-19.rollup.json`; they did not alter weekly ranks.
- **Sources:** verified primary pages: [2612.26424](https://arxiv.org/abs/2612.26424), [2612.28743](https://arxiv.org/abs/2612.28743), [2612.19018](https://arxiv.org/abs/2612.19018), [2612.28930](https://arxiv.org/abs/2612.28930), [2612.18003](https://arxiv.org/abs/2612.18003), [2612.28106](https://arxiv.org/abs/2612.28106), [2612.18018](https://arxiv.org/abs/2612.18018), [2612.26905](https://arxiv.org/abs/2612.26905), [2612.22806](https://arxiv.org/abs/2612.22806), [2612.26624](https://arxiv.org/abs/2612.26624). Each evidence field links its HN story where one was collected.
