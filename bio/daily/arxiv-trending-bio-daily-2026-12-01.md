# arXiv Trending Biology & Biomedicine — Daily, 2026-12-01

## Headline

Daily biology and biomedicine announcement batch, 2026-12-01: eight in-scope new submissions. The sample is led by quantitative methods and reusable pipelines, spanning mRNA precipitation, protein-design scoring, gene–morphology evidence, and biomedical simulation. Spoken agenda: process and protein methods first, then genomics and antiviral resources, followed by stewardship and imaging tools. This is a relevance-ranked list of notable recent papers, not a measured popularity chart: arXiv has no official trending chart, the attention evidence for this batch was sparse, and arXiv omits much experimental and clinical biomedical research available elsewhere.

## Notable recent papers (relevance-ranked)

### 1. [Mechanistic Modeling of mRNA Precipitation in Batch and Continuous Operation via Population Balance Models (PBMs)](https://arxiv.org/abs/2611.38367)
- **Abstract:** Population-balance models calibrated on inline measurements from two mRNA constructs favor aggregation and size-dependent breakage and predict continuous-precipitator outlet behavior without refitting.
- **Authors:** Hasan Al-Mahayni; Rajan R. Bhawnani; Younghyeon Kim; Krystian Ganko; Maria del Carme Pons Royo; Allan S. Myerson; Richard D. Braatz
- **arXiv:** `2611.38367v1` (published 2026-11-27T23:31:53Z; categories: `physics.chem-ph`, `q-bio.QM`)
- **Evidence for ranking:** Signals score 0.25; one cross-list (q-bio.QM). No matching Hugging Face or Hacker News attention was recorded. Ranked highly for direct mRNA-process relevance and calibration against measured data.
- **Claimed contribution:** The authors report that a nucleation–aggregation–breakage model best fit both constructs and predicted continuous-operation measurements within stated bounds.
- **Caveat:** The abstract reports only two constructs; transfer to broader sequences, operating conditions, or manufacturing scale remains unshown.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** RNA & transcriptomics; Quantitative methods; Molecular & cell biology

### 2. [PACK*: Probably Approximately Correct Partition Function Estimation for Ensemble-Based Protein Design](https://arxiv.org/abs/2611.38486)
- **Abstract:** PACK* uses importance sampling and dynamic programming to estimate protein-design partition functions with finite-sample confidence intervals, reducing costly energy minimizations in reported benchmarks.
- **Authors:** Liyang Zhu; Jonathan D. Jou; Allen C. McBride; Bruce R. Donald
- **arXiv:** `2611.38486v1` (published 2026-11-28T03:48:39Z; categories: `q-bio.BM`, `cs.DS`, `q-bio.QM`)
- **Evidence for ranking:** Signals score 0.50; two cross-lists (cs.DS, q-bio.QM). No matching Hugging Face or Hacker News attention was recorded. Strong fit to protein design and reported evaluation across 36 complexes and 136 design problems.
- **Claimed contribution:** The authors report median Spearman correlation 0.996 against MARK* across 873 sequence evaluations and speedups up to three orders of magnitude in a scaling benchmark.
- **Caveat:** The reported evidence is computational comparison and scaling; the abstract does not report prospective wet-lab validation of designed binders.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Biochemistry & proteins; Quantitative methods; Bioinformatics & sequence analysis

### 3. [PathGeneLink: Constructing Evidence-Grounded Gene-Histomorphology Associations toward Morphology-Grounded Evaluation of Virtual Molecular Predictions](https://arxiv.org/abs/2611.38715)
- **Abstract:** PathGeneLink builds literature-grounded gene-expression/morphology relationships with clinician review and tests gene-specific evidence links against blinded clinician judgments.
- **Authors:** Arjun Beniwal; David R. Chang; Cheng-Han Wu; Xuan Gong; Kun-Hsing Yu
- **arXiv:** `2611.38715v1` (published 2026-11-28T10:17:51Z; categories: `cs.AI`, `q-bio.GN`)
- **Evidence for ranking:** Signals score 0.25; one cross-list (q-bio.GN). No matching Hugging Face or Hacker News attention was recorded. Relevance is supported by the gene-level evaluation against clinician review.
- **Claimed contribution:** The authors report 88.9% agreement with clinicians (precision 0.77, recall 0.83; 379 gene–assumption pairs across 12 genes) for the evaluated linking step.
- **Caveat:** The evaluation is limited to a small gene panel and does not establish that morphology-grounded checks improve spatial-transcriptomics prediction accuracy.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** DNA & genomics; Biomedical & translational medicine; Omics & single-cell methods

### 4. [Broad-spectrum antiviral database (BSA-DB): a curated collection of broad-spectrum antiviral agents assembled by large language model mining and expert curation](https://arxiv.org/abs/2611.38250)
- **Abstract:** BSA-DB consolidates reported activity records for 13,194 compounds active against at least two of 22 WHO Blueprint viruses, with standardized annotations and cheminformatic summaries.
- **Authors:** Hovhannes Matevosyan; Narek Petrosyan; Levon Kharatyan; Iren Okminyan; Arman Kharatyan; Astghik Hakobyan; Vardan Harutyunyan; Mher Matevosyan; Hovakim Zakaryan
- **arXiv:** `2611.38250v1` (published 2026-11-27T20:07:58Z; categories: `q-bio.BM`, `cs.LG`)
- **Evidence for ranking:** Signals score 0.25; one cross-list (cs.LG). No matching Hugging Face or Hacker News attention was recorded. The arXiv record identifies an accepted/published article in Antiviral Research (2026), DOI `10.1016/j.antiviral.2026.106575`.
- **Claimed contribution:** The authors present a curated, searchable resource assembled from ChEMBL, PubChem, and BindingDB; reported activity is at most 10,000 nM against at least two target viruses.
- **Caveat:** This is a database and cheminformatic analysis of reported assays, not independent confirmation of antiviral efficacy or clinical benefit; source assays may differ.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Biomedical & translational medicine; Biochemistry & proteins; Bioinformatics & sequence analysis

### 5. [Reinforcement Learning for Antibiotic Stewardship in a Simulated Hospital Ward with Coupled Within-Host and Transmission Dynamics](https://arxiv.org/abs/2611.38426)
- **Abstract:** A PPO prescriber policy is evaluated in a simulated ward coupling within-host susceptible/resistant bacteria and transmission, optimizing treatment, resistance, cost, and adverse-effect objectives.
- **Authors:** Hsuan-Wei Lee; Te-Chun Liu
- **arXiv:** `2611.38426v1` (published 2026-11-28T01:58:53Z; categories: `q-bio.QM`, `cs.AI`, `cs.LG`, `physics.soc-ph`)
- **Evidence for ranking:** Signals score 0.75; three cross-lists (cs.AI, cs.LG, physics.soc-ph), the widest cross-list breadth among in-scope candidates. No matching Hugging Face or Hacker News attention was recorded. Included for direct antimicrobial-stewardship relevance, not as clinical evidence.
- **Claimed contribution:** In 50 evaluations of a 200-slot, 30-day simulation, the authors report a lower terminal resistant fraction and higher model-defined cure rate than random prescribing.
- **Caveat:** Results are from the specified simulation and have not been validated against hospital data; reward design also influences the learned tiered strategy.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods; Molecular & cell biology

### 6. [Event timing precision under graded gene activation: an analytical approach](https://arxiv.org/abs/2611.38329)
- **Abstract:** An analytical two-gene stochastic model studies how graded activation thresholds and slopes affect first-passage-time variability, with results checked by stochastic simulation.
- **Authors:** Juan Sebastiaan Hernandez; Sayeh Rezaee; Cesar Nieto; Abhyudai Singh
- **arXiv:** `2611.38329v1` (published 2026-11-27T22:21:41Z; categories: `q-bio.MN`)
- **Evidence for ranking:** Signals score 0.00; zero cross-lists and no external attention recorded in the supplied pool. The zero is not evidence of low importance; included for direct gene-expression and molecular-network relevance.
- **Claimed contribution:** The authors derive conditions for lower timing noise in a two-gene burst-dilution model and report agreement with stochastic simulations.
- **Caveat:** The result is theoretical/computational for a two-gene model; experimental validation and extension to longer cascades are not reported in the abstract.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Gene regulation & epigenetics; Quantitative methods; Molecular & cell biology

### 7. [PAUSCT: A Discrete-Adjoint Framework for Iterative Full-Wave Image Reconstruction in Ultrasound and Photoacoustic Computed Tomography](https://arxiv.org/abs/2611.39080)
- **Abstract:** PAUSCT provides a differentiable 2D/3D acoustic forward model and discrete-adjoint gradients for ultrasound and photoacoustic reconstruction, tested against automatic differentiation and in virtual imaging.
- **Authors:** Gangwon Jeong; Mark A. Anastasio
- **arXiv:** `2611.39080v1` (published 2026-11-28T20:10:17Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Signals score 0.00; zero cross-lists and no external attention recorded in the supplied pool. Included for direct medical-physics relevance; zero score does not indicate lack of merit.
- **Claimed contribution:** The authors report gradient agreement below 0.006% relative RMS in selected 2D tests and compare reconstructions in a simulated 3D breast-phantom study.
- **Caveat:** The results are numerical and phantom-based, not clinical imaging evidence; the phantom reconstruction error also depends strongly on the speed-of-sound model.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Medical physics & imaging; Quantitative methods; Biomedical & translational medicine

### 8. [MedGeomBench-Core: Source-referenced regression testing of quantitative and spatial fidelity in medical image conversion](https://arxiv.org/abs/2611.39139)
- **Abstract:** MedGeomBench-Core tests whether medical-image conversions preserve represented values and spatial geometry across synthetic DICOM transport, conversion, and reindexing cases.
- **Authors:** Yuntao Wang
- **arXiv:** `2611.39139v1` (published 2026-11-28T22:46:47Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Signals score 0.00; zero cross-lists and no external attention recorded in the supplied pool. Included for direct medical-imaging quality-control relevance; zero score does not indicate lack of merit.
- **Claimed contribution:** Across eight synthetic geometries and 216 attempts/comparisons, the authors report that numerical array equality did not guarantee spatial preservation and provide bounded regression checks.
- **Caveat:** The benchmark uses synthetic geometries and its abstract states that clinical validity and independent external reproducibility were not established.
- **Announcement type:** new submission, 2026-12-01 batch
- **Themes:** Medical physics & imaging; Quantitative methods; Biomedical & translational medicine

## Trending Research Themes

- **Quantitative methods with explicit test settings:** PACK* compares partition-function estimates across protein–ligand complexes; the mRNA study calibrates population-balance models on inline measurements and tests continuous operation; PAUSCT checks adjoint gradients and a virtual phantom; MedGeomBench compares value and geometry preservation. These are distinct applications, not evidence of one field-wide methodological shift.
- **Molecular and biomedical pipelines are being made reusable:** BSA-DB organizes antiviral assay records; PathGeneLink curates gene–morphology evidence; PACK* exposes a sampling-based protein-design estimator. The shared pattern is infrastructure or evaluation methodology, not a shared biological finding.
- **Model-based intervention questions remain bounded by their validation setting:** the antibiotic stewardship policy is tested in a simulated ward, while graded gene activation is analyzed in a two-gene stochastic model. Neither abstract reports validation in a clinical ward or experimental cell system, respectively.

## Open Problems and Research Directions

- **mRNA precipitation transferability (Al-Mahayni et al.):** the abstract fits two constructs and reports a continuous-unit prediction. A useful next test would add chemically distinct mRNA constructs, independently measured particle-size distributions, and a blinded continuous-run validation over feed concentration, shear, and residence-time ranges. This would test whether fitted aggregation and breakage parameters transfer rather than merely refit.
- **Protein-design experimental utility (Zhu et al.):** PACK* is benchmarked computationally against MARK*. Prospective designs could be selected before measurement, then compared using blinded binding assays and structural checks, with runtime and uncertainty intervals reported alongside hit rates. That would test whether faster partition-function estimates preserve experimentally useful ranking.
- **Gene–morphology generalization (Beniwal et al.):** the gene-specific review covers 12 genes. Evaluation on independent institutions, additional genes and tissue types, with prespecified blinded clinician labels, could estimate how stable the evidence links are and whether they improve downstream spatial-transcriptomics assessment.
- **Stewardship policy realism (Lee and Liu):** the paper explicitly lacks hospital-data validation. A next step could replay policies on de-identified historical prescribing and microbiology data, test sensitivity to reward weights and resistance dynamics, then assess a constrained prospective silent-mode deployment before any interventional use. This is a research-validation proposal, not a treatment recommendation.

## Takeaway

The most concrete molecular result in this batch is a measured-data mRNA precipitation model; the strongest computational tools concern protein-design scoring and gene–morphology evidence. Several other contributions are simulations, theoretical models, or medical-imaging software tests. No candidate had recorded HF/HN attention in the supplied pool, so this should be read as a relevance-ranked snapshot—not a popularity claim—and none of these arXiv papers represents comprehensive biomedical coverage.

## Method and sources

- **Window:** daily announcement batch from 2026-11-27 19:00:00 UTC through 2026-11-30 19:00:00 UTC; announced 2026-12-01 01:00:00 UTC. This uses the latest batch, not a prior batch. Snapshot: 2026-12-01 03:07:58 UTC.
- **Candidate collection:** supplied signal file `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-01.signals.json`; its category set was `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, `physics.med-ph`. A broad arXiv API query over that exact category set and announcement interval returned nine candidates; eight were retained. The excluded candidate, *Pachinko*, is a general founder-outcome method and its record did not establish the molecular or biomedical application required for this report. All eight selected abstracts and metadata were checked against arXiv abstract pages.
- **Ranking:** no independent HF/HN attention matches were present (`with_attention: 0`); all retained scores are cross-list-only (0–3 cross-lists; scores 0.00–0.75). Scores are reported as supplied, not treated as popularity. The list is ordered by demonstrated fit to molecular biology/biomedicine, with cross-list breadth and concrete evaluation as supporting signals. A zero score means no external attention signal was found, not that a paper is unimportant. No prior-window comparison was available.
- **Unavailable source:** Semantic Scholar data were unavailable in the supplied collection (HTTP 400); a direct Graph API retry returned HTTP 429. Citation and influential-citation counts are therefore not used. HF and Hacker News collectors reported successful source retrieval, but no candidate-level matches. Exact-title web searches for selected papers did not surface relevant independent technical discussion.
- **Primary sources:** arXiv abstract pages linked above. The BSA-DB arXiv record gives *Antiviral Research* 256 (2026) 106575 and DOI `10.1016/j.antiviral.2026.106575`. No prior-window evidence was used. This arXiv-only snapshot is not a representative index of experimental biology or clinical preprints; many such papers appear on bioRxiv or medRxiv. The report is not a systematic review or clinical guidance.
