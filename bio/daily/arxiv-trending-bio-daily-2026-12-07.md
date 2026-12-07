# arXiv Trending Bio — Daily Report — 2026-12-07

## Headline

Biology and biomedicine, announcement batch 2026-12-07: four notable recent papers. The small batch is dominated by computational methods for spatial omics and perturbation-response modeling, alongside statistical evaluation and radiation-treatment planning. Spoken agenda: tissue-to-omics prediction, joint genetic/chemical perturbation learning, noisy-baseline correction, and beam-angle optimization. arXiv has no official trending chart; this is an inferred, relevance-ranked selection from an incomplete arXiv biomedical corpus, not a readership ranking or a survey of bioRxiv, medRxiv, or the biomedical literature. No candidate in the supplied pool had recorded HF/HN engagement or citation values; zero signals do not establish lack of importance.

## Notable recent papers (relevance-ranked)

Ranked by demonstrated relevance to biology/biomedicine because measured attention was sparse; collector signal values are reported, not treated as popularity evidence.

### 1. [Uncertainty-Aware Heterogeneous Graph Learning for Spatial Transcriptomics Prediction from Histology](https://arxiv.org/abs/2612.07070)
- **Abstract:** HeteroST combines spatial and long-range morphological graphs, masked-gene regularization, and uncertainty estimates to predict spatial molecular profiles from H&E images.
- **Authors:** Bai Sun, Jingkun Yu, Haoyang Li
- **arXiv:** `2612.07070v1` (published 2026-12-04T08:33:39Z; categories: `cs.LG` (primary), `cs.AI`, `cs.CV`, `q-bio.QM`)
- **Evidence for ranking:** Supplied signal score 0.75, entirely from 3 cross-lists (0.75 component); no candidate-level HF upvotes, HN points/comments, or citation component was recorded. Relevance-first placement, not a popularity claim.
- **Claimed contribution:** The authors report best average Pearson correlation across four resolution settings, first place on 12 of 17 datasets, and transfer experiments to spatial metabolomics and proteomics; uncertainty ordering reduced retained MAE by 16.5–25.0% when the 20% most uncertain predictions were discarded (arXiv abstract and Results).
- **Caveat:** These are benchmark prediction results, not prospective clinical validation; correlation and uncertainty stratification do not establish clinical utility or calibrated confidence in new institutions and assay settings.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Omics & single-cell methods; RNA & transcriptomics; Biomedical & translational medicine

### 2. [CrispyDrug: A Causal Framework for Learning Shared Representations of Genetic and Chemical Perturbations](https://arxiv.org/abs/2612.06605)
- **Abstract:** CrispyDrug learns shared latent representations of genetic and chemical interventions from single-cell expression data and evaluates held-out perturbation prediction and cross-type retrieval.
- **Authors:** Frederic Saab, Valentyn Melnychuk, Jonas Schweisthal, Stefan Feuerriegel, Dieter Saur
- **arXiv:** `2612.06605v1` (published 2026-12-03T22:45:24Z; categories: `cs.LG` (primary), `q-bio.GN`)
- **Evidence for ranking:** Supplied signal score 0.25, entirely from 1 cross-list (0.25 component); no candidate-level HF upvotes, HN points/comments, or citation component was recorded. Ranked for direct genomics and perturbation relevance.
- **Claimed contribution:** In one fused K562 setting (1,089 genetic perturbations, 289 drugs, and 432,448 cells), the authors report improved performance for the joint prediction task and a shared representation supporting cross-perturbation retrieval; the paper describes causal interpretation under stated identification assumptions (arXiv abstract and Experiments).
- **Caveat:** The evaluation is centered on K562 data and held-out perturbations; causal interpretation depends on cross-study exchangeability, and the method does not identify gene-regulatory mechanisms or correct unmeasured cross-study confounding (authors' Outlook).
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** RNA & transcriptomics; Omics & single-cell methods; Bioinformatics & sequence analysis

### 3. [Correcting Split-Sample Skill Scores for a Noisy Baseline](https://arxiv.org/abs/2612.06889)
- **Abstract:** This paper corrects split-sample prediction skill scores when a noisy training-derived baseline contaminates both test halves, and studies uncertainty estimates and reporting contrasts.
- **Authors:** Jinsong Tan
- **arXiv:** `2612.06889v1` (published 2026-12-04T05:18:08Z; categories: `cs.LG` (primary), `q-bio.QM`, `stat.ME`)
- **Evidence for ranking:** Supplied signal score 0.50, entirely from 2 cross-lists (0.50 component); no candidate-level HF upvotes, HN points/comments, or citation component was recorded. Ranked for direct applications to Perturb-seq and functional MRI, not for measured popularity.
- **Claimed contribution:** The author derives a noise-corrected score and nested interval procedure, with simulations and applications to perturbation screens and natural-scenes fMRI; the paper reports that training-only shrinkage can score positively against the measured mean even when it does not outperform a noise-free reference (arXiv abstract and application/results sections).
- **Caveat:** The inference depends on assumptions about independent training splits and context structure; the author says coverage results rely on a narrow regime, some leave-one-context-out intervals under-cover, and the methods do not justify claims for a new-study target without held-out studies (Discussion: Scope and Limits).
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Quantitative methods; Omics & single-cell methods; Biomedical & translational medicine

### 4. [Beam angle optimization for intensity-modulated radiation therapy using iterative quantum annealing with a surrogate model](https://arxiv.org/abs/2612.07258)
- **Abstract:** The authors combine exact fluence-map linear programming with a learned quadratic surrogate and quantum annealing to search for beam-angle sets in IMRT.
- **Authors:** Xinru Liu, Manabu Machida
- **arXiv:** `2612.07258v1` (published 2026-12-04T10:41:49Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Supplied signal score 0.00 and 0 cross-lists; no candidate-level HF upvotes, HN points/comments, or citation component was recorded. This zero is not evidence of low scientific value; this entry is included for direct medical-physics relevance.
- **Claimed contribution:** The authors prove finite termination and global optimality if the iteration limit is sufficiently large, and report numerical experiments on liver and prostate cases from the CORT dataset using a D-Wave annealer (arXiv abstract).
- **Caveat:** Evidence is limited to numerical planning cases; the paper does not report patient outcomes or prospective clinical evaluation, and the optimality guarantee is conditional on a sufficiently large iteration limit.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Medical physics & imaging; Quantitative methods; Biomedical & translational medicine

## Trending Research Themes

- **Spatial molecular profiles from routine histology:** HeteroST combines local spatial adjacency with long-range morphology and reports evaluation across transcriptomic resolutions plus metabolomics/proteomics. This is one paper, so it signals a specific method direction rather than a field-wide shift.
- **Perturbation response modeling and reference quality:** CrispyDrug learns across genetic and chemical perturbations in single-cell RNA-seq, while Tan's score correction shows how a noisy baseline can alter interpretation of perturbation-screen predictions. These works address different stages of analysis and are not independent validations of one another.
- **Optimization for biomedical workflows:** The IMRT paper applies surrogate-assisted quantum annealing to beam-angle selection. It is a single numerical study, not evidence of clinical benefit.

## Open Problems and Research Directions

- **External validation of histology-to-omics predictions:** HeteroST reports multi-dataset benchmarks and uncertainty patterns, but not prospective clinical utility. A useful follow-up would preregister institution-held-out and assay-held-out tests, quantify calibration of uncertainty against independent spatial assays, and evaluate whether uncertainty-based abstention improves downstream analysis.
- **Testing causal transport across perturbation studies:** CrispyDrug's causal interpretation relies on cross-study exchangeability and it does not model unmeasured batch or culture differences. Replicate selected genetic and drug perturbations across independently run cell lines/labs, hold out whole studies, and test whether shared embeddings predict measured counterfactual response patterns without conflating prediction with mechanistic discovery.
- **Coverage under realistic dependence and study shift:** Tan identifies narrow theoretical regimes and limitations for new-study inference. Simulations and prespecified reanalyses could vary context heterogeneity, shared noise, and study clustering, then compare interval coverage against held-out-study targets and training-only comparators.
- **Planning robustness beyond benchmark cases:** The IMRT study uses liver/prostate CORT cases. A next computational evaluation could compare against established angle-selection optimizers over a broader, independently specified set of planning cases, reporting dose constraints, beam counts, computation time, and robustness to planning perturbations before any clinical interpretation.

## Takeaway

This announcement batch contains four relevant papers but no measurable candidate-level external attention in the supplied signals, so “hottest” cannot be substantiated as a popularity claim. The clearest biology-facing methods are histology-to-spatial-omics prediction and joint perturbation modeling; their evidence remains computational and benchmark-based, with transportability and validation still open.

## Method and sources

- **Window:** daily latest arXiv announcement batch; submission window 2026-12-03 19:00:00 UTC through 2026-12-04 19:00:00 UTC. The batch was announced 2026-12-07 at 01:00:00 UTC. Snapshot time: 2026-12-07T03:09:49Z. This uses the 2026-12-07 announcement batch, not an earlier announcement date, although its submission window closed on Dec 4.
- **Category query:** `(cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph) AND submittedDate:[202612031900 TO 202612041900]`. The arXiv API returned four records (fewer than the 200-result page size), matching the supplied candidate pool; the records were deduplicated by arXiv ID. Each selected abstract page and the API metadata were checked. The three most relevant papers were also read in arXiv HTML, including their introduction/results and available limitations or scope sections.
- **Ranking:** The supplied signal file `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-07.signals.json` is the primary attention evidence. The candidate scores were 0.75 (3 cross-lists) for HeteroST, 0.50 (2) for the split-sample paper, 0.25 (1) for CrispyDrug, and 0.00 (0) for IMRT. Their listed score components were only cross-list counts; no candidate-level HF/HN engagement or citation component was present. Because `with_attention` was 0, this is a relevance-ranked “Notable recent papers” list, not a popularity ranking. A zero score means no external attention was found in the collected candidate signals, not that a paper is unimportant.
- **Source availability:** arXiv listing, Hugging Face, Hacker News, and arXiv lookup were marked `ok` in the supplied file; candidate records contained no HF/HN engagement values. Semantic Scholar was unavailable in the collector (`HTTPError: 400 Bad Request`), so no Semantic Scholar citation or influential-citation claims are made. No independent technical discussion signal was recorded for these candidates.
- **Primary sources:** [2612.07070](https://arxiv.org/abs/2612.07070) · [2612.06605](https://arxiv.org/abs/2612.06605) · [2612.06889](https://arxiv.org/abs/2612.06889) · [2612.07258](https://arxiv.org/abs/2612.07258). Full text was read for the first three at `https://arxiv.org/html/<arXiv-id>v1`.
- **Scope caveat:** This is a point-in-time summary of the configured arXiv categories, not a representative or comprehensive index of biomedical preprints. Many experimental and clinical preprints are on bioRxiv or medRxiv. Results described above are author-reported preprint evidence; no clinical advice or practice-changing claims are implied.
