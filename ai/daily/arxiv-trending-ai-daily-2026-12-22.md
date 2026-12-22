# arXiv AI daily — 22 December 2026

Notable recent papers in the 22 December announcement batch: 8 papers, led by work on making agent behavior more reliable through explicit statistical guards, runtime intervention, and better training-time signals. I’ll cover agent reliability and scaling, then embodied and inference work. This is an inferred ordering, not an official arXiv trending chart; the candidate pool had no recorded Hugging Face or Hacker News attention, and recent-paper citation evidence was unavailable.

## Top papers (ranked)

### 1. [Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests](https://arxiv.org/abs/2612.31884)
- **Abstract:** The paper evaluates LLM decisions on 630 simulated A/B experiments and proposes extracting an analysis plan before seeing results, then enforcing deterministic statistical checks against that locked plan.
- **Authors:** Venkata Muttineni, Maureen Gager
- **arXiv:** `2612.31884v1` (published 2026-12-19T03:24:28Z; categories: `cs.AI`, `cs.CL`, `cs.LG`, `stat.ME`)
- **Evidence for ranking:** Signal score 0.75, entirely from 3 cross-lists; no Hugging Face or Hacker News attention was recorded. Its placement among tied-score papers reflects the directly evaluated agent-decision guard and clear quantified results, not an attention ranking.
- **Claimed contribution:** The authors report that enforcing the guard reduced false launches on planted traps to 0–0.6% across tested models and increased correct launches for frontier models; these are results on their simulated benchmark.
- **Caveat:** The authors state the benchmark is simulated, with isolated visible traps rather than combined or raw-data-dependent failures; plan extraction remains a weak point and should be confirmed by a person.
- **Announcement type:** new submission, announcement-batch date 2026-12-22
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Safety & alignment

### 2. [Local Hire, Global Model: A Cross-National Conjoint Experiment on Applicant Identity and Recruiter Instructions in LLM-Assisted Screening](https://arxiv.org/abs/2612.32343)
- **Abstract:** A preregistered conjoint experiment across four labor markets tests how applicant attributes and recruiter instructions affect open-weight LLM screening choices among synthetic applicants.
- **Authors:** Mirza Samad Ahmed Baig, Syeda Anshrah Gillani, Asher Ali IkramUllah
- **arXiv:** `2612.32343v1` (published 2026-12-19T15:58:01Z; categories: `cs.CL`, `cs.AI`, `cs.CY`, `cs.HC`)
- **Evidence for ranking:** Signal score 0.75, entirely from 3 cross-lists; no Hugging Face or Hacker News attention was recorded. Its cross-national, randomized design and direct audit relevance break the tie on demonstrated research substance, not measured popularity.
- **Claimed contribution:** The authors report that diversity instructions reduced majority-group effects across four markets, while a local-talent instruction produced a strong Saudi-nationality preference in that market; they recommend testing recruiter instructions, not only neutral prompts.
- **Caveat:** The confirmatory experiment used synthetic applicants and five open-weight models; the three proprietary models were an extension, so the results are not evidence about actual hiring outcomes.
- **Announcement type:** new submission, announcement-batch date 2026-12-22
- **Themes:** Evaluation & benchmarks; Safety & alignment

### 3. [FLaME: Grounding Large Language Models for Embodied Reasoning of Spatial Processes](https://arxiv.org/abs/2612.31692)
- **Abstract:** FLaME combines hierarchical scene and spatial-belief memory with a counterfactual model and active sensing to answer questions about partially observed continuous spatial fields, evaluated on WiFi fields in simulation and real-world experiments.
- **Authors:** Sai Krishna Ghanta, Ramvyas Parasuraman
- **arXiv:** `2612.31692v1` (published 2026-12-18T21:47:09Z; categories: `cs.RO`, `cs.AI`, `cs.LG`, `cs.NI`)
- **Evidence for ranking:** Signal score 0.75, entirely from 3 cross-lists; no Hugging Face or Hacker News attention was recorded. The paper has a robotics primary category plus three AI/ML/neural cross-lists, with simulation and physical evaluation described in the paper.
- **Claimed contribution:** The authors report a 19.9 percentage-point improvement over their strongest baseline in simulated reasoning and present a simulator with ground-truth spatial fields and embodied sensing.
- **Caveat:** The authors limit the study to WiFi RSSI; the physical study uses one robot in one laboratory, and they report degraded performance on unseen intervention compositions and no established causal identifiability.
- **Announcement type:** new submission, announcement-batch date 2026-12-22
- **Themes:** Robotics & control; Multimodal & vision-language; Agents & reasoning

### 4. [Coarse-Grained Dynamics and Scaling Laws of Multi-Agent Collective AutoResearch](https://arxiv.org/abs/2612.32244)
- **Abstract:** The paper models multi-agent autonomous research as stochastic growth on a knowledge hypergraph, derives scaling laws for knowledge growth and completion time, and reports experiments with up to 256 language-model agents.
- **Authors:** Hanchun Wang
- **arXiv:** `2612.32244v1` (published 2026-12-19T14:59:49Z; categories: `physics.soc-ph`, `cond-mat.stat-mech`, `cs.LG`, `cs.MA`)
- **Evidence for ranking:** Signal score 0.75, entirely from 3 cross-lists; no Hugging Face or Hacker News attention was recorded. Its multi-agent theory and reported 256-agent validation make it a relevant, distinct agent-scaling result among tied-score candidates.
- **Claimed contribution:** The author derives conditions for linear speedup and competition, including a crowding-limit growth rate scaling of N^(1/n) when short-time success probability scales as t^n; the abstract says parameters are calibrated from single-agent data.
- **Caveat:** The reported scaling laws are conditional on the model’s assumptions and calibration; the abstract does not establish that the same scaling holds for deployed research teams or other agent architectures.
- **Announcement type:** new submission, announcement-batch date 2026-12-22
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 5. [PATH-GRPO: Placement-Aware Teacher Hinting for Data-Scarce Multi-Turn Agents](https://arxiv.org/abs/2612.32529)
- **Abstract:** PATH-GRPO uses a teacher-selected restart turn and a temporary insight derived from a reference solution to turn all-failed GRPO groups into a learning signal for multi-turn agents.
- **Authors:** Shubhashis Roy Dipta, Xiaohu Xie, Daniel Bis, Lichao Wang, Benjamin Z. Yao
- **arXiv:** `2612.32529v1` (published 2026-12-19T19:39:28Z; categories: `cs.CL`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.50, entirely from 2 cross-lists; no Hugging Face or Hacker News attention was recorded. Within this lower-score tier, it stands out for quantified comparisons on two agent benchmarks and a reported ablation of hint placement.
- **Claimed contribution:** The authors report gains over GRPO at 4B and 9B on AppWorld and TravelPlanner, and find that teacher-chosen turn placement, stripping the hint before updates, and teacher access to reference solutions matter in their ablations.
- **Caveat:** The authors say the method requires a verifier, a reference solution per task, and an external teacher; it was evaluated on two benchmarks with one training run per setting.
- **Announcement type:** new submission, announcement-batch date 2026-12-22
- **Themes:** Training & adaptation; Agents & reasoning

### 6. [RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone](https://arxiv.org/abs/2612.32443)
- **Abstract:** RAPID allocates per-layer, per-token, and per-dimension KV-cache compression using context-derived attention information and reports evaluation on four language models.
- **Authors:** Yuval Shemla, Eldar Kleiner, Edo Liberty, Alexandr Andoni
- **arXiv:** `2612.32443v1` (published 2026-12-19T17:45:26Z; categories: `cs.AI`, `cs.IR`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.50, entirely from 2 cross-lists; no Hugging Face or Hacker News attention was recorded. It is included for a concrete systems contribution with compression and latency measurements rather than popularity evidence.
- **Claimed contribution:** The authors report that RAPID++ at 20× compression is within 1 point of full-cache quality on three tested models and within 2.3 points on the fourth for LongHealth and RULER; they report 153 seconds to compress a 64K-token GPT-OSS-120B context on one H200.
- **Caveat:** The reported quality evidence covers four models and two named evaluation tasks; the abstract does not establish the same quality/runtime trade-off across other workloads or serving setups.
- **Announcement type:** new submission, announcement-batch date 2026-12-22
- **Themes:** Efficient inference & systems

### 7. [Runtime Intervention for Reliable Coding Agents](https://arxiv.org/abs/2612.32257)
- **Abstract:** ProcPilot monitors coding-agent rollouts and remediates process defects through trajectory edits, action injection, and workspace restoration, with reported tests on SWE-bench Verified and SWE-bench Pro.
- **Authors:** Zhonghao Jiang, Haoye Wang, Jiakun Liu, Meng Yan, David Lo, Zhongxin Liu
- **arXiv:** `2612.32257v1` (published 2026-12-19T15:08:26Z; categories: `cs.AI`, `cs.CL`, `cs.SE`)
- **Evidence for ranking:** Signal score 0.50, entirely from 2 cross-lists; no Hugging Face or Hacker News attention was recorded. Its controlled runtime interventions and reported downstream training-supervision results make it a notable coding-agent reliability paper.
- **Claimed contribution:** The authors report 5.73–17.39% resolution-rate gains for tested models and improved results after fine-tuning on ProcPilot trajectories, on the two named benchmarks.
- **Caveat:** The abstract’s evaluation is limited to two software-engineering benchmarks and three instantiated interveners (redundant exploration, goal drift, and unvalidated submission).
- **Announcement type:** new submission, announcement-batch date 2026-12-22
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Training & adaptation

### 8. [Coconut Tree: Adaptive Branching for Continuous Latent Reasoning](https://arxiv.org/abs/2612.32386)
- **Abstract:** COCONUT Tree maintains separate latent reasoning trajectories and adaptively allocates branching width from output-token collision probabilities, reporting improvements across three latent-reasoning frameworks.
- **Authors:** Benjamin Patrick Evans, Sumitra Ganesh, Leo Ardon
- **arXiv:** `2612.32386v1` (published 2026-12-19T16:39:29Z; categories: `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.50, entirely from 2 cross-lists; no Hugging Face or Hacker News attention was recorded. The reported 24-setting comparison and live inference measurements provide a concrete efficiency case within the lower-score tier.
- **Claimed contribution:** The authors report that adaptive branching beats a compute-matched fixed-width frontier and reduces wall-clock time by 13.6–60.0% and estimated dense-model FLOPs by 50.3–84.1% versus fixed width 8 in their COCONUT tests.
- **Caveat:** The abstract’s evidence spans three latent-reasoning frameworks and 24 settings; its reported live wall-clock and FLOP reductions are specifically relative to the fixed-width baseline, not a general guarantee across models or inference systems.
- **Announcement type:** new submission, announcement-batch date 2026-12-22
- **Themes:** Agents & reasoning; Efficient inference & systems

## Trending Research Themes

- **Reliability is moving into the agent’s control loop, not just its prompt.** The A/B-test guard makes statistical decisions deterministic after plan extraction; ProcPilot edits or restores runtime state; PATH-GRPO changes where training hints enter. These are distinct interventions, not evidence of one established best practice.
- **Agent scaling and compute allocation are being made explicit.** The multi-agent AutoResearch paper derives conditions for speedup and crowding, while COCONUT Tree adapts latent path width and RAPID allocates memory bits across KV-cache dimensions. The common theme is resource allocation; the methods and evaluation settings differ.
- **Grounding in task structure remains a recurring design choice.** FLaME uses spatial beliefs and counterfactual fields for embodied reasoning; the screening study shows that recruiter instructions alter model choices across labor markets. The former is a robotics system, the latter an audit experiment—not a single multimodal trend.

## Open Problems and Research Directions

- **A/B guard robustness — author-stated open problem:** The guard paper’s simulated traps are isolated and dashboard-visible; real experiments may have correlated metrics, combined traps, raw-data failures, and dashboard variation. **Research direction (synthesis):** test enforced guards on historical or prospectively shadowed experiments with realistic correlated metrics and data-pipeline faults, while separately measuring plan-extraction errors and human confirmation. [Don't Let the Agent Peek](https://arxiv.org/abs/2612.31884)
- **Embodied spatial generalization — author-stated open problem:** FLaME reports WiFi-only evaluation, one robot/lab in its physical study, failure on unseen intervention compositions, and no established causal identifiability. **Research direction (synthesis):** replicate across buildings, radio conditions, and platforms, then evaluate new combinations of interventions and calibrated uncertainty before using counterfactual predictions for control. [FLaME](https://arxiv.org/abs/2612.31692)
- **Data-scarce RL applicability — author-stated open problem:** PATH-GRPO needs a verifier, reference solution, and external teacher, and has only two benchmark domains and one run per setting. **Research direction (synthesis):** test alternative guidance sources where gold solutions are unavailable and run repeated seeds with teacher-cost and transfer measurements. [PATH-GRPO](https://arxiv.org/abs/2612.32529)
- **Agent scaling outside modeled conditions — synthesis from the AutoResearch paper:** The derived speedup/crowding relations depend on the paper’s stochastic-growth model and single-agent calibration. Test the predictions prospectively with heterogeneous agents, varying shared-record contention, and tasks whose question pool grows over time. [Coarse-Grained Dynamics and Scaling Laws of Multi-Agent Collective AutoResearch](https://arxiv.org/abs/2612.32244)

## Takeaway

This batch’s strongest coherent signal is agent reliability: papers move safeguards into statistical code, runtime state, and the placement of training feedback. That is a cluster of promising approaches, not yet a demonstrated general shift; all listed items lack measured HF/HN attention in the supplied signals, and the ranking is therefore a relevance-led shortlist rather than a popularity chart.

## Method and sources

- **Window:** daily announcement batch, 2026-12-18 19:00:00 UTC through 2026-12-21 19:00:00 UTC; announcement date 2026-12-22, announced at 2026-12-22 01:00:00 UTC. This uses the latest supplied batch, not a prior batch.
- **Snapshot:** 2026-12-22 03:06:23 UTC.
- **Corpus query:** arXiv core AI categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`. The supplied signals list 329 arXiv candidates; all eight selected papers were checked on their arXiv abstract pages, with full HTML text inspected for the top three.
- **Inference method:** the supplied candidate scores are the primary ranking evidence. Scores are 0.75 for papers with 3 cross-lists and 0.50 for papers with 2 cross-lists; for each selected item the score is entirely the cross-list component. The collector recorded no external-attention-positive candidates (`with_attention: 0`), so ties were broken by demonstrated AI relevance and evidence described in each entry; these are “notable recent papers,” not verified popularity leaders. A zero score or lack of recorded attention is not evidence of low research value.
- **Source availability:** Hugging Face, Hacker News, arXiv listings, and arXiv abstract lookups were marked available in the supplied signal file. Semantic Scholar citations and influential-citation counts were unavailable in that file, so they are not used. The snapshot has no citation totals to compare.
- **Selected primary pages:** [2612.31884](https://arxiv.org/abs/2612.31884), [2612.32343](https://arxiv.org/abs/2612.32343), [2612.31692](https://arxiv.org/abs/2612.31692), [2612.32244](https://arxiv.org/abs/2612.32244), [2612.32529](https://arxiv.org/abs/2612.32529), [2612.32443](https://arxiv.org/abs/2612.32443), [2612.32257](https://arxiv.org/abs/2612.32257), [2612.32386](https://arxiv.org/abs/2612.32386). The primary abstract pages supply authors, versions, publication dates, categories, and abstracts; the top-three caveats were checked against their arXiv HTML paper text.
