# arXiv Trending AI — Weekly — 2026-11-26 to 2026-12-03

**Headline.** The configured AI corpus yields 10 attention-ranked papers for the 26 November 2026 19:00 UTC–3 December 2026 19:00 UTC window (weekly signal batch announced 4 December); the clearest pattern is evaluation of agents in longer, more grounded workflows, alongside conditional video/world generation. This report moves from agent harnesses and model efficiency through embodied and multimodal benchmarks to generative systems. arXiv has no official trending chart: ordering is inferred from available attention signals, and citation evidence is limited because Semantic Scholar data was unavailable and very recent papers have had little time to accrue citations.

Snapshot: 2026-12-05T13:29:46Z.

## Top papers (ranked)

### 1. [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442)
- **Abstract:** Freehand gives frontier models a shell, memory, and a usage meter while leaving workflow choices to the model; the authors report better, cheaper, and faster results than comparison harnesses across 11 settings.
- **Authors:** Zezi Zeng; Yuke Zhao; Muzhao Tian; Yifan Yang; Qi Dai; et al.
- **arXiv:** `2612.02442v1` (published 2026-12-01T18:59:11Z; categories: `cs.AI`, `cs.CL`, `cs.SE`)
- **Evidence for ranking:** Collector score 23.969 (HF component 15.579, HN points 3.454, HN comments 0.693, code stars 3.743, cross-lists 0.500); raw signals: 179 HF upvotes, 1,783 linked-code stars, 9 HN points/1 comment, 2 cross-list categories. [HF signal](https://huggingface.co/papers/2612.02442) · [HN discussion](https://news.ycombinator.com/item?id=50749174).
- **Claimed contribution:** The authors introduce a general-purpose, low-prescription agent harness and report it outperforming first-party harnesses in all 11 tested settings, with lower average cost and runtime (arXiv abstract).
- **Caveat:** The reported advantage is specific to five domains and three frontier model families; the abstract says first-party harnesses win again with lower-tier models.
- **Announcement type:** new submission; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Agents & reasoning; Efficient inference & systems

### 2. [Recurloop Transformer: Superposition Across Depth and Tokens](https://arxiv.org/abs/2612.03907)
- **Abstract:** Recurloop combines shared-weight depth and cross-token loops using gated feedback and two-stream multiplexing, with the authors reporting improved matched-compute results across models from 113M to 1.3B parameters.
- **Authors:** Wenjun Feng; Yifei Shen; Hao Liu; Jinbo Sun; Haoxiang Guan; et al.
- **arXiv:** `2612.03907v1` (published 2026-12-02T14:25:40Z; categories: `cs.CL`)
- **Evidence for ranking:** Collector score 18.939 (HF 14.461, HN points 2.414, code stars 2.064); raw signals: 123 HF upvotes, 61 linked-code stars, 4 HN points/0 comments. [HF signal](https://huggingface.co/papers/2612.03907) · [HN discussion](https://news.ycombinator.com/item?id=50765898).
- **Claimed contribution:** The authors propose a recurrent transformer architecture that preserves a token pathway while fusing carried history, reporting up to 2.39× FLOP efficiency and 1.64×–1.85× H100 training speedups in their tested setting (arXiv abstract).
- **Caveat:** Evaluations span 113M–1.3B parameters and matched-token/FLOP comparisons; the abstract does not establish scaling behavior beyond that range.
- **Announcement type:** new submission; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Training & adaptation; Efficient inference & systems

### 3. [Time to Ground: Can GUI Grounding Match Human Efficiency?](https://arxiv.org/abs/2611.41659)
- **Abstract:** The paper introduces a human-time-referenced GUI grounding benchmark and metric, finding that agents approach human efficiency on simple tasks but remain substantially behind on small targets, complex interfaces, and stringent response-time tasks.
- **Authors:** Chenhao Dang; Jiahe Song; Tonghan Wang; Xiaoce Wang; Li Meng; et al.
- **arXiv:** `2611.41659v2` (published 2026-11-30T17:14:17Z; updated 2026-12-03T13:22:00Z; categories: `cs.CV`, `cs.AI`)
- **Evidence for ranking:** Collector score 18.853 (HF 16.784, code stars 1.819, cross-lists 0.250); raw signals: 268 HF upvotes, 37 linked-code stars, 1 cross-list category. [HF signal](https://huggingface.co/papers/2611.41659).
- **Claimed contribution:** The authors present ScreenSpot-Efficiency (9,160 tasks) and H-GATE, evaluating accuracy and latency against human completion times across five benchmarks and 87 inference configurations (arXiv abstract).
- **Caveat:** The authors report unresolved gaps on small targets, complex interfaces, and time-sensitive interaction; the most efficient model also varies by hardware.
- **Announcement type:** revision; updated 2026-12-03T13:22:00Z; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Evaluation & benchmarks

### 4. [EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments](https://arxiv.org/abs/2612.04362)
- **Abstract:** EmbodiVerse evaluates physical-AI models on 1,000 tasks across 143 embodiments, including missing configuration information and sensor or actuator faults, and reports continuing difficulty with reliable contact control and dynamic stabilization.
- **Authors:** Chengyang Li; Bai Xu; Chi Su; Anqi Li; Haowen Sun; et al.
- **arXiv:** `2612.04362v1` (published 2026-12-02T18:59:55Z; categories: `cs.RO`)
- **Evidence for ranking:** Collector score 18.462 (HF 16.126, code stars 2.336); raw signals: 215 HF upvotes and 106 linked-code stars. [HF signal](https://huggingface.co/papers/2612.04362).
- **Claimed contribution:** The authors introduce a real-to-sim benchmark for open-world embodiments and report tests of embodiment awareness and online identification under deployment-like disruptions (arXiv abstract).
- **Caveat:** The authors specifically identify precise contact control and continuous dynamic stabilization as unresolved; benchmark evidence alone does not establish reliable real-world deployment.
- **Announcement type:** new submission; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Robotics & control; Evaluation & benchmarks

### 5. [PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act](https://arxiv.org/abs/2612.00725)
- **Abstract:** In a 94-level interactive 3D escape-room benchmark, the authors find that six frontier MLLMs solve localized-clue tasks far more often than tasks combining extensive exploration and complex puzzles, and test an evidence-grounded memory method.
- **Authors:** Ran Chen; Haodong Wang; Haojian Huang
- **arXiv:** `2612.00725v1` (published 2026-12-01T02:03:56Z; categories: `cs.RO`)
- **Evidence for ranking:** Collector score 17.275 (HF 16.379, code stars 0.896); raw signals: 234 HF upvotes and 5 linked-code stars. [HF signal](https://huggingface.co/papers/2612.00725).
- **Claimed contribution:** The authors introduce PuzzleMixEscape and CoordMem; they report that selectively surfaced task-relevant memory raises escape rate by 4.2%, whereas dumping the full memory yields no gain (arXiv abstract).
- **Caveat:** Results are on a constructed escape-room benchmark with six tested MLLMs; transfer to open-world physical tasks is not established by the abstract.
- **Announcement type:** new submission; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Multimodal & vision-language

### 6. [Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://arxiv.org/abs/2612.02428)
- **Abstract:** This survey argues that video generation is moving from open-ended invention toward conditional rendering guided by references or externally constructed structure, and organizes the design space into a specification ladder.
- **Authors:** Xinye Li; Liuzhou Zhang; Te Sun; Shipeng Luo; Lingshuai Lin; et al.
- **arXiv:** `2612.02428v1` (published 2026-12-01T18:57:01Z; categories: `cs.CV`, `cs.AI`)
- **Evidence for ranking:** Collector score 17.171 (HF 14.461, code stars 2.460, cross-lists 0.250); raw signals: 123 HF upvotes, 136 linked-code stars, 1 cross-list category. [HF signal](https://huggingface.co/papers/2612.02428).
- **Claimed contribution:** The authors synthesize more than 340 works and compare 72 representative systems, proposing a specification ladder and reviewing interfaces, proxy interpretation, training, streaming, and adherence evaluation (arXiv abstract).
- **Caveat:** This is a synthesis and systems comparison, not a controlled causal test of the claimed field-wide shift; the framework is based on the surveyed works and selected systems.
- **Announcement type:** new submission; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Multimodal & vision-language

### 7. [AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?](https://arxiv.org/abs/2611.38800)
- **Abstract:** AAAWorld evaluates generated games with human play-before-judge ratings and reports results from 11,794 qualified evaluations, including cases where player feedback outperforms automated-report-guided self-improvement.
- **Authors:** Pengfei Zhou; Yixing Ma; Weidong Tang; Hexin Wang; Shuo Liang; et al.
- **arXiv:** `2611.38800v1` (published 2026-11-28T12:55:42Z; categories: `cs.AI`, `cs.CV`)
- **Evidence for ranking:** Collector score 16.782 (HF 14.182, code stars 2.350, cross-lists 0.250); raw signals: 112 HF upvotes, 109 linked-code stars, 1 cross-list category. [HF signal](https://huggingface.co/papers/2611.38800).
- **Claimed contribution:** The authors present a human-grounded benchmark of 1,001 games, a Reference Attainment measure, and an evaluation protocol that uses gameplay evidence and human ratings (arXiv abstract).
- **Caveat:** The reported comparisons cover the benchmark's game/genre sample, eight models, and five harnesses; they do not establish performance across all game-development settings.
- **Announcement type:** new submission; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Evaluation & benchmarks; Agents & reasoning

### 8. [Beers: Unlocking Pixel-Space Generation in Pretrained Vision-Language Model](https://arxiv.org/abs/2612.03216)
- **Abstract:** Beers keeps a pretrained VLM's visual and language backbones in an end-to-end model for image understanding, pixel-space generation, and editing, with the authors reporting comparable-scale generation results while preserving much of the VLM's understanding ability.
- **Authors:** Yiqian Zhang; Xiangzhao Hao; Yi Song; Yichen Zhang; Zhenyu Zhang; et al.
- **arXiv:** `2612.03216v1` (published 2026-12-02T05:53:48Z; categories: `cs.CV`)
- **Evidence for ranking:** Collector score 15.970 (HF 14.101, code stars 1.869); raw signals: 109 HF upvotes and 41 linked-code stars. [HF signal](https://huggingface.co/papers/2612.03216).
- **Claimed contribution:** The authors propose a dimension bottleneck in a gated detail-residual pathway and progressive training with masked reconstruction and instruction-based editing (arXiv abstract).
- **Caveat:** The abstract frames the performance comparison among unified multimodal models of comparable scale; it does not establish superiority over all image-generation systems.
- **Announcement type:** new submission; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Multimodal & vision-language; Training & adaptation

### 9. [3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities](https://arxiv.org/abs/2612.01413)
- **Abstract:** 3AGameFactory-GameBench evaluates game production across construction, asset generation, and playtesting/refinement, with the authors reporting weak reference consistency and integration failures despite high-quality standalone assets.
- **Authors:** Yifan Yang; Bohan Zeng; Kaixin Zhu; Tianqi Xiao; Yuanyi Yan; et al.
- **arXiv:** `2612.01413v2` (published 2026-12-01T09:44:50Z; updated 2026-12-02T07:55:53Z; categories: `cs.AI`)
- **Evidence for ranking:** Collector score 15.921 (HF 12.233, code stars 3.688); raw signals: 58 HF upvotes and 1,597 linked-code stars. [HF signal](https://huggingface.co/papers/2612.01413).
- **Claimed contribution:** The authors propose a full-cycle benchmark that separates white-box construction, standalone assets, and iterative playtesting while retaining integrated game quality as the end target (arXiv abstract).
- **Caveat:** The paper's own results show current systems remain unreliable at complete game production; evidence is bounded to the benchmark's constructed cases and evaluated systems.
- **Announcement type:** revision; updated 2026-12-02T07:55:53Z; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Evaluation & benchmarks; Agents & reasoning

### 10. [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)
- **Abstract:** SWM2 uses geospatial records and an agentic workflow to choose scenario constraints and camera routes for street-level and aerial city simulations, reporting improvements over SWM1 on street-level FVD and aerial camera error.
- **Authors:** Geon Yeong Park; Gayoung Lee; Jungho Lee; Minhyeok Heo; Minkyung Kwon; et al.
- **arXiv:** `2612.05086v1` (published 2026-12-03T06:39:10Z; categories: `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Collector score 15.737 (HF 13.630, code stars 1.857, cross-lists 0.250); raw signals: 93 HF upvotes, 40 linked-code stars, 1 cross-list category. [HF signal](https://huggingface.co/papers/2612.05086).
- **Claimed contribution:** The authors combine a query-driven agent, geospatial constraints, reference editing, and joint street/aerial video modeling; they report 27.3% lower street-level FVD and 65.9% lower aerial camera error versus SWM1 (arXiv abstract).
- **Caveat:** Evidence is centered on Seoul and its geospatial/reference-video pipeline; generalization to other cities and settings is not established by the abstract.
- **Announcement type:** new submission; individual daily batch date not supplied in the weekly signal file.
- **Themes:** Agents & reasoning; Multimodal & vision-language

## Trending Research Themes

- **Agents are being evaluated as complete workflows, not just answer generators.** Freehand exposes harness decisions to the model; PuzzleMixEscape tests exploration, memory, and action; AAAWorld and 3AGameFactory measure multi-stage creation and repair. These are related evaluation targets, not evidence that one agent design is now dominant.
- **Human-grounded and diagnostic evaluation is prominent.** Time to Ground anchors accuracy and latency to human task times; AAAWorld uses human gameplay ratings; EmbodiVerse adds embodiment and fault variation. Together these papers emphasize where task success alone hides practical performance gaps.
- **World/video generation is becoming more structured and action-conditioned.** The generative-renderer survey organizes external scene specifications, while SWM2 uses geospatial constraints and camera planning. The first is a field synthesis and the second a system report; the pair suggests a direction, not a settled methodological shift.
- **Efficiency work spans both model architecture and deployment.** Recurloop reports compute-matched gains from recurrent weight sharing; Beers shares a pretrained vision-language backbone across understanding, generation, and editing; Time to Ground shows that the best latency/accuracy trade-off depends on hardware. These are distinct methods rather than a single shared recipe.

## Open Problems and Research Directions

- **Open problem (authors):** Lower-tier models do not show Freehand's frontier-model advantage, while PuzzleMixEscape agents still struggle to notice failed physical actions and maintain multi-stage plans. **Research direction (synthesis):** test harness flexibility and memory selection across model capability levels, longer tasks, recovery failures, and cost/reliability trade-offs. [Freehand](https://arxiv.org/abs/2612.02442); [PuzzleMixEscape](https://arxiv.org/abs/2612.00725)
- **Open problem (authors):** EmbodiVerse identifies precise contact control and continuous stabilization as difficult; Time to Ground finds accuracy/latency gaps on small targets, complex interfaces, and urgent interactions. **Research direction (synthesis):** evaluate robust policies under controlled sensor/actuator faults and real-time interface changes, reporting both task quality and latency across hardware. [EmbodiVerse](https://arxiv.org/abs/2612.04362); [Time to Ground](https://arxiv.org/abs/2611.41659)
- **Open problem (authors):** AAAWorld and 3AGameFactory report that playable quality, reference consistency, and integration remain weaker than isolated asset or code generation. **Research direction (synthesis):** run stage-wise interventions and end-to-end human play tests that measure whether improvements in construction, assets, or refinement survive integration. [AAAWorld](https://arxiv.org/abs/2611.38800); [3AGameFactory-GameBench](https://arxiv.org/abs/2612.01413)
- **Open problem (synthesis from scope):** The generative-renderer survey and SWM2 point to explicit scene/camera structure as useful, but the survey's system sample and SWM2's Seoul-centered evaluation leave cross-city adherence and transfer open. **Research direction:** evaluate the same scenario specifications across cities, sensor/viewpoint conditions, and held-out trajectories, measuring both visual fidelity and structural adherence. [Generative Renderers](https://arxiv.org/abs/2612.02428); [Seoul World Model 2](https://arxiv.org/abs/2612.05086)
- **Open problem (synthesis from tested scale):** Recurloop's reported gains stop at 1.3B parameters, and Beers' comparison is among comparable-scale unified multimodal models. **Research direction:** test compute-matched scaling and capability retention at larger sizes, on held-out tasks, and under inference-cost constraints. [Recurloop](https://arxiv.org/abs/2612.03907); [Beers](https://arxiv.org/abs/2612.03216)

## Takeaway

This week's strongest observable momentum is around agents tested in grounded, multi-step settings and benchmarks that expose latency, integration, and physical-control failures. Conditional world/video generation and architecture-level efficiency also drew attention, but the results are preprints with bounded evaluations; the unavailable citation feed and the short age of these papers leave longer-term impact uncertain.

## Method and sources

- **Window:** 2026-11-26T19:00:00Z through 2026-12-03T19:00:00Z (seven days); the weekly signal record says it was announced at 2026-12-04T01:00:00Z. Snapshot: 2026-12-05T13:29:46Z. Window uses the supplied weekly signals file's bounds, not the run date.
- **Scope/query:** Core categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; the source collector returned a 4,493-paper category pool and 287 candidates with attention. Each selected paper's primary arXiv abstract page was fetched and checked for title, abstract, author order, publication date, and categories. Canonical arXiv links are attached to titles above.
- **Ranking:** The supplied candidate scores and components determined ordering; raw HF upvotes, linked-code GitHub stars, HN points/comments where present, and cross-list breadth are reported entry by entry. Collector weights are HF upvotes 3.0, HN points 1.5, HN comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25; the listed component values are collector-calculated contributions, not standalone popularity measurements. Zero or absent signals are not evidence of unimportance. No author prestige or arXiv listing order was used.
- **Source availability:** arXiv, Hugging Face, and Hacker News collection statuses were `ok`; Semantic Scholar was unavailable (collector status `error`), so citation and influential-citation evidence could not be checked and was not used to rank. PDFs for the top three were downloaded, but PDF text extraction was not practical in this environment; paper-specific summaries and caveats therefore rely on the verified primary abstracts rather than unverified full-text claims.
- **Continuity:** The daily rollup covers editions dated 2026-11-30 through 2026-12-04. Among these ten papers, Seoul World Model 2 appeared in the 2026-12-04 daily edition at rank 1. No selected paper recurred in multiple daily editions; indeed, the rollup's entries each have one appearance. Continuity is noted but did not change this week's signal-based ordering.
- **Attention links:** HF Papers pages and the two HN items are linked in the ranking evidence. For papers without a recorded HN item, no HN value is asserted. The signals snapshot is `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2026-12-03.signals.json`; continuity data is `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2026-12-05.rollup.json`.
