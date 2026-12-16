# arXiv AI — 2026-12-16 announcement batch

Six papers are ranked for this batch, led by statistical graphical modeling of distribution-valued data and evaluation that reflects operational outcomes. A second pattern is building agents that retain useful skills or act safely under constraints; the spoken agenda is distribution-aware models, queue-aware compression, coordinated autonomy, skill retention, and runtime safety. Global caveat: arXiv has no official trending chart, so this ordering is inferred; the signal pool records no external-attention hits and Semantic Scholar citation data was unavailable, so popularity cannot be established.

## Top papers (ranked)

### 1. [Nonparametric Graphical Models for Distributional Random Objects](https://arxiv.org/abs/2612.23604)
- **Abstract:** The authors introduce DASG, a two-layer-kernel graphical model for random distributions on function spaces, and use a mean additive precision operator to estimate conditional dependence beyond mean trajectories.
- **Authors:** Dianjun Lin, Kuang-Yao Lee, Qi Zhang, Bing Li, Lingzhou Xue
- **arXiv:** `2612.23604v1` (published 2026-12-15T02:39:25Z; categories: `stat.ME`, `cs.LG`, `math.ST`, `stat.AP`, `stat.ML`)
- **Evidence for ranking:** The supplied signals assign score 1.00, entirely from four cross-lists (component 1.00), tied for the highest candidate score; no HF or HN attention was recorded. It is placed ahead of the other score-1.00 candidate by its later publication timestamp.
- **Claimed contribution:** The authors derive error bounds and graph-selection consistency under stated conditions, and report simulations plus an ADHD-200 rsfMRI application with group-specific patterns not apparent from regional mean trajectories.
- **Caveat:** The formal guarantees rely on the paper's assumptions; empirical results are simulations and one ADHD-200 rsfMRI application, not evidence of transfer across arbitrary domains.
- **Announcement type:** new submission, announcement batch 2026-12-16
- **Themes:** Statistical & graphical modeling

### 2. [Global Fidelity Hides Queue Churn: Evaluating Compressed Tree Ensembles for Retrospective Fraud Review](https://arxiv.org/abs/2612.23208)
- **Abstract:** The authors compare seven compression strategies using queue fidelity and show that high label agreement can coexist with substantial changes in which cases reach a fraud-review queue.
- **Authors:** Zhaoyi Li, Chuhong Xu, Hang Xiao, Kainan Zhou, Lu Yi et al.
- **arXiv:** `2612.23208v1` (published 2026-12-14T19:16:33Z; categories: `cs.AI`, `cs.CY`, `cs.LG`, `q-fin.CP`, `q-fin.RM`)
- **Evidence for ranking:** The supplied signals assign score 1.00, entirely from four cross-lists (component 1.00), tied for the highest candidate score; no HF or HN attention was recorded. It follows rank 1 by the published-time tie-break.
- **Claimed contribution:** The authors introduce queue fidelity (the fraction of the original fixed-capacity review queue retained) and report that adding it changed model selection in 39 of 48 exploratory comparisons.
- **Caveat:** The study uses retrospective e-commerce and card-transaction windows, not an online queueing policy; these split- and domain-specific results do not establish deployment impact.
- **Announcement type:** new submission, announcement batch 2026-12-16
- **Themes:** Evaluation & benchmarks; Efficient inference & systems

### 3. [Collaborative Autonomy under Limited Communication: Planning, Reasoning, and Multi-Agent Coordination](https://arxiv.org/abs/2612.23458)
- **Abstract:** SPARTAN combines LLM reasoning about missing teammate information with a hierarchical task planner that constrains actions, coordinating agents through small task-level messages and reasoning during communication outages.
- **Authors:** Liangqi Yuan, Jonah McFadden, Stanislav Ponomarev, Christopher G. Brinton
- **arXiv:** `2612.23458v1` (published 2026-12-14T23:42:54Z; categories: `eess.SY`, `cs.AI`, `cs.MA`, `cs.RO`)
- **Evidence for ranking:** Supplied score 0.75, entirely from three cross-lists (component 0.75); no HF/HN attention was recorded. It shares the next three papers' score and is placed ahead of them by the published-time tie-break.
- **Claimed contribution:** The authors report a multi-UAV search-and-rescue case study in which SPARTAN is 2.7× faster than a task planner without links and sends 30.1× less data than an LLM agent.
- **Caveat:** The reported evaluation is a multi-UAV search-and-rescue case study; the authors identify adaptation beyond expert knowledge and scaling across space and time as future work.
- **Announcement type:** new submission, announcement batch 2026-12-16
- **Themes:** Agents & reasoning; Robotics & control; Safety & alignment

### 4. [Aligning Human and Machine Skills for Continual Learning](https://arxiv.org/abs/2612.23431)
- **Abstract:** Gradient Skill Decomposition maps annotated math and coding skills to model-gradient directions and uses those directions to constrain later fine-tuning, with the authors reporting improved retention over standard LoRA across their tested task sequences.
- **Authors:** Qishuo Yin, Yikai Wu, Nicholas Roberts, Abhishek Panigrahi, Sanjeev Arora
- **arXiv:** `2612.23431v1` (published 2026-12-14T23:15:03Z; categories: `cs.LG`, `cs.AI`, `cs.CL`, `stat.ML`)
- **Evidence for ranking:** Supplied score 0.75, entirely from three cross-lists (component 0.75); no HF/HN attention was recorded. It is fourth among the equal-score candidates by the published-time tie-break.
- **Claimed contribution:** The authors report 64.2–87.1% mean Jaccard overlap on held-out math solutions across three models, and improved math retention over LoRA in all 18 tested model–task settings without replay.
- **Caveat:** Evidence is limited to the paper's annotated math and coding tasks and three tested models; it does not establish that the learned skill directions transfer to arbitrary capabilities or model families.
- **Announcement type:** new submission, announcement batch 2026-12-16
- **Themes:** Training & adaptation; Interpretability

### 5. [Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games](https://arxiv.org/abs/2612.23339)
- **Abstract:** The authors formulate tool-call enforcement as a two-player safety game and learn runtime interventions through self-play and policy/value-guided Monte Carlo tree search.
- **Authors:** Ruiyang Xu, Shimeng Dai, Xinyu Qiu, Chuhong Xu, Bo Su, Ziyao Chen
- **arXiv:** `2612.23339v1` (published 2026-12-14T21:23:07Z; categories: `cs.CR`, `cs.AI`, `cs.LG`, `cs.SE`)
- **Evidence for ranking:** Supplied score 0.75, entirely from three cross-lists (component 0.75); no HF/HN attention was recorded. It ranks fifth among equal-score candidates by the published-time tie-break.
- **Claimed contribution:** On AgentDojo with a live open-weight agent, the authors report reducing in-distribution attack success from 24.2% to 0.0%; learned-shield inference is about 230 μs per decision in their controlled scaling experiments.
- **Caveat:** The inference figure excludes training and other deployment overhead, and the authors report domain-dependent trade-offs between attack protection and benign task utility.
- **Announcement type:** new submission, announcement batch 2026-12-16
- **Themes:** Safety & alignment; Agents & reasoning; Efficient inference & systems

### 6. [CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining](https://arxiv.org/abs/2612.23219)
- **Abstract:** CoCo-Alpha trains a single LLM agent to mine financial signals through market interaction, summarizing interaction histories into reusable alpha-skills and using those skills for token-level on-policy self-distillation.
- **Authors:** Gaochen Wu, Yuehan Jin, Junhui Liu, Dingbin Huang, Hengyu Zhang et al.
- **arXiv:** `2612.23219v1` (published 2026-12-14T19:22:34Z; categories: `cs.LG`, `cs.AI`, `cs.CE`, `cs.CL`)
- **Evidence for ranking:** Supplied score 0.75, entirely from three cross-lists (component 0.75); no HF/HN attention was recorded. It ranks sixth among equal-score candidates by the published-time tie-break.
- **Claimed contribution:** On unseen test seeds in the CSI500 setting, the authors report annualized excess return of 0.582 within the evolution window and 0.407 out of window, with a 3.657 out-of-window information ratio.
- **Caveat:** The abstract reports results for unseen seeds in one CSI500 setting; it provides no evidence here for live-market performance or transfer to other markets.
- **Announcement type:** new submission, announcement batch 2026-12-16
- **Themes:** Agents & reasoning; Training & adaptation

## Trending Research Themes

- **Models of distribution-valued data:** DASG represents each node as a distribution and models conditional dependence beyond its mean. This is an isolated methodological signal in this batch, not evidence of a broad shift.
- **Agents under operational constraints:** SPARTAN combines inference about absent teammate information with a task planner that enforces action constraints; the learned safety-game shield similarly moves tool safety from prompting into runtime intervention. CoCo-Alpha is a third agentic case, focused on persistent market-task behavior rather than safety.
- **Retention and internalized experience:** GSD protects named skill directions during continual fine-tuning, while CoCo-Alpha turns interaction histories into agent skills and trains with on-policy self-distillation. These are related attempts to preserve useful behavior, but use distinct methods and evaluation settings rather than demonstrating one general solution.
- **Evaluation closer to deployment outcomes:** The fraud-compression study measures queue membership rather than relying only on label agreement or AUC; SPARTAN reports mission time and communication volume, while the safety shield reports attack success and decision latency. This batch suggests attention to operational measures, not a demonstrated field-wide methodological shift.
- **Category mix:** Among these six, two have primary category `cs.LG`, one `cs.AI`, one `stat.ME`, one `eess.SY`, and one `cs.CR`; all are cross-listed into the configured AI corpus. This is the selected list, not the distribution of all 359 arXiv listings.

## Open Problems and Research Directions

- **Open problem — distributional graph recovery:** DASG's guarantees are conditional on assumptions and its empirical application is to ADHD-200 rsfMRI. A follow-up could test sensitivity to within-distribution sample size and recoverability across other data domains and larger graphs. (Nonparametric Graphical Models for Distributional Random Objects)
- **Open problem — queue stability outside retrospective splits:** The fraud-compression authors explicitly distinguish their retrospective evaluation from an online queueing policy. A follow-up could prospectively measure queue fidelity, analyst capacity, fraud recall, and scoring cost across time and changing fraud patterns. (Global Fidelity Hides Queue Churn)
- **Open problem — coordination beyond the case study:** SPARTAN's authors name adaptation beyond expert knowledge and scaling across space and time as unresolved directions. A useful next test would vary outage duration, team size, robot type, and constraint violations in multi-mission evaluations. (Collaborative Autonomy under Limited Communication)
- **Open problem — skill alignment scope:** GSD's evidence uses annotated math/coding examples and three models. As a synthesis, test annotation noise, skill overlap, checkpoint changes, and substantially broader model/task families to learn when a protected gradient subspace remains meaningful. (Aligning Human and Machine Skills for Continual Learning)
- **Open problem — safety/utility and total cost:** The safety-game paper reports domain-dependent benign-utility trade-offs and excludes training and other deployment overhead from its inference figure. A follow-up could measure end-to-end cost and utility under adaptive, distribution-shifted attacks and varied tool domains. (Scalable Runtime Safety Enforcement)

## Takeaway

This batch combines one statistical-methods paper extending graph modeling to distributions with several applied studies of AI operating under deployment constraints. The clearest agent pattern is balancing task performance with safety, communication, or retained capability; the evidence is preliminary and tied to specific applications, and the supplied signals do not establish popularity.

## Method and sources

- **Window:** Daily arXiv batch announced 2026-12-16 at 01:00 UTC; submissions/revisions from 2026-12-14 19:00 UTC through 2026-12-15 19:00 UTC. This is the latest batch, not a prior-batch substitute. Snapshot: 2026-12-16T03:06:33Z.
- **Scope/query:** Core categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; selected papers were either primary-category matches or cross-listed to this corpus. The supplied collector reports 359 arXiv listings and 150 candidate records; its note warns that the pool is capped and not exhaustive for very large categories.
- **Ranking:** The supplied signals file was the primary evidence. Its scores are log1p-damped weighted sums; among these six candidates, ranks 1–2 have four cross-lists and score 1.00, while ranks 3–6 have three and score 0.75; cross-list breadth was the only nonzero component. Equal scores were ordered by descending publication timestamp as the recency tie-break. The file reports zero candidates with recorded external attention; its HF and HN sources were marked available, but no attention match was present. A zero score is not evidence of unimportance.
- **Unavailable source:** Semantic Scholar was marked unavailable in the supplied signal file, so citation and influential-citation evidence could not be used. No citation totals or citation-velocity claims are made.
- **Primary verification:** Each selected paper's arXiv abstract page was retrieved directly and checked for title, authors, version, dates, categories, and abstract: [2612.23604](https://arxiv.org/abs/2612.23604), [2612.23208](https://arxiv.org/abs/2612.23208), [2612.23458](https://arxiv.org/abs/2612.23458), [2612.23431](https://arxiv.org/abs/2612.23431), [2612.23339](https://arxiv.org/abs/2612.23339), [2612.23219](https://arxiv.org/abs/2612.23219). PDFs for ranks 1–3 were also extracted to check introductions and paper-specific boundaries. The configured web extraction service could not open URL content, so primary pages were retrieved directly over HTTPS.
- **Theme assignment:** `Statistical & graphical modeling` was added for DASG because none of the controlled themes precisely describes statistical graphical modeling.
- **Signal file:** `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-16.signals.json`
