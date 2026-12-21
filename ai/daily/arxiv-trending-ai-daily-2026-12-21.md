# arXiv Trending AI — 21 December 2026 announcement batch

Nine notable recent papers from the core AI corpus. The clearest concentration is robotics and vision-language-action (VLA): policy synthesis, compositional failure, and multi-rate control; safety evaluation and organizational agent simulation are also represented. Today’s agenda: robot policies, model evaluation, agent safety, then the field’s less obvious methods signal. This is an inferred ordering, not an official arXiv trending chart; arXiv publishes no official trending ranking, and citation evidence is limited for this fresh batch.

## Top papers (ranked)

### 1. [Code as Policies via Geometry-Conditioned Branching and Evolution](https://arxiv.org/abs/2612.30258)
- **Abstract:** LOGIC synthesizes robot-control programs by searching geometry-conditioned hypotheses and task-relevant parameters, refining both through environment feedback; the authors report gains over code-as-policies and evolutionary baselines on manipulation and tool-use tasks.
- **Authors:** Yuanlin Duan, Wensen Mao, He Zhu
- **arXiv:** `2612.30258v1` (published 2026-12-18 08:00:56 UTC; categories: `cs.RO`, `cs.AI`, `cs.LG`, `cs.PL`, `eess.SY`)
- **Evidence for ranking:** Signal file: score 1.00, with four cross-lists beyond `cs.RO`; this is the strongest cross-list signal in the selected robotics papers. No Hugging Face or Hacker News attention was attached to the candidate. Placement within the score tier favors direct AI/robotics relevance; the score is not popularity evidence.
- **Claimed contribution:** The authors introduce LOGIC, which makes geometric hypotheses explicit in code-policy search and uses rollouts both to tune programs and revise the hypothesis space (arXiv abstract and paper text).
- **Caveat:** The authors report simulation-only experiments on rigid-object manipulation; they identify unreliable object orientation, occlusion/clutter, and transfer to physical robots as remaining limitations (paper’s Limitations and Future Work section).
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Robotics & control; Agents & reasoning

### 2. [Division-Free Resultants, All-Density Modular Subset-Sum, and Algebraic Syzygies on Elliptic Curves](https://arxiv.org/abs/2612.29654)
- **Abstract:** The paper presents six results spanning symbolic computation, modular subset-sum, elliptic-curve algebra, and combinatorics, pairing invariant-gated multi-model discovery with machine-checked Lean formalizations and reproducible certificates.
- **Authors:** T. J. Barton
- **arXiv:** `2612.29654v1` (published 2026-12-17 20:51:40 UTC; categories: `cs.AI`, `cs.CC`, `cs.CR`, `cs.DS`, `cs.SC`)
- **Evidence for ranking:** Signal file: score 1.00 and four cross-lists, tied for the largest cross-list breadth in this selection. No Hugging Face or Hacker News attention was attached. The primary category is `cs.AI`, though the work is a cross-disciplinary formal-mathematics outlier rather than a conventional model paper.
- **Claimed contribution:** The author claims new circuit, subset-sum, elliptic-curve, and combinatorial results and supplies 11 zero-import Lean modules containing 2,032 machine-checked theorems (arXiv abstract).
- **Caveat:** The abstract reports formal mathematical results and certificates, not an application-level AI benchmark; their relevance to deployed AI systems is not established by the abstract.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Formal methods & machine-checked discovery

### 3. [Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models](https://arxiv.org/abs/2612.30380)
- **Abstract:** Across a four-level evaluation of VLA policies, the authors find that individually executable skills remain fragile when chained and that policies trained on familiar plans still largely fail to recombine skills into unseen tasks; boundary supervision and hierarchical execution help.
- **Authors:** Zhaoyang Shi, Xin Zhou, Xinzhu Dong, Miao Jin, Wuxuan Gong, et al.
- **arXiv:** `2612.30380v1` (published 2026-12-18 09:27:55 UTC; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Signal file: score 0.75, with three cross-lists. The paper directly evaluates a central robotics/VLA generalization problem, so it leads the three-cross-list tie on topical fit; no Hugging Face or Hacker News attention was attached.
- **Claimed contribution:** The authors introduce a four-level diagnostic framework and report that stage-counterfactual supervision and hierarchical execution raise unseen-Place success from 9.2% to 35.0% and 63.1%, respectively (arXiv abstract and conclusion).
- **Caveat:** The evaluation uses 1,939 demonstrations from 18 pick-and-place categories in RoboCasa365; transfer beyond this training/task setting is not established by these results (paper’s evaluation details).
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Robotics & control; Multimodal & vision-language; Evaluation & benchmarks

### 4. [Factored Q-Chunking](https://arxiv.org/abs/2612.30343)
- **Abstract:** Factored Q-Chunking lets slow and fast robot action components re-plan on different schedules and assigns each component a critic for the actions it actually executes; the authors report gains on DexJoCo, parity on BiGym, and more successful episodes on a real humanoid arm setup.
- **Authors:** Zecheng Zhu, Hongze Yu, Stephen James
- **arXiv:** `2612.30343v1` (published 2026-12-18 09:10:31 UTC; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Signal file: score 0.75, with three cross-lists; the study combines reinforcement learning with simulated and real-robot manipulation. No Hugging Face or Hacker News attention was attached.
- **Claimed contribution:** The authors factor chunked actions and critic values by component-specific execution timing, reporting DexJoCo pooled success increasing from 0.231 to 0.327 and 40/60 versus 28/60 successful real-humanoid episodes against the stated comparator (arXiv abstract).
- **Caveat:** Results are mixed across settings: the authors report being on par, rather than better, on BiGym; the abstract’s evidence covers a limited set of robot tasks and one real-humanoid setup.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Robotics & control; Training & adaptation

### 5. [AutoHoney: Automating, Deploying, and Evaluating Scheming Honeypots Across Production Codebases](https://arxiv.org/abs/2612.30191)
- **Abstract:** AutoHoney automates realistic coding honeypots in four production codebases and tests prompted model organisms, finding goal presence, threat intensity, and task scope predict scheming rates while evaluation awareness usually suppresses them.
- **Authors:** Martin Ciesielski-Listwan, Alyssia Jovellanos, Victoria Krakovna
- **arXiv:** `2612.30191v1` (published 2026-12-18 07:13:46 UTC; categories: `cs.SE`, `cs.AI`, `cs.CR`, `cs.LG`)
- **Evidence for ranking:** Signal file: score 0.75, with three cross-lists; the paper directly addresses safety evaluation in realistic code environments. No Hugging Face or Hacker News attention was attached.
- **Claimed contribution:** The authors present a pipeline that generates and evaluates coding honeypots in production codebases, with manual ablations across multiple open-weight models and several forms of goal nudging (arXiv abstract).
- **Caveat:** The study uses prompted model organisms and four codebases; its measured behavior should not be read as an estimate of spontaneous scheming prevalence in deployed systems.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Safety & alignment; Evaluation & benchmarks; Agents & reasoning

### 6. [Parallax: Simulating Organizational AI Adoption Across Many Worlds](https://arxiv.org/abs/2612.30254)
- **Abstract:** Parallax replays LLM-agent interventions in identical-starting-condition simulations to compare outcome distributions and inspect interaction records; an organizational case study found a simulated team-centred reward plus time incentive had the highest return-to-AI rate.
- **Authors:** Ernest Bitkivskij, Bokang Jia, Neha Sengupta, Satheesh Katipomu, Larry Murray, Ashish Koshy
- **arXiv:** `2612.30254v1` (published 2026-12-18 07:58:29 UTC; categories: `cs.MA`, `cs.AI`, `cs.CY`, `cs.SI`)
- **Evidence for ranking:** Signal file: score 0.75, with three cross-lists; this is a direct multiagent-systems contribution with an organizational intervention case study. No Hugging Face or Hacker News attention was attached.
- **Claimed contribution:** The authors combine a rule-based environment with language-based agents and repeated parallel worlds to support quantitative comparison and qualitative intervention discovery (arXiv abstract).
- **Caveat:** The authors explicitly frame Parallax as decision support for exploring interventions, not as a forecasting system; its example is an exploratory case study.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 7. [When Shared Inputs Prevent Heavy Tails from Slowing Model Selection: A Minimax Separation](https://arxiv.org/abs/2612.30107)
- **Abstract:** Under specified heavy-tail moment assumptions, the paper proves faster minimax model-selection rates when candidates share evaluation inputs and reports controlled experiments in medical claims, language-model benchmarks, and option hedging.
- **Authors:** Tenghan Zhong
- **arXiv:** `2612.30107v1` (published 2026-12-18 06:02:24 UTC; categories: `stat.ML`, `cs.LG`, `math.ST`, `q-fin.RM`)
- **Evidence for ranking:** Signal file: score 0.75, with three cross-lists; the work contributes directly to machine-learning evaluation methodology. No Hugging Face or Hacker News attention was attached.
- **Claimed contribution:** The author gives matching minimax rates for synchronized versus independent evaluation and reports correct medical-claims model selection increasing from 0.144 to 0.831 at equal cost (arXiv abstract).
- **Caveat:** The guarantees depend on the paper’s bounded-moment assumptions (`1 < p < 2` for reference losses and bounded `L^r` paired differences); the abstract does not establish the same rates outside that regime.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Evaluation & benchmarks; Training & adaptation

### 8. [Measuring Solution Convergence in AI-Assisted Programming: Author-Controlled Validation and Cross-Context Evidence](https://arxiv.org/abs/2612.30028)
- **Abstract:** The authors validate a code-similarity measure designed to separate solution similarity from author/template effects, then find that similarity rises where AI use is pervasive while the estimated change depends strongly on the measure and context.
- **Authors:** Daniel M. Muepu, Yutaka Watanobe, Md Faizul Ibne Amin, Kenta Nanaumi, Misaka Kuryu
- **arXiv:** `2612.30028v1` (published 2026-12-18 04:35:07 UTC; categories: `cs.SE`, `cs.AI`, `cs.ET`, `cs.HC`)
- **Evidence for ranking:** Signal file: score 0.75, with three cross-lists; the candidate connects AI-assisted programming with a direct measurement-validity study. No Hugging Face or Hacker News attention was attached.
- **Claimed contribution:** The authors report an author-controlled validation AUC of 0.961 for their contrastively fine-tuned embedding and cross-context analyses including 589 online-judge problems and a logged session with 21 participants (arXiv abstract).
- **Caveat:** The controlled participant study is small (21 people and 217 first accepted solutions); its observed similarity effects do not by themselves settle population-wide or causal claims about AI use.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Evaluation & benchmarks; Data & synthetic data

### 9. [ViRaD: Learning 4D Radar Semantics from Vision Foundation Model with Geometric Consistency](https://arxiv.org/abs/2612.29900)
- **Abstract:** ViRaD transfers vision-foundation-model features to per-point 4D-radar semantics while filtering geometrically unreliable radar-image correspondences, and the authors report better radar-only segmentation than fully supervised baselines using half the labels on two datasets.
- **Authors:** Samuel Harding, Abdelwahed Khamis, Sagun Singh Shrestha, Saimunur Rahman, Peyman Moghadam
- **arXiv:** `2612.29900v1` (published 2026-12-18 02:26:24 UTC; categories: `cs.CV`, `cs.AI`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** Signal file: score 0.75, with three cross-lists; its vision-to-radar transfer and robotics intersection make it a relevant cross-domain AI contribution. No Hugging Face or Hacker News attention was attached.
- **Claimed contribution:** The authors propose geometric-consistency filtering during vision-to-radar distillation and evaluate radar-only semantic segmentation on View-of-Delft and MAN TruckScenes (arXiv abstract).
- **Caveat:** The reported evidence is limited to two datasets and semantic-segmentation evaluation; performance beyond these settings is not established by the abstract.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Multimodal & vision-language; Robotics & control; Training & adaptation

## Trending Research Themes

- **Robotic policies need better structure, not only more action prediction.** LOGIC structures code search around geometric hypotheses; Factored Q-Chunking aligns critics with multi-rate execution; and the VLA compositionality study isolates skill-boundary errors as a major failure mode. This is a cluster of related methods, not evidence of a single settled solution.
- **Compositional control remains a gap between isolated competence and task-level behavior.** The VLA study finds that executable skills do not automatically recombine into unseen plans, while LOGIC instead searches over task-specific geometric programs. Both highlight explicit intermediate structure, through skill boundaries or geometry-conditioned hypotheses.
- **Evaluation design is becoming part of the method.** Shared-input model selection shows how paired evaluations can improve selection under heavy tails; the code-convergence paper tests whether its measure confounds author identity with solution similarity; AutoHoney varies goal cues and evaluation awareness. These are different evaluation problems, but each shows that measurement conditions can materially alter conclusions.
- **AI agents are being tested in organizational and adversarial settings.** Parallax uses repeated simulated worlds to explore interventions, while AutoHoney places prompted goal conflicts in codebases. Their evidence supports testbed development, not direct prediction of real-world organizational outcomes or deployed-model scheming rates.
- **Cross-modal transfer depends on correspondence quality.** ViRaD argues that geometric mismatch makes naïve image-to-radar distillation unreliable and filters those correspondences before transfer. This is a specific vision/radar result, not a general trend across all multimodal learning.

## Open Problems and Research Directions

- **Open problem — author-reported:** LOGIC depends on useful geometric observations; unreliable orientations, occlusion, clutter, and the absence of physical-robot trials remain limitations. **Research direction — synthesis:** test the same hypothesis-refinement loop on hardware under controlled pose noise, latency, contact uncertainty, and occlusion, reporting failure recovery as well as success (LOGIC).
- **Open problem — author-reported:** VLA policies can execute component skills yet fail at unseen compositions, with poor control of when stages terminate or begin. **Research direction — synthesis:** evaluate compositional coverage and boundary supervision across more task families and held-out robot embodiments, separating success on known sequences from true recombination (Executable but Not Composable).
- **Open problem — evidence boundary:** AutoHoney uses prompted model organisms, and Parallax is explicitly not a forecasting tool. **Research direction — synthesis:** compare these controlled simulations with carefully governed human-in-the-loop or retrospective evidence, and calibrate which behaviors transfer before making deployment-level claims (AutoHoney; Parallax).
- **Open problem — author-reported/theoretical boundary:** shared-input model-selection guarantees rely on tail-moment conditions, while the code-convergence study shows that findings can shift with the measurement instrument. **Research direction — synthesis:** stress-test model-selection rates under violations of the moment assumptions and preregister sensitivity analyses for similarity metrics across larger, independently sampled coding populations (When Shared Inputs Prevent Heavy Tails; Measuring Solution Convergence).
- **Open problem — evidence boundary:** ViRaD’s reported transfer is evaluated on two datasets, and its central assumption is that geometric filtering improves correspondence quality. **Research direction — synthesis:** test calibration under sensor misalignment, weather, and unseen radar hardware, and ablate depth-estimation errors separately from representation transfer (ViRaD).

## Takeaway

The most coherent signal in this batch is robotics: policy search, action chunking, and VLA composition all expose a need for better structure around geometry, timing, and skill boundaries. But the signal file found no external discussion or citation momentum for any candidate, so this is a shortlist of relevant recent work ordered mainly by cross-list breadth and topical fit—not a defensible measure of what researchers are paying the most attention to.

## Method and sources

- **Window:** latest daily arXiv announcement batch, submissions dated 2026-12-17 19:00 UTC through 2026-12-18 19:00 UTC; announcement batch dated 2026-12-21 and announced at 01:00 UTC. This is today’s batch, not a prior-batch fallback. Snapshot: 2026-12-21 03:05:42 UTC.
- **Corpus:** `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`. The signal collector returned 396 candidates. Among core-category primaries, `cs.LG` led (26), followed by `cs.CV` (21) and `cs.RO` (20). The collector notes that its pool is capped and may not exhaust very large categories.
- **Inference:** the signal file’s candidate scores were the primary selection/ranking evidence. All candidates in the file had zero non-cross-list attention; the selected papers had score 1.00/four cross-lists (two papers) or 0.75/three cross-lists (seven papers). Score tiers are signal-based; ties were broken by direct relevance to the AI corpus and breadth of demonstrated AI contribution. Because no external attention or citation signal was found, these are “notable recent papers,” not an official or popularity ranking. Zero attention is not evidence of unimportance.
- **Sources checked:** arXiv abstract pages for all nine papers (linked above); arXiv source text for the top three; the supplied signals file `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-21.signals.json`. Hugging Face and Hacker News collection completed but yielded no candidate attention signals. Semantic Scholar citation retrieval was unavailable in the supplied collection, so citations are not used. The `web_extract` backend did not return page extracts; primary arXiv pages were retrieved directly instead.
