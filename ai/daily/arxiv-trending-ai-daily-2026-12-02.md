# arXiv Trending AI — 2 December 2026

## Headline

AI announcement batch of 2 December 2026: six selected papers, led by work that shifts agents toward preparation, information gathering, and verifiable interaction rather than only generating a final answer. Spoken agenda: self-evolving post-training, proactive compute, and new evaluations for clinical, map, legal, and robotic agents. arXiv has no official trending chart, so this ordering is inferred; attention evidence is sparse and citation evidence for papers this recent is limited.

## Top papers (ranked)

### 1. [Zero-Data On-Policy Self-Evolution of Large Language Models](https://arxiv.org/abs/2612.00577)
- **Abstract:** The paper introduces OPSE, which has a model synthesize problem–hint pairs for iterative on-policy self-distillation, reporting average gains of 1.5–3.3 points across four competition-math benchmarks after one round.
- **Authors:** Jiashuo Sun, Xueqiang Xu, Hao Zhang, Chengsong Huang, Shaokun Zhang, et al.
- **arXiv:** `2612.00577v1` (published 2026-11-30 23:58:17 UTC; categories: `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Hugging Face Daily Papers listed 2 upvotes for this paper on 2 December, the only confirmed paper-specific positive attention signal among the selected papers. No matching Hacker News story was found in the batch-window query. The vote count is a point-in-time total, not a gain during this window.
- **Claimed contribution:** The authors' abstract describes OPSE as a zero-data synthesizer that writes problems around strategies the solver may overlook, then trains on generated hints selected by their effect on teacher–student divergence and answer consensus.
- **Caveat:** The authors state that their reward depends on checkable final-answer agreement; extending it to open-ended tasks remains future work.
- **Announcement type:** new submission, 2026-12-02 batch
- **Themes:** Training & adaptation; Data & synthetic data

### 2. [Scaling Proactive Compute: When Agents Anticipate the Task](https://arxiv.org/abs/2612.00191)
- **Abstract:** The paper studies agents using available context and tool-wait time to prepare for future tasks, reporting improved test-time efficiency and faster progress on selected offline and online benchmarks.
- **Authors:** Shayan Talaei, Gino Chiaranaipanich, Amirreza Zeinali, Amir Youssefi, Azalia Mirhoseini, Amin Saberi
- **arXiv:** `2612.00191v1` (published 2026-11-30 19:03:30 UTC; categories: `cs.AI`)
- **Evidence for ranking:** No paper-specific Hugging Face vote or matching Hacker News story was verified. It is placed next for its broad evaluation—four model families and nine offline benchmarks—and concrete test-time and tool-wait results; this is a relevance judgment, not evidence of popularity.
- **Claimed contribution:** The authors define and scale “proactive compute”: spending tokens on an environment before a task arrives or while tools run, including structured and multi-agent study for contexts larger than one window.
- **Caveat:** The paper reports that continuation prompts became unreliable beyond 128k tokens in five of six single-study runs; larger contexts required structured or multi-agent approaches, and the experiments remain benchmark-specific.
- **Announcement type:** new submission, 2026-12-02 batch
- **Themes:** Agents & reasoning; Efficient inference & systems

### 3. [INTERACT-Med: Clinically Grounded and Controllable Patient Simulation for Medical Agent Evaluation](https://arxiv.org/abs/2612.00262)
- **Abstract:** The authors present a patient-simulation framework and MedQA-derived benchmark that vary disclosure, conversational friction, and information distortion to test medical agents’ clinical information gathering and verification.
- **Authors:** Tianran Hu, Ben Nguyen, Jimmy Feng, Daniel Yue Zhang, Yuan (Christy) Li, et al.
- **arXiv:** `2612.00262v1` (published 2026-11-30 19:37:48 UTC; categories: `cs.AI`)
- **Evidence for ranking:** No paper-specific Hugging Face vote or matching Hacker News story was verified. It is included for a methodologically explicit evaluation of 27 agents and its controlled, fact-level design; placement reflects relevance within this batch, not measured attention.
- **Claimed contribution:** The authors operationalize a taxonomy of 107 patient behaviors, drawn from a review of 339 publications, in a framework that links clinical facts, patient behavior, disclosure, and opportunities to correct distorted information.
- **Caveat:** The authors state that simulated behavior frequencies are not calibrated to real encounters and simulator fidelity has not been quantitatively established; the first benchmark uses MedQA-derived cases and does not cover the full range of clinical consultation skills.
- **Announcement type:** new submission, 2026-12-02 batch
- **Themes:** Evaluation & benchmarks; Agents & reasoning

### 4. [MIKU: Training-Free Adaptation of Vision-Language-Action Models via Retrieval-Augmented Flow Steering](https://arxiv.org/abs/2612.00519)
- **Abstract:** MIKU stores operator corrections as latent-key/direction pairs and retrieves them to steer a flow-matching robot policy, with the authors reporting a mean success-rate increase from 24% to 68% after one corrected episode on six perturbed LIBERO-plus tasks.
- **Authors:** Kaneyoshi Hiratsuka, Satoshi Yamamori, Jun Morimoto
- **arXiv:** `2612.00519v1` (published 2026-11-30 23:10:47 UTC; categories: `cs.RO`)
- **Evidence for ranking:** No paper-specific Hugging Face vote or matching Hacker News story was verified. It is included for a distinct low-overhead adaptation result in the configured robotics corpus; the ranking is based on technical relevance, not demonstrated online momentum.
- **Claimed contribution:** The authors propose retaining human interventions in the policy’s latent space and reapplying a stored correction at sufficiently similar states, without updating model weights.
- **Caveat:** The abstract’s evidence is limited to six perturbed LIBERO-plus tasks and a single corrected episode; transfer to physical robots or substantially different task families is not established there.
- **Announcement type:** new submission, 2026-12-02 batch
- **Themes:** Robotics & control; Training & adaptation

### 5. [GLIMPSE: Grounding LLM Agents In Live Map Services through Probing, Sampling, and Execution](https://arxiv.org/abs/2612.00323)
- **Abstract:** GLIMPSE lets agents inspect live ArcGIS schemas, sample stored values, and test spatial filters, achieving 86.7–88.8% execution accuracy on 286 answerable GeoPlan-Bench requests.
- **Authors:** Marzieh Mehdizadeh, Nathan Brown, Ricardo Castro Garcia
- **arXiv:** `2612.00323v1` (published 2026-11-30 20:34:49 UTC; categories: `cs.AI`)
- **Evidence for ranking:** No paper-specific Hugging Face vote or matching Hacker News story was verified. It is included for a clear tool-use result: with the same model and dense retriever, execution accuracy rose from 26.6% to 88.8% when agents could inspect and query the services. This is task-specific evidence, not popularity evidence.
- **Claimed contribution:** The authors combine service probing, value sampling, execution, and a deterministic verifier to revise spatial query plans across a catalog of 730 ArcGIS layers.
- **Caveat:** The evaluation contains 291 requests, 255 generated from executed reference plans, and is scoped to GeoPlan-Bench and ArcGIS services; generalization to other live data systems is not shown in the abstract.
- **Announcement type:** new submission, 2026-12-02 batch
- **Themes:** Agents & reasoning; Retrieval & knowledge; Evaluation & benchmarks

### 6. [SLED: Evaluating LLMs as Answerers and Judges for Low-Resource Domain-Specific Legal QAs](https://arxiv.org/abs/2612.00337)
- **Abstract:** SLED evaluates language models as Arabic legal answerers and judges on 125 Kuwait Labour Law question–answer pairs, finding high within-judge stability but low cross-judge correctness agreement.
- **Authors:** Osamah Abduljalil, Hessah Alfurih, Waad Alhoshan
- **arXiv:** `2612.00337v1` (published 2026-11-30 20:47:46 UTC; categories: `cs.AI`, `cs.CL`)
- **Evidence for ranking:** No paper-specific Hugging Face vote or matching Hacker News story was verified. It is included for its direct comparison of answer quality, judge consistency, and expert alignment in an underrepresented legal QA setting; lower placement reflects the narrower evaluation scope, not a lack of importance.
- **Claimed contribution:** The authors introduce a dual-assessment framework and report mean within-judge ICC of 0.92 versus cross-judge correctness ICC of 0.42, alongside expert review of 100 stratified answers.
- **Caveat:** Evidence comes from one legal jurisdiction and 125 Arabic QA pairs, so the results do not establish judge reliability across legal systems or broader legal tasks.
- **Announcement type:** new submission, 2026-12-02 batch
- **Themes:** Evaluation & benchmarks

## Trending Research Themes

- **Agents are being evaluated on gathering and preparing evidence, not just final answers.** INTERACT-Med tests whether agents elicit and verify clinical facts; GLIMPSE tests whether agents inspect actual map schemas and values; SLED separates answer quality from judge reliability. This is a recurring evaluation direction in this small sample, not evidence that any one benchmark is definitive.
- **More computation is being moved to the right time or the right interaction.** Scaling Proactive Compute moves work before tasks arrive or into tool-wait time, while OPSE synthesizes training examples for successive rounds and MIKU reuses human corrections without gradient updates. These are distinct mechanisms, but each tries to make model effort better targeted rather than simply larger.
- **The selected corpus is concentrated in cs.AI, with a robotics signal.** Five selected papers have primary category cs.AI; MIKU is primary cs.RO. OPSE cross-lists cs.CL and cs.LG, and SLED cross-lists cs.CL. The small, attention-sparse set does not support a claim of a field-wide shift.

## Open Problems and Research Directions

- **Open problem — extending self-evolution beyond checkable answers:** OPSE’s authors say its reward depends on verifiable final-answer agreement and identify open-ended tasks as future work. **Research direction:** test whether process- or rubric-based verification can replace exact-answer agreement, measuring reward reliability and unintended answer-preserving shortcuts (OPSE, [2612.00577](https://arxiv.org/abs/2612.00577)).
- **Open problem — proactive studies can become too long or stale:** the proactive-compute paper reports single-study limits beyond 128k tokens and points to the need to decide how long to study and how to adapt to changing context. **Research direction:** benchmark adaptive stop/refresh policies under repository or filesystem changes, including the amortized cost and performance when anticipated tasks differ from actual tasks (Scaling Proactive Compute, [2612.00191](https://arxiv.org/abs/2612.00191)).
- **Open problem — patient simulation realism and benchmark scope:** INTERACT-Med’s authors state that simulated behavior distributions are not calibrated to real encounters and simulator adherence is not quantitatively validated; MedQA-derived cases omit parts of clinical practice. **Research direction:** calibrate behaviors against standardized-patient or real consultation data, then test speech, non-verbal cues, repeated visits, and clinical cases outside MedQA (INTERACT-Med, [2612.00262](https://arxiv.org/abs/2612.00262)).
- **Open problem — grounding under changing external data:** GLIMPSE shows a large benefit from sampling live map values, but its evidence is tied to a benchmark with many generated requests and one service ecosystem. **Research direction:** use held-out cities, providers, and human-authored requests, and measure accuracy as schemas and stored values change (GLIMPSE, [2612.00323](https://arxiv.org/abs/2612.00323)).
- **Open problem — scope of correction reuse and evaluator agreement:** MIKU’s abstract tests six simulated manipulation tasks; SLED tests a single legal domain and finds low cross-judge agreement. **Research direction:** evaluate MIKU on physical robots and unseen intervention contexts, and test SLED-style answer/judge separation across additional jurisdictions with multiple independent legal experts (MIKU, [2612.00519](https://arxiv.org/abs/2612.00519); SLED, [2612.00337](https://arxiv.org/abs/2612.00337)).

## Takeaway

This batch’s clearest common thread is more capable agents built around better preparation, interaction, and measurement—not simply larger models. Only OPSE had a verified paper-specific attention count in the checked sources, so treat the rest as technically notable recent work rather than a popularity ranking.

## Method and sources

- **Window:** daily; 2026-11-30 19:00:00 UTC through 2026-12-01 19:00:00 UTC (start inclusive, end exclusive). **Announcement batch:** 2026-12-02 at 01:00 UTC; this is today’s batch, not a prior batch. **Snapshot:** 2026-12-02 03:12:17 UTC.
- **Category scope:** `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`. Category recent/current pages were checked across the configured set; every selected arXiv abstract page and its version history were verified, and all six are v1 submissions within the time window. The selected set is not a complete census of that large batch.
- **Ranking:** arXiv supplies no trend ordering. The prepared signal file `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-02.signals.json` had an empty candidate pool (`pool_size: 0`); its arXiv listing and lookup were unavailable (HTTP 403). I therefore used it as the primary signal-status record, then checked Hugging Face Daily Papers and Hacker News directly. HF’s 2 December endpoint returned 2 upvotes for OPSE; a date-window search of 21 arXiv-linked HN stories yielded no match among these six. A zero or missing attention signal is not evidence of unimportance. No numeric combined trend score was constructed.
- **Citation signals:** the prepared Semantic Scholar record contained no matched papers; a fresh Graph API batch request was unavailable (HTTP 429). No citation counts are asserted.
- **Sources:** [arXiv categories](https://arxiv.org/list/cs.AI/recent), [Hugging Face Daily Papers for 2026-12-02](https://huggingface.co/papers/date/2026-12-02), [Hacker News Algolia search](https://hn.algolia.com/). Primary abstract pages: [2612.00577](https://arxiv.org/abs/2612.00577), [2612.00191](https://arxiv.org/abs/2612.00191), [2612.00262](https://arxiv.org/abs/2612.00262), [2612.00519](https://arxiv.org/abs/2612.00519), [2612.00323](https://arxiv.org/abs/2612.00323), and [2612.00337](https://arxiv.org/abs/2612.00337). Full HTML text was checked for the top three where available.
