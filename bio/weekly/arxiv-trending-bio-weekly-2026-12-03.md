# arXiv Biology & Biomedicine — Weekly window ending 3 December 2026

## Headline

The 4 December 2026 announcement covers the weekly 26 November–3 December biology/biomedicine window: 84 candidates and 12 notable selections, led by computational molecular generation and design, with stochastic biochemical theory, DNA search, sequencing, and human T-cell regulation also represented. The spoken agenda moves from 3D molecular and protein models through DNA/RNA design and sequencing to glycan prediction and cell-state-dependent transcription. arXiv has no official trending chart; this is an inferred ranking from sparse attention signals and incomplete biomedical coverage, not a readership chart or a representative view of biology/medicine.

## Notable recent papers (ranked)

### 1. [MolGPF: A Periodic-Table-Wide Generative Pre-trained Flow Model for 3D Molecules](https://arxiv.org/abs/2612.00782)
- **Abstract:** The authors present an equivariant continuous–discrete flow model for generating 3D molecules across all 118 elements, including transition-metal bonding, trained on 4.86 million conformers.
- **Authors:** Shangqian Chen, Guojiang Zhao, Jiawen Wang, Jiankun Wang, Hongshuai Wang, Zhifeng Gao, Linfeng Zhang
- **arXiv:** `2612.00782v1` (published 2026-12-01T02:39:16Z; categories: `cs.AI`, `physics.chem-ph`, `q-bio.BM`)
- **Evidence for ranking:** 1.886 (citations component 1.386 + cross-list component 0.500); Semantic Scholar: 1 citation, 0 influential; 2 cross-lists. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** Across computational benchmarks, the authors report monotonic scaling gains, improved conditional generation for organometallic complexes and QM9 properties, and reduced inference cost versus selected baselines.
- **Caveat:** Evidence is computational (benchmark and quantum-chemistry evaluations), not experimental synthesis or biological activity; the authors note limitations for large organometallic complexes, incomplete element coverage in training data, and quadratic attention scaling.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** Molecular generative modeling, Quantitative methods

### 2. [Weakly reversible stochastic mass-action systems are positive recurrent](https://arxiv.org/abs/2611.36789)
- **Abstract:** The authors prove positive recurrence, non-explosion, and factorial-type stationary-tail bounds for finite weakly reversible stochastic mass-action reaction networks on each communicating class.
- **Authors:** Sibo Peng, Chen Deng, Yuntao Zou, Ruixuan Li
- **arXiv:** `2611.36789v2` (published 2026-11-27T01:54:09Z; revised 2026-12-03T10:58:14Z; categories: `math.PR`, `math.DS`, `q-bio.MN`)
- **Evidence for ranking:** 1.886 (citations component 1.386 + cross-list component 0.500); Semantic Scholar: 1 citation, 0 influential; 2 cross-lists. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** The theorem resolves a conjecture of Anderson and Kim; the authors also report Lean 4 formal verification of the factorial occupation bound and finite mean return time.
- **Caveat:** This is a mathematical result under the stated network and rate assumptions, not an empirical study of biochemical systems; the v2 comment says a coauthor was added, not that the theorem changed.
- **Announcement type:** revision, weekly announcement batch 2026-12-04
- **Themes:** Molecular & cell biology, Quantitative methods

### 3. [Weaving 3D Physics and Property Models on a Self-Improving Molecular Loom](https://arxiv.org/abs/2611.38107)
- **Abstract:** The authors introduce Loom, a modular molecular-design loop combining generators, property predictors, interatomic potentials, uncertainty estimates, and quantum-chemistry calibration.
- **Authors:** Shangqian Chen, Guojiang Zhao, Yu Zeng, Xinye Li, Hongshuai Wang, Zhifeng Gao, Linfeng Zhang
- **arXiv:** `2611.38107v2` (published 2026-11-27T03:38:19Z; revised 2026-12-03T08:20:40Z; categories: `cs.AI`, `q-bio.BM`)
- **Evidence for ranking:** 1.636 (citations component 1.386 + cross-list component 0.250); Semantic Scholar: 1 citation, 0 influential; 1 cross-list. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** On scaffold-disjoint OE62 and other computational evaluations, the authors report improved calibration, less surrogate reward hacking, and gains in blind hit yield during inner- and outer-loop optimization.
- **Caveat:** Evaluation includes benchmark and quantum-chemistry calculations, not synthesized compounds or measured biological activity; results depend on the selected predictors, quantum reference calculations, and generator benchmarks.
- **Announcement type:** revision, weekly announcement batch 2026-12-04
- **Themes:** Molecular generative modeling, Quantitative methods

### 4. [Biophysical Scaling Laws of Radiation Cell Death: Chromosome-Arm Targets, Genome-Size Amplification, Apparent Biphasic Recovery, and Multiscale Hierarchy](https://arxiv.org/abs/2611.37060)
- **Abstract:** The authors analytically reformulate a multi-target radiation cell-killing model to derive DNA-target length, genome-size scaling, and apparent recovery patterns from a single repair rate.
- **Authors:** Yuichiro Manabe, Yukitoshi Hirota, Yoko Akiyama, Fuminobu Sato
- **arXiv:** `2611.37060v1` (published 2026-11-27T08:22:14Z; categories: `physics.bio-ph`, `physics.med-ph`)
- **Evidence for ranking:** 1.636 (citations component 1.386 + cross-list component 0.250); Semantic Scholar: 1 citation, 0 influential; 1 cross-list. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** The analysis reuses a parameterization previously fitted to V79 split-dose data and published models, deriving proposed chromosome-arm-scale targets and predictions across radiobiological regimes without new fitting parameters.
- **Caveat:** This is a theoretical model analysis calibrated primarily against published V79 and model data, not a new cell experiment, animal study, or clinical radiotherapy evaluation; the proposed scaling predictions need independent experimental tests.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** Biomedical & translational medicine, Quantitative methods

### 5. [Intermittent Target Search on DNA with Broad Sliding-Time Distributions](https://arxiv.org/abs/2612.03103)
- **Abstract:** The authors use a first-passage renewal framework to analyze protein target search on DNA, showing theoretically how sliding-time distributions and unbinding affect search efficiency.
- **Authors:** Jitin Rajoria, Arnab Pal
- **arXiv:** `2612.03103v1` (published 2026-12-02T04:01:32Z; categories: `cond-mat.stat-mech`, `cond-mat.soft`, `physics.bio-ph`, `physics.chem-ph`, `q-bio.QM`)
- **Evidence for ranking:** 1.000, entirely the cross-list component (4 cross-lists); Semantic Scholar: 0 citations, 0 influential. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** The model derives mean and fluctuation relations independent of microscopic details and predicts a finite optimal detachment rate for anomalous subdiffusive sliding; ordinary diffusion's benefit depends on reattachment rate and DNA length.
- **Caveat:** The conclusions are theoretical and depend on the specified stochastic search framework; the paper does not report direct measurements of protein motion or target-finding in cells.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** DNA & genomics, Quantitative methods

### 6. [Pachinko: Inferring founder-level outcomes of biological interventions from aggregate counts](https://arxiv.org/abs/2611.39213)
- **Abstract:** The author derives calibrated identities for estimating founder-level intervention outcomes from aggregate counts while allowing dependent outcomes within a lineage.
- **Authors:** Shuoshuo Wang
- **arXiv:** `2611.39213v1` (published 2026-11-29T01:27:19Z; categories: `physics.bio-ph`, `math.PR`, `q-bio.PE`, `q-bio.QM`, `stat.ME`)
- **Evidence for ranking:** 1.000, entirely the cross-list component (4 cross-lists); Semantic Scholar: 0 citations, 0 influential. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** The paper evaluates finite-sample behavior in 5,800 synthetic two-arm experiments and states the assumptions needed for recovery, including independence between founders and a shared outcome law across exposure.
- **Caveat:** The experiments are synthetic and the author explicitly frames the result as a measurement framework, not an empirical biological mechanism; identification depends on calibrated reference channels and assumptions about seeding and exposure.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** Molecular & cell biology, Quantitative methods

### 7. [True Random Numbers as a Free By-Product of Routine DNA Sequencing](https://arxiv.org/abs/2612.06012)
- **Abstract:** The authors model the physical observation order of molecules in DNA-sequencing runs as a source of randomness and analyze bias and extractable min-entropy.
- **Authors:** Puru Sharma, Gary Yipeng Goh, Bin Gao, Milica Djuric-Jovicic, Djordje Jevdjic
- **arXiv:** `2612.06012v1` (published 2026-12-03T16:23:09Z; categories: `cs.IT`, `cs.CR`, `q-bio.BM`, `q-bio.GN`)
- **Evidence for ranking:** 0.750, entirely the cross-list component (3 cross-lists); Semantic Scholar: 0 citations, 0 influential. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** They report generators across sequencing platforms and a pairwise construction yielding about 0.5 bits per read, with a source model and security bound under a stated adversary model.
- **Caveat:** Passing statistical tests alone cannot establish unpredictability; security depends on the physical-source and adversary assumptions and would need independent operational validation across instruments and preparations.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** DNA & genomics, Quantitative methods

### 8. [Permuted Evolutionary Tuning Improves Protein Language Modeling for Variant Effect Prediction](https://arxiv.org/abs/2612.04304)
- **Abstract:** The authors continue-train a protein language model with a permuted homologous sequence denoising objective and evaluate zero-shot variant-effect prediction on ProteinGym.
- **Authors:** Saar Shoer, Etowah Adams, Robert Steele, Mohammed AlQuraishi
- **arXiv:** `2612.04304v1` (published 2026-12-02T18:38:22Z; categories: `cs.AI`, `cs.LG`, `q-bio.BM`, `q-bio.PE`)
- **Evidence for ranking:** 0.750, entirely the cross-list component (3 cross-lists); Semantic Scholar: 0 citations, 0 influential. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** They report Spearman correlation rising from 0.397 to 0.432 for substitutions and from 0.215 to 0.491 for insertions/deletions versus ProtT5; the indel score remains below PoET's 0.517 overall.
- **Caveat:** These are benchmark correlations for computational predictions, not prospective experimental tests of newly designed variants; results depend on ProteinGym task composition and evaluation splits.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** Biochemistry & proteins, Bioinformatics & sequence analysis

### 9. [GlycoGen: Glycan Structure Prediction with Crystallizing Flows](https://arxiv.org/abs/2611.40991)
- **Abstract:** The author presents a discrete flow-matching model and deterministic low-step sampler for predicting glycan structures directly from tandem mass spectra.
- **Authors:** Romain Lacombe
- **arXiv:** `2611.40991v1` (published 2026-11-30T12:02:33Z; categories: `q-bio.QM`, `cs.AI`, `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** 0.750, entirely the cross-list component (3 cross-lists); Semantic Scholar: 0 citations, 0 influential. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** On the 76,774-spectrum CandyCrunch v2 benchmark, the abstract reports 92.67% top-1 accuracy in 17 passes and 90.19% in one pass, 11.7 percentage points above GlycoBART with a reported 14–61× speedup.
- **Caveat:** Evaluation is benchmark-based and depends on the spectrum dataset and annotation/reference structures; the paper does not establish generalization to all glycomes or clinical interpretation. The arXiv comment reports NeurIPS 2026 acceptance, not a validation signal.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** Biochemistry & proteins, Bioinformatics & sequence analysis

### 10. [HydraFlow: A Controlled Comparison of Guidance Mechanisms for 5'UTR Design](https://arxiv.org/abs/2612.03343)
- **Abstract:** The authors compare six guidance strategies for discrete-flow generation of mRNA 5′UTRs, assessing both target-property alignment and distributional similarity.
- **Authors:** Jae-Won Lee, Sang-Heon Lee, Seungjin Choi, Hyunjin Shin
- **arXiv:** `2612.03343v1` (published 2026-12-02T07:51:21Z; categories: `q-bio.QM`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** 0.500, entirely the cross-list component (2 cross-lists); Semantic Scholar: 0 citations, 0 influential. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** On a closed-form synthetic benchmark and an MPRA library, predictor-guided methods report mean normalized Wasserstein-1 distances of 27–30% across mean ribosome load, minimum free energy, and GC content, versus about 43% for classifier-free guidance.
- **Caveat:** The reported comparison is specific to the models, targets, and assay-derived library; matching the measured property distribution does not itself establish improved protein expression or performance in other cell types.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** RNA & transcriptomics, Quantitative methods

### 11. [PACK*: Probably Approximately Correct Partition Function Estimation for Ensemble-Based Protein Design](https://arxiv.org/abs/2611.38486)
- **Abstract:** The authors introduce PACK*, a randomized importance-sampling method with finite-sample confidence intervals for partition functions used to score ensemble-based protein designs.
- **Authors:** Liyang Zhu, Jonathan D. Jou, Allen C. McBride, Bruce R. Donald
- **arXiv:** `2611.38486v1` (published 2026-11-28T03:48:39Z; categories: `q-bio.BM`, `cs.DS`, `q-bio.QM`)
- **Evidence for ranking:** 0.500, entirely the cross-list component (2 cross-lists); Semantic Scholar: 0 citations, 0 influential. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** Across 873 evaluations for 36 protein–ligand complexes, the reported median Spearman correlation with MARK* scores is 0.996; a 136-problem scaling benchmark derived from 38 complexes reports speedups up to three orders of magnitude.
- **Caveat:** The evidence concerns computed partition functions and binding scores, not experimentally measured binding or successful protein design; comparisons are to the named computational baseline and benchmark sets.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** Biochemistry & proteins, Quantitative methods

### 12. [Mediator kinase-module and SAGA core subunits reverse transcriptional control across human T cell states](https://arxiv.org/abs/2612.05256)
- **Abstract:** The author reanalyzes three human CD4+ T-cell perturbation studies and reports that Mediator and SAGA subunit loss can have opposite transcriptional effects in resting and stimulated cells.
- **Authors:** Amir Asiaee
- **arXiv:** `2612.05256v1` (published 2026-12-03T08:42:31Z; categories: `q-bio.MN`, `stat.AP`)
- **Evidence for ranking:** 0.250, entirely the cross-list component (1 cross-list); Semantic Scholar: 0 citations, 0 influential. No HF/HN engagement or code-star component recorded.
- **Claimed contribution:** The analysis reports 42 genes with opposite-direction effects, enhancer-remodeling and transcription-factor associations, and differences between MED12 loss and CDK8/19 inhibition.
- **Caveat:** This is a reanalysis, not a new perturbation experiment; the abstract does not give donor counts, and the reported mechanistic associations do not establish clinical effects or generalize to other cell contexts without replication.
- **Announcement type:** new submission, weekly announcement batch 2026-12-04
- **Themes:** Gene regulation & epigenetics, Molecular & cell biology

## Trending Research Themes

The strongest repeated cluster is computational molecular design: MolGPF and Loom build broader 3D generation/property-optimization systems, while PACK* accelerates ensemble protein-design scoring. These results use computational benchmarks and quantum or energy models; they are not independent experimental demonstrations of biological activity. A second cluster concerns sequence modeling and measurement: the variant-effect model evaluates protein sequence predictions on ProteinGym, HydraFlow compares RNA 5′UTR guidance methods against a synthetic benchmark and MPRA-derived library, and the sequencing-randomness paper treats physical read order as a possible entropy source. DNA target search adds a theoretical account of protein–DNA motion rather than a new assay. Finally, two papers center mechanistic/mathematical interpretation: the mass-action theorem gives a general stochastic-network result, while the T-cell reanalysis emphasizes state-dependent transcriptional effects. These are patterns in this selected corpus, not evidence of a field-wide shift.

## Open Problems and Research Directions

MolGPF and Loom both motivate validation beyond computational generation: test generated organometallic and drug-like candidates with independent synthesis, structural characterization, and property assays, while measuring scaffold-disjoint generalization and uncertainty calibration. The MolGPF authors specifically point to hapticity-aware representations, sparse attention for large complexes, and training coverage for currently underrepresented element families.

For PLM, HydraFlow, and GlycoGen, a useful next step is prospective evaluation on held-out proteins, cell types, glycan classes, and instrument runs, with matched baseline models and experimentally measured outcomes where applicable; for HydraFlow, separate property-target attainment from distributional fidelity and protein-expression measurements. These proposals extend the papers' benchmark boundaries rather than imply that computational gains transfer automatically.

The sequencing-randomness paper itself notes that statistical tests cannot prove unpredictability. Independent replication across instruments, library-preparation protocols, run sizes, and adversary knowledge, followed by a conservative entropy audit, would test the physical-source assumptions. The mass-action theorem's formal proof and the radiation-model scaling predictions likewise invite, respectively, continued verification of generality and targeted cell experiments across dose rates and cell/genome contexts.

## Notable shifts

Daily editions in the supplied rollup (1–4 December; rollup coverage starts 29 November) had already featured several selected entries: PACK* appeared twice (1 and 2 December), each time at best daily rank 1, making it the clearest recurrence; GlycoGen appeared once (2 December, best rank 2); HydraFlow once (3 December, best rank 2); True Random Numbers once (4 December, best rank 1); and the T-cell study once (4 December, best rank 3). Those daily appearances describe continuity only and were not added to the weekly signal scores or ranking.

## Takeaway

This window's measurable signal is thin: the selected leaders combine a small number of Semantic Scholar citations with cross-list breadth, while the rest are ordered mainly by cross-listing. The most repeated research direction is computational molecular and sequence design, but most reported gains remain benchmark- or model-based; the T-cell paper is a data reanalysis, and the biochemical network and radiation papers are mathematical/theoretical. Follow-up experimental and independent validation should determine which modeled gains translate to biological systems.

## Method and sources

- **Window:** weekly, 2026-11-26 19:00:00 UTC through 2026-12-03 19:00:00 UTC; the window's announcement is 2026-12-04 01:00:00 UTC (batch date 2026-12-04). Snapshot: 2026-12-05 13:35:43 UTC.
- **Candidate pool:** the supplied signals file contains 84 papers across `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`, plus relevant cross-lists. The configured arXiv query is `https://export.arxiv.org/api/query?search_query=cat:q-bio.BM+OR+cat:q-bio.GN+OR+cat:q-bio.MN+OR+cat:q-bio.SC+OR+cat:q-bio.CB+OR+cat:q-bio.TO+OR+cat:q-bio.QM+OR+cat:cs.BI+OR+cat:physics.med-ph&sortBy=submittedDate&sortOrder=descending&start=0&max_results=200`. Every selected paper was checked against its arXiv abstract page and metadata; the 12 entries above are a relevance-filtered selection, not a claim that the arXiv corpus or biomedical literature is complete.
- **Ranking:** began with the supplied candidate scores and score components; no new numeric score was invented. The collector's weights are HF upvotes 3, HN points 1.5, HN comments 1, citations 2, influential citations 1, code stars 0.5, and cross-lists 0.25. Its 84-candidate pool records `with_attention: 4`; none of these 12 had recorded HF upvotes, HN points/comments, or code-star components. The first four had one Semantic Scholar citation each and zero influential citations; the remaining selected papers had zero citations and zero influential citations. Scores for the latter group are from cross-list breadth only. Zero or low signal is not proof of low importance. Semantic Scholar citation counts are current totals at lookup, not gains during this week. All five collector sources (arXiv, Hugging Face, Hacker News, arXiv lookup, Semantic Scholar) reported status `ok`; none was unavailable.
- **Attention and continuity inputs:** [weekly signals JSON](/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2026-12-03.signals.json); [daily-edition rollup JSON](/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2026-12-05.rollup.json). Daily appearance counts are reported only as continuity, not ranking evidence.
- **Primary sources:** each entry links to its canonical arXiv abstract page; selected abstracts and category/version metadata were verified from arXiv records.
- **Citation corroboration:** Semantic Scholar Graph API batch lookup for each selected `arXiv:<id>` requested title, authors, year, citation count, influential-citation count, reference count, publication types, fields of study, and external IDs. No influential citations were returned for selected papers.
- **Interpretation:** computational predictions, mathematical models, assay-derived benchmarks, and human-cell perturbation reanalyses are labeled separately; none of these papers is presented as clinical practice-changing evidence.
