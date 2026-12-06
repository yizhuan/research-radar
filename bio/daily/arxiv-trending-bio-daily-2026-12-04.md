# Biology & biomedicine — arXiv announcement batch 2026-12-04

## Headline

Eight notable papers from the 2026-12-04 arXiv batch span T-cell transcription, DNA sequence design, transcriptomic interpretation, spatial omics, and medical imaging. The agenda is to separate computational prediction from experimental evidence and ask where independent validation is still missing. This is a relevance-ranked selection, not a measured popularity chart: arXiv has no official trending chart, the collected pool found no external-attention signals for any of its 14 candidates, and arXiv omits much biomedical research published on bioRxiv, medRxiv, and elsewhere.

## Notable recent papers

### 1. [Mediator kinase-module and SAGA core subunits reverse transcriptional control across human T cell states](https://arxiv.org/abs/2612.05256)
- **Abstract:** Analysis across three human CD4+ T-cell perturbation datasets reports that MED12/CCNC and SAGA-core perturbations can reverse the direction of gene regulation between resting and stimulated states.
- **Authors:** Amir Asiaee
- **arXiv:** `2612.05256v1` (published 2026-12-03T08:42:31Z; categories: `q-bio.MN`, `stat.AP`)
- **Evidence for ranking:** Signal score 0.25, entirely from one cross-list (0.25); Semantic Scholar total citations 0 and influential citations 0. Relevance is strong because the study connects transcriptional regulation to human T-cell state.
- **Claimed contribution:** The preprint reports 72 genes with consistent opposite-direction effects across resting and stimulated states, enhancer-remodeling convergence, and a distinction between MED12 loss and CDK8/19 inhibition; these are analyses of perturbation datasets, not clinical outcomes.
- **Caveat:** Conclusions depend on the source perturbation studies and activation conditions; the authors emphasize that coactivator loss should not be treated as equivalent to kinase blockade.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** Gene regulation & epigenetics; Molecular & cell biology

### 2. [GPA: Generative Population Annealing for Test-Time Sequence Design with Pretrained Generative Models](https://arxiv.org/abs/2612.04555)
- **Abstract:** GPA uses annealed population sampling around frozen sequence generators and reward models to search for regulatory DNA sequences with different predicted activity–fidelity trade-offs.
- **Authors:** Anirban Sarkar, Alejandra Duran, Peter K Koo
- **arXiv:** `2612.04555v1` (published 2026-12-02T19:34:56Z; categories: `q-bio.GN`, `cs.AI`)
- **Evidence for ranking:** Signal score 0.25, entirely from one cross-list; Semantic Scholar total citations 0 and influential citations 0. The arXiv comment says accepted to NeurIPS 2026 (a venue-status signal, not a readership measure).
- **Claimed contribution:** On enhancer and promoter benchmarks, the authors report competitive in-silico sequence design using thousands-sequence pools, with predicted activity traded against sequence fidelity and diversity.
- **Caveat:** All validation is computational. The paper notes that several comparisons use different pretrained generators, and the practical mutation steps are not shown to preserve the theoretical target distribution exactly; no experimental activity is established.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Quantitative methods

### 3. [YMiRNet: Multimodal Transfer Learning for Data-Scarce miRNA-Protein Interaction Prediction](https://arxiv.org/abs/2612.04736)
- **Abstract:** YMiRNet combines miRNA sequence, protein evolutionary profiles, and protein contact maps to score candidate miRNA–protein interactions after pretraining on a larger RNA-binding dataset.
- **Authors:** Sasan Azizian, Elham Rastegari, Juan Cui
- **arXiv:** `2612.04736v1` (published 2026-12-02T23:13:47Z; categories: `q-bio.QM`)
- **Evidence for ranking:** Signal score 0 (no external attention found), cross-lists 0, Semantic Scholar citations 0 and influential citations 0. The arXiv comment reports acceptance at IEEE BIBM 2026; ranked for direct RNA/protein relevance, not measured popularity.
- **Claimed contribution:** On the inherited target test set of 3,605 labeled examples, the authors report accuracy 0.862, F1 0.868, and ROC-AUC 0.879; ablations show small point-estimate gains from source pretraining and multimodal features.
- **Caveat:** This is held-out-example classification, not prospective interaction discovery. The paper notes that cold-protein/cold-miRNA and independent external evaluations are absent; these scores do not establish physical binding.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** RNA & transcriptomics; Biochemistry & proteins; Bioinformatics & sequence analysis

### 4. [Resolving cell states in spatial transcriptomics with SCATTER](https://arxiv.org/abs/2611.34798)
- **Abstract:** SCATTER estimates cell-type proportions and cell-type-specific expression profiles at spatial-transcriptomics spots by combining local counts, spatial neighbors, and annotated single-cell reference data.
- **Authors:** Lei Huang, Yun Gong, Weiqiang Lin, Lindong Jiang, Hui Shen, Chaoyang Zhang, Hong-Wen Deng
- **arXiv:** `2611.34798v2` (first submitted 2026-11-25T17:50:26Z; revised 2026-12-02T21:29:05Z; categories: `q-bio.QM`)
- **Evidence for ranking:** This revision was not among the 14 scored signal candidates, so no per-paper score or citation value is available. The v2 timestamp falls inside the window; the paper is included for its direct relevance to spatial transcriptomics and its reported comparisons across six pseudo-spot benchmarks.
- **Claimed contribution:** The revised preprint reports higher within-cell-type spatial correlations than comparator methods across 79.6–98.9% of eligible paired comparisons, plus analyses of Xenium, MERFISH, Visium, and Visium HD datasets.
- **Caveat:** Cell-type profiles are model estimates informed by reference data and deconvolution assumptions; benchmark comparisons and exploratory tissue analyses are not equivalent to direct measurement of every inferred cell state.
- **Announcement type:** revision, 2026-12-04 announcement batch (v2 posted 2026-12-02)
- **Themes:** Omics & single-cell methods; RNA & transcriptomics; Bioinformatics & sequence analysis

### 5. [Prediction-to-Pathway Tracing: Explainable Pan-Cancer Classification and Biological Interpretation of Transcriptomic Profiles](https://arxiv.org/abs/2612.05830)
- **Abstract:** This framework tests whether gene-level explanations of a pan-cancer RNA-seq classifier reflect model dependence rather than expression abundance alone, using enrichment, matched controls, randomization, and feature perturbation.
- **Authors:** Keniel Peart, Joanna Grundy
- **arXiv:** `2612.05830v1` (published 2026-12-03T14:43:14Z; categories: `cs.LG`, `q-bio.GN`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.50, entirely from two cross-lists; Semantic Scholar total citations 0 and influential citations 0. The relevance is supported by direct analysis of TCGA transcriptomic profiles across 33 tumour types.
- **Claimed contribution:** The authors report 93.1% test accuracy and show that attribution methods differ under expression-matched controls and gene perturbation; their abstract concludes that recovered signatures mainly reflect tissue identity rather than malignancy-specific processes.
- **Caveat:** High classification accuracy and pathway enrichment do not by themselves validate biological explanations. Marker sets show limited agreement across model configurations and random initializations.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis; Biomedical & translational medicine

### 6. [True Random Numbers as a Free By-Product of Routine DNA Sequencing](https://arxiv.org/abs/2612.06012)
- **Abstract:** The authors model sequencing observation order as a source of randomness and propose extraction methods that use read order across sequencing technologies and library types.
- **Authors:** Puru Sharma, Gary Yipeng Goh, Bin Gao, Milica Djuric-Jovicic, Djordje Jevdjic
- **arXiv:** `2612.06012v1` (published 2026-12-03T16:23:09Z; categories: `cs.IT`, `cs.CR`, `q-bio.BM`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.75, entirely from three cross-lists (the largest score in the pool); Semantic Scholar total citations 0 and influential citations 0. This score reflects cross-list breadth only, not observed readership.
- **Claimed contribution:** The preprint reports standard randomness-test results across tested sequencing technologies and a physical-model-based min-entropy bound for a specified threat model; one construction yields about 0.5 bits per read.
- **Caveat:** Statistical tests alone cannot prove unpredictability. The entropy bound depends on the physical/threat model and the run measured, so the authors say it must be remeasured for other runs.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Quantitative methods

### 7. [A conservative scheme for the Nernst-Planck-Poisson equations with discontinuous coefficients for describing terminal processes in excitable cells](https://arxiv.org/abs/2612.06250)
- **Abstract:** A conservative numerical scheme models ion concentrations and electrical potentials across cell-membrane interfaces, including persistent permeability changes.
- **Authors:** Andrey Zakharov
- **arXiv:** `2612.06250v1` (published 2026-12-03T18:42:49Z; categories: `q-bio.QM`, `physics.bio-ph`)
- **Evidence for ranking:** Signal score 0.25, entirely from one cross-list; Semantic Scholar total citations 0 and influential citations 0. Included for its explicit membrane-electrodiffusion and excitable-cell focus.
- **Claimed contribution:** The author reports a mass-conserving coupling scheme for a Nernst–Planck–Poisson model and simulations of four ionic species during short-term permeability changes.
- **Caveat:** This is a numerical model, not experimental validation of the proposed physiological or pathological dynamics. The arXiv comment notes that the paper is in Russian.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** Molecular & cell biology; Quantitative methods

### 8. [Suppression of hepatic blood signal for high-resolution multifrequency MR elastography of the liver](https://arxiv.org/abs/2612.05822)
- **Abstract:** The study tests whether DANTE blood-signal suppression reduces vessel-related artifacts in multifrequency liver MR elastography using a numerical phantom and healthy volunteers.
- **Authors:** Yanglei Wu, Hossein S. Aghamiry, Jakob Schattenfroh, Carsten Warmuth, Yikun Wang, Lynn Savic, Rolf Reiter, Jing Guo, Ingolf Sack
- **arXiv:** `2612.05822v1` (published 2026-12-03T14:39:23Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score 0, cross-lists 0, Semantic Scholar citations 0 and influential citations 0. Included for direct biomedical imaging relevance; zero score is not evidence of low scientific value.
- **Claimed contribution:** The authors report fewer vessel-affected image areas in 15 healthy volunteers and reduced simulated reconstruction artifacts; low-frequency stiffness-related measures also changed after suppression.
- **Caveat:** The in-vivo cohort is small and healthy, and the study does not establish diagnostic performance or clinical benefit in liver disease.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

## Trending Research Themes

- **Context-aware molecular regulation:** The T-cell study reports state-dependent reversals in perturbation effects, while SCATTER estimates cell-specific expression from spatially mixed transcript counts. Both emphasize that biological signals depend on cellular context, but their evidence types differ: perturbation-data analysis versus computational deconvolution.
- **Sequence and transcriptome models need controls beyond headline metrics:** GPA benchmarks predicted regulatory-DNA design; YMiRNet predicts labeled miRNA–protein pairs; Prediction-to-Pathway Tracing tests attribution against expression-matched and randomized controls. None alone establishes experimental sequence function, direct binding, or causal cancer biology.
- **Measurement and model assumptions matter in biomedical methods:** The DNA-randomness paper models physical sources of bias, the excitable-cell paper focuses on conservation at membrane interfaces, and the liver-MRE study measures vessel-related imaging artifacts. These are separate problems, not evidence of a single field-wide shift.

## Open Problems and Research Directions

- **Move prediction toward independent biological tests.** For GPA, test selected designs with prospective reporter assays across held-out cell types and compare observed activity, specificity, and sequence fidelity with model predictions. For YMiRNet, evaluate entity-disjoint protein/miRNA splits, independent datasets, calibration, and a targeted binding-assay set. The papers' current benchmark results do not supply those validations.
- **Test context dependence across donors and perturbation protocols.** The T-cell preprint motivates a matched activation time course with independent donors, direct perturbation of the implicated coactivators, and separate CDK8/19 inhibition controls; this would help distinguish state effects from dataset- and protocol-specific effects.
- **Validate inferred spatial profiles against orthogonal measurements.** SCATTER's estimates could be checked on tissues with matched spatial assays and cell-resolved reference measurements, with evaluation stratified by cell type, platform, and lesion/tumour context.

## Takeaway

The most biologically grounded signal in this batch is not a popularity spike but a set of methods asking how state, context, and measurement alter interpretation. The supplied attention collection found no external-attention signals, so these papers are notable by relevance rather than demonstrably trending; the computational results and small healthy-volunteer imaging study should not be mistaken for clinical validation.

## Method and sources

- **Window:** daily; submissions and qualifying updates from 2026-12-02 19:00:00 UTC through 2026-12-03 19:00:00 UTC. The batch was announced 2026-12-04 01:00:00 UTC. Snapshot: 2026-12-06 03:10:04 UTC. The report uses the prior announcement batch because the current date (2026-12-06) has no daily batch in the supplied signal record.
- **Candidate categories:** `q-bio.BM OR q-bio.GN OR q-bio.MN OR q-bio.SC OR q-bio.CB OR q-bio.TO OR q-bio.QM OR cs.BI OR physics.med-ph`. The arXiv API query returned the 14 first-submission candidates in the supplied signal file and four older records updated during the window. Three update comments only report an added coauthor; SCATTER v2 was included as the in-window revision in this relevance-ranked selection. Each selected paper's metadata and abstract were checked against its arXiv abstract page.
- **Ranking:** The supplied signal file is primary: `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-04.signals.json`. Its candidate pool has `with_attention: 0`; all 14 candidates have zero Semantic Scholar citations and influential citations, and the collected source statuses are `ok` for arXiv (14), Hugging Face (230), Hacker News (32), arXiv lookup (257), and Semantic Scholar (14). The supplied score uses log1p-damped weighted signals (HF upvotes 3.0, HN points 1.5, HN comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5, cross-lists 0.25). For these candidates the reported nonzero scores are solely cross-list breadth, not demonstrated popularity. Zero scores do not imply unimportance. The four revision records were not scored in the supplied pool; this report ranks eight papers by relevance and evidence type rather than popularity.
- **Primary sources:** [T-cell study](https://arxiv.org/abs/2612.05256); [GPA](https://arxiv.org/abs/2612.04555) and [NeurIPS 2026 listing](https://neurips.cc/virtual/2026/loc/sydney/poster/151988); [YMiRNet](https://arxiv.org/abs/2612.04736); [SCATTER v2](https://arxiv.org/abs/2611.34798v2); [Prediction-to-Pathway Tracing](https://arxiv.org/abs/2612.05830); [DNA sequencing randomness](https://arxiv.org/abs/2612.06012); [Nernst–Planck–Poisson model](https://arxiv.org/abs/2612.06250); [liver MRE](https://arxiv.org/abs/2612.05822).
- **Coverage caveat:** arXiv biomedical coverage is incomplete and not representative of all clinical or experimental preprints. This is not a systematic review, clinical guideline, or treatment recommendation.
