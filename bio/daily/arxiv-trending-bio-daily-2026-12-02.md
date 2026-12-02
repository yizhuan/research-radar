# arXiv Biology & Biomedicine — Daily announcement batch, 2026-12-02

## Headline

The latest batch announced 2026-12-02 covers the 2026-11-30 19:00–2026-12-01 19:00 UTC arXiv window. Nine notable papers span protein and glycan inference, gene-regulation methods, sequence analysis, mRNA processing and translational datasets. Spoken agenda: molecular-modeling methods first, then genomics and cell-state evaluation, followed by mRNA processing and biomedical resources/cohorts. arXiv has no official trending chart; the supplied attention pool is empty and the ranking below is inferred from relevance, not measured popularity. arXiv also provides incomplete biomedical coverage, particularly for experimental and clinical preprints.

## Notable recent papers (relevance-ranked)

### 1. [PACK*: Probably Approximately Correct Partition Function Estimation for Ensemble-Based Protein Design](https://arxiv.org/abs/2611.38486)
- **Abstract:** PACK* estimates protein-design partition functions using importance sampling and dynamic programming, with finite-sample confidence intervals intended to reduce costly energy calculations.
- **Authors:** Liyang Zhu; Jonathan D. Jou; Allen C. McBride; Bruce R. Donald
- **arXiv:** `2611.38486v1` (published 2026-11-28T03:48:39Z; categories: `q-bio.BM`, `cs.DS`, `q-bio.QM`)
- **Evidence for ranking:** No candidate score was supplied (`pool_size: 0`); Semantic Scholar returned 0 citations and 0 influential citations at the snapshot. Included for direct protein-design relevance, two relevant cross-lists and reported evaluation on 36 complexes and 136 design problems.
- **Claimed contribution:** The authors report that all 900 confidence intervals in exhaustive-enumeration tests contained the target values; across 873 sequence evaluations the median Spearman correlation with MARK* was 0.996. In timed tests, 118 completed comparisons were 2.8–1,088.7 times faster under the reported resource settings.
- **Caveat:** The guarantees depend on the stated tail assumption for importance weights; evidence is computational, and the SHV-1–BLIP contact result is a modeled ensemble/contact proxy, not a prospective binding experiment.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Biochemistry & proteins; Quantitative methods; Bioinformatics & sequence analysis

### 2. [GlycoGen: Glycan Structure Prediction with Crystallizing Flows](https://arxiv.org/abs/2611.40991)
- **Abstract:** GlycoGen uses discrete flow matching with a deterministic crystallizing sampler to infer glycan structures from tandem mass spectra.
- **Authors:** Romain Lacombe
- **arXiv:** `2611.40991v1` (published 2026-11-30T12:02:33Z; categories: `q-bio.QM`, `cs.AI`, `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** No candidate score was supplied (`pool_size: 0`); Semantic Scholar returned 0 citations and 0 influential citations. Included for direct glycomics relevance, cross-list breadth, and evaluation on 76,774 spectra. The arXiv comment says accepted at NeurIPS 2026; acceptance is not an attention metric.
- **Claimed contribution:** The author reports 92.67% top-1 accuracy in 17 sampling passes and 90.19% in one pass on CandyCrunch v2, with a reported 14×–61× speedup over GlycoBART.
- **Caveat:** These are benchmark prediction results; the abstract does not establish generalization across independent laboratories, instruments or glycan datasets. The arXiv page had no HTML full text, so this summary relies on the verified abstract and record metadata.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis; Quantitative methods

### 3. [PSD-GRN: Pseudotime-Enhanced Signed Directed Graph Learning for Gene Regulatory Network](https://arxiv.org/abs/2611.40324)
- **Abstract:** PSD-GRN combines pseudotime-stage expression features with signed, directed graph learning to predict regulatory states for ordered gene pairs in single-cell RNA-seq data.
- **Authors:** Qi Chen; Kai Wang; Hongliang Zhang; Wei Xiong; Yuan-nong Ye; Bin Zhao
- **arXiv:** `2611.40324v1` (published 2026-11-30T03:04:28Z; categories: `q-bio.MN`)
- **Evidence for ranking:** No candidate score was supplied (`pool_size: 0`); Semantic Scholar returned 0 citations and 0 influential citations. Included for direct single-cell gene-regulation relevance and evaluation across seven benchmark datasets plus an independent IPF cohort.
- **Claimed contribution:** The authors report five-split benchmark gains over their compared baselines. In the IPF analysis, 58 of 463 frozen candidates reproduced both predicted trajectory-specific states in an independent cohort; the paper reports significant enrichment under its permutation tests.
- **Caveat:** These are computational predictions from cross-sectional single-cell data, not direct perturbation validation. Pseudotime and reference-GRN incompleteness can affect results; only a small subset met the paper’s stricter donor-balanced and external-replication criteria.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Gene regulation & epigenetics; RNA & transcriptomics; Bioinformatics & sequence analysis

### 4. [Mechanistic Modeling of mRNA Precipitation in Batch and Continuous Operation via Population Balance Models (PBMs)](https://arxiv.org/abs/2611.38367)
- **Abstract:** Population-balance models calibrated against inline measurements from two mRNA constructs favor aggregation and size-dependent breakage and predict continuous-precipitator outlet behavior without refitting.
- **Authors:** Hasan Al-Mahayni; Rajan R. Bhawnani; Younghyeon Kim; Krystian Ganko; Maria del Carme Pons Royo; Allan S. Myerson; Richard D. Braatz
- **arXiv:** `2611.38367v1` (published 2026-11-27T23:31:53Z; categories: `physics.chem-ph`, `q-bio.QM`)
- **Evidence for ranking:** No candidate score was supplied (`pool_size: 0`); Semantic Scholar returned 0 citations and 0 influential citations. Included for direct mRNA-process relevance, its q-bio cross-list and calibration against measured concentration and particle-chord data.
- **Claimed contribution:** The authors report that a nucleation–aggregation–breakage model fit both constructs best among tested models and predicted continuous-operation outlet concentration and mean chord length without refitting.
- **Caveat:** Only two constructs and one continuous precipitator are reported; transfer to other sequences, feed conditions and manufacturing scales remains unshown.
- **Announcement type:** new submission (cross-listed into `q-bio.QM`), 2026-12-01 batch
- **Themes:** RNA & transcriptomics; Biochemistry & proteins; Quantitative methods

### 5. [Adaptive BML](https://arxiv.org/abs/2611.41096)
- **Abstract:** Adaptive BML selects a requested number of longest maximal exact matches without requiring a fixed minimum-match threshold in advance.
- **Authors:** Travis Gagie
- **arXiv:** `2611.41096v1` (published 2026-11-30T12:53:06Z; categories: `q-bio.GN`)
- **Evidence for ranking:** No candidate score was supplied (`pool_size: 0`); Semantic Scholar returned 0 citations and 0 influential citations. Included for direct genomics and read-matching relevance, with a reported benchmark on roughly 580,000 Oxford Nanopore reads against an index of about 5,900 bacterial genomes.
- **Claimed contribution:** The author reports finding five longest matches per read in 11 minutes on one thread, compared with 1.9 hours for BML and 8.0 hours for a forward–backward method in the described setup.
- **Caveat:** The runtime comparison is tied to that dataset, implementation and hardware; the abstract does not establish improved downstream classification accuracy or performance on other sequencing settings.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 6. [Ovarian cancer dissemination reveals a convergent immune ecosystem](https://arxiv.org/abs/2611.40391)
- **Abstract:** The authors connect a diffuse metastatic pattern in ovarian cancer with immune attenuation and report cross-centre MRI prediction of that pattern.
- **Authors:** Yangyang Zhang; Zilong Wang; Stéphanie Nougaret; Zhihao Zhang; Yongqi Chen; Chu Han; Ya Zhang; Xiang Zhang; Xuxia Zhang; Xingfa Chen; Xiaochun Wan; Zijing Lin; Shuai Liu; Hui Li; Jun Zhu; Zheng Feng; Hao Wen; Yanping Zhong; Yunqiu Zhang; Jie Duan; Jun Li; Haiyan Zhu; Wei Jiang; Xingzhu Ju; Xiaohua Wu; Shuo Wang; Haiming Li; Qinhao Guo
- **arXiv:** `2611.40391v1` (published 2026-11-30T04:11:57Z; categories: `q-bio.QM`)
- **Evidence for ranking:** No candidate score was supplied (`pool_size: 0`); Semantic Scholar returned 0 citations and 0 influential citations. Included for molecular-oncology relevance and the reported 5,587-patient analysis, single-cell/spatial profiling and four-centre MRI validation.
- **Claimed contribution:** The authors report an adjusted overall-survival hazard ratio of 1.96 for the identified dissemination pattern after complete macroscopic resection, and a pooled MRI AUC of 0.814 across four centres.
- **Caveat:** This is observational and model-validation evidence, not causal evidence or proof of clinical utility. MRI performance does not establish improved patient outcomes or practice-changing value.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Biomedical & translational medicine; Omics & single-cell methods; Gene regulation & epigenetics

### 7. [Select-then-Knock: Multi-Split Feature Selection for Compact Biomarker Nomination](https://arxiv.org/abs/2611.37993)
- **Abstract:** Select-then-Knock combines multi-split elastic-net screening with approximate Model-X knockoff filtering to nominate compact biomarker sets from correlated omics features.
- **Authors:** Ronen Nir; Gal Keinan
- **arXiv:** `2611.37993v1` (published 2026-11-15T11:50:05Z; categories: `q-bio.QM`, `cs.LG`, `stat.ML`)
- **Evidence for ranking:** No candidate score was supplied (`pool_size: 0`); Semantic Scholar returned 0 citations and 0 influential citations. Included for molecular-data biomarker selection and its explicit error-control analysis; it appeared in the 2026-12-01 q-bio.QM new-listing batch despite the earlier v1 timestamp.
- **Claimed contribution:** The authors report smaller feature sets and lower mean false-discovery proportion than Stabl in their benchmarks; at 20,000 features, memory use was 7.1× lower and runtime 1.6× lower than direct full-dimensional Model-X knockoff filtering.
- **Caveat:** The final selected set has no proven false-discovery-rate guarantee, and synthetic-outcome benchmarks do not establish biological validity; recovery power was comparable or lower.
- **Announcement type:** new q-bio listing (v1 submission dated 2026-11-15), 2026-12-01 batch
- **Themes:** Omics & single-cell methods; Bioinformatics & sequence analysis; Quantitative methods

### 8. [Broad-spectrum antiviral database (BSA-DB): a curated collection of broad-spectrum antiviral agents assembled by large language model mining and expert curation](https://arxiv.org/abs/2611.38250)
- **Abstract:** BSA-DB consolidates reported activity records for 13,194 compounds active against at least two of 22 WHO Blueprint viruses, with standardized annotations and cheminformatic summaries.
- **Authors:** Hovhannes Matevosyan; Narek Petrosyan; Levon Kharatyan; Iren Okminyan; Arman Kharatyan; Astghik Hakobyan; Vardan Harutyunyan; Mher Matevosyan; Hovakim Zakaryan
- **arXiv:** `2611.38250v1` (published 2026-11-27T20:07:58Z; categories: `q-bio.BM`, `cs.LG`)
- **Evidence for ranking:** No candidate score was supplied (`pool_size: 0`); Semantic Scholar returned 0 citations and 0 influential citations. Included for direct antiviral and molecular-resource relevance; the arXiv record gives an Antiviral Research publication and DOI `10.1016/j.antiviral.2026.106575`.
- **Claimed contribution:** The authors present a searchable resource curated from ChEMBL, PubChem and BindingDB; inclusion requires reported activity at or below 10,000 nM against at least two target viruses.
- **Caveat:** This is a database of reported assays and cheminformatic analysis, not independent confirmation of antiviral efficacy or clinical benefit; source assays may differ.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine; Bioinformatics & sequence analysis

### 9. [Right Look, Wrong Destination: What Velocity-Field Models of Perturbation Cannot See Yet](https://arxiv.org/abs/2611.39907)
- **Abstract:** The authors introduce interpretable baselines and diagnostics for conditional velocity-field models, finding that simple baselines can match or beat published models and that unseen-condition predictions may point to the wrong outcome.
- **Authors:** Abhishek Sharma; Aleksej Zelezniak
- **arXiv:** `2611.39907v1` (published 2026-11-29T17:28:42Z; categories: `cs.LG`, `q-bio.CB`, `q-bio.GN`, `q-bio.QM`)
- **Evidence for ranking:** No candidate score was supplied (`pool_size: 0`); Semantic Scholar returned 0 citations and 0 influential citations. Included for its direct relevance to gene-perturbation prediction and cross-listing in three biology/quantitative categories.
- **Claimed contribution:** The authors report that simple baselines compete with or exceed published approaches on several evaluated benchmarks, while predictions for unseen conditions are often closer to outcomes under other conditions than to the intended outcomes.
- **Caveat:** The paper is a benchmark and diagnostic analysis; it does not show that every velocity-field model fails, and descriptor distances alone may be insufficient to characterize biological response.
- **Announcement type:** new submission (cross-listed from `cs.LG`), 2026-12-01 batch
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis; Quantitative methods

## Trending Research Themes

- **Computational inference for molecular structure and interactions:** PACK* estimates protein-design ensembles and partition functions; GlycoGen predicts glycans from tandem mass spectra. Both report benchmark gains, but use different data and validation regimes; neither alone establishes broad biological or clinical performance.
- **Gene-regulatory and perturbation models need stronger evaluation:** PSD-GRN combines pseudotime with signed directed networks, while Right Look, Wrong Destination tests whether conditional generative models beat simpler baselines. Adaptive BML addresses a separate genomics bottleneck—matching sequencing reads to reference genomes.
- **Molecular-process modeling and reusable biomedical data:** the mRNA study calibrates precipitation models to inline measurements; BSA-DB organizes antiviral assay records; Select-then-Knock focuses on compact biomarker nomination. These are distinct tools rather than evidence of a single field-wide shift.
- **Translational studies pair molecular profiles with cohort-scale phenotypes:** the ovarian-cancer preprint links dissemination patterns with immune and imaging measures. Its observational design does not establish causality or clinical utility.

## Open Problems and Research Directions

- **Protein-design validation (PACK*):** Test prospective sequence rankings in blinded binding assays across complexes and compare results under alternative energy models. This would check whether the reported computational ranking and uncertainty estimates transfer to measured binding.
- **Glycan prediction generalization (GlycoGen):** Evaluate on independently acquired spectra from multiple laboratories and instruments, with a prespecified structure ground truth and held-out glycan families; report accuracy and calibration by acquisition setting.
- **Gene-network predictions (PSD-GRN):** The authors note dependence on inferred pseudotime, incomplete reference networks and cohort differences. Additional independent cohorts, alternative trajectory methods and direct perturbation assays for prioritized edges would distinguish reproducible predictions from annotation or trajectory artifacts.
- **mRNA process transfer (Al-Mahayni et al.):** Extend beyond two constructs and test independently measured particle-size distributions over feed, shear and residence-time ranges, including longer continuous runs.
- **Biomarker selection (Select-then-Knock):** Test on real molecular cohorts with prespecified validation sets and independent experimental follow-up; quantify the false-discovery behavior and recovery trade-off beyond synthetic outcomes.

## Takeaway

This announcement batch is strongest in computational tools for protein/glycan inference and single-cell or genomic analysis, with additional measured-process and cohort-scale biomedical work. The attention collectors produced no candidate pool, so none of these papers can responsibly be called the most popular or objectively hottest; this is a relevance-ranked, arXiv-only snapshot, not a view of all biomedical preprints.

## Method and sources

- **Window:** daily announcement window 2026-11-30T19:00:00Z through 2026-12-01T19:00:00Z; announced 2026-12-02T01:00:00Z. This is the latest batch announced today, not a prior-day batch. UTC snapshot: 2026-12-02T03:17:08Z.
- **Candidate signals:** used `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-02.signals.json` as primary attention evidence. It reports `pool_size: 0`, `with_attention: 0`, and `candidates: []`; therefore no per-paper scores could be cited and zero is not interpreted as unimportance. Signal-source status: arXiv listing and arXiv lookup both returned HTTP 403; Hugging Face was `ok` with 175 items and Hacker News `ok` with 24 items, but neither yielded candidate matches; Semantic Scholar signal collection was `ok` with count 0. The configured weights were HF upvotes 3.0, HN points 1.5, HN comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5 and cross-lists 0.25; no signal score was available to apply.
- **Verification and ranking:** traversed the latest listings for `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM` and `physics.med-ph`; verified every selected title, abstract and metadata on its arXiv abstract page. The `cs.BI` listing URL returned “Invalid archive or category,” so that category could not be independently traversed. A direct Semantic Scholar Graph API batch lookup returned records for all nine selected papers; each had current `citationCount: 0` and `influentialCitationCount: 0` (these are current totals, not gains during this window). With no candidate-level external attention, the list is ranked by direct relevance and reported evidence, not popularity. Several entries are new cross-listings in the 2026-12-01 category batch; their original v1 timestamps are preserved above. No prior-window comparison or independent discussion signal was used.
- **Category query:** `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`.
- **Primary sources:** the linked arXiv abstract pages; full text was also read for PACK* and PSD-GRN. The GlycoGen abstract page was verified, but arXiv had no HTML version available. Semantic Scholar Graph API query: `https://api.semanticscholar.org/graph/v1/paper/batch?fields=paperId,title,authors,year,citationCount,influentialCitationCount,referenceCount,publicationTypes,fieldsOfStudy,externalIds`. The BSA-DB record lists *Antiviral Research* 256 (2026) 106575, DOI `10.1016/j.antiviral.2026.106575`.
- **Coverage caveat:** arXiv is not a representative index of biomedical research; many experimental and clinical preprints appear on bioRxiv or medRxiv. This is neither a systematic review nor clinical guidance.
