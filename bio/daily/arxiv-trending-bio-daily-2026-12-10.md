# arXiv Biology and Biomedicine — 10 December 2026 announcement

## Headline

The 10 December biology/biomedicine announcement batch contains 10 in-scope papers from 8–9 December. The corpus leans toward computational methods with concrete molecular or medical validation: protein-solvation simulation, antibody sequence generation, cell-conditioned drug-synergy prediction, and imaging or tissue-mechanics studies. Because no candidate had recorded external-attention engagement, this is a relevance-ranked list of notable recent papers, not a popularity ranking. arXiv has no official trending chart, and this inferred assessment uses a small, incomplete arXiv slice of biomedical research; it does not cover bioRxiv, medRxiv, or the biomedical literature as a whole.

## Notable recent papers

### 1. [Training on sampled conformations brings learned Poisson-Boltzmann solvation to molecular dynamics](https://arxiv.org/abs/2612.14467)
- **Abstract:** DynaPB learns a correction to generalized-Born solvation from protein structures and sampled conformations; on 14 held-out peptides and proteins it better matched Poisson–Boltzmann conformational energy differences and forces than 11 generalized-Born variants, while running a median 417 times faster than serial Poisson–Boltzmann evaluation on one CPU core.
- **Authors:** Yongxian Wu, Junhao Liu
- **arXiv:** `2612.14467v1` (published 2026-12-09 07:08:10 UTC; categories: `q-bio.BM`, `cs.LG`, `physics.chem-ph`, `physics.comp-ph`)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists (0.25 each); no external-attention component was recorded. The protein/biomolecular simulation focus makes it especially relevant to this report.
- **Claimed contribution:** The authors report improved agreement with Poisson–Boltzmann reference energy differences and forces on held-out systems, energy conservation in short simulations, and faster evaluations.
- **Caveat:** The reported tests are computational and cover 14 systems; the abstract does not establish accuracy across broader biomolecular ensembles or long simulations.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

### 2. [Conditional Walk-Jump Sampling: Predictor-Free Guidance for Antibody Design](https://arxiv.org/abs/2612.14017)
- **Abstract:** Conditional Walk-Jump Sampling steers discrete sequence generation toward antibody repertoire contexts; the authors evaluate controllability on large sequence data and report more candidates within five sequence edits of known SARS-CoV-2 binders under binding-enriched than binding-depleted V-gene-pair conditions.
- **Authors:** Taylor Joren, Sarah A. Robinson, Homa MohammadiPeyhani, Sai Pooja Mahajan, Edith Lee, Stephen Lillington, Qixin Bei, Saeed Saremi, Jae Hyeon Lee, Richard Bonneau, Isidro Hötzel, Vladimir Gligorijević, Simon Kelow, Nathan C. Frey
- **arXiv:** `2612.14017v1` (published 2026-12-08 21:53:20 UTC; categories: `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Collector score 0.25, entirely from 1 cross-list; no external-attention component was recorded. It has direct antibody-sequence-design relevance. The arXiv comment notes ICLR 2025 workshop presentations, not independent popularity evidence.
- **Claimed contribution:** The authors propose classifier-free conditional guidance for discrete Walk-Jump Sampling and report steerable exploration across antibody sequence contexts.
- **Caveat:** The abstract describes sequence-level and repertoire-based computational evaluation, not experimental antibody binding or therapeutic validation.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis; Quantitative methods

### 3. [CIDER: Progressive Cell-Conditioning for Drug Synergy Prediction](https://arxiv.org/abs/2612.14516)
- **Abstract:** CIDER carries cell context across molecular-feature and knowledge-graph views for drug-combination response prediction; authors report better results than strong baselines on DrugCombDB and OncologyScreen in transductive and cold-start settings.
- **Authors:** Jixuan Peng, Tingfang Wu, Weiran Cai
- **arXiv:** `2612.14516v1` (published 2026-12-09 07:53:36 UTC; categories: `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.25, entirely from 1 cross-list; no external-attention component was recorded. The arXiv record says accepted to AAAI 2027, a publication-status signal rather than an attention measure.
- **Claimed contribution:** The authors attribute gains to cell conditioning within each data view and cross-view evidence exchange, supported by benchmark experiments and ablations.
- **Caveat:** This is predictive modeling on existing datasets; the abstract does not report prospective experiments confirming predicted synergies in new cell lines or patients.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Biomedical & translational medicine; Bioinformatics & sequence analysis; Quantitative methods

### 4. [Separating Signal from Shortcuts: Negative Controls for Learning Dose-Response from Brain MRI After Glioblastoma Radiotherapy](https://arxiv.org/abs/2612.14068)
- **Abstract:** In MRI from 144 patients, negative controls exposed likely anatomical confounding in several post-radiotherapy dose associations; an ADC association did not replicate under a prespecified protocol in an independent 19-patient cohort.
- **Authors:** Arnav Shenoy, Ricky Savjani
- **arXiv:** `2612.14068v1` (published 2026-12-08 22:51:29 UTC; categories: `physics.med-ph`, `cs.CV`)
- **Evidence for ranking:** Collector score 0.25, entirely from 1 cross-list; no external-attention component was recorded. Ranked for its direct biomedical question and use of an independent validation cohort.
- **Claimed contribution:** The authors show how borrowed-dose and contralateral mirror-voxel controls can test whether learned dose-response patterns reflect treatment rather than anatomy; their independent ADC test was null (p=0.88).
- **Caveat:** The 19-patient replication could not rule out an effect emerging only months after treatment; this is not a clinical decision tool.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine; Quantitative methods

### 5. [MM-PET-AI: Unified Whole-Body Lesion Segmentation across FDG, DOTATATE, and PSMA PET/CT](https://arxiv.org/abs/2612.13994)
- **Abstract:** A shared PET/CT model trained on 2,814 scans across three radiotracer families and 12 tumor types achieved mean Dice 0.602 in the reported test split and was also evaluated on two external datasets.
- **Authors:** Haoyue Zhang, Alesia Vazquez-Quiroga, Fahmida Haque, Esther Mena, Evrim B Turkbey, Jorge A. Carrasquillo, M. Liza Lindenberg, Charalampos S. Floudas, Rosandra N. Kaplan, Elizabeth M. Hill, Karel Pacak, Svetlana D. Pack, Frank I. Lin, Peter L. Choyke, Baris Turkbey, Stephanie Harmon
- **arXiv:** `2612.13994v1` (published 2026-12-08 21:23:22 UTC; categories: `cs.CV`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.25, entirely from 1 cross-list; no external-attention component was recorded. Ranked for biomedical scope and the reported multicohort/external evaluation.
- **Claimed contribution:** The authors report one model for lesion segmentation across FDG, DOTATATE, and PSMA studies, with external Dice scores of 0.642 on DEEP-PSMA and 0.564 on QIN-Breast.
- **Caveat:** Cohort composition and tracer-specific performance vary, with lower reported Dice for PSMA; external test performance does not by itself establish clinical utility.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine; Bioinformatics & sequence analysis

### 6. [Platform-Independent Virtual Monoenergetic Imaging for Spectral CT and Virtual Imaging Trials](https://arxiv.org/abs/2612.14353)
- **Abstract:** An open-source processing chain for spectral CT was compared with phantom scans from three scanner types; simulated-versus-physical resolution and noise-texture measures differed by averages of 5% and 3% across 40–140 keV.
- **Authors:** Dale Black, Surya Naidu, Sabee Molloi
- **arXiv:** `2612.14353v1` (published 2026-12-09 05:12:45 UTC; categories: `eess.IV`, `physics.med-ph`)
- **Evidence for ranking:** Collector score 0.25, entirely from 1 cross-list; no external-attention component was recorded. The work directly concerns medical imaging and reports comparison against physical scans.
- **Claimed contribution:** The authors present a common virtual monoenergetic image-generation pipeline intended for virtual imaging trials across energy-integrating and photon-counting systems.
- **Caveat:** Validation described in the abstract uses phantoms and an XCAT heart simulation, not patient imaging or clinical outcomes.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Medical physics & imaging; Quantitative methods

### 7. [Inverse modeling of thermal expansion coefficients in heterogeneous biological tissue, with application to porcine liver](https://arxiv.org/abs/2612.14062)
- **Abstract:** A finite-element inverse method estimates spatially varying thermal-expansion tensors from strain measurements; after numerical tests, the authors apply it to digital-image-correlation measurements from a porcine liver specimen.
- **Authors:** Prakarsh Pandey, Alexander McGhee, Audrey Evans, Susan Hagness, Chu Ma, Christian Franck, Shiva Rudraraju
- **arXiv:** `2612.14062v1` (published 2026-12-08 22:45:58 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Collector score 0; the candidate record contained no attention or cross-list signals. Zero means no external attention was found by this collector, not that the work is unimportant. Included for direct biological-tissue measurement relevance.
- **Claimed contribution:** The authors report recovery of heterogeneous patterns in numerical verification and anisotropic thermal expansion estimates in the porcine liver specimen.
- **Caveat:** The experimental application is one porcine specimen; broader tissue and measurement validation is needed before generalizing.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Molecular & cell biology; Biomedical & translational medicine; Quantitative methods

### 8. [Persistent and Changing Higher-Order Dependence in Dynamic Vine Copulas](https://arxiv.org/abs/2612.14404)
- **Abstract:** The method separates changing higher-order dependence from pairwise association changes; simulations and a hippocampal-ripple application in rat cohorts are reported.
- **Authors:** Houman Safaai
- **arXiv:** `2612.14404v1` (published 2026-12-09 06:04:18 UTC; categories: `stat.ME`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.25, entirely from 1 cross-list; no external-attention component was recorded. Included because the paper applies a quantitative method to biological neural activity.
- **Claimed contribution:** The authors report recovery of planted third-order episodes in simulations and a higher-order association contrast in rat hippocampal-ripple data.
- **Caveat:** The empirical results are from animal neural recordings and model-based analyses; the authors report no clear held-out gain from allowing changing coefficients across place-field classes.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Quantitative methods

### 9. [One-Year Survival After Acute-Care Hospitalization for Uterine, Tubo-Ovarian, and Cervical Malignancies: Cox Regression, Restricted Mean Survival Time, and Hierarchical Bayesian Time-Varying Survival Modeling](https://arxiv.org/abs/2612.14320)
- **Abstract:** A retrospective MIMIC-IV cohort of 1,590 hospitalized women reports one-year survival estimates by gynecologic cancer type; the apparent tubo-ovarian mortality excess changed direction after adjustment for metastatic disease, comorbidity, and emergency presentation.
- **Authors:** Sunday A. Adetunji, Rhoda Oyewusi
- **arXiv:** `2612.14320v1` (published 2026-12-09 04:37:57 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Collector score 0; no attention or cross-list signals were recorded. Included for direct biomedical relevance, not popularity. The arXiv record identifies this as an accepted/published journal manuscript (DOI: 10.33545/gynae.2026.v10.i4ah.2816).
- **Claimed contribution:** The authors compare survival estimators and report that the case-mix hazard ratio for tubo-ovarian versus uterine malignancy (1.30) shifted to 0.76 after additional adjustment, with the adjusted interval including or bordering the null.
- **Caveat:** This is an observational acute-care cohort, not a population prognosis or causal comparison; its findings should not be read as treatment guidance.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 10. [CNN-Based Surrogate Prediction of MRI RF Field Maps from RF Coil Configuration Parameters: A Feasibility Study](https://arxiv.org/abs/2612.14447)
- **Abstract:** A CNN surrogate trained on simulated fields from a single head phantom predicts MRI RF field maps for evaluated coil configurations; on 500 test cases, the authors report 380–570-fold faster generation than electromagnetic simulation.
- **Authors:** Yunkun Zhao, Xiaoliang Zhang
- **arXiv:** `2612.14447v1` (published 2026-12-09 06:48:47 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Collector score 0; no attention or cross-list signals were recorded. Included as a relevant medical-physics feasibility study, not as a trending paper.
- **Claimed contribution:** The authors report lower prediction error than a pointwise MLP and rapid field-map generation within the tested simulation setup.
- **Caveat:** The authors note that additional anatomies, coil geometries, and experimental measurements are needed; this is not a clinical MRI validation.
- **Announcement type:** new submission, 10 December 2026 batch
- **Themes:** Medical physics & imaging; Quantitative methods

## Trending Research Themes

- Computational methods are being tied to task-specific validation rather than only generic prediction: DynaPB tests conformational energy differences and forces, cWJS tests antibody-context controllability, and CIDER compares cell-conditioned synergy predictions in two datasets. These are distinct computational settings, not independent experimental confirmation of biological effects.
- Biomedical imaging papers emphasize robustness and portability: the glioblastoma MRI study uses negative controls and an independent cohort; MM-PET-AI spans tracers and external datasets; the spectral-CT pipeline compares simulated and physical phantom scans; the MRI RF surrogate remains a simulation-based feasibility study. These papers differ substantially in validation type.
- Experimental tissue and animal-data applications appear alongside model development: the thermal-expansion method is applied to a porcine liver specimen, while dynamic higher-order dependence is examined in rat hippocampal-ripple data. Neither supports broad claims beyond its measurement setting.

## Open Problems and Research Directions

- DynaPB: test generalization across larger, structurally diverse proteins and longer molecular-dynamics trajectories, and compare not only reference energies but downstream conformational ensembles and observables.
- cWJS and CIDER: prospective wet-lab evaluation could check whether sequence-level antibody candidates bind as intended and whether top-ranked drug combinations reproduce in unseen cell lines; keep these as separate experiments because they address different biological claims.
- Glioblastoma MRI: larger independent longitudinal cohorts with prespecified timing could distinguish immediate from delayed dose effects, particularly since the 19-patient replication cannot exclude late-emerging effects.
- MM-PET-AI and spectral CT: evaluate across institutions, scanner/protocol shifts, and adjudicated patient data, reporting tracer- and lesion-size-stratified error before any clinical-use claim.
- Tissue thermal expansion: replicate across specimens and tissue regions with independent measurement protocols to quantify between-sample and directional variability.

## Takeaway

The batch offers several technically concrete methods, but the signal collector found no measurable candidate-level external engagement, and Semantic Scholar citation data were unavailable. Treat this as a relevance-ranked snapshot, not a chart of what researchers are reading. The strongest empirical boundaries range from held-out simulations to phantom, animal, retrospective-cohort, and small independent validation studies; none should be conflated with clinical effectiveness.

## Method and sources

- **Window:** daily announcement batch, 2026-12-08 19:00:00 UTC through 2026-12-09 19:00:00 UTC; announced 2026-12-10 01:00:00 UTC. This uses the latest batch, not an older batch. Snapshot generated at 2026-12-10 03:08:40 UTC.
- **Candidate corpus:** the configured category query `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`, filtered to the stated submission window and sorted by submitted date. The arXiv API returned 10 results (all retained; no further pagination was needed). All 10 candidate abstract pages were checked on arXiv; `2612.14447` was verified at its versioned page (`/abs/2612.14447v1`).
- **Ranking:** arXiv does not provide an official trend ranking. The collector returned 10 candidates and `with_attention: 0`. Hugging Face and Hacker News collection status was `ok`, but no candidate had an engagement component recorded. Semantic Scholar returned an HTTP 400 error, so citation counts and influential-citation measures were unavailable. The reported collector scores are preserved as evidence, not treated as popularity: 0.75 for `2612.14467` came only from 3 cross-lists; 0.25 for `2612.14516`, `2612.14404`, `2612.14353`, `2612.14068`, `2612.14017`, and `2612.13994` came only from 1 cross-list each; the three zero-score candidates had no external-attention or cross-list components. Zero is not evidence of low importance. Because attention evidence is absent, papers are ordered by relevance and the specificity of reported validation, not by measured popularity.
- **Full-text boundary:** PDF extraction was not available in this environment (`pdftotext` and Python PDF extraction libraries were absent, and Python's pip module was unavailable). Therefore, summaries and caveats rely on the verified arXiv abstracts and metadata rather than claimed full-text review.
- **Coverage caveat:** arXiv is not a representative biomedical index; many clinical and experimental preprints are on bioRxiv or medRxiv. This is not a systematic review or clinical evidence assessment.
- **Primary sources:** [2612.14467](https://arxiv.org/abs/2612.14467), [2612.14017](https://arxiv.org/abs/2612.14017), [2612.14516](https://arxiv.org/abs/2612.14516), [2612.14068](https://arxiv.org/abs/2612.14068), [2612.13994](https://arxiv.org/abs/2612.13994), [2612.14353](https://arxiv.org/abs/2612.14353), [2612.14062](https://arxiv.org/abs/2612.14062), [2612.14404](https://arxiv.org/abs/2612.14404), [2612.14320](https://arxiv.org/abs/2612.14320), [2612.14447v1](https://arxiv.org/abs/2612.14447v1). Signal source: `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-10.signals.json`.
