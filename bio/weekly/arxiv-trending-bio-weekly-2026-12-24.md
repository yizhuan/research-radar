# arXiv biology & biomedicine weekly report — 2026-12-25 announcement

12 papers in the weekly candidate window, led by methods for protein representations, genomic/biomolecular modeling, and biomedical measurement. Spoken agenda: start with a tractography result that dominates the available citation signal, then compare protein and chemistry tools with RNA, imaging, and DNA-storage methods. arXiv has no official trending chart; this is an inferred, evidence-ranked selection from a narrow arXiv corpus, which omits much experimental and clinical preprint activity published on bioRxiv, medRxiv, and elsewhere.

## Notable recent papers (inferred order)

### 1. [Reinforcement Tractography: a Hybrid Approach for Robust Segmentation of Complex Fiber Bundles](https://arxiv.org/abs/2612.32600)
- **Abstract:** The authors combine probabilistic pathway exploration with deterministic streamline tracking and conditional-random-field compartment assignment, evaluating against a realistic phantom and 88 Human Connectome Project test–retest scans.
- **Authors:** Ryan P. Cabeen, Arthur W. Toga
- **arXiv:** `2612.32600v1` (published 2026-12-19T21:42:24Z; categories: `cs.CV`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 5.380 (citation component 5.130; cross-list component 0.250); Semantic Scholar recorded 12 total citations and 0 influential citations, cross-list breadth 1. Citation velocity at the 2026-12-26 02:13:45Z signal snapshot was 1.939 citations/day (12 divided by 6.188 days); this is a current-total/age proxy, not citations gained during this week. No HF or HN item-level signal was attached.
- **Claimed contribution:** Authors report higher phantom accuracy and better topographic organization and scan–rescan reliability than the tested deterministic and probabilistic baselines.
- **Caveat:** The paper assumes one optimal fiber compartment per voxel and explicitly notes that broader comparison with other tractography algorithms is needed; this is a method evaluation, not clinical evidence.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 2. [Beyond the Update Boundary: Explanation Reproducibility in Clinical Time-Series Models](https://arxiv.org/abs/2612.38057)
- **Abstract:** On an audited MIMIC-IV ICU cohort spanning three eras, the authors compare seed-to-seed Integrated Gradients attribution stability for bounded and fully fine-tuned updates of a two-stream clinical model.
- **Authors:** Fatema Ferdous Tamanna, K. M. Merajul Arefin, Md Abdul Masud
- **arXiv:** `2612.38057v1` (published 2026-12-19T19:53:45Z; categories: `cs.LG`, `cs.AI`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 1.886 (citations 1.386; cross-lists 0.500); Semantic Scholar total citations 1, influential citations 0, cross-list breadth 2. Age-normalized citation velocity was 0.160/day at the signal snapshot. The arXiv page records acceptance to the AAAI 2027 AI4TS workshop (non-archival); no HF/HN item-level signal was attached.
- **Claimed contribution:** The authors report that attribution agreement can fall sharply as learning rate rises while AUROC changes little, and that freezing an encoder alone does not preserve its explanations; their MIMIC-IV analysis covers 2,124 vasopressor and 2,044 intubation incident stays in the final-era evaluation cohorts.
- **Caveat:** This is a retrospective, single-database model analysis, not evidence that explanations are clinically correct or that a model improves patient care; the authors call for external validation such as eICU.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 3. [AlphaSurf: On-the-Fly Surface Computations for Protein Representation Learning](https://arxiv.org/abs/2612.37254)
- **Abstract:** AlphaSurf uses a proxy surface derived from the boundary of an alpha-complex to avoid costly protein-surface triangulation while retaining useful geometry for learning.
- **Authors:** Victor Gertner, Frédéric Cazals, Vincent Mallet
- **arXiv:** `2612.37254v1` (published 2026-12-22T15:13:33Z; categories: `q-bio.BM`)
- **Evidence for ranking:** Signal score 1.386, entirely its citation component; Semantic Scholar recorded 1 total citation, 0 influential citations, and 0 cross-lists. Age-normalized citation velocity was 0.289/day at the signal snapshot. No HF/HN item-level signal was attached.
- **Claimed contribution:** The authors report surface generation in about 27 ms at roughly 1,300 vertices, competitive benchmark performance, and faster on-the-fly processing that enables data augmentation and learning from molecular-dynamics frames.
- **Caveat:** The evidence is computational and benchmark-based; it does not demonstrate experimentally improved protein design or binding. The paper notes that spectral preprocessing remains a bottleneck.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 4. [$χ_0$: Empirical Laws Guide Atomistic Modeling at Scale](https://arxiv.org/abs/2612.35451)
- **Abstract:** The authors introduce a graph-free atomistic model and empirical scaling rules for allocating data, model size, and compute across chemistry tasks.
- **Authors:** Eric Qu, Tobias Kreiman, Kelvin Lee, Atul Thakur, Yutong Bai, Aditi S. Krishnapriyan
- **arXiv:** `2612.35451v1` (published 2026-12-21T18:44:42Z; categories: `cs.LG`, `cond-mat.mtrl-sci`, `physics.chem-ph`, `physics.comp-ph`, `q-bio.BM`)
- **Evidence for ranking:** Signal score 1.000, all from cross-list breadth 4; Semantic Scholar citations 0 and influential citations 0. No HF/HN item-level signal was attached. A zero citation count here means no recorded citation attention, not lack of merit.
- **Claimed contribution:** Authors report one set of weights evaluated across molecules, catalysts, and materials, with distillation and rapid fine-tuning as routes to scale.
- **Caveat:** The reported results are model evaluations and computational demonstrations, not experimental confirmation of new biochemical findings; the biomedical relevance is molecular/atomistic rather than clinical.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Biochemistry & proteins; Quantitative methods

### 5. [Dynamic catalysis is the opposite of kinetic proofreading](https://arxiv.org/abs/2612.39970)
- **Abstract:** A stochastic model proposes that uncoordinated catalyst conformational changes can raise turnover using biochemical energy, with a speed–dissipation trade-off but no improvement beyond equilibrium selectivity limits.
- **Authors:** James B Wang, Akshit Goyal, Avi I. Flamholz
- **arXiv:** `2612.39970v1` (published 2026-12-23T21:05:15Z; categories: `q-bio.MN`, `cond-mat.dis-nn`, `cond-mat.stat-mech`, `physics.chem-ph`)
- **Evidence for ranking:** Signal score 0.750, all from cross-list breadth 3; Semantic Scholar citations 0 and influential citations 0. No HF/HN item-level signal was attached; the zero score/citation signal is not evidence of low scientific value.
- **Claimed contribution:** The authors' model predicts turnover enhancement from stochastic conformational switching, paid for by futile-cycle dissipation, and distinguishes this from kinetic proofreading's energy–selectivity relation.
- **Caveat:** This is a theoretical model; the proposed mechanism and its quantitative predictions need biochemical or catalytic experiments.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Biochemistry & proteins; Quantitative methods

### 6. [Tau2Braak: MRI-Free Tau-PET Braak Staging via Discrete Flow Matching for Alzheimer's Disease](https://arxiv.org/abs/2612.38638)
- **Abstract:** Tau2Braak predicts ordinal Braak stage from a single tau-PET scan by sampling plausible anatomy and averaging stage predictions, with disagreement used to flag cases for MRI review.
- **Authors:** Saurav Dosi, Wanbin Tan, Hassan Rivaz, Gloria Chiang, Amir H. Goldan
- **arXiv:** `2612.38638v1` (published 2026-12-23T09:06:13Z; categories: `cs.CV`, `cs.LG`, `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.500 from cross-list breadth 2; Semantic Scholar citations 0 and influential citations 0. This paper appeared in the 2026-12-24 daily edition at rank 3 (rollup appearances: 1). No HF/HN item-level signal was attached.
- **Claimed contribution:** The authors report 84.9% seven-stage and 89.6% four-class accuracy on 167 scans from two sites with five-fold cross-validation, plus no-retraining evaluations on ADNI4 and NACC.
- **Caveat:** Retrospective image-set results do not establish clinical readiness; cohort size, tracer and site mix, and independent prospective validation remain important boundaries.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Biomedical & translational medicine; Medical physics & imaging

### 7. [Post-hoc detection of AI-generated proteins from sequence alone](https://arxiv.org/abs/2612.38435)
- **Abstract:** ALIBI is an ensemble classifier intended to identify AI-generated protein sequences without requiring generator-side watermarking.
- **Authors:** Jonathan R. Ouyang
- **arXiv:** `2612.38435v1` (published 2026-12-23T06:46:41Z; categories: `q-bio.BM`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.500 from cross-list breadth 2; Semantic Scholar citations 0 and influential citations 0. It appeared in the 2026-12-24 daily edition at rank 1 (rollup appearances: 1). No HF/HN item-level signal was attached.
- **Claimed contribution:** The author reports high detection rates at specified false-positive thresholds on held-out sequences from several design models, plus tests on other model families and designed PDB entries.
- **Caveat:** These are sequence-benchmark results, not validation of a deployed biosecurity screen; changing generators, sequence distributions, or adversarial strategies could alter false-positive and detection rates.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine

### 8. [OligoBench: Benchmarking Foundation Models for Biological Feature Discovery in Oligonucleotide Design](https://arxiv.org/abs/2612.36282)
- **Abstract:** OligoBench tests whether general-purpose foundation models can derive useful target-transcript features for predicting ASO and siRNA activity without receiving binding sites or activity labels.
- **Authors:** Pedram Hosseini, Alexander J. Kral, Poorya Hosseini
- **arXiv:** `2612.36282v1` (published 2026-12-22T05:01:23Z; categories: `cs.AI`, `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.500 from cross-list breadth 2; Semantic Scholar citations 0 and influential citations 0. It appeared in the 2026-12-23 daily edition at rank 1 (rollup appearances: 1). No HF/HN item-level signal was attached.
- **Claimed contribution:** Across four ASO/siRNA activity datasets, the authors report that model-derived target-context features improve fixed downstream predictors over oligonucleotide-only baselines.
- **Caveat:** This is a feature-discovery benchmark, not a wet-lab test of newly designed oligonucleotides or a clinical efficacy study; performance may depend on dataset composition and the fixed predictors.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis

### 9. [Non-parametric diffusion models for proteins](https://arxiv.org/abs/2612.37480)
- **Abstract:** OracleDiff builds protein structures by retrieving and averaging local fragments from known structures during diffusion, avoiding neural-network training for the denoiser.
- **Authors:** Wujie Wang, Junhao Xiong, Liam Bai, Rian Kormos, John Ingraham, Gevorg Grigoryan
- **arXiv:** `2612.37480v1` (published 2026-12-22T17:00:00Z; categories: `cs.LG`, `q-bio.BM`, `stat.ML`)
- **Evidence for ranking:** Signal score 0.500 from cross-list breadth 2; Semantic Scholar citations 0 and influential citations 0. No HF/HN item-level signal was attached.
- **Claimed contribution:** Authors report CPU-scale backbone sampling and extensions to motif scaffolding, unseen topologies, and all-atom sequence/side-chain design without retraining.
- **Caveat:** Novelty, designability, and structural plausibility are computational claims; experimental folding, stability, and function are not established by the abstract's reported evaluations.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 10. [Towards Image-Oriented Supervision via Gene Expression Deconvolution](https://arxiv.org/abs/2612.40632)
- **Abstract:** The method uses spatial-transcriptomics and single-cell RNA-seq deconvolution as weak supervision to estimate cell-type proportions from H&E image patches.
- **Authors:** Emanuele Carelli, Kazuya Nishimura, Hajime Nagahara
- **arXiv:** `2612.40632v1` (published 2026-12-24T09:07:21Z; categories: `cs.CV`, `q-bio.GN`, `q-bio.TO`)
- **Evidence for ranking:** Signal score 0.500 from cross-list breadth 2; Semantic Scholar citations 0 and influential citations 0. It appeared in the 2026-12-25 daily edition at rank 2 (rollup appearances: 1). No HF/HN item-level signal was attached.
- **Claimed contribution:** The authors report improved performance over adapted baselines on three public datasets using visually coherent gene-to-image categories, consistency regularization, and a proportion-aware ensemble.
- **Caveat:** The training targets are inferred proportions rather than direct cell-level ground truth; performance depends on the deconvolution and tissue-label assumptions.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Omics & single-cell methods; Biomedical & translational medicine

### 11. [A four-branch contrastive learning framework for metabolite identification from tandem mass spectra](https://arxiv.org/abs/2612.30890)
- **Abstract:** QuadCoMS jointly aligns four molecular and tandem-mass-spectrum representations to retrieve metabolite structures from spectra.
- **Authors:** Manuel Ruiz-Botella, Jordi Capellades, Roger Giné, Oscar Yanes, Marta Sales-Pardo, Roger Guimerà
- **arXiv:** `2612.30890v1` (published 2026-12-18T14:46:36Z; categories: `cs.LG`, `cs.AI`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.500 from cross-list breadth 2; Semantic Scholar citations 0 and influential citations 0. No HF/HN item-level signal was attached.
- **Claimed contribution:** On the held-out MassSpecGym formula-constrained benchmark, authors report Recall@1 25.9%, Recall@5 53.8%, and Recall@20 78.4%, and a data-driven peak vocabulary that does not require precursor formula annotations.
- **Caveat:** Benchmark retrieval metrics do not by themselves establish metabolite identity in untargeted biological samples; orthogonal standards or experimental confirmation remain important.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 12. [Beezy: A Hybrid DNA Storage Architecture for Strand Order Recovery](https://arxiv.org/abs/2612.40309)
- **Abstract:** Beezy combines sequence payload features, short headers, and a digital position map to recover the ordering of DNA-storage strands.
- **Authors:** Guanjin Qu, Tao Han, Huaming Wu
- **arXiv:** `2612.40309v1` (published 2026-12-24T04:46:54Z; categories: `cs.IR`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.250 from cross-list breadth 1; Semantic Scholar citations 0 and influential citations 0. It appeared in the 2026-12-25 daily edition at rank 5 (rollup appearances: 1). No HF/HN item-level signal was attached.
- **Claimed contribution:** Authors report full recovery of an image file in vitro at 7× sequencing depth and in simulation at 11× depth with 10% combined insertion/deletion/substitution errors; their 45.45% nucleotide-saving estimate is a calculation for a 48-nt strand budget.
- **Caveat:** The in-vitro demonstration is a limited file-recovery test, and the storage-efficiency calculation excludes primers and error-correction redundancy.
- **Announcement type:** new submission, weekly announcement window announced 2026-12-25
- **Themes:** DNA & genomics; Quantitative methods

## Trending Research Themes

- **Protein representation and generation are being optimized for data and compute efficiency.** AlphaSurf targets surface-construction cost; OracleDiff replaces a trained denoiser with fragment retrieval; χ₀ targets scaling of atomistic models. ALIBI addresses provenance screening for designed sequences. All are computational contributions; the papers do not collectively establish experimental protein function or a general shift toward one design paradigm.
- **Biology-aware inference is moving across modalities.** OligoBench evaluates transcript-context feature discovery for oligonucleotides; image-oriented supervision maps molecular cell-type proportions onto H&E patches; QuadCoMS aligns spectra and molecular structure. Their evidence is benchmark-based, and the labels/tasks differ, so these are parallel method directions rather than independent validation of one approach.
- **Reliability and measurement boundaries remain central in biomedical ML.** Reinforcement Tractography evaluates fiber-bundle accuracy and repeatability; Beyond the Update Boundary measures seed sensitivity in clinical explanations; Tau2Braak tests PET-only staging against expert labels and other cohorts. They study different data and endpoints, and none establishes clinical utility.
- **Molecular mechanisms and storage offer smaller, distinct signals.** Dynamic catalysis proposes a testable stochastic mechanism without biochemical validation; Beezy combines simulated error tolerance with an in-vitro DNA-storage demonstration. They do not support a broader field-wide trend by themselves.

## Open Problems and Research Directions

- **Test generality beyond the evaluated setting.** For Reinforcement Tractography, compare additional probabilistic and deterministic algorithms and acquisition protocols, as the authors caution; for Tau2Braak, evaluate prospectively across sites, tracers, and scanners with prespecified abstention/MRI-referral rules.
- **Connect computational protein results to biological outcomes.** For AlphaSurf and OracleDiff, assess whether speed gains preserve performance on independent protein–protein interaction, binding, and design tasks, then validate selected designs with structural and functional assays. For ALIBI, test held-out and adaptively generated sequences, calibration at operationally low false-positive rates, and robustness to sequence distribution shifts.
- **Validate data-derived features and supervision against independent measurements.** For OligoBench, test model-generated features on prospective oligonucleotide assays and new target transcripts; for image-oriented supervision, compare inferred proportions with matched pathology annotations or orthogonal spatial assays across tissues and laboratories; for QuadCoMS, confirm candidate metabolites with standards or orthogonal analytical methods.
- **Probe the modeled mechanisms directly.** For dynamic catalysis, measure turnover and energy dissipation under controlled conformational switching in a biochemical or catalytic system, and test whether increased speed trades off against selectivity as predicted.

## Takeaway

The strongest measurable attention signal is an unusually high Semantic Scholar citation total for the tractography paper, but overall external-attention coverage is thin. The more defensible weekly picture is a set of technically varied methods—protein geometry and generation, biological feature learning, and imaging/model reliability—with validation boundaries that remain substantial. Zero or sparse signal scores should be read as missing attention evidence, not as evidence of low importance.

## Method and sources

- **Window:** weekly candidate interval 2026-12-17 19:00:00 UTC through 2026-12-24 19:00:00 UTC; announcement timestamp 2026-12-25 01:00:00 UTC (announcement date 2026-12-25). This uses the supplied weekly signal file's window. Snapshot time: 2026-12-26 02:13:45 UTC (`generated_at` in that file). It is therefore a weekly window ending with the 2026-12-25 announcement, not a live count through the snapshot time.
- **Candidate categories:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`, with cross-listed papers retained where their primary contribution is clearly biomedical or molecular.
- **Pool and ranking:** the supplied collector traversed 115 arXiv candidates; selection began from that pool and verified each selected primary arXiv abstract page. We use the supplied score and components plus Semantic Scholar totals, cross-list breadth, and relevance. Because only three selected candidates had nonzero Semantic Scholar citation signals and there were no attached HF/HN item signals, the list is titled “Notable recent papers,” not presented as a measured popularity chart. Signal scores are collector outputs, not an official arXiv ranking. Citation counts are totals at collection, not citations gained in the week. The citation-velocity figures above divide those totals by days since first submission, floored at one day.
- **Unavailable signals:** Hugging Face collection failed with HTTP 400; those upvotes are unavailable, not zero. Hacker News collection succeeded (76 items), but no item-level HN points/comments were attached to these selected candidates. Semantic Scholar collection succeeded for 115 records; all selected papers have 0 influential citations in the supplied snapshot. Absence of an attached HN signal or zero attention score is not evidence that a paper is unimportant.
- **Daily-edition continuity:** the supplied rollup covers daily reports dated 2026-12-21 through 2026-12-25. Six of these twelve selected papers had already appeared: OligoBench (Dec 23, rank 1), ALIBI (Dec 24, rank 1), Tau2Braak (Dec 24, rank 3), image-oriented gene-expression supervision (Dec 25, rank 2), Dynamic catalysis (Dec 25, rank 4), and Beezy (Dec 25, rank 5). Each had one appearance; none recurred across daily editions. This continuity evidence did not determine the weekly ordering.
- **Primary sources:** individual arXiv abstract pages linked in each entry. Signal snapshot: `/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2026-12-24.signals.json`. Daily rollup: `/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2026-12-26.rollup.json`. PDF/source text was checked for the three highest-signal papers where practical.
- **Coverage boundary:** this is an arXiv-only report, not a comprehensive biology or clinical literature scan. Purely clinical preprints are not practice-changing evidence, and no patient-specific medical advice is offered.
