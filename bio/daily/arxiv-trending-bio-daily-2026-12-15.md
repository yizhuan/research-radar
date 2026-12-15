# arXiv Biology and Biomedicine — Daily, 2026-12-15

## Headline

The 15 December 2026 biology and biomedicine announcement batch yielded 9 eligible papers in the configured arXiv categories for the 11 December 19:00–14 December 19:00 UTC submission window. This is a relevance-ranked “Notable recent papers” list, not a popularity chart: no candidate-level Hugging Face upvotes or Hacker News points/comments were recorded; Semantic Scholar collection failed, so citation signals are unknown. The available nonzero scores came only from cross-listing. The selected work is led by TCR–pMHC prediction, cross-species aging transcriptomics, and computational tumor–immune modeling, alongside medical-imaging methods. There is no official arXiv trending chart, and arXiv is incomplete biomedical coverage; clinical and experimental preprints often appear on bioRxiv or medRxiv.

## Notable recent papers (ranked)

Ranked primarily by direct biology/biomedicine relevance because external attention evidence was sparse; signal scores and their components are reported transparently and are not popularity measures.

### 1. [Continual evolution of TCR-pMHC binding prediction with a multi-agent virtual dry-wet loop](https://arxiv.org/abs/2612.19276)
- **Abstract:** Introduces a multi-agent workflow that continually curates T-cell receptor–peptide-MHC binding data, updates predictors, and recommends candidate targets to researchers.
- **Authors:** Yuyan Zhang, Yiling Zhou, Xinyuan Zhu, Jiadong Lu, Xinting Hu, Fuli Feng
- **arXiv:** `2612.19276v1` (published 2026-12-11T19:05:25Z; categories: `cs.AI`, `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Signal score 0.50, entirely from two cross-lists (`cross_lists: 2`); no candidate-level HF or HN activity was recorded. The signal collector’s Semantic Scholar source failed (HTTP 400), so citation evidence is unavailable.
- **Claimed contribution:** The authors report a paired cross-species dataset 3.15 times the largest published comparator, relative AUROC gains of 13.2% on an external benchmark and 22–29% on closely related unseen peptides, plus 44.3% mean top-100 target recall on researchers’ subsequent studies. The full-text discussion says sequence-only prediction remains near chance for peptides differing by three or more residues from training examples.
- **Caveat:** These are dataset, benchmark, and recommendation results, not evidence of clinical utility; the abstract does not establish experimental validation of each recommended target.
- **Announcement type:** new submission, 2026-12-15 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis; Biomedical & translational medicine

### 2. [Disjointed aging-associated transcriptomic changes and local cell-type fraction shifts across mammals and invertebrates](https://arxiv.org/abs/2612.19563)
- **Abstract:** Compares age-associated gene-expression and cell-fraction patterns across human, mouse, fly, and worm datasets, finding local, tissue- and species-dependent signals rather than one uniform transcriptomic signature.
- **Authors:** Abolfazl Alipour
- **arXiv:** `2612.19563v1` (published 2026-12-12T02:14:49Z; categories: `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.00 with no listed score components; zero indicates no attention in recorded components, not lack of importance. No candidate-level HF/HN signal was recorded; Semantic Scholar citation signals are unknown because collection failed (HTTP 400).
- **Claimed contribution:** The author reports 39 corrected cell-type-fraction tests among 577, and fewer-gene expression concentration with age in human heart and blood but not brain. Three mammalian brain cell-type associations passed internal sensitivity checks but did not reach corrected significance in three smaller independent follow-up cohorts.
- **Caveat:** The paper describes the analysis as exploratory in places; human brain findings are cohort-sensitive and the reported follow-up failures limit replication. It is an observational transcriptomic analysis, not evidence of an aging mechanism.
- **Announcement type:** new submission, 2026-12-15 batch
- **Themes:** RNA & transcriptomics; Omics & single-cell methods; DNA & genomics

### 3. [Priming anti-tumor immunity via nutritional adjuvant therapy: A mathematical modeling and virtual cohort study regarding metabolic competition](https://arxiv.org/abs/2612.19888)
- **Abstract:** Uses a calibrated tumor–immune–nutrient model and simulated mouse cohort to examine how nutrient-delivery timing could alter modeled tumor and T-cell dynamics.
- **Authors:** Liuyu Wang, Chenghang Li, Xiyin Liang, Jinzhi Lei
- **arXiv:** `2612.19888v1` (published 2026-12-12T11:49:24Z; categories: `q-bio.TO`)
- **Evidence for ranking:** Signal score 0.00 with no listed components; no candidate-level HF/HN attention was recorded. Semantic Scholar citation data were unavailable from the signal run (HTTP 400).
- **Claimed contribution:** The authors calibrated model parameters against published murine tumor trajectories and report in silico comparisons across a heterogeneous virtual cohort of 1,000 mice: at matched cumulative dose, a front-loaded then tapered nutrient schedule outperformed constant infusion in simulation.
- **Caveat:** The dosing comparison is model-derived; this preprint does not report a new experiment administering the proposed schedule, nor human evidence. It should not be read as nutritional or cancer-treatment advice.
- **Announcement type:** new submission, 2026-12-15 batch
- **Themes:** Molecular & cell biology; Quantitative methods; Biomedical & translational medicine

### 4. [Brain Tumor Detection using intraoperative Ultrasound (ioUS)](https://arxiv.org/abs/2612.20243)
- **Abstract:** Tests model chaining for glioma segmentation in intraoperative ultrasound, using YOLO26 localization to prompt MedSAM2 or crop inputs for nnU-Net.
- **Authors:** Greg Bisbjerg, Lauren Dominello, Patrick Li, Douglas McDonough, Steven Qian, Alhassan S. Yasin
- **arXiv:** `2612.20243v1` (published 2026-12-12T21:02:55Z; categories: `cs.CV`, `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.50, entirely from two cross-lists (`cross_lists: 2`); no candidate-level HF/HN activity was recorded. Semantic Scholar evidence was unavailable (HTTP 400).
- **Claimed contribution:** On the BraTioUS dataset with a patient-level split, the authors report chained MedSAM2 mean Dice rising from 0.572 to 0.908, median Dice 0.939, and a five-fold nnU-Net ensemble median Dice of 0.959 on full images. Their YOLO26–nnU-Net pipeline averaged 1.054 seconds per full image.
- **Caveat:** These are segmentation results on a dataset split, not evidence of prospective intraoperative performance or improved patient outcomes; the abstract gives no external-cohort validation.
- **Announcement type:** new submission, 2026-12-15 batch
- **Themes:** Biomedical & translational medicine; Medical physics & imaging; Quantitative methods

### 5. [Solid tissue-mimicking phantoms with long-term photostability for PpIX fluorescence imaging systems](https://arxiv.org/abs/2612.19396)
- **Abstract:** Develops quantum-dot phantoms intended to mimic glioma tissue optics and protoporphyrin IX fluorescence for benchmarking fluorescence-imaging systems.
- **Authors:** Yucheng Bian, Silvère Ségaud, Hélio M. Gil, Matthew Elliot, Jonathan Shapey, Tom Vercauteren, Graeme J. Stasiuk, Sebastien Ourselin, Yijing Xie
- **arXiv:** `2612.19396v1` (published 2026-12-11T21:16:49Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.00 with no listed components; no candidate-level HF/HN activity was recorded. Semantic Scholar citation data were unavailable (HTTP 400).
- **Claimed contribution:** The authors report spectral measurements over 12 weeks and tests with an in-house multispectral imager and a commercial surgical microscope, proposing a reproducible, long-term photostable fluorescence phantom.
- **Caveat:** Phantom stability and instrument testing do not establish equivalence to biological tissue or clinical benefit; the abstract does not report inter-laboratory benchmarking.
- **Announcement type:** new submission, 2026-12-15 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

### 6. [Quantitative time-of-flight cascade gamma-ray imaging of 225Ac on a 148-cm long-axial-field-of-view PET: a Monte Carlo feasibility study with 3D rotational-hyperboloid reconstruction](https://arxiv.org/abs/2612.19686)
- **Abstract:** Simulates an end-to-end time-of-flight cascade-gamma imaging and reconstruction pipeline for actinium-225 dosimetry on a long-axial-field-of-view PET design.
- **Authors:** Xiangxi Meng, Xin Zhao, Zhengkun Dong, Zhao Wang, Hui Liu, Zhaoheng Xie
- **arXiv:** `2612.19686v1` (published 2026-12-12T06:07:50Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.00 with no listed components; no candidate-level HF/HN attention was recorded. Semantic Scholar evidence was unavailable (HTTP 400).
- **Claimed contribution:** The authors report Monte Carlo results across seven phantom studies, including 862.60 cps/MBq central sensitivity and +2.52% whole-body activity bias in an XCAT phantom.
- **Caveat:** The evidence is simulation-based, including modeled phantoms; experimental scanner measurements and patient dosimetry are not reported in the abstract.
- **Announcement type:** new submission, 2026-12-15 batch
- **Themes:** Medical physics & imaging; Quantitative methods; Biomedical & translational medicine

### 7. [Toward scalable virtual imaging trials: Synthesizing virtual patient populations using guided diffusion models informed by body size](https://arxiv.org/abs/2612.19554)
- **Abstract:** Presents a conditional latent-diffusion approach for generating whole-body virtual patients whose body-size characteristics can be specified for imaging simulations.
- **Authors:** Cornelio Salvador III Salinas, Pengfei Guo, Can Zhao, Pooyan Sahbaee, Ehsan Abadi, Ehsan Samei, Daguang Xu, William P. Segars
- **arXiv:** `2612.19554v1` (published 2026-12-12T02:02:41Z; categories: `cs.CV`, `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.25, entirely from one cross-list (`cross_lists: 1`); no candidate-level HF/HN activity was recorded. Semantic Scholar citation evidence unavailable (HTTP 400).
- **Claimed contribution:** Trained on 2,500 whole-body CT patients, the authors report 7.66% mean absolute percentage error for generated versus requested BMI and a lower encoder-feature Fréchet distance than the compared state-of-the-art models.
- **Caveat:** The abstract reports synthetic-data realism metrics and CT simulation, not downstream trial validity, coverage of clinical populations, or improved imaging decisions.
- **Announcement type:** new submission, 2026-12-15 batch
- **Themes:** Medical physics & imaging; Quantitative methods

### 8. [Lessons Learnt and Quantified: Residual Connections, Similarity Losses and Cross-Modality Reuse](https://arxiv.org/abs/2612.19311)
- **Abstract:** Analyzes residual and similarity-loss variants for reusing vessel-segmentation models across imaging modalities and datasets.
- **Authors:** Andreas Maier, Sheethal Bhat, Daniel Mosig, Timo Tischer, Benedikt Kleinsasser, Martin Schicht, Elke Lütjen-Drecoll, Siming Bayer
- **arXiv:** `2612.19311v1` (published 2026-12-11T19:38:17Z; categories: `cs.CV`, `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.25, entirely from one cross-list (`cross_lists: 1`); no candidate-level HF/HN activity was recorded. Semantic Scholar evidence unavailable (HTTP 400). The arXiv comment says submitted to MIDL 2027, not accepted.
- **Claimed contribution:** The authors compare transfer from two source datasets to 17 other datasets each (18 labeled datasets across eight modality groups), and report close transfer scores for the revised residual and similarity methods under an identity ablation.
- **Caveat:** The authors warn that some reference annotations omit or misrepresent visible anatomy, making Dice-based rankings unreliable for fine-vessel recovery; the abstract itself reports qualitative as well as quantitative evidence.
- **Announcement type:** new submission, 2026-12-15 batch
- **Themes:** Medical physics & imaging; Quantitative methods

### 9. [Generalized Hierarchical Block Encoding for Matrix Product State Compression of Arbitrary-Dimensional Data](https://arxiv.org/abs/2612.19710)
- **Abstract:** Introduces a hierarchical matrix-product-state encoding for compressing multidimensional arrays with arbitrary axis sizes, including MRI data.
- **Authors:** Max G. Richter, Myron Theocharakis, Alan Piovesana, Aaron Sander
- **arXiv:** `2612.19710v1` (published 2026-12-12T06:54:13Z; categories: `physics.data-an`, `cs.IT`, `physics.med-ph`, `quant-ph`)
- **Evidence for ranking:** Signal score 0.75, entirely from three cross-lists (`cross_lists: 3`); this is the pool’s highest score but reflects category breadth only. No candidate-level HF/HN activity; Semantic Scholar citation data unavailable (HTTP 400).
- **Claimed contribution:** On 2D–4D MRI benchmarks, the authors report a compression ratio of 21.6 for one 4D fMRI tensor versus 3.1 for volume-by-volume compression at matched image quality; results versus classical codecs vary by dimension.
- **Caveat:** This is a compression benchmark, not a clinical imaging study; the authors report that G-HBE trails JPEG 2000 in 2D and TTHRESH in 3D and 4D at the stated comparison point.
- **Announcement type:** new submission, 2026-12-15 batch
- **Themes:** Medical physics & imaging; Quantitative methods

## Trending Research Themes

These are patterns within this nine-paper candidate set, not claims about the entire biology or biomedical literature. Computational and measurement infrastructure dominates: six papers test imaging, segmentation, reconstruction, synthetic-patient generation, or data compression (2612.20243, 2612.19396, 2612.19686, 2612.19554, 2612.19311, 2612.19710). Their evidence is mostly dataset benchmarking, phantom measurement, or simulation, so these results should not be conflated with clinical validation. A smaller molecular/omics cluster targets biological heterogeneity from complementary directions: continual TCR–pMHC prediction and data curation (2612.19276), transcriptomic differences across age and species (2612.19563), and a mathematical model of nutrient competition in tumor–immune dynamics (2612.19888). The overlap is a push toward data- and model-driven workflows; no common experimental validation or field-wide shift is established by this small arXiv-only sample.

## Open Problems and Research Directions

The leading molecular papers motivate distinct validation steps. For Agentic-TPH (2612.19276), prospective, blinded testing of newly recommended TCR–pMHC pairs—especially peptides far from training sequences—and reporting assay-level outcomes would test whether continual curation translates into useful discoveries. The tumor–nutrient model (2612.19888) is calibrated against murine tumor trajectories, but its front-loaded schedule remains simulated; a preclinical comparison of schedules at matched cumulative nutrient exposure, with tumor growth and immune-cell measurements prespecified, would test its prediction without implying a human recommendation. For the aging analysis (2612.19563), larger independent cohorts with donor-level replication and harmonized cell-type definitions are important because three mammalian brain signals did not achieve corrected significance in the smaller follow-up cohorts.

The imaging studies likewise suggest validation priorities, rather than clinical conclusions. For ioUS segmentation (2612.20243), external multi-center patient-level evaluation and prospective workflow timing could test generalization beyond BraTioUS. For fluorescence phantoms (2612.19396), inter-laboratory measurements and comparison against tissue-relevant optical references could test reproducibility and calibration transfer. The Monte Carlo 225Ac work (2612.19686) needs physical phantom and scanner validation before the simulated dosimetry performance can be generalized. These are proposed follow-ups grounded in the papers’ evidence boundaries.

## Takeaway

This batch offers a compact set of computational immunology, transcriptomics, tumor–immune modeling, and biomedical-imaging methods, but the attention data do not support calling any paper demonstrably “trending.” The most biology-centered results are still bounded by dataset or model validation; the imaging contributions are predominantly benchmark, phantom, or simulation studies. Treat the list as a snapshot of notable arXiv work, not a measure of popularity or a substitute for broader biomedical literature.

## Method and sources

- **Window:** daily announcement batch dated 2026-12-15; eligible submission window 2026-12-11 19:00:00Z to 2026-12-14 19:00:00Z. The latest batch is dated 2026-12-15, announced at 01:00:00Z; this report uses that batch, not a prior batch.
- **Snapshot:** 2026-12-15 03:25:53Z.
- **Candidate pool:** supplied signal file `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-15.signals.json` (pool size 9; arXiv and arXiv lookup status `ok`; signal weights/components are preserved in each entry). Independent broad arXiv API query used `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`, sorted by submitted date descending; results extended beyond the daily window, and the nine window papers matched the signal candidate pool.
- **Ranking:** no candidate-level HF upvotes or HN points/comments were recorded. Nonzero scores reflect cross-list counts only (0.25 per cross-list in this pool); zero scores mean no attention in the recorded components, not lack of importance. Semantic Scholar collection failed for the pool (HTTP 400), so citation totals, influential citations, and citation velocity are unknown. Because attention evidence was sparse, entries are labeled “Notable recent papers” and ranked by direct biological/biomedical relevance; scores are disclosed, not interpreted as popularity. No independent web-discussion signal was used.
- **Verification:** all nine selected arXiv abstract pages were checked for title, authors, version/date, categories, and abstract. The introductions, results, and discussion/limitations where available were also reviewed for the top three by relevance. All are v1 submissions in this announcement batch; no revisions were eligible.
- **Coverage caveat:** arXiv is not a representative index of biomedical preprints; many clinical and experimental biology papers are instead posted to bioRxiv or medRxiv. This is not a systematic review or clinical evidence assessment.
- **Sources:** [arXiv abstract pages](https://arxiv.org/abs/2612.19276), [2612.19563](https://arxiv.org/abs/2612.19563), [2612.19888](https://arxiv.org/abs/2612.19888), [2612.20243](https://arxiv.org/abs/2612.20243), [2612.19396](https://arxiv.org/abs/2612.19396), [2612.19686](https://arxiv.org/abs/2612.19686), [2612.19554](https://arxiv.org/abs/2612.19554), [2612.19311](https://arxiv.org/abs/2612.19311), [2612.19710](https://arxiv.org/abs/2612.19710). Signal source: supplied JSON path above. Semantic Scholar source status/error: `error` / `HTTPError: HTTP Error 400: Bad Request` in that JSON.
