# arXiv Biology & Biomedicine — 4 December 2026

## Headline

Eight notable papers from the 4 December announcement batch: computational sequence and molecular design, context-dependent gene regulation, and methods that transfer across biological states or measurement scales. This report covers DNA design, human T-cell perturbations, RNA–protein scoring, spatial transcriptomics, molecular modeling, stochastic reaction networks, and fMRI. arXiv has no official trending chart; this is an inferred relevance ranking from sparse attention signals and incomplete biomedical coverage, not a measure of readership. No candidate had a detected Hugging Face or Hacker News engagement component; Semantic Scholar was unavailable. The highest supplied score (0.50) reflects cross-list breadth alone.

## Notable recent papers (ranked by demonstrated relevance)

### 1. [GPA: Generative Population Annealing for Test-Time Sequence Design with Pretrained Generative Models](https://arxiv.org/abs/2612.04555)
- **Abstract:** GPA uses annealed sequential Monte Carlo to steer frozen DNA generators with a frozen function predictor, evaluating enhancer and promoter designs through computational benchmarks.
- **Authors:** Anirban Sarkar, Alejandra Duran, Peter K Koo
- **arXiv:** `2612.04555v1` (published 2026-12-02T19:34:56Z; categories: `q-bio.GN`, `cs.AI`)
- **Evidence for ranking:** Signal-file score 0.25, entirely from one cross-list; no detected HF, HN, citation, or code-star component. The arXiv comment says accepted to NeurIPS 2026 (status, not popularity evidence).
- **Claimed contribution:** The authors report competitive computational results against inference-time and trained baselines across enhancer/promoter benchmarks; comparisons include activity–fidelity trade-offs, cross-oracle scoring, and a sequence audit. The paper reports no experimental validation.
- **Caveat:** All validation is computational; the authors note that held-out predictors and sequence audits do not establish biological activity or specificity. Some comparisons also use different generator backbones.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 2. [Mediator kinase-module and SAGA core subunits reverse transcriptional control across human T cell states](https://arxiv.org/abs/2612.05256)
- **Abstract:** The study reports that perturbing Mediator kinase-module or SAGA core subunits reverses expression effects between resting and stimulated human CD4+ T-cell states.
- **Authors:** Amir Asiaee
- **arXiv:** `2612.05256v1` (published 2026-12-03T08:42:31Z; categories: `q-bio.MN`, `stat.AP`)
- **Evidence for ranking:** Signal-file score 0.25, entirely from one cross-list; no detected HF, HN, citation, or code-star component. The abstract reports analysis across three public perturbation studies; this is relevance evidence, not a popularity signal.
- **Claimed contribution:** The author reports state-dependent expression changes across three public human CD4+ T-cell perturbation studies, with supporting chromatin, transcription-factor, cytokine, and apoptosis analyses. The paper distinguishes MED12 loss from CDK8/19 inhibition.
- **Caveat:** The author reports no new perturbation experiments; donor counts are modest, and some activation-adjusted analyses are descriptive rather than causal mediation. Secretome and apoptosis assays covered MED12 knockout alone.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Gene regulation & epigenetics; Molecular & cell biology; Biomedical & translational medicine

### 3. [Transferability of Spatiotemporal coVariance Neural Networks for Multiscale fMRI Analysis](https://arxiv.org/abs/2612.04584)
- **Abstract:** The authors test whether a covariance-based neural network trained at one brain-atlas resolution transfers to other resolutions for resting-state fMRI forecasting.
- **Authors:** Saurabh Sihag, Andrea Cavallo, Yucheng Zhu, Elvin Isufi, Gonzalo Mateos, Alejandro Ribeiro
- **arXiv:** `2612.04584v1` (published 2026-12-02T20:06:04Z; categories: `cs.LG`, `eess.SP`, `q-bio.QM`)
- **Evidence for ranking:** Signal-file score 0.50, entirely from two cross-lists; no detected HF, HN, citation, or code-star component. The arXiv comment notes an Asilomar 2026 presentation.
- **Claimed contribution:** A theorem gives a resolution-transfer bound under a shared continuous-limit assumption. In HCP resting-state fMRI, the authors trained on one participant at 314 regions and evaluated transfer across four atlas sizes in 819 participants; forecasting error and age associations persisted across scales.
- **Caveat:** This is a forecasting-method study, not clinical validation of an age biomarker. The network was trained on one participant, and the reported age associations are observational.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Medical physics & imaging; Quantitative methods

### 4. [YMiRNet: Multimodal Transfer Learning for Data-Scarce miRNA-Protein Interaction Prediction](https://arxiv.org/abs/2612.04736)
- **Abstract:** YMiRNet combines miRNA sequence, protein evolutionary profiles, and protein contact maps to score miRNA–protein interaction examples after pretraining on a larger RNA–protein resource.
- **Authors:** Sasan Azizian, Elham Rastegari, Juan Cui
- **arXiv:** `2612.04736v1` (published 2026-12-02T23:13:47Z; categories: `q-bio.QM`)
- **Evidence for ranking:** Signal-file score 0.00, meaning no external attention was found in the collected signals, not that the paper is unimportant. The arXiv comment says accepted at IEEE BIBM 2026; this is a status signal, not popularity evidence.
- **Claimed contribution:** On an inherited example-level test set of 3,605 labeled examples, the authors report accuracy 0.862, F1 0.868, and ROC-AUC 0.879, with smaller gains over sequence-only and concatenation ablations.
- **Caveat:** This is held-out-example classification, not validated candidate discovery or experimental interaction confirmation. The paper identifies absent cold-protein/cold-miRNA and external tests, unresolved label quality, and incomplete reproduction metadata.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** RNA & transcriptomics; Biochemistry & proteins; Bioinformatics & sequence analysis

### 5. [Resolving cell states in spatial transcriptomics with SCATTER](https://arxiv.org/abs/2611.34798)
- **Abstract:** SCATTER estimates spot-level cell-type proportions and cell-type-specific expression by combining spatial transcriptomic counts, neighboring spots, and annotated single-cell references.
- **Authors:** Lei Huang, Yun Gong, Weiqiang Lin, Lindong Jiang, Hui Shen, Chaoyang Zhang, Hong-Wen Deng
- **arXiv:** `2611.34798v2` (published 2026-11-25T17:50:26Z; latest revision 2026-12-02T21:29:05Z; categories: `q-bio.QM`)
- **Evidence for ranking:** Not in the six-paper signal pool, so no per-paper signal score is available. Ranked for direct relevance to spatial transcriptomics and a substantive v2 revision; this must not be read as a zero attention score.
- **Claimed contribution:** In six pseudo-spot benchmarks, the authors report higher within-cell-type spatial correlations than three comparators for 79.6–98.9% of eligible paired comparisons, then demonstrate applications in breast-cancer Xenium/Visium and multiple-sclerosis MERFISH datasets.
- **Caveat:** Most evidence is benchmark comparison or inferred expression, not perturbational validation. Inferred ligand–receptor pairs and neighborhood associations remain candidates rather than demonstrated mechanisms.
- **Announcement type:** revision (v2), 2026-12-04 batch
- **Themes:** Omics & single-cell methods; RNA & transcriptomics

### 6. [Weaving 3D Physics and Property Models on a Self-Improving Molecular Loom](https://arxiv.org/abs/2611.38107)
- **Abstract:** Loom combines molecular generators, property predictors, and interatomic potentials in a computational loop intended to improve generated 3D molecular candidates while limiting surrogate-model failure.
- **Authors:** Shangqian Chen, Guojiang Zhao, Yu Zeng, Xinye Li, Hongshuai Wang, Zhifeng Gao, Linfeng Zhang
- **arXiv:** `2611.38107v2` (published 2026-11-27T03:38:19Z; latest revision 2026-12-03T08:20:40Z; categories: `cs.AI`, `q-bio.BM`)
- **Evidence for ranking:** Not in the six-paper signal pool, so no per-paper signal score is available. Ranked for molecular-design relevance and a substantive v2 revision; no attention score is inferred.
- **Claimed contribution:** The authors report computational scaffold-disjoint benchmarks and quantum-chemistry calibration rounds, including reduced surrogate reward-hacking gaps and increased hit counts under their specified scoring pipeline.
- **Caveat:** These are computational molecular-generation and property-scoring results; they do not establish synthesis, biochemical activity, or therapeutic efficacy.
- **Announcement type:** revision (v2), 2026-12-04 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 7. [Weakly reversible stochastic mass-action systems are positive recurrent](https://arxiv.org/abs/2611.36789)
- **Abstract:** The authors prove positive recurrence for finite weakly reversible stochastic mass-action networks and bound stationary-distribution tails under the stated network assumptions.
- **Authors:** Sibo Peng, Chen Deng, Yuntao Zou, Ruixuan Li
- **arXiv:** `2611.36789v2` (published 2026-11-27T01:54:09Z; latest revision 2026-12-03T10:58:14Z; categories: `math.PR`, `math.DS`, `q-bio.MN`)
- **Evidence for ranking:** Not in the six-paper signal pool, so no per-paper signal score is available. Ranked for mathematical relevance to biochemical reaction networks and a v2 revision, not measured attention.
- **Claimed contribution:** The authors state that the result resolves the Anderson–Kim conjecture for finite weakly reversible networks; the proof includes a Lyapunov construction and reports formal verification of key arguments in Lean 4.
- **Caveat:** The theorem applies to the specified stochastic mass-action model and network class; its conclusions do not automatically describe every biochemical network or measured cell system.
- **Announcement type:** revision (v2), 2026-12-04 batch
- **Themes:** Molecular & cell biology; Quantitative methods

### 8. [Commitment depth and the lifetime of nearly irreversible decisions in stochastic reaction networks](https://arxiv.org/abs/2612.00935)
- **Abstract:** The paper studies how weak reverse reactions change exit-time scaling from nearly closed states in stochastic mass-action networks, deriving conditions for polynomial or exponential lifetimes.
- **Authors:** Sibo Peng, Chen Deng, Yuntao Zou, Ruixuan Li
- **arXiv:** `2612.00935v2` (published 2026-12-01T04:31:28Z; latest revision 2026-12-03T11:04:56Z; categories: `math.PR`, `math.DS`, `q-bio.MN`)
- **Evidence for ranking:** Not in the six-paper signal pool, so no per-paper signal score is available. Ranked for mathematical relevance to biochemical reaction networks and a v2 revision, not measured attention.
- **Claimed contribution:** The authors derive an epsilon-to-the-minus-depth mean-exit-time law under finite-neighborhood or stated structural/control conditions, and give counterexamples showing that the law can fail without such controls.
- **Caveat:** The scaling results depend on explicit network, recurrence, or excursion assumptions; they are mathematical results rather than measurements of biological decision lifetimes.
- **Announcement type:** revision (v2), 2026-12-04 batch
- **Themes:** Molecular & cell biology; Quantitative methods

## Trending Research Themes

These are recurring lines in this small, selected batch, not evidence of a field-wide shift. First, model-guided generation is being treated as a controlled search problem: GPA separates a frozen sequence generator from reward annealing, while Loom tries to constrain molecular-generation loops with physics and applicability checks. Both remain computational. Second, transfer across contexts or representations appears in distinct forms: the fMRI study transfers a model across atlas resolutions, YMiRNet transfers a multimodal classifier from RNA–protein examples to a smaller miRNA-associated set, and SCATTER estimates cell-specific expression from mixed spatial spots. Their evidence and validation settings differ, so they should not be treated as one validated approach. Third, biological systems are analyzed as state-dependent or stochastic: the T-cell study reports opposite perturbation effects across activation states, while the two reaction-network papers derive formal properties under different mathematical assumptions.

## Open Problems and Research Directions

- **Test sequence-design predictions experimentally.** GPA explicitly leaves validation computational. A next step is to synthesize matched candidate sets across reward temperatures and baselines, then measure activity, cell-type specificity, and sequence fidelity in independent MPRA experiments. Use held-out cell types and predictors to distinguish predictor transfer from measured function.
- **Separate cell-state effects from cohort and assay effects.** The T-cell paper integrates three public studies with modest donor counts and no newly generated perturbations. Prospective perturbations across resting and stimulated states, with more donors and matched single-cell RNA/protein or chromatin measurements, could test whether the reported direction switches replicate and clarify which effects are within-state versus compositional.
- **Evaluate molecular-interaction models on entities they have not seen.** YMiRNet's reported test is example-level and the authors identify missing cold-protein, cold-miRNA, homology-controlled, and external tests. Entity-disjoint evaluation with transparent negative-label provenance, calibration, and independent binding assays would better establish candidate-ranking utility.
- **Validate spatial and scale transfer outside the development settings.** SCATTER could be tested against independent spatial platforms and perturbation-grounded cell-state references; the fMRI transfer result could be repeated across scanners, cohorts, atlases, and acquisition sessions. These tests would establish robustness beyond the reported datasets, not clinical utility by themselves.
- **Connect mathematical conditions to curated reaction systems.** The two stochastic-network papers make assumptions central to their conclusions. Mapping those assumptions onto curated biochemical and gene-regulatory networks, then testing predicted recurrence or lifetime scaling in explicitly designed stochastic simulations, would clarify where the theorems apply and where additional conditions are required.

## Takeaway

The batch is notable for methods that manage transfer and model uncertainty, alongside one human T-cell analysis that emphasizes biological context. The signal file did not measure meaningful external engagement for these papers, and Semantic Scholar was unavailable, so this is a relevance-ranked snapshot—not a defensible claim about what arXiv readers found hottest. Computational predictions and mathematical guarantees remain distinct from experimental or clinical evidence.

## Method and sources

- **Window:** daily batch announced 2026-12-04T01:00:00Z; arXiv window 2026-12-02T19:00:00Z through 2026-12-03T19:00:00Z. Report snapshot: 2026-12-04T03:12:02Z. This uses the latest batch, not a prior announcement batch.
- **Configured category query:** `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`.
- **Candidate and ranking method:** started from `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-04.signals.json` (generated 2026-12-04T03:07:44Z; pool size 6). Its candidate scores were 0.50 for the fMRI paper (two cross-lists), 0.25 for GPA and the T-cell paper (one cross-list each), and 0.00 for the other three listed candidates. Those scores had no detected Hugging Face upvotes, Hacker News points/comments, Semantic Scholar citation, or code-star component. A broad arXiv API query returned 10 window-eligible records: six new submissions and four revisions; a second 200-record page contained no additional eligible records. Four substantive revisions missing from the signal pool were added and explicitly left without per-paper signal scores. Eight papers are included after verifying their abstract pages; two AAA submissions were excluded because their abstract pages returned HTTP 404 during retrieval. With attention evidence sparse, the list is titled “Notable recent papers” and ordered by biological relevance, reported evidence, and update status, not by a fabricated popularity score.
- **Source status:** Hugging Face and Hacker News collection status was `ok`, but no selected candidate carried an item-level engagement component. Semantic Scholar returned HTTP 400 and no citation counts were used. The `cs.BI` category `/new` listing returned HTTP 400; the broad API query was used for that category. This report covers arXiv only, not bioRxiv, medRxiv, or the biomedical literature as a whole.
- **Primary sources:** Each linked arXiv abstract page was checked. Full-text HTML was also reviewed for GPA, the T-cell study, the fMRI study, and YMiRNet. API and listing references: [arXiv API query](https://export.arxiv.org/api/query?search_query=cat:q-bio.BM%20OR%20cat:q-bio.GN%20OR%20cat:q-bio.MN%20OR%20cat:q-bio.SC%20OR%20cat:q-bio.CB%20OR%20cat:q-bio.TO%20OR%20cat:q-bio.QM%20OR%20cat:cs.BI%20OR%20cat:physics.med-ph&sortBy=submittedDate&sortOrder=descending&start=0&max_results=200); [arXiv recent listings](https://arxiv.org/list/q-bio.GN/recent).
