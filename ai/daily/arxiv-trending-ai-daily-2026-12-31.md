# arXiv Trending AI — 31 December 2026

Today's AI-category announcement batch contains 10 notable papers, led by cost-aware agent planning and evaluation of when LLM agents should act, stop, or ask for approval. The agenda: budgeted agent planning, approval safety, theoretical learning results, and applied AI for finance, vision, science, and communication. This is an inferred ranking, not an official arXiv trending chart; only one candidate carried a recorded external-attention entry, and citation evidence is limited because Semantic Scholar data was unavailable.

## Top papers (ranked)

### 1. [DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints](https://arxiv.org/abs/2612.47551)
- **Abstract:** DECAF jointly budgets plan-graph expansion, route selection, and replanning; across five benchmarks the authors report lower spending, with small success gains on four and a tie on one.
- **Authors:** Seongyun Lee, Gangwoo Kim, Çağatay Demiralp, Suvodeep Majumder, Konstantinos Kanellis, Song Feng
- **arXiv:** `2612.47551v1` (published 2026-12-30 01:26:04 UTC; categories: `cs.CL`, `cs.AI`)
- **Evidence for ranking:** The signals record a Hugging Face Papers listing featured 2026-12-31, 1 comment, 0 upvotes, and 0 linked GitHub stars; the arXiv record has 1 cross-list and score 0.25 (cross-list component 0.25). It is the only candidate with an external-attention field, but that signal is modest.
- **Claimed contribution:** The paper presents a shared-budget policy for acquiring plan candidates, choosing an affordable route, and purchasing repairs; its five-benchmark comparison reports 15–22% lower spend and success changes of +0.8 to +3.0 percentage points on four tasks, with a tie on the fifth (paper abstract and Sections 3–4).
- **Caveat:** The authors note that optimistic simulations, harmful state merges, and under-reserved tool costs can mislead the planner; cheaper routes sometimes lose accuracy, and the primary comparison does not include paired uncertainty intervals (Section 7).
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Agents & reasoning; Efficient inference & systems

### 2. [What the Trading Desk Knows: Knowledge and Practice Gaps in LLM Option Valuation](https://arxiv.org/abs/2612.47398)
- **Abstract:** In a paired study of 65 option-valuation questions, two language models benefit from different documents depending on whether their error is missing method knowledge or an unstated desk convention.
- **Authors:** Abhinav Arora, Nandan Seth, Min Heo, Neisarg Dave
- **arXiv:** `2612.47398v1` (published 2026-12-29 21:52:23 UTC; categories: `q-fin.ST`, `cs.AI`, `cs.CL`, `q-fin.CP`, `q-fin.MF`)
- **Evidence for ranking:** Highest supplied score among the selected set: 1.00, entirely from 4 cross-lists (component 1.00); no Hugging Face or Hacker News signal is recorded for this entry.
- **Claimed contribution:** The authors distinguish knowledge gaps from practice gaps and report that reference material can close different gaps for Claude Opus 5 and Gemini 3.1 Flash-Lite; they conclude that stronger models may need conventions more than methods (abstract and Sections 5–8).
- **Caveat:** The evaluation uses 65 questions and two models, focused on option surfaces, lattice pricing, and higher-order Greeks; its results do not establish behavior across other finance tasks or model families.
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Retrieval & knowledge; Evaluation & benchmarks

### 3. [SignoffBench: What Do LLM Agents Say When They Ask for Approval?](https://arxiv.org/abs/2612.47438)
- **Abstract:** SignoffBench tests whether approval summaries expose facts that should make a user stop, finding frequent omissions among smaller models and improved summaries from prompts that ask about effects, fit, and grounds.
- **Authors:** Ziang Ni, Peng Zou
- **arXiv:** `2612.47438v1` (published 2026-12-29 22:45:37 UTC; categories: `cs.CL`, `cs.AI`, `cs.HC`, `cs.SE`)
- **Evidence for ranking:** Supplied score 0.75 from 3 cross-lists (component 0.75); no Hugging Face or Hacker News signal is recorded for this entry. It is tied on score with ranks 4–10; tie order is for relevance and theme coverage, not a measured popularity difference.
- **Claimed contribution:** The authors introduce 240 paired scenarios across nine models and find that small models request approval in 45% of cases that should stop and omit the decisive fact in 44% of those requests; asking for effects, fit, and grounds improves summaries, but does not improve overall safety when the model chooses the next step (abstract and Sections 3–6).
- **Caveat:** The authors describe the scenarios as constructed, English-only, and single-sample, and test adapted field prompts outside full product systems and secondary risk models (Limitations).
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Safety & alignment; Evaluation & benchmarks; Agents & reasoning

### 4. [When Does a Tool-Using Agent Probe Again? A Falsifiable Black-Box Test of Circuit-Breaker Behavior in a Single-Configuration Pilot](https://arxiv.org/abs/2612.48064)
- **Abstract:** ProbeGate proposes a black-box test that distinguishes a genuinely value-sensitive recovery probe from retry timers by varying horizon and outcome persistence, then reports a small tool-free pilot.
- **Authors:** Jiapeng Li
- **arXiv:** `2612.48064v1` (published 2026-12-30 09:16:53 UTC; categories: `cs.CR`, `cs.AI`, `cs.LG`, `cs.SE`)
- **Evidence for ranking:** Supplied score 0.75 from 3 cross-lists (component 0.75); no Hugging Face or Hacker News signal is recorded for this entry. Tied on score with ranks 3 and 5–10.
- **Claimed contribution:** The paper derives a horizon-by-persistence probing wedge and introduces ProbeGate with public/oracle separation and role-swapped aliases; the pilot reports the predicted distinguishing behavior for the tested configuration (abstract).
- **Caveat:** The authors explicitly withhold population-significance claims because the pilot has fewer than 20 blocks; they identify finite-tree arithmetic as the strongest rival explanation and propose a further transfer test (abstract).
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 5. [Online Fair Division of Mixed Manna with Predictions](https://arxiv.org/abs/2612.48210)
- **Abstract:** For online allocation where items can be goods or chores, the paper characterizes fairness guarantees from predicted net values or separate goods-and-chores totals, including how guarantees degrade under wrong predictions.
- **Authors:** Nicholas Teh
- **arXiv:** `2612.48210v1` (published 2026-12-30 10:55:46 UTC; categories: `cs.GT`, `cs.AI`, `cs.LG`, `cs.MA`)
- **Evidence for ranking:** Supplied score 0.75 from 3 cross-lists (component 0.75); no Hugging Face or Hacker News signal is recorded for this entry. Tied on score with ranks 3–4 and 6–10.
- **Claimed contribution:** The author proves that predicted net values suffice for PROP1 and, with two agents, EF1 when accurate, while predictions of both goods and chores totals yield a PROP1 guarantee with an Õ(√T) shortfall bound even when predictions are wrong (abstract).
- **Caveat:** These are theoretical guarantees under the paper’s online allocation model and stated valuation bounds; the abstract does not report an empirical deployment evaluation.
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Agents & reasoning

### 6. [Predictive Energy-Based Attractors for Open-Ended Streaming Visual Memory](https://arxiv.org/abs/2612.47753)
- **Abstract:** PEBA uses non-exclusive scene activations and dynamically spawned registers to maintain a constant-state streaming visual memory, with reported improvements in revisit recall, tracking, and 3D consistency across several video settings.
- **Authors:** Qing Su, Jiaxin Yuan, Shihao Ji
- **arXiv:** `2612.47753v1` (published 2026-12-30 04:51:37 UTC; categories: `cs.CV`, `cs.AI`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** Supplied score 0.75 from 3 cross-lists (component 0.75); no Hugging Face or Hacker News signal is recorded for this entry. Tied on score with ranks 3–5 and 7–10.
- **Claimed contribution:** The authors introduce Predictive Energy-Based Attractors, a self-supervised streaming memory with O(1) state and report consistent gains on ScanNet, HM3D, ScanNet++, EPIC-KITCHENS, and KITTI, including memory routing for SAM 2.1 and StreamVGGT (abstract).
- **Caveat:** The abstract reports consistent improvements but does not give numerical effect sizes, memory-budget comparisons, or deployment latency figures.
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Multimodal & vision-language; Retrieval & knowledge

### 7. [ATLAS - Actionable Topic Learning At Scale: Distilling LLM Expertise into Actionable Insights](https://arxiv.org/abs/2612.47363)
- **Abstract:** ATLAS iteratively refines clustered topics with LLM assistance and distills them into a reusable T5 classifier, reporting improved topic labels and lower inference cost than labeling each document with an LLM.
- **Authors:** Jay Desai, Srinivasan H. Sengamedu
- **arXiv:** `2612.47363v1` (published 2026-12-29 20:59:49 UTC; categories: `cs.CL`, `cs.AI`, `cs.IR`, `cs.LG`)
- **Evidence for ranking:** Supplied score 0.75 from 3 cross-lists (component 0.75); no Hugging Face or Hacker News signal is recorded for this entry. Tied on score with ranks 3–6 and 8–10.
- **Claimed contribution:** The authors report a +17.7 percentage-point increase in LLM-judged label accuracy over an unsupervised baseline, a pooled gain of about 10 points from two other model-family judges where refinement ran, and 71–213× lower inference cost than per-document LLM labeling (abstract).
- **Caveat:** The authors note that the pooled gains did not occur in every run and that their domain-customization features were not evaluated (abstract).
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Training & adaptation; Data & synthetic data

### 8. [Neural potential functional theory for self-consistent electron densities, energies, and forces without orbitals](https://arxiv.org/abs/2612.47446)
- **Abstract:** NeuralPFT uses an equivariant transformer to learn an orbital-free potential functional and reports improved self-consistent electronic-structure predictions on organic molecules and external-field tests.
- **Authors:** Danish Khan, Miguel Nouman, Sandeep Sharma
- **arXiv:** `2612.47446v1` (published 2026-12-29 22:49:49 UTC; categories: `physics.chem-ph`, `cs.AI`, `cs.LG`, `quant-ph`)
- **Evidence for ranking:** Supplied score 0.75 from 3 cross-lists (component 0.75); no Hugging Face or Hacker News signal is recorded for this entry. Tied on score with ranks 3–7 and 9–10.
- **Claimed contribution:** The authors report 41–58% lower errors on several molecular properties than the most competitive direct energy-prediction models, plus 73–90% lower errors for field-induced properties than a same-geometry-trained polarizable ML potential (abstract).
- **Caveat:** The reported evidence is centered on closed- and open-shell organic molecules and specified electronic-structure tasks; the abstract does not establish performance across broader chemical families.
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Training & adaptation

### 9. [A Mathematical Theory of AI Flow for Communication](https://arxiv.org/abs/2612.47569)
- **Abstract:** The paper proposes a graph-entropy framework linking communication objectives, information compression, and computational cost, and formulates laws for capacity and collaboration among models.
- **Authors:** Jiangjing Hu, Cheng Yuan, Jiawei Shao, Xuelong Li
- **arXiv:** `2612.47569v1` (published 2026-12-30 01:46:34 UTC; categories: `cs.AI`, `cs.IT`, `cs.LG`, `eess.SP`)
- **Evidence for ranking:** Supplied score 0.75 from 3 cross-lists (component 0.75); no Hugging Face or Hacker News signal is recorded for this entry. Tied on score with ranks 3–8 and 10.
- **Claimed contribution:** The authors formulate three graph-entropy-based laws, including information capacity, familial-model collaboration, and multi-model collaboration (abstract).
- **Caveat:** The abstract presents a theoretical framework and laws but no empirical benchmark validation.
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Efficient inference & systems

### 10. [Universal law of double descent from a single eigenvalue](https://arxiv.org/abs/2612.47897)
- **Abstract:** The paper attributes double descent in convex learning to the replicon eigenvalue and extends the account to wide fully connected networks trained with small steps.
- **Authors:** Gilhan Kim
- **arXiv:** `2612.47897v1` (published 2026-12-30 07:13:40 UTC; categories: `cond-mat.dis-nn`, `cond-mat.stat-mech`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Supplied score 0.75 from 3 cross-lists (component 0.75); no Hugging Face or Hacker News signal is recorded for this entry. Tied on score with ranks 3–9.
- **Claimed contribution:** The author identifies a replicon-based mechanism for the peak and second descent, specifies conditions under which the second descent is absent, and predicts further peaks with correlated features (abstract).
- **Caveat:** The abstract’s exact replicon relation assumes vanishing regularization and independent equal-variance features; its stated non-convex extension is limited to wide fully connected networks trained with small steps.
- **Announcement type:** new submission, 2026-12-31 announcement batch
- **Themes:** Training & adaptation

## Trending Research Themes

- **Agent behavior is being studied as a control and accountability problem.** DECAF allocates a task budget across planning and repair; ProbeGate asks whether retries reflect genuine recovery reasoning; SignoffBench tests whether approval requests expose facts that should halt an action. These are distinct studies, not evidence of one settled agent architecture.
- **Evaluation is moving from final answers toward decision points and failure-sensitive checks.** SignoffBench uses paired scenarios differing in one decisive tool result, while ProbeGate varies horizon and recovery persistence to distinguish a policy from lookalike retry traces. Both emphasize tests that make a claimed capability falsifiable.
- **Context and memory are being structured rather than simply enlarged.** The option-valuation study finds that documents can supply conventions rather than merely facts; PEBA groups streaming observations into persistent scene registers; ATLAS refines topic labels before distilling them into a compact classifier. The papers address different scales, but each makes representation or context structure central.
- **Theory and applied modeling remain a broad, heterogeneous strand.** The replicon account of double descent and AI Flow’s graph-entropy laws are theoretical proposals; NeuralPFT applies learned functionals to electronic structure. This batch does not establish a single new methodological consensus across these works.
- **Category mix in this selected slice:** most entries intersect `cs.AI` with `cs.CL` or `cs.LG`; robotics/vision and scientific applications are also present. Because the 10 are selected by sparse signals and relevance, this is not a population-level category-frequency estimate for all 340 papers.

## Open Problems and Research Directions

- **Separate useful replanning from expensive or mistaken replanning.** DECAF identifies optimistic simulations, state-merging errors, and cost under-reservation as risks, and reports latency and irreversible mistakes as open concerns. A follow-up could test conservative cost bounds and independent permission checks in interactive environments with irreversible actions, reporting paired uncertainty intervals.
- **Test whether approval summaries help real users, not just model readers.** SignoffBench says its constructed English-only scenarios test whether a summary makes an informed decision possible, not whether people will make one. A next study could compare concise effects/fit/grounds summaries in multilingual, product-native workflows and measure user detection, decision time, false holds, and whether the action is actually stopped.
- **Stress-test the circuit-breaker claim beyond the pilot.** ProbeGate reports a single-configuration pilot and flags finite-tree arithmetic as a rival explanation. Repeating the factorial test across models, budget levels, and held-out service traces would test whether the diagnostic transfers beyond the pilot setup.
- **Check the scope of theory-derived predictions.** The double-descent paper states strong assumptions for its exact eigenvalue relation; AI Flow’s abstract does not report benchmark validation. Follow-ups could test predicted peak locations under correlated-feature shifts and operationalize AI Flow’s compression/compute laws on reproducible communication tasks, respectively.
- **Quantify scaling and deployment trade-offs for persistent visual memory.** PEBA reports consistent benchmark improvements but its abstract supplies no effect sizes or latency figures. A controlled evaluation could report recall, tracking, memory growth, and update cost against matched streaming-memory baselines over longer sequences and revisits.

## Takeaway

The clearest common thread is not a new model family but more explicit control of what an AI system does with limited information, budget, and user authority. The strongest popularity evidence remains thin: most selected papers earn their place through arXiv cross-list breadth, while the few behavioral and performance results are early, task-bounded preprint evidence.

## Method and sources

- **Window:** daily arXiv announcement window 2026-12-29 19:00:00 UTC through 2026-12-30 19:00:00 UTC; the batch was announced 2026-12-31 01:00:00 UTC. This is the latest batch for today, not a prior-batch fallback.
- **Snapshot:** 2026-12-31 03:05:01 UTC, from the supplied signals file.
- **Scope/query:** core categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; cross-listed papers retained where AI relevance is explicit. The collector reports 340 arXiv candidates and 150 scored candidate records.
- **Inference:** arXiv provides no official trending chart. The supplied score uses cross-list count and available attention inputs. DECAF is the only selected entry with recorded external attention (Hugging Face: featured on 2026-12-31, one comment, zero upvotes); its score is 0.25 from one cross-list. The option-valuation paper scores 1.00 from four cross-lists. The other eight score 0.75 from three cross-lists each; their order is a relevance/theme-coverage tie-break, not a claim of different popularity. Zero recorded attention is not evidence of unimportance. No citations are reported as period gains.
- **Source availability:** arXiv, Hugging Face, Hacker News, and arXiv lookup collection were marked available in the signal file. Semantic Scholar was unavailable at collection time, so citation and influential-citation evidence could not be incorporated. Candidate abstracts, versions, dates, authors, and categories were checked on each linked arXiv abstract page.
- **arXiv abstract pages:** [DECAF](https://arxiv.org/abs/2612.47551); [Option valuation](https://arxiv.org/abs/2612.47398); [SignoffBench](https://arxiv.org/abs/2612.47438); [ProbeGate](https://arxiv.org/abs/2612.48064); [Mixed-manna fair division](https://arxiv.org/abs/2612.48210); [PEBA](https://arxiv.org/abs/2612.47753); [ATLAS](https://arxiv.org/abs/2612.47363); [NeuralPFT](https://arxiv.org/abs/2612.47446); [AI Flow](https://arxiv.org/abs/2612.47569); [Double descent](https://arxiv.org/abs/2612.47897).
- **Corroborating attention source:** [Hugging Face Papers: DECAF](https://huggingface.co/papers/2612.47551).
