# arXiv Biology & Biomedicine — 26 November 2026 announcement batch

## Headline

Six notable papers from the latest batch visible on arXiv's category listings (Thursday, 26 November 2026) span RNA inverse design, DNA–protein binding, molecular generation, transcriptomic deconvolution, and drug-target forecasting. The shared thread is computational methods making biological constraints or evaluation leakage explicit. Spoken agenda: molecular binding first, then RNA/molecule design and translational-prediction caveats. This uses a prior announcement batch because the 30 November signal file returned no arXiv candidates and the official recent listings showed no newer dated batch. arXiv has no official trending chart; the ranking is inferred from sparse signals and relevance, and arXiv is incomplete biomedical coverage—not a substitute for bioRxiv, medRxiv, or the wider literature.

## Notable recent papers (ranked by relevance)

Attention evidence was absent for the selected candidates. The order below is by fit to the requested biology/biomedicine scope, not popularity. The prior batch's reported scores reflect cross-listing only; they are not readership or attention measures.

### 1. [Exclusion and internal structure in the association/dissociation kinetics of DNA-binding proteins in the fast diffusion limit](https://arxiv.org/abs/2611.33740)
- **Abstract:** The authors develop a coarse-grained stochastic model for multi-state DNA-binding proteins with steric exclusion and fit it to previously measured Replication Protein A (RPA) binding dynamics on single-stranded DNA.
- **Authors:** Xiangting Li, Tom Chou
- **arXiv:** `2611.33740v1` (published 2026-11-25T04:01:12Z; categories: `q-bio.BM`, `cond-mat.soft`, `cond-mat.stat-mech`, `q-bio.QM`)
- **Evidence for ranking:** Prior-batch signal score 0.75; 3 cross-lists, the only score component. No HF-upvote, HN-point/comment, or citation signal was recorded.
- **Claimed contribution:** The authors report an effective Markov model and mean-field approximation incorporating protein footprint and conformational switching; multisegment states capture facilitated exchange in the fitted RPA–ssDNA system.
- **Caveat:** The work is theoretical and fits earlier RPA measurements rather than reporting a new biochemical experiment; the fast-diffusion assumption and transfer to other proteins need system-specific validation.
- **Announcement type:** new submission, 2026-11-26 announcement batch
- **Themes:** Biochemistry & proteins; DNA & genomics; Quantitative methods

### 2. [KnitNet: Learning to Search at Inference Time for Exact RNA Inverse Design](https://arxiv.org/abs/2611.33812)
- **Abstract:** KnitNet uses folding-verifier feedback to iteratively edit candidate nucleotide sequences toward exact computational matches to target RNA structures.
- **Authors:** Antonia Panescu, Xin Wang, Haoran Xu, Qingyu Chen, Carlos Oliver, Rex Ying
- **arXiv:** `2611.33812v1` (published 2026-11-25T05:42:56Z; categories: `q-bio.BM`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Prior-batch signal score 0.50; 2 cross-lists, the only score component. No HF-upvote, HN-point/comment, or citation signal was recorded.
- **Claimed contribution:** Across five secondary-structure benchmarks, the authors report an average 21-percentage-point increase in exact solve rate over continued sampling with 70% less time-to-solve; they also report computational results for pseudoknots and 3D self-consistency.
- **Caveat:** Exact matches are defined by computational folding verifiers; the study does not establish that designed sequences adopt the target structure or function in laboratory assays.
- **Announcement type:** new submission, 2026-11-26 announcement batch
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis; Quantitative methods

### 3. [From the Deterministic Hook Effect to Stochastic Reliability in Ternary Complex Formation](https://arxiv.org/abs/2611.33753)
- **Abstract:** Deterministic equations and stochastic simulations model how mediator dose, reaction volume, and copy-number thresholds affect reliable formation of ternary complexes.
- **Authors:** Deepak K. Agrawal
- **arXiv:** `2611.33753v1` (published 2026-11-25T04:12:08Z; categories: `math.DS`, `q-bio.BM`, `q-bio.MN`)
- **Evidence for ranking:** Prior-batch signal score 0.50; 2 cross-lists, the only score component. No HF-upvote, HN-point/comment, or citation signal was recorded.
- **Claimed contribution:** In a minimal reversible binding network, the author reports that stochastic reliability depends on compartment volume and copy-number threshold, and that faster ternary-complex completion or slower breakup improves modeled reliability.
- **Caveat:** This is a minimal mathematical/simulation study, not an experimental measurement or a prediction for a specific drug, assay, or pathway.
- **Announcement type:** new submission, 2026-11-26 announcement batch
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

### 4. [MolGPAO: Molecular Generative Pre-trained Autoregressive Octree with Speculative Decoding and Sub-Millisecond Seam Healing for 3D Molecules](https://arxiv.org/abs/2611.33985)
- **Abstract:** MolGPAO combines autoregressive 3D octree generation with geometric refinement to generate drug-like molecular structures, evaluated on molecular and quantum-chemistry benchmarks.
- **Authors:** Shangqian Chen, Guojiang Zhao, Zheng Cheng, Jiankun Wang, Hongshuai Wang, Zhifeng Gao
- **arXiv:** `2611.33985v1` (published 2026-11-25T08:41:30Z; categories: `cs.LG`, `cs.AI`, `q-bio.BM`)
- **Evidence for ranking:** Prior-batch signal score 0.50; 2 cross-lists, the only score component. No HF-upvote, HN-point/comment, or citation signal was recorded.
- **Claimed contribution:** The authors report improved valid-connected molecule yield and computational speed on GEOM-Drugs, comparisons on QM9, and DFT-based evaluation on OE62.
- **Caveat:** These are benchmark and simulation results; they do not demonstrate that generated molecules can be synthesized, are biologically active, or have therapeutic value.
- **Announcement type:** new submission, 2026-11-26 announcement batch
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine; Quantitative methods

### 5. [Cell-Type-Specific Expression Is Hard to Predict from Bulk, but It Is Still Useful](https://arxiv.org/abs/2611.34166)
- **Abstract:** The authors derive limits on estimating cell-type-specific expression from bulk RNA and test the prognostic value of deconvolved features in non-small-cell lung cancer survival modeling.
- **Authors:** Gadi Naveh, Amit Miller, Gal Keinan
- **arXiv:** `2611.34166v1` (published 2026-11-25T10:57:38Z; categories: `cs.LG`, `q-bio.QM`, `stat.ML`)
- **Evidence for ranking:** Prior-batch signal score 0.50; 2 cross-lists, the only score component. No HF-upvote, HN-point/comment, or citation signal was recorded. The arXiv record also notes a workshop acceptance; that is publication-status context, not an attention metric.
- **Claimed contribution:** The authors derive closed-form accuracy bounds and analyze 106 curated cell-type/gene pairs; their retrospective survival model using deconvolved features performs comparably to a sparse model on bulk genes while attributing signals to cell types.
- **Caveat:** The survival analysis is not prospective clinical validation, and the 106 targets were found post hoc to have higher learnability scores.
- **Announcement type:** new submission, 2026-11-26 announcement batch
- **Themes:** RNA & transcriptomics; Omics & single-cell methods; Biomedical & translational medicine

### 6. [Did the Model Forecast It, or Already Know It? Evaluating Large Language Models for Novel Drug-Target Prioritisation with a Temporal Knowledge-Graph Oracle](https://arxiv.org/abs/2611.34247)
- **Abstract:** A temporal knowledge-graph benchmark tests whether six open language models forecast target–disease pairs entering first clinical trials or exploit evidence recorded after the decision date.
- **Authors:** Pui Chung Siu, Yuan Liang, Claudia Cabrera, Mani Mudaliar, Arkaitz Zubiaga
- **arXiv:** `2611.34247v1` (published 2026-11-25T12:10:57Z; categories: `cs.AI`, `q-bio.QM`)
- **Evidence for ranking:** Prior-batch signal score 0.25; 1 cross-list, the only score component. No HF-upvote, HN-point/comment, or citation signal was recorded. The arXiv record notes a workshop acceptance; this is not an attention metric.
- **Claimed contribution:** In the authors' retrospective, time-stamped evaluation, unaided models rank roughly like trial-history baselines, while newer graph retrieval often leaks the target–trial answer through post-decision evidence.
- **Caveat:** The result is specific to this historical benchmark and does not demonstrate prospective target discovery or clinical success.
- **Announcement type:** new submission, 2026-11-26 announcement batch
- **Themes:** Biomedical & translational medicine; Bioinformatics & sequence analysis; Quantitative methods

## Trending Research Themes

- **Models of molecular binding under constraints:** Li and Chou incorporate DNA occupancy, footprint size, and protein conformational switching; Agrawal examines stochastic reliability in ternary binding. Both are mathematical/computational analyses, not new experimental discoveries.
- **Inference-time search and generated structures:** KnitNet uses folding feedback to search RNA sequence space, while MolGPAO uses octree generation and refinement for 3D molecules. These are separate benchmarked computational contributions; they do not establish experimentally validated function.
- **Biological prediction needs careful evaluation:** Naveh et al. examine which cell-type-specific RNA features are recoverable from bulk data, while Siu et al. show how post-decision evidence can inflate apparent drug-target forecasting. Both motivate time-aware, external validation; neither supplies prospective clinical evidence.

## Open Problems and Research Directions

These are synthesis proposals grounded in the selected papers, not claims that the authors proposed or validated the follow-up work.

- **Test binding models experimentally:** Li and Chou fit earlier RPA–ssDNA data, while Agrawal's reaction network is a model. Biochemical time-course measurements across protein footprints, binding concentrations, and reaction volumes could test whether the predicted exchange and reliability regimes generalize beyond fitted or idealized settings.
- **Separate computational design from molecular function:** For KnitNet, synthesize a preregistered subset of designed sequences and test structure with an orthogonal probing method, then assess function against matched controls—especially for pseudoknotted targets. For MolGPAO, compare generated structures with prospective synthesis and assay outcomes, not only benchmark metrics.
- **Evaluate predictors using strictly time-stamped external data:** Independent cohorts and frozen cut-off dates could test whether cell-type deconvolution features and drug-target rankings generalize without post-hoc target selection or post-decision graph leakage.

## Takeaway

The batch's most directly biological work models DNA/protein and ternary-complex interactions; adjacent computational studies address RNA design, cell-type expression, and target prioritization. The signals support relevance and cross-list breadth only—not a claim that these are the most-read or most popular papers.

## Method and sources

- **Window:** Daily request dated 2026-11-30. Its signal file records a nominal announcement window of 2026-11-26T19:00:00Z–2026-11-27T19:00:00Z, but contains 0 candidates. The latest dated batch visible on the official category recent pages was Thursday, 2026-11-26; this report therefore uses that prior batch, whose recorded window is 2026-11-24T19:00:00Z–2026-11-25T19:00:00Z and announcement time 2026-11-26T01:00:00Z. Snapshot: 2026-11-30T03:07:14Z.
- **Signal evidence:** The 2026-11-30 signal file has pool_size 0 and with_attention 0; its arXiv, Hugging Face, Hacker News, arXiv-lookup, and Semantic Scholar source statuses are `ok`, with counts 0, 82, 24, 106, and 0 respectively. I also used the prior batch's pre-collected file, which has 15 candidates and with_attention 0. Its selected scores (0.25–0.75) are cross-list-only. Hugging Face/Hacker News returned collection results but no linked attention values for these candidates. Semantic Scholar was unavailable in the prior signal run (HTTP 429); a direct follow-up request also returned HTTP 429. No citation counts are inferred from this failure. A zero score means no recorded external attention, not that a paper is unimportant.
- **Candidate pool and ranking:** Started with the 15 candidates from `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-11-26.signals.json`; selected six relevant papers after verifying their primary arXiv abstract pages. Because no independent attention was recorded, the list is titled “Notable recent papers” and ranked by relevance to molecular biology, RNA/genomics, and biomedicine—not popularity. The deterministic score is disclosed per paper and is not treated as a trend score.
- **Categories:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`. The broad arXiv API query returned 200 results through 2026-11-11, beyond the selected window; the `cs.BI` recent-list endpoint returned HTTP 400, so the API query was used for that category. Official abstract pages were fetched for all six papers. PDF full-text extraction was not practical in this environment (no `pdftotext` or installed PDF text library), so claims are kept within the verified abstracts. arXiv biomedical coverage is incomplete; clinical and experimental preprints commonly appear on bioRxiv or medRxiv and are outside this report.
- **Primary sources:** [2611.33740](https://arxiv.org/abs/2611.33740), [2611.33812](https://arxiv.org/abs/2611.33812), [2611.33753](https://arxiv.org/abs/2611.33753), [2611.33985](https://arxiv.org/abs/2611.33985), [2611.34166](https://arxiv.org/abs/2611.34166), and [2611.34247](https://arxiv.org/abs/2611.34247). The signals are from the two dated local JSON files named above.
