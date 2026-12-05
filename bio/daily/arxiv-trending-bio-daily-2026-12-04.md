# arXiv Biology & Biomedicine — 4 December 2026

## Headline

The latest available batch is the 4 December announcement (the supplied snapshot has no 5 December batch); it contains 14 eligible new submissions, of which six are selected here. The dominant pattern is computational sequence and transcriptome analysis, alongside human T-cell regulation and a small-cohort imaging method. Agenda: sequencing-derived randomness, DNA design, pan-cancer interpretation, state-dependent immune regulation, miRNA–protein prediction, and liver elastography. arXiv has no official trending chart; this is a relevance-ranked inference from sparse signals and incomplete biomedical coverage, not a readership ranking.

## Notable recent papers (ranked by relevance; attention evidence sparse)

### 1. [True Random Numbers as a Free By-Product of Routine DNA Sequencing](https://arxiv.org/abs/2612.06012)
- **Abstract:** The authors use the physical observation order of DNA molecules during routine sequencing as a potential source of randomness, and model biases to estimate extractable unpredictability.
- **Authors:** Puru Sharma, Gary Yipeng Goh, Bin Gao, Milica Djuric-Jovicic, Djordje Jevdjic
- **arXiv:** `2612.06012v1` (published 2026-12-03T16:23:09Z; categories: `cs.IT`, `cs.CR`, `q-bio.BM`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.75, entirely from three cross-lists (0.25 each); no HF upvotes, HN points/comments, or code stars were recorded. Semantic Scholar recheck: 0 citations and 0 influential citations (current totals, not period gains).
- **Claimed contribution:** The authors report generators for several sequencing platforms and a physical model of bias/dependence; a pairwise construction yields about 0.5 bits per read and is analyzed for min-entropy under a stated adversary model.
- **Caveat:** Passing statistical tests alone does not demonstrate unpredictability. Security bounds depend on the authors’ physical and adversary assumptions and, for the reported bound, on per-run measurement; the paper also flags endpoint and flow-cell security risks.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** DNA & genomics; Quantitative methods

### 2. [Prediction-to-Pathway Tracing: Explainable Pan-Cancer Classification and Biological Interpretation of Transcriptomic Profiles](https://arxiv.org/abs/2612.05830)
- **Abstract:** The authors test whether gene-attribution explanations of a pan-cancer RNA-seq classifier reflect model-dependent biology, using expression-matched controls, randomised models, enrichment, and feature replacement.
- **Authors:** Keniel Peart, Joanna Grundy
- **arXiv:** `2612.05830v1` (published 2026-12-03T14:43:14Z; categories: `cs.LG`, `q-bio.GN`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.50, entirely from two cross-lists (0.25 each); no HF upvotes, HN points/comments, or code stars were recorded. Semantic Scholar recheck: 0 citations and 0 influential citations (current totals, not period gains).
- **Claimed contribution:** On TCGA profiles spanning 33 tumour types, the authors report 93.1% test accuracy and show that enrichment alone also appears for expression-based and untrained-model controls; feature replacement better separates the trained model’s attributions from those controls.
- **Caveat:** The authors report limited stability across model configurations and that signatures largely reflect tissue identity rather than malignancy-specific programs. Sample-level splits could place samples from one TCGA participant in different splits, so participant-disjoint and external validation remain important.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis

### 3. [Mediator kinase-module and SAGA core subunits reverse transcriptional control across human T cell states](https://arxiv.org/abs/2612.05256)
- **Abstract:** Reanalysis of public human CD4+ T-cell perturbation datasets reports that loss of Mediator kinase-module or SAGA core subunits can reverse gene-expression effects between resting and stimulated states.
- **Authors:** Amir Asiaee
- **arXiv:** `2612.05256v1` (published 2026-12-03T08:42:31Z; categories: `q-bio.MN`, `stat.AP`)
- **Evidence for ranking:** Signal score 0.25, entirely from one cross-list; no HF upvotes, HN points/comments, or code stars were recorded. Semantic Scholar recheck: 0 citations and 0 influential citations (current totals, not period gains).
- **Claimed contribution:** The author reports state-dependent effects across three public human T-cell perturbation studies, with supporting chromatin, transcription-factor, cytokine, and apoptosis analyses; MED12 loss differed from CDK8/19 inhibition.
- **Caveat:** This is a reanalysis, not a new perturbation study. Donor counts are modest; activation-adjusted results are descriptive rather than causal mediation, and secretome/apoptosis assays covered MED12 knockout alone.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** Gene regulation & epigenetics; Molecular & cell biology; Omics & single-cell methods

### 4. [GPA: Generative Population Annealing for Test-Time Sequence Design with Pretrained Generative Models](https://arxiv.org/abs/2612.04555)
- **Abstract:** GPA uses annealed sequential Monte Carlo to guide frozen DNA generators with a frozen function predictor, evaluating sequence designs for enhancer and promoter benchmarks.
- **Authors:** Anirban Sarkar, Alejandra Duran, Peter K Koo
- **arXiv:** `2612.04555v1` (published 2026-12-02T19:34:56Z; categories: `q-bio.GN`, `cs.AI`)
- **Evidence for ranking:** Signal score 0.25, entirely from one cross-list; no HF upvotes, HN points/comments, or code stars were recorded. Semantic Scholar recheck: 0 citations and 0 influential citations (current totals, not period gains). The arXiv comment reports NeurIPS 2026 acceptance; this is status information, not an attention metric.
- **Claimed contribution:** The authors report computational competitiveness against inference-time, gradient, tree-search, and reward-fine-tuned methods, and characterize activity–fidelity trade-offs across DNA generator types.
- **Caveat:** All validation is computational. The paper itself notes that specialised baselines retain higher raw activity, accessibility, or diversity at their own operating points; predicted function does not establish biological activity.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Quantitative methods

### 5. [YMiRNet: Multimodal Transfer Learning for Data-Scarce miRNA-Protein Interaction Prediction](https://arxiv.org/abs/2612.04736)
- **Abstract:** YMiRNet combines miRNA sequence, protein evolutionary profiles, and contact maps to score miRNA–protein interaction examples after pretraining on a larger RNA-binding resource.
- **Authors:** Sasan Azizian, Elham Rastegari, Juan Cui
- **arXiv:** `2612.04736v1` (published 2026-12-02T23:13:47Z; categories: `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.00; no external attention component was found, which is not evidence of unimportance. Semantic Scholar recheck: 0 citations and 0 influential citations (current totals, not period gains). The arXiv comment reports IEEE BIBM 2026 acceptance, not a popularity signal.
- **Claimed contribution:** On an inherited held-out-example benchmark, the authors report accuracy 0.862, F1 0.868, and ROC-AUC 0.879, with modest ablation differences for pretraining, multimodal input, and attention fusion.
- **Caveat:** This evaluates example-level classification, not discovery or experimental confirmation of new interactions. The authors call for entity-disjoint evaluation and identify provenance and uncertainty questions in the underlying resources.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** RNA & transcriptomics; Biochemistry & proteins; Bioinformatics & sequence analysis

### 6. [Suppression of hepatic blood signal for high-resolution multifrequency MR elastography of the liver](https://arxiv.org/abs/2612.05822)
- **Abstract:** A liver MR elastography study combines a numerical phantom with paired acquisitions in 15 healthy volunteers to assess whether blood-signal suppression reduces vessel-related reconstruction artifacts.
- **Authors:** Yanglei Wu, Hossein S. Aghamiry, Jakob Schattenfroh, Carsten Warmuth, Yikun Wang, Lynn Savic, Rolf Reiter, Jing Guo, Ingolf Sack
- **arXiv:** `2612.05822v1` (published 2026-12-03T14:39:23Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.00; no external attention component was found, which is not evidence of unimportance. Semantic Scholar recheck: 0 citations and 0 influential citations (current totals, not period gains).
- **Claimed contribution:** The authors report that DANTE blood-signal suppression reduced vessel-affected areas by 29.6% at high frequencies and 25.9% at low frequencies in vivo, while low-frequency shear-wave speed and loss angle were about 9% lower with suppression.
- **Caveat:** The in-vivo sample comprised 15 healthy volunteers; this methods study does not establish diagnostic performance or clinical benefit. Low-frequency differences also indicate that suppression changes measured viscoelastic quantities, not just artifacts.
- **Announcement type:** new submission, 2026-12-04 announcement batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

## Trending Research Themes

These patterns describe this small selected batch, not a field-wide shift. First, sequence data and pretrained sequence models are used in distinct ways: the sequencing-randomness paper treats observation order as a physical signal, while GPA searches DNA designs under a frozen predictor. Second, the transcriptome papers emphasize context and controls: Prediction-to-Pathway Tracing tests explanation faithfulness against abundance and model controls, while the T-cell analysis reports regulation that changes with activation state. Third, translation spans very different evidence levels: YMiRNet and GPA are computational evaluations, whereas the liver MRE paper includes a numerical phantom and a small paired healthy-volunteer study. These are complementary examples, not independent validation of a shared method.

## Open Problems and Research Directions

- **Establish experimental function for generated sequences.** GPA’s benchmarks are computational. Follow-up could synthesize matched designs across reward temperatures and baselines, then compare predicted scores with independent reporter assays across held-out cell types and predictors.
- **Test whether transcriptomic explanations generalize beyond tissue identity.** The pan-cancer study reports unstable marker sets and sample-level splits. Participant-disjoint splits, external cohorts, and tasks that explicitly control tissue-of-origin signals would help distinguish tumour-specific signal from identity markers.
- **Replicate state-dependent T-cell effects prospectively.** The T-cell paper reanalyzes public datasets with modest donor counts and no new perturbation specimens. Independent donor-matched perturbations across resting and stimulated states, paired with single-cell RNA/protein or chromatin measurements, could test the reported reversals and distinguish within-state changes from shifts in cell composition.
- **Evaluate miRNA–protein scoring on unseen entities.** YMiRNet reports held-out examples and identifies entity-disjoint evaluation as a need. Cold-protein and cold-miRNA splits, transparent label provenance, calibrated ranking, and independent binding assays would better assess candidate discovery.
- **Assess imaging reproducibility and disease relevance.** The liver MRE results come from 15 healthy volunteers. Larger, independent cohorts could test repeatability across scanners and frequencies and determine how blood suppression affects measurements in relevant liver conditions; this would still require separate clinical-utility evaluation.

## Takeaway

This batch offers several technically relevant methods, but the supplied attention signals did not identify measurable HF/HN engagement, and follow-up Semantic Scholar totals were zero for all six selected papers. The list is therefore relevance-ranked, not a defensible popularity chart. Sequence-model predictions and transcriptomic analyses need independent biological validation; the liver imaging result is an early methods study, not clinical evidence.

## Method and sources

- **Window:** daily arXiv period 2026-12-02T19:00:00Z through 2026-12-03T19:00:00Z; announced 2026-12-04T01:00:00Z. Snapshot: 2026-12-05T03:11:06Z. The current date is 5 December; this report uses the latest batch present in the supplied snapshot, announced the prior day.
- **Configured categories:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`. A broad arXiv API query sorted by submission date returned 200 records (oldest returned 2026-11-18); all 14 records from the exact announcement window were within that page. The signal file also contains 14 candidates for that window.
- **Ranking:** Started from `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-04.signals.json` (generated 2026-12-05T03:08:55Z; 14 candidates; `with_attention: 0`). The signal weights include 0.25 per cross-list; selected scores were 0.75 (three cross-lists), 0.50 (two), 0.25 (one; two papers), and 0.00 (none; two papers). No selected candidate had HF-upvote, HN-point/comment, or code-star components. Since these inputs did not show external engagement, selection and ordering emphasize direct relevance and reported evidence; a zero score is not treated as lack of importance.
- **Citation corroboration:** The signal collector’s Semantic Scholar source failed with HTTP 429. A later Semantic Scholar Graph API batch query succeeded on 2026-12-05; all six selected papers returned 0 citations and 0 influential citations. These are current totals, not gains in this window. No citation-velocity claim is made.
- **Verification:** All six linked arXiv abstract pages returned HTTP 200 and were checked against arXiv API metadata. HTML full text was reviewed for the top three ranked papers (2612.06012, 2612.05830, 2612.05256). All six are new submissions in the 4 December batch. This report covers arXiv only; it is not representative of bioRxiv, medRxiv, or biomedical research as a whole.
- **Primary sources:** [arXiv API category query](https://export.arxiv.org/api/query?search_query=cat:q-bio.BM%20OR%20cat:q-bio.GN%20OR%20cat:q-bio.MN%20OR%20cat:q-bio.SC%20OR%20cat:q-bio.CB%20OR%20cat:q-bio.TO%20OR%20cat:q-bio.QM%20OR%20cat:cs.BI%20OR%20cat:physics.med-ph&sortBy=submittedDate&sortOrder=descending&start=0&max_results=200); [Semantic Scholar Graph API](https://api.semanticscholar.org/graph/v1/paper/batch).
