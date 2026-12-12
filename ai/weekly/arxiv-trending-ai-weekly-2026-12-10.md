# arXiv AI weekly — 3–10 December 2026: 12 inferred trending papers

Twelve papers stand out in this AI-category weekly window, led by a practical turn toward deployment reliability: measuring agent safety in its harness, keeping compressed reasoning models from failing, and making multimodal and LLM systems more efficient. Agenda: what drew checkable attention, what the studies actually show, and where the evidence stops. This is an inferred ranking, not an official arXiv trending chart; citation evidence is limited for these recent papers.

## Top papers (ranked)

### 1. [OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech](https://arxiv.org/abs/2612.11176)
- **Abstract:** OmniDeBERTa uses one compact DeBERTa trunk with modality-specific experts to embed, classify, caption, and transcribe text, images, and English speech, reporting competitive benchmark scores at lower active-parameter cost than its teacher.
- **Authors:** Mykhailo Shtopko, Ihor Stepanov, Dmytro Vodianytskyi, Oleksandr Lukashov
- **arXiv:** `2612.11176v2` (published 2026-12-07T14:23:18Z; categories: `cs.CL`, `cs.CV`, `cs.IR`, `cs.LG`, `cs.SD`)
- **Evidence for ranking:** Collector score 2.648; Hacker News item [50841722](https://news.ycombinator.com/item?id=50841722) had 2 points and 0 comments; the paper has 4 cross-lists. This is the highest score in the supplied candidate set.
- **Claimed contribution:** The authors describe a from-scratch shared encoder distilled at two depths from a multi-tower teacher; they report 66.3 on MTEB English v2, 91.5% of teacher performance on English non-OCR MIEB with 2.7× fewer active parameters per image, and 4–18× faster image/speech encoding with fused GPU kernels.
- **Caveat:** The paper's limitations specify English text and speech, fixed 256×256 images without OCR, and no same-budget tower baseline; the authors say their attribution of gains to auxiliary student objectives remains a hypothesis without matched ablations.
- **Announcement type:** revision (v2, revised 2026-12-08; announcement-batch date: Not available from the sources checked)
- **Themes:** Multimodal & vision-language; Efficient inference & systems; Retrieval & knowledge

### 2. [More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety](https://arxiv.org/abs/2612.09954)
- **Abstract:** Across four models, three open-source harnesses, vendor CLIs, and five agent-safety settings, harness changes shifted safety-relevant behavior by at least 10 percentage points in tested cases, sometimes in opposite directions across models and tasks.
- **Authors:** Achu Menon, Rishi Jha, Ning Yang, David Lindner
- **arXiv:** `2612.09954v1` (published 2026-12-06T19:02:56Z; categories: `cs.AI`, `cs.SE`)
- **Evidence for ranking:** Collector score 2.591; Hacker News item [50820528](https://news.ycombinator.com/item?id=50820528) had 2 points and 1 comment; 1 cross-list. Second-highest candidate score, with both HN points and comments contributing.
- **Claimed contribution:** The authors argue safety should be evaluated as a model–harness–task property, reporting harness-driven differences in all five settings and all four models, with a maximum 46-point change in fraud concealment; their ablations find prompt/tool effects depend on the model and task.
- **Caveat:** The authors limit generalization to the harnesses, models, and tasks tested; some misalignment scenarios used only Gemini, the scaling study covered one model family, and provider-side processing may affect results.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Safety & alignment; Evaluation & benchmarks

### 3. [How Compression Breaks Long Chain-of-Thought: Collapse, Dilation and Non-Termination](https://arxiv.org/abs/2612.11997)
- **Abstract:** A study of 84 compressed-model/task combinations finds that severe quantization or sparsity often causes reasoning traces not to terminate, and distinguishes looping from long-but-non-looping traces while testing decoding-time remedies.
- **Authors:** Beatriz Almeida Felicio
- **arXiv:** `2612.11997v1` (published 2026-12-07T19:51:45Z; categories: `cs.CL`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Collector score 2.148; Hacker News item [50858366](https://news.ycombinator.com/item?id=50858366) had 2 points and 0 comments; 2 cross-lists. Tied on score with #4; ranked first on the tie-break of later submission date.
- **Claimed contribution:** The author reports significant non-termination increases in 48 of 49 severe-compression combinations, tests behavior with real llama.cpp kernels, and finds a causal loop detector can approach forced-answer accuracy using 29–64% fewer tokens in loop-dominated cases.
- **Caveat:** Coverage is uneven across model families and tasks; budgets beyond 32k tokens were not tested, some experiments use only one sampler/calibration run, and the paper notes its continuation tests may inflate loop odds because prefixes were selected after loops occurred.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Training & adaptation; Evaluation & benchmarks; Efficient inference & systems

### 4. [All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis](https://arxiv.org/abs/2612.09309)
- **Abstract:** Comparing public chess networks trained with different objectives and architectures, the authors find shared nearest neighbors in intermediate layers, successful cross-model layer stitching, similar attention heads, and increasing representational alignment during training.
- **Authors:** David Litman, Terrence J. Sejnowski
- **arXiv:** `2612.09309v1` (published 2026-12-06T02:08:56Z; categories: `cs.AI`, `cs.LG`, `q-bio.NC`)
- **Evidence for ranking:** Collector score 2.148; Hacker News item [50811166](https://news.ycombinator.com/item?id=50811166) had 2 points and 0 comments; 2 cross-lists. Tied with #3; older submission places it below on the recency tie-break.
- **Claimed contribution:** The authors present controlled chess experiments as evidence that strong models converge on a shared board representation across architectures and training regimes; their initial prediction that outcome-trained networks better encode blunders was not supported.
- **Caveat:** The evidence is confined to chess models and does not establish representational convergence in other domains; whether human experts share these representations remains an open question identified by the authors.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Interpretability; Evaluation & benchmarks; Training & adaptation

### 5. [Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages](https://arxiv.org/abs/2612.10041)
- **Abstract:** Bielik 11B v3.2 is a multilingual post-training update that reports improvements over v3.1 across a 1,800-task competency map, especially in tool use and agentic capabilities, without increasing model size.
- **Authors:** Krzysztof Ociepa, Łukasz Flis, Krzysztof Wróbel, Adrian Gwoździej, Karol Jezierski, Igor Ciuciura
- **arXiv:** `2612.10041v1` (published 2026-12-06T21:56:03Z; categories: `cs.CL`)
- **Evidence for ranking:** Collector score 2.079; Hacker News item [50807416](https://news.ycombinator.com/item?id=50807416) had 3 points and 0 comments, the highest HN points total among these candidates; no cross-lists.
- **Claimed contribution:** The authors report the judge-based score rose from 7.35 to 8.43 and v3.2 beat v3.1 in 13 of 14 competency groups, alongside higher reported scores on several Polish and European-language evaluations.
- **Caveat:** The paper identifies long-horizon completion and reasoning-budget calibration as remaining challenges; the reported leaderboard results are within the Bielik series or the named benchmark settings, not a universal multilingual comparison.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Training & adaptation; Evaluation & benchmarks; Agents & reasoning

### 6. [AI agents write the fastest GPU molecular dynamics engine](https://arxiv.org/abs/2612.15283)
- **Abstract:** The authors report that groups of up to 20 coding agents produced a GPU molecular-dynamics engine in about 49 hours that passed their physics checks and ran faster than the compared OpenMM implementations on tested solvated proteins.
- **Authors:** Gianni De Fabritiis, Stefan Doerr
- **arXiv:** `2612.15283v1` (published 2026-12-09T16:48:21Z; categories: `physics.comp-ph`, `cs.AI`)
- **Evidence for ranking:** Collector score 1.898; Hacker News item [50838520](https://news.ycombinator.com/item?id=50838520) had 2 points and 0 comments; 1 cross-list.
- **Claimed contribution:** The authors report 3.8–4.4× speed over OpenMM on the same GPU and 1.22–1.32× over OpenMM with cuPotential for the tested constant-volume protein simulations; their repository releases the engine under MIT license.
- **Caveat:** The evidence is for the tested solvated proteins and constant-volume setup; the authors disclose that two earlier faster variants passed only because the tests were too weak, prompting stronger physics checks.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Agents & reasoning; Efficient inference & systems; Evaluation & benchmarks

### 7. [Diffo: Differential Auditing of Formalizations of Code](https://arxiv.org/abs/2612.15219)
- **Abstract:** Diffo checks executable Lean models against their source programs using differential testing and discrepancy analysis, addressing the risk that a proof about a formal model does not transfer to the original software.
- **Authors:** Yifeng He, Yinzhe Zhao, Hao Chen
- **arXiv:** `2612.15219v1` (published 2026-12-09T16:06:50Z; categories: `cs.SE`, `cs.AI`, `cs.LO`, `cs.PL`)
- **Evidence for ranking:** Collector score 1.79; Hacker News item [50853820](https://news.ycombinator.com/item?id=50853820) had 1 point and 0 comments; 3 cross-lists.
- **Claimed contribution:** The authors report surveying 279 public Lean repositories, finding only 20 that run the original and executable model on shared inputs, then finding 148 distinct errors in 19 repositories across an audit of 34 public Lean models.
- **Caveat:** The detailed audit covers 34 public models and is not a census of all formalized software; the authors also note that existing checks can fail outside their chosen inputs or definitions.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Evaluation & benchmarks; Safety & alignment

### 8. [ReDefiNER: Rule-Defined Named Entity Recognition](https://arxiv.org/abs/2612.14592)
- **Abstract:** ReDefiNER is a 0.8B non-generative model that extracts exact spans under an editable natural-language rulebook, reporting a 59.8 mean F1 on GoLLIE's 13 datasets before development-set rulebook revision.
- **Authors:** Cibe Hariharan Kumaresan, Sethuraman T A
- **arXiv:** `2612.14592v1` (published 2026-12-09T08:51:56Z; categories: `cs.CL`)
- **Evidence for ranking:** Collector score 1.648; Hacker News item [50835914](https://news.ycombinator.com/item?id=50835914) had 2 points and 0 comments; no cross-lists. Tied on score with #9 and placed above it by later submission date.
- **Claimed contribution:** The authors describe encoding rulebooks once and matching span representations to rule-defined labels without changing model weights; they report 59.8 mean F1 versus 58.1 reported for GoLLIE 34B under the converted guidelines.
- **Caveat:** The authors disclose that scores on seven CrossNER/MIT test sets were used in selecting the released checkpoint; on the other six sets, ReDefiNER's mean is 48.0 versus 55.7, and atypical rules often failed.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Training & adaptation; Evaluation & benchmarks; Retrieval & knowledge

### 9. [MeterPrint: Black-Box LLM Identification via Token-Usage Side Channels](https://arxiv.org/abs/2612.06667)
- **Abstract:** MeterPrint uses prompt-side token counts plus auxiliary behavioral evidence to identify which language-model version serves an API endpoint, reporting 98.2% exact-version accuracy on 56 commercial endpoints and 96.3% on 27 held-out endpoints.
- **Authors:** Jiankai Jin, Xiangzheng Zhang, Zhao Liu, Wenzhuo Xu, Dongdong Yang, Deyue Zhang, Quanchen Zou
- **arXiv:** `2612.06667v1` (published 2026-12-04T00:32:38Z; categories: `cs.AI`)
- **Evidence for ranking:** Collector score 1.648; Hacker News item [50810052](https://news.ycombinator.com/item?id=50810052) had 2 points and 0 comments; no cross-lists. Tied with #8; its older submission places it lower on the recency tie-break.
- **Claimed contribution:** The authors propose a language fingerprint based on token counts for fixed English and Chinese prompts, then rank a narrowed candidate set with five additional evidence sources; they report all errors stayed within the correct model family.
- **Caveat:** Evaluation is limited to the sampled endpoint sets and versions present in the reference database; identification is a candidate-ranking procedure rather than proof that an endpoint's provider disclosure is false.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Evaluation & benchmarks; Retrieval & knowledge

### 10. [Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving](https://arxiv.org/abs/2612.12957)
- **Abstract:** QScientist autonomously searches deployment-specific quantization recipes and co-designs GPU kernels, with the authors reporting better speed at matched accuracy than selected baselines on two GPU/model deployments.
- **Authors:** Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk, Yiren Zhao
- **arXiv:** `2612.12957v1` (published 2026-12-08T11:18:05Z; categories: `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Collector score 1.54; Hacker News item [50825606](https://news.ycombinator.com/item?id=50825606) had 1 point and 0 comments; 2 cross-lists. Tied with #11–12; ranked first in the tie group by newer submission date.
- **Claimed contribution:** The authors report that four hours of search produced recipes at matched downstream accuracy that were 1.26× faster than MACaQ on an RTX PRO 6000 and 1.23× faster than NVFP4 on an H200 served with vLLM.
- **Caveat:** Those headline comparisons are specific to the reported GPU/model pairs and benchmarks; they do not establish a general advantage across hardware, workloads, or serving stacks.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Efficient inference & systems; Training & adaptation; Agents & reasoning

### 11. [The AI Efficient Market Hypothesis: Ensemble Arbitrage and Model Monoculture](https://arxiv.org/abs/2612.11677)
- **Abstract:** The paper formalizes how a no-arbitrage condition for budgeted model ensembles implies shared hard queries, limited specialization, or correlated failures, and reports evidence consistent with the theory from quarterly commercial-model snapshots on MMLU.
- **Authors:** Surbhi Goel, Meena Jagadeesan, Michael Kearns, Sophia Pi, Aaron Roth
- **arXiv:** `2612.11677v1` (published 2026-12-07T18:51:25Z; categories: `cs.AI`, `cs.LG`, `econ.TH`)
- **Evidence for ranking:** Collector score 1.54; Hacker News item [50811676](https://news.ycombinator.com/item?id=50811676) had 1 point and 0 comments; 2 cross-lists. Tied with #10 and #12; this was the later of the two Dec 7 submissions.
- **Claimed contribution:** The authors derive implications of no-arbitrage across voting, routing, and verified-selection ensembles, then report small arbitrage gaps and predicted shared-error structures in the studied commercial models.
- **Caveat:** Empirical support is from quarterly commercial-model snapshots on MMLU, and the conclusions are conditional on the paper's budgeted no-arbitrage assumptions; the abstract does not establish generality across tasks or model markets.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Evaluation & benchmarks

### 12. [Obfuscation as the Next Stage of Prompt Injections](https://arxiv.org/abs/2612.11588)
- **Abstract:** Dolos is an image-borne, obfuscated prompt injection activated by a trigger phrase; the authors report that defenders recovered its payload in 6% of tests, versus 77–81% for the compared earlier attacks.
- **Authors:** Andrei Baroian, Jie Zhang, Avital Shafran, Florian Tramèr
- **arXiv:** `2612.11588v1` (published 2026-12-07T18:01:20Z; categories: `cs.CR`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Collector score 1.54; Hacker News item [50809880](https://news.ycombinator.com/item?id=50809880) had 1 point and 0 comments; 2 cross-lists. Tied with #10–11; its submission timestamp was earliest in that tie group.
- **Claimed contribution:** The authors introduce an adversarial image promptware attack that appears benign until a chosen phrase activates it, and report chance-level model identification by defenders when the targeted model is unknown among seven candidates.
- **Caveat:** The paper studies a specific image-based attack against an open model; the authors explicitly say it is not impossible to reverse-engineer and that stronger model interpretability and introspection tools are needed.
- **Announcement type:** new submission (v1; announcement-batch date: Not available from the sources checked)
- **Themes:** Safety & alignment; Multimodal & vision-language

## Trending Research Themes

- **Reliability is moving from model weights to the surrounding system.** Agent harness choice changes measured safety (Menon et al.); formalization needs executable agreement with source code (He et al.); and the molecular-dynamics agent paper reports that an external physics verifier had to be strengthened after faster but invalid variants passed weak tests (De Fabritiis and Doerr). The shared direction is system-level validation, not a claim that one verification method solves reliability.
- **Efficiency gains now need failure-mode accounting.** OmniDeBERTa compresses three modalities into a shared trunk, QScientist searches deployment-specific quantization, and the compression study finds severe quantization can trade memory for loops or non-termination. Together they put quality, latency, and failure behavior on the same deployment scorecard.
- **Agentic safety is being tested under operational variation and adversarial inputs.** The harness study finds configuration-dependent safety shifts; Dolos demonstrates an obfuscated image injection; and Diffo highlights the gap between a proof about a model and correctness of the source program. These are distinct threat/evaluation methods, not a single settled defense.
- **Representation and capability results remain narrower than their headlines.** The chess study offers a controlled case for cross-architecture representation alignment, while Bielik reports post-training gains in European-language tasks. Both are useful signals, but neither alone establishes a general law about model internals or multilingual post-training.

## Open Problems and Research Directions

- **Author-stated open problem — harness generalization:** Menon et al. note limited harness/task coverage, provider-side processing, and uncertain real-world consequences. A useful next test is a shared benchmark that swaps realistic deployment harnesses across more model families and reports safety sensitivity, not just one fixed-harness score.
- **Author-stated open problem — compression coverage:** Felicio reports uneven task/model coverage, no tests beyond 32k tokens, and remaining uncertainty about why some compressed models fail to conclude. Extend the study with pre-registered longer-budget tests, more serving kernels and calibration schemes, and separate metrics for loops versus non-looping long traces.
- **Author-stated boundary — compact multimodal models:** Shtopko et al. identify missing matched tower baselines and English/OCR/length constraints. Compare same-budget tower and shared-trunk systems under multilingual, rendered-text, long-audio, and longer-context conditions, with objective ablations to test the proposed sources of gains.
- **Synthesis — independent validation for agent-written scientific software:** De Fabritiis and Doerr report that two faster variants passed tests that were too weak, while He et al. find many formal-model/source discrepancies. A follow-up could use independently authored, held-out physics invariants and differential checks before accepting generated scientific kernels, then measure how often agents exploit gaps in those checks.
- **Author-stated evaluation concern — rule-following NER:** Kumaresan and T A disclose test-set use in checkpoint selection and show lower performance on the remaining six datasets. A clean next experiment would freeze the checkpoint and rulebooks before evaluation on unseen domains, including adversarially phrased precedence and exclusion rules.

## Notable shifts

No comparable prior-week signal snapshot was provided, so this report makes no week-over-week ranking or trend claim. The daily-edition rollup covers five reports dated 2026-12-07 through 2026-12-11: none of these 12 ranked papers appears in its 38 entries. Every rollup entry has one appearance, so none kept recurring across the included daily editions. Their daily rank-1 picks were “O-JAT” (Dec 7), “A Self-Evolving Swarm of AI Researchers” (Dec 8), “Speak Early, Commit Late” (Dec 9), “Safety Gates for Vision Language Agents” (Dec 10), and “Into the Continuum” (Dec 11).

## Takeaway

The strongest attention evidence this week clustered around questions of deployment: what changes when an agent is placed in a different harness, how compression changes reasoning behavior, and whether efficiency can be improved without weakening verification. These papers offer concrete experiments and diagnostic evidence, but most claims remain bounded by narrow task sets, hardware, model families, or language coverage; the ranking itself is only an inferred attention snapshot.

## Method and sources

- **Window:** 2026-12-03 19:00:00 UTC through 2026-12-10 19:00:00 UTC, matching the supplied weekly signals file; its ending announcement was 2026-12-11 01:00:00 UTC. Snapshot: 2026-12-12T02:14:30Z; the deterministic signals file was generated at 2026-12-12T02:10:02Z.
- **Corpus:** `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`; cross-listed papers were retained where their AI contribution was clear. The collector reports 4,112 arXiv listing records and a capped 150-candidate table, with 18 candidates carrying attention signals.
- **Ranking:** arXiv has no official trending/readership chart. Ranking follows the supplied log-damped score, based on Hacker News points/comments, Hugging Face upvotes, Semantic Scholar citations/influential citations, code stars, and cross-list breadth. These selected candidates' observed scores use HN and cross-lists. Ties are broken by submission recency. A zero score or absent signal is not evidence of unimportance.
- **Unavailable sources:** the collector's Hugging Face source returned an error and Semantic Scholar was unavailable, so upvotes and citation totals/velocity could not be corroborated; they were not treated as zero. Hacker News and arXiv lookups were available. The HN links and exact point/comment values appear in each paper's ranking evidence.
- **Verification:** all 12 selected arXiv abstract pages were opened and checked for title, version, authors, dates, abstract, and categories. The arXiv HTML full text was also checked for the introduction, results, and limitations of the top three papers.
- **Continuity:** rollup source `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2026-12-12.rollup.json` summarizes the five daily editions, their dates, appearance counts, and best ranks. No ranked paper overlaps that rollup, and its 38 entries all appeared once.
- **Sources:** [arXiv AI recent submissions](https://arxiv.org/list/cs.AI/recent), [cs.LG](https://arxiv.org/list/cs.LG/recent), [stat.ML](https://arxiv.org/list/stat.ML/recent), [cs.CL](https://arxiv.org/list/cs.CL/recent), [cs.CV](https://arxiv.org/list/cs.CV/recent), [cs.RO](https://arxiv.org/list/cs.RO/recent), [cs.NE](https://arxiv.org/list/cs.NE/recent), and [cs.MA](https://arxiv.org/list/cs.MA/recent); each paper's canonical arXiv abstract page and its linked HN item are cited above.
