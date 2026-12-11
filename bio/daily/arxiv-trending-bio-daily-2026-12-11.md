# Biology and biomedicine on arXiv — 2026-12-11 announcement batch

**Notable recent papers: 7 selected from 10 eligible candidates.** The batch spans protein-variant prediction, genomic regulatory models, cell-development forecasting, and mathematical models of biological dynamics. This report moves from sequence and protein prediction to cell-level modeling and experimental measurement design. No candidate had a matched Hugging Face or Hacker News attention signal, so the papers below are ordered by biological relevance, not measured popularity. arXiv has no official trending chart, and this is an inferred ranking from an incomplete biomedical corpus; much experimental and clinical work appears on bioRxiv, medRxiv, or elsewhere.

## Notable recent papers

### 1. [Diagnosing and Correcting Structural Deficiencies in Protein Language Model-Based Mutation Stability Predictions](https://arxiv.org/abs/2612.16089)
- **Abstract:** The authors analyze where ESM-2 mutation-stability predictions fail and test a lightweight correction model that adds five structural features to its raw score.
- **Authors:** Krish Gopalan; Sanjay Balaji
- **arXiv:** `2612.16089v1` (published 2026-12-10 04:22:27 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Candidate-pool score 0.00 (cross-lists 0; no matched HF/HN attention); selected for direct protein-biochemistry relevance. The zero score is not evidence of low importance.
- **Claimed contribution:** The preprint reports larger ESM-2 errors for charge-changing mutations and says a correction using five structural features closes much of the gap to a structure-aware model. It reports evaluation on an independent set of 598 clinical variants; this is computational validation, not a clinical-utility study.
- **Caveat:** The authors note limited clinical-gene/structure coverage, a mismatch between short training domains and some large clinical proteins, and uneven gains across metrics. Variant classification performance does not establish clinical validity.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine

### 2. [Task Adaptation Preferentially Improves Shared Regulatory-Effect Prediction in Genomic Language Models](https://arxiv.org/abs/2612.15732)
- **Abstract:** The authors compare adapted and frozen genomic language models on enhancer activity and measured sequence-perturbation effects, including effects shared across cell contexts and context-specific effects.
- **Authors:** Nirjhor Datta; Adnan Arefeen; Swakkhar Shatabda; M Sohel Rahman
- **arXiv:** `2612.15732v1` (published 2026-12-09 19:49:23 UTC; categories: `q-bio.GN`)
- **Evidence for ranking:** Candidate-pool score 0.00 (cross-lists 0; no matched HF/HN attention); strong direct fit to genomics and regulatory sequence analysis. Zero means no external attention was found, not that the paper is unimportant.
- **Claimed contribution:** In matched DeepSTARR experiments, the preprint reports improved enhancer-activity correlations after adapting DNABERT-2 and NT-100M; across its tested settings, gains were larger for regulatory effects shared between HepG2 and K562 than for their differences. The paper evaluates predictions against measured perturbation assays; it does not establish causal regulatory mechanisms.
- **Caveat:** The authors caution that the controlled assays cover a limited set of models, enhancer systems, and cell contexts; the main matched DeepSTARR adaptation comparison uses one training seed, and assay noise and endpoint reliability limit interpretation of shared-versus-specific effects.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** DNA & genomics; Gene regulation & epigenetics; Bioinformatics & sequence analysis

### 3. [CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis](https://arxiv.org/abs/2612.15808)
- **Abstract:** CellDev-LLM feeds cell-history measurements and optional cell images through frozen Gemma 3 4B embeddings for prediction of cell fate, division timing, and future measurements.
- **Authors:** Jingfeng Pan; Manuel Schürch; Guoye Guan
- **arXiv:** `2612.15808v1` (published 2026-12-09 21:28:54 UTC; categories: `q-bio.QM`, `cs.LG`)
- **Evidence for ranking:** Candidate-pool score 0.25 (one cross-list; score component 0.25; no matched HF/HN attention); relevant quantitative developmental-biology method. The score is a corpus signal, not a measure of quality.
- **Claimed contribution:** On cell-level splits from one wild-type *C. elegans* embryo, the authors report 73.9% seven-class fate accuracy versus 73.0% for their matched conventional baseline, and 5.50 versus 5.55 time points mean absolute error for division timing; adding segmented images raised fate accuracy to 79.3% within the embedding pipeline.
- **Caveat:** All experiments use one embryo, gene-expression values are population-averaged reporter profiles mapped by lineage, and splits are by cell rather than embryo. The authors also report that conventional methods outperform the LLM-based model on multistep forecasting.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Molecular & cell biology; Omics & single-cell methods; Quantitative methods

### 4. [ADAPT: Aggregate, Defer, and Align for Reliable Phenotype Screening under Treatment and Experiment Shift](https://arxiv.org/abs/2612.16337)
- **Abstract:** ADAPT combines prediction, replicate-well aggregation, and confidence-based deferral for cell-morphology phenotype screening under treatment and experiment shifts.
- **Authors:** Junsu Lim; Kyeonghun Kim; Jieun Lee; Sewon Park; Youngung Han; Eunseob Choi; Ken Ying-Kai Liao; Hyuk-Jae Lee; Nam-Joon Kim
- **arXiv:** `2612.16337v1` (published 2026-12-10 08:27:26 UTC; categories: `cs.LG`, `cs.CV`, `q-bio.QM`)
- **Evidence for ranking:** Candidate-pool score 0.50 (two cross-lists; score component 0.50; no matched HF/HN attention); tied-highest cross-list component among selected papers, plus direct cell-phenotype relevance. This is not evidence of popularity.
- **Claimed contribution:** On RxRx2 HUVEC Cell Painting data covering 37 immune and vascular stimuli, the authors report that replicate averaging and selective deferral improve accepted-prediction performance under held-out-treatment shifts; under experiment shift, control-based alignment helps, while aggregation benefits largely disappear.
- **Caveat:** The held-out experiments show substantial domain sensitivity, and some response groups are difficult to distinguish. The reported results are benchmark-specific and do not validate phenotype screening for other cells, assays, or laboratory settings.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Molecular & cell biology; Omics & single-cell methods; Quantitative methods

### 5. [Differentiable renewal networks for learning interpretable non-Markovian dynamics](https://arxiv.org/abs/2612.16195)
- **Abstract:** Differentiable renewal networks model context-dependent waiting-time distributions to infer non-Markovian dynamics from population snapshots.
- **Authors:** Aurelien Pelissier
- **arXiv:** `2612.16195v1` (published 2026-12-10 06:15:48 UTC; categories: `cs.LG`, `physics.soc-ph`, `q-bio.QM`)
- **Evidence for ranking:** Candidate-pool score 0.50 (two cross-lists; score component 0.50; no matched HF/HN attention); the abstract reports biological applications and a held-out longitudinal check. Cross-listing is the only positive pool signal.
- **Claimed contribution:** The preprint proposes a continuous-time neural framework intended to preserve waiting-time laws and parameter sensitivities; it reports validation of inferred bacterial division-time distributions against held-out longitudinal measurements, alongside computational tests on other systems.
- **Caveat:** This is a modeling-method paper, not a direct experimental study of biological mechanism. The breadth of its reported applications does not substitute for independent validation in each system.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Quantitative methods; Molecular & cell biology; Bioinformatics & sequence analysis

### 6. [Information Matching For Optimal Experiment Design of Pre-Therapeutic Scans](https://arxiv.org/abs/2612.15706)
- **Abstract:** Information matching chooses measurements and precision targets based on whether they constrain a requested radiopharmaceutical dose prediction, rather than merely reducing parameter uncertainty.
- **Authors:** Jackson Pond; Christian N. K. Anderson; Tahir Yusufaly; Mark K. Transtrum
- **arXiv:** `2612.15706v1` (published 2026-12-09 19:21:04 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Candidate-pool score 0.00 (cross-lists 0; no matched HF/HN attention); included for direct biomedical measurement-design relevance. Zero is not a judgment of importance.
- **Claimed contribution:** Reanalyzing eleven published datasets from eight patients with a DOTATATE dosimetry model, the authors report that the existing protocol did not reach their nominal 10% uncertainty target for kidney, marrow, and tumor time-integrated activity; the model identifies tumor perfusion and, in metastatic cases, metastatic volume as important information gaps.
- **Caveat:** This is model-based reanalysis of a small existing patient dataset, not prospective protocol validation or evidence of improved treatment outcomes. The authors report that no tested schedule constrained dose to unimaged metastases.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 7. [Multi-step activation in network-level signalling models:node reduction, orientability and travelling fronts](https://arxiv.org/abs/2612.16014)
- **Abstract:** The authors analyze how representing sequentially phosphorylated signalling proteins with a two-state node changes steady states and travelling-front behavior in network-level models.
- **Authors:** Chathranee Jayathilaka; Mark B. Flegg
- **arXiv:** `2612.16014v1` (published 2026-12-10 02:42:40 UTC; categories: `q-bio.MN`, `math.DS`)
- **Evidence for ranking:** Candidate-pool score 0.25 (one cross-list; score component 0.25; no matched HF/HN attention); direct molecular-signalling relevance. The signal reflects cross-listing only.
- **Claimed contribution:** In a mathematical model with a three-form sequentially activated node and a quasi-steady-state reduction, the preprint reports that fitted two-form parameters differ from copied parameters; a Latin-hypercube analysis over 10,000 parameter sets supports the bias shift, and the model predicts altered bistability and travelling fronts.
- **Caveat:** The evidence is analytical and computational, not experimental validation of a specific signalling pathway. The authors' conclusions depend on the modeled kinetic assumptions and reduction.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Molecular & cell biology; Quantitative methods

## Trending Research Themes

- **Stress-testing predictive models rather than relying on aggregate scores:** The protein-stability study (Gopalan and Balaji) examines mutation classes and structural context; the genomic-model study (Datta et al.) separates shared from cell-context-specific regulatory effects; ADAPT (Lim et al.) tests treatment and experiment shifts. These are distinct datasets and tasks, not independent confirmation of one common biological mechanism.
- **Temporal and context-dependent biological prediction:** CellDev-LLM (Pan et al.) uses developmental-cell histories, while differentiable renewal networks (Pelissier) infer waiting-time dynamics and the multi-step signalling model (Jayathilaka and Flegg) analyzes phosphorylation-state reduction. Their evidence ranges from one-embryo prediction to mathematical modeling; it does not establish a field-wide shift.
- **Measurement design tied to biological predictions:** Information matching (Pond et al.) asks whether pre-therapeutic measurements constrain dose predictions. ADAPT likewise makes acquisition/deferral choices in a cell-screening benchmark, but those are different applications and should not be treated as cross-validation of one another.

## Open Problems and Research Directions

- **Generalization across biological contexts:** Author-stated limitations in the genomic-model paper include a narrow set of cell contexts and assays; ADAPT reports loss of aggregation benefits under experiment shift; CellDev-LLM uses one embryo. A concrete follow-up would evaluate frozen and adapted predictors across independently acquired experiments, additional cell lines or embryos, and pre-registered held-out contexts, while keeping assay-specific baselines and splits consistent.
- **Independent validation of protein and cell predictions:** The protein-model paper flags limited gene and structure coverage and uneven metric gains; CellDev-LLM notes that its image gains and single-embryo results need confirmation. Follow-up could use a held-out, experimentally measured mutation-stability set with broader protein structures and a multi-embryo developmental dataset, with assay-level and organism-level separation between training and testing.
- **When fitted models identify mechanisms versus correlations:** The genomic-model authors explicitly caution that perturbation prediction does not establish causal mechanisms; the renewal-network and signalling papers are predominantly computational. A useful next step would pair their predictions with controlled sequence perturbations or time-resolved pathway measurements, then test whether inferred context effects or kinetic reductions predict outcomes not used for fitting.
- **Unmeasured metastatic compartments in dosimetry:** Information matching reports that no tested scan schedule constrained dose to unimaged metastases. A follow-up analysis could evaluate whether additional imaging or other independently measured inputs reduce uncertainty in held-out patient datasets, with uncertainty calibration assessed before considering prospective protocol studies.

## Takeaway

The batch's clearest contribution is methodological: several papers probe when biological predictions remain reliable across mutation types, cell contexts, experiments, or measurement choices. The evidence is mostly computational or retrospective, with limited experimental checks in some studies; none supports a general claim of clinical readiness.

## Method and sources

- **Window:** daily arXiv announcement interval 2026-12-09 19:00:00 UTC to 2026-12-10 19:00:00 UTC; announced 2026-12-11 01:00:00 UTC. This is the latest batch, not a prior-day batch. Snapshot: 2026-12-11 03:08:15 UTC.
- **Candidate corpus:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`. A date-bounded arXiv API query over these categories returned 10 records, matching the 10 candidates in the supplied signals file; each selected abstract page and metadata were checked on arXiv.
- **Ranking:** the supplied signals file is primary: `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-11.signals.json`. All ten candidates had zero matched Hugging Face/Hacker News engagement signals (`with_attention: 0`); selected candidates have pool scores 0.00–0.50, arising only from cross-list breadth (weight 0.25 per cross-list). Those scores are not popularity or quality scores. Papers are therefore listed as notable recent work, ordered by relevance. The collector's Semantic Scholar source failed with HTTP 400; citation counts and influential-citation evidence were unavailable, not zero. Hugging Face and Hacker News source collection returned successfully, but no candidate-level matches contributed engagement signals.
- **Primary sources:** each linked arXiv abstract page above; full text was additionally checked for the first three papers where available. Claims and evidence are attributed to the preprints. This is neither a comprehensive biomedical literature survey nor clinical guidance; arXiv coverage of biology and medicine is incomplete.
