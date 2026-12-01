# Daily AI papers — arXiv announcement batch 2026-12-01

Eight notable papers from today's batch point to agentic/world-model systems grounded in explicit workflows, observations, or action feedback; evaluation design and efficient generation are also visible threads. Brief agenda: CAD agents, world simulation, robot coordination and control, diagnostic interviewing, language-resource methods, and diffusion efficiency. arXiv has no official trending chart, so this ordering is inferred from collected attention and cross-list signals; the candidate pool shows sparse popularity evidence and citation data were unavailable, especially limiting claims about very recent papers.

Window: 2026-11-27 19:00 UTC–2026-11-30 19:00 UTC; announcement batch: 2026-12-01 01:00 UTC. Snapshot: 2026-12-01 03:05 UTC. This is the latest batch, not a prior-batch fallback.

## Top papers (ranked)

### 1. [Mining and Simulating Engineer Workflows for Agentic CAD Modeling](https://arxiv.org/abs/2611.38444)
- **Abstract:** Workflow-CAD uses engineer-level workflows as actions in a closed-loop CAD agent and introduces a benchmark spanning text-to-part, drawing reconstruction, and complex assemblies.
- **Authors:** Sunqi Fan, Runqi Yin, Lingshan Chen, Zhiguang Liu, Yongming Rao, et al.
- **arXiv:** `2611.38444v1` (published 2026-11-28 02:28:47 UTC; categories: `cs.AI` primary, `cs.CV`)
- **Evidence for ranking:** Collector score 3.546 (HF-upvote component 3.296; cross-list component 0.25); Hugging Face Papers records 2 upvotes and 9 comments. This is the strongest recorded independent-attention signal in the candidate pool; no HN or citation signal is recorded for this entry.
- **Claimed contribution:** The authors report that Workflow-CAD outperforms prior agentic CAD systems and improves pass@1 by 22 percentage points over CADDesigner on motion-aware assembly; they also release Workflow-CAD-Bench.
- **Caveat:** The reported comparisons are on the proposed benchmark tasks; the abstract does not establish performance on deployment-scale engineering workflows.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 2. [What do Mayan Embeddings Capture? Overcoming the Long-Tail through Graph Topologies and Native Expert Validation](https://arxiv.org/abs/2611.39138)
- **Abstract:** This study evaluates Node2Vec embeddings for morphologically rich Yucatec Maya using a 717,471-token corpus and a 90-pair, native-expert-rated semantic gold standard.
- **Authors:** Silvia Fernández-Sabido, Jorge Reyes-Magaña
- **arXiv:** `2611.39138v1` (published 2026-11-28 22:44:44 UTC; categories: `cs.CL` primary, `cs.AI`, `cs.CY`, `cs.LG`, `cs.SI`)
- **Evidence for ranking:** Collector score 1.0 (cross-list component 1.0); the candidate is cross-listed in four additional categories. No HF-upvote, HN, or citation signal is recorded for this candidate, so this is a relevance/cross-list signal rather than measured broad attention.
- **Claimed contribution:** The authors report graph-based embeddings correlate with expert semantic judgments (Spearman ρ=0.593 overall; ρ=0.807 on high-consensus pairs), while their Word2Vec and FastText baselines are not significant.
- **Caveat:** The evaluation uses one language and a 90-word-pair gold standard, so the result does not establish that the method generalizes across Mayan languages or larger lexicons.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Training & adaptation; Data & synthetic data; Evaluation & benchmarks

### 3. [PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning](https://arxiv.org/abs/2611.38268)
- **Abstract:** PAN 2 combines an LLM's structured predictions of conceptual states with a latent diffusion model's perceptual predictions to simulate action consequences and support multi-step physical reasoning.
- **Authors:** PAN Team, Jiuhai Chen, Mingkai Deng, Zeyu Feng, Yi Gu, et al.
- **arXiv:** `2611.38268v1` (published 2026-11-27 20:39:02 UTC; categories: `cs.LG` primary, `cs.AI`, `cs.CL`, `cs.CV`, `cs.RO`)
- **Evidence for ranking:** Collector score 1.0 (cross-list component 1.0); four cross-lists connect it across language, vision, AI, and robotics. No HF-upvote, HN, or citation signal is recorded for this candidate.
- **Claimed contribution:** The authors report 84.5% on their six-dimension physical-intelligence evaluation and 34.0% full-plan completion (75.1% step completion), and say both conceptual and perceptual components are necessary in their ablations.
- **Caveat:** Full-plan completion is 34.0% in the reported evaluation, and the results are tied to the paper's 6D-PI and plan-completion tests rather than demonstrated general-purpose physical deployment.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Agents & reasoning; Multimodal & vision-language; Robotics & control

### 4. [Grounded Deliberations Help Multi-Robot Teams Collaborate on High-Stakes Tasks](https://arxiv.org/abs/2611.39127)
- **Abstract:** The paper introduces a four-environment communication benchmark for teams of robots with partial evidence and HUDDLE, a protocol for sharing local context, grounding visual claims, and assessing evidence before a joint vote.
- **Authors:** Mohammadreza Teymoorianfard, Saaduddin Mahmud, Jean-Philippe Monteuuis, Jonathan Petit, Shlomo Zilberstein, et al.
- **arXiv:** `2611.39127v1` (published 2026-11-28 22:23:02 UTC; categories: `cs.RO` primary, `cs.AI`, `cs.CL`, `cs.MA`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-lists across robotics, AI, language, and multiagent systems. No HF-upvote, HN, or citation signal is recorded for this candidate.
- **Claimed contribution:** The authors report that unstructured VLM communication can drive team accuracy near chance in some settings, while HUDDLE improves decision accuracy by up to 42 percentage points.
- **Caveat:** The reported evidence is from four modeled environments; the abstract also notes that frontier models struggle on harder cases and incur higher cost and latency.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Robotics & control; Agents & reasoning; Safety & alignment

### 5. [DIPSY: Evaluating Diagnostic Information Acquisition in LLM-Based Psychiatric Interviews](https://arxiv.org/abs/2611.38986)
- **Abstract:** DIPSY evaluates how doctor LLMs acquire missing diagnostic evidence through multi-turn interviews with a profile-grounded patient simulator, measuring hypotheses, questions, efficiency, and decisions.
- **Authors:** Jisu Shin, Migyeong Kang, Jihyun Kim, Hangyeol Yoo, KyungTae Lim, et al.
- **arXiv:** `2611.38986v1` (published 2026-11-28 17:19:01 UTC; categories: `cs.CL` primary, `cs.AI`, `cs.CY`, `cs.HC`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-lists spanning AI, language, society, and HCI. No HF-upvote, HN, or citation signal is recorded for this candidate.
- **Claimed contribution:** The authors report that models with similar final diagnostic accuracy differ substantially in hypothesis coverage, question effectiveness, interview efficiency, and evidence sufficiency under DIPSY.
- **Caveat:** The framework uses a simulated patient that selectively reveals profile-grounded evidence; its measured behavior is not clinical validation with patients or clinicians.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Evaluation & benchmarks; Agents & reasoning; Safety & alignment

### 6. [Closed-form Action Projection for Constrained World Model Planning in Robotics](https://arxiv.org/abs/2611.38921)
- **Abstract:** CAP projects proposed robot actions into a hard, state-dependent admissible set in closed form, using live controller state and environmental observations without online optimization or a learned constraint model.
- **Authors:** Hasan Taha Bagci, Jieyi Bi, Fatma Elif Yalcindag, Xiang Zhou, Emre Koyuncu, Zhiguang Cao
- **arXiv:** `2611.38921v1` (published 2026-11-28 15:41:49 UTC; categories: `cs.RO` primary, `cs.AI`, `cs.LG`, `eess.SY`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-lists span robotics, AI, machine learning, and control. No HF-upvote, HN, or citation signal is recorded for this candidate.
- **Claimed contribution:** The authors state that CAP provably enforces the derived constraints and report preventing force-limit violations on peg insertion, gear meshing, and nut threading while maintaining high task success.
- **Caveat:** The empirical evaluation covers three contact-rich manufacturing tasks; the guarantee concerns the stated admissible-action formulation and does not by itself establish safety under unmodeled constraints or sensing errors.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Robotics & control; Safety & alignment; Efficient inference & systems

### 7. [LeMémoire: Memory-Conditioned JEPA World Models for Planning in Changing Worlds](https://arxiv.org/abs/2611.38780)
- **Abstract:** LeMémoire conditions a JEPA world-model predictor on a persistent memory of the agent's own action-outcome transitions to adapt its plans to hidden dynamics shifts without changing model weights.
- **Authors:** Sadman Rakib Pinon, Adamo Orsini, Linlian Jiang, Zhixiang Chi, Jacob Kingi, et al.
- **arXiv:** `2611.38780v1` (published 2026-11-28 12:28:40 UTC; categories: `cs.LG` primary, `cs.AI`, `cs.CV`, `cs.RO`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-lists span AI, vision, and robotics. No HF-upvote, HN, or citation signal is recorded for this candidate.
- **Claimed contribution:** The authors report that on PushT the memory-conditioned model raises out-of-range planning success from 50% to 72%, and report gains over test-time training in 11 of 12 paired comparisons across their environments and backbones.
- **Caveat:** Results cover three environments and the tested dynamics shifts; the abstract does not establish transfer to real robots or arbitrary unseen changes.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Robotics & control; Agents & reasoning; Training & adaptation

### 8. [Representation-Augmented Diffusions](https://arxiv.org/abs/2611.38485)
- **Abstract:** RAD feeds aligned semantic representations back into the diffusion denoiser, aiming to improve data efficiency and reduce training iterations and sampling steps while preserving generation quality.
- **Authors:** Farrin Marouf Sofian, Kushagra Pandey, Stephan Mandt
- **arXiv:** `2611.38485v1` (published 2026-11-28 03:45:59 UTC; categories: `cs.CV` primary, `cs.AI`, `cs.LG`, `stat.ML`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-lists span AI, machine learning, and statistics. No HF-upvote, HN, or citation signal is recorded for this candidate.
- **Claimed contribution:** The authors report matching SiT's class-conditional ImageNet 256×256 FID with 70× fewer training iterations, without classifier-free guidance, and describe transfer to text-conditioned image generation.
- **Caveat:** The 70× comparison is for the specified ImageNet setting and FID target; the abstract does not establish the same efficiency gain across datasets, metrics, or deployment conditions.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Training & adaptation; Efficient inference & systems; Multimodal & vision-language

## Trending Research Themes

- Action-grounded world models and structured interaction recur across PAN 2's conceptual/perceptual simulation, HUDDLE's evidence-grounded team deliberation, CAP's state-dependent action constraints, and LeMémoire's transition memory. The common direction is to condition decisions on observations and consequences, but the papers address different tasks and do not constitute a single validated recipe.
- Task-specific evaluation is prominent: Workflow-CAD-Bench tests spatial CAD generation and assembly; DIPSY measures evidence acquisition rather than only final diagnosis; HUDDLE evaluates decentralized decision-making. This is a methodological emphasis on measuring intermediate behavior, not evidence that benchmarks alone solve reliability.
- Evaluation spans categories rather than concentrating only in cs.LG: the selected slate includes robotics, language, vision, AI, and multiagent work, while three papers have cs.RO as primary category. This is a selected-candidate observation, not a field-wide frequency estimate.
- Efficiency and resource adaptation appear in distinct forms: RAD targets diffusion training/sampling cost, while the Yucatec Maya embedding work targets sparse, morphologically complex language data. These are separate isolated signals, not a common new method.

## Open Problems and Research Directions

- Open problem (author-reported): PAN 2's full-plan completion is 34.0% despite 75.1% step completion, indicating compounding failures across multi-step plans. Research direction (synthesis): test longer-horizon completion under controlled increases in per-step reliability, with held-out environments and outcome checks against real observations. [PAN 2]
- Open problem (author-reported): HUDDLE's abstract says communication remains a key bottleneck; more complex cases still challenge frontier models, with cost and latency trade-offs. Research direction (synthesis): evaluate how protocol performance changes with message budgets, delayed or noisy observations, and heterogeneous robot teams. [HUDDLE]
- Open problem (paper-boundary): DIPSY's profile-grounded simulator and CAP's three manufacturing tasks do not establish real-world clinical or broad hardware safety. Research direction (synthesis): validate the DIPSY acquisition measures with clinician-reviewed cases, and test CAP under sensor uncertainty and constraint shifts before making deployment claims. [DIPSY; CAP]
- Open problem (paper-boundary): The Yucatec Maya semantic gold standard contains 90 word pairs; generalization beyond this language and sample remains unshown. Research direction (synthesis): replicate expert validation across additional Mayan languages, dialects, and rare inflected forms. [Mayan Embeddings]

## Takeaway

The strongest visible signal is a modest but coherent push toward AI systems that reason through structured workflows, observed evidence, or their own action histories, alongside better task-level evaluation. Only Workflow-CAD has a recorded external-attention signal in this candidate pool; the remaining ordering mainly reflects cross-list breadth, and unavailable citation data mean this should be read as a short list of notable new work, not a definitive popularity ranking.

## Method and sources

Daily scope: the latest arXiv announcement window, 2026-11-27 19:00 UTC through 2026-11-30 19:00 UTC (announced 2026-12-01 01:00 UTC), across primary/cross-listed `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`. The collector supplied 399 arXiv candidates; its arXiv, Hugging Face, Hacker News, and arXiv lookup sources reported available. It found one candidate with external attention. Selection starts with the supplied candidate scores: Workflow-CAD ranks first on recorded HF upvotes and a cross-list component; remaining entries are ordered by collector score, then cross-list breadth, with category relevance as a tie-breaker. The score is a collector signal, not an arXiv popularity metric. A zero or missing external-attention value is not evidence of low research value. Semantic Scholar citation data were unavailable in this snapshot (the collector marked that source as an error), so no citation totals or velocity are used. No prior-window comparison was available for this report.

Each selected paper's primary arXiv abstract page was fetched and checked for title, abstract, authors, submission date, and categories; all eight are v1 submissions in the announcement batch. The top three PDFs were downloaded, but full-text extraction could not be completed because no PDF text extractor was available in the runtime; contribution and caveat claims therefore rely on verified abstracts, not a full-text review. arXiv pages: [2611.38444](https://arxiv.org/abs/2611.38444), [2611.39138](https://arxiv.org/abs/2611.39138), [2611.38268](https://arxiv.org/abs/2611.38268), [2611.39127](https://arxiv.org/abs/2611.39127), [2611.38986](https://arxiv.org/abs/2611.38986), [2611.38921](https://arxiv.org/abs/2611.38921), [2611.38780](https://arxiv.org/abs/2611.38780), [2611.38485](https://arxiv.org/abs/2611.38485). Corroborating attention: [Hugging Face Papers entry for Workflow-CAD](https://huggingface.co/papers/2611.38444) (2 upvotes, 9 comments in the collector snapshot). The collector's Semantic Scholar source was unavailable; citation information is not inferred from that absence.
