# arXiv Biology & Biomedicine Weekly — 2026-12-18 announcement, 11 notable papers

The 2026-12-18 announcement closes this weekly window with 11 selected papers spanning protein/cell imaging, molecular generation, immune-receptor prediction and biochemical modeling. The strongest recorded collector scores come from cross-list breadth, not measured engagement; no independent attention or citation signal was available for these candidates. Spoken agenda: how well do new computational representations and models connect to controlled cell or molecular experiments? arXiv has no official trending chart, this is an inferred relevance-weighted ranking from sparse signals, and arXiv incompletely covers biomedical research; many clinical and experimental preprints instead appear on bioRxiv or medRxiv.

## Notable recent papers

### 1. [MisLocus: A single-cell imaging benchmark for protein mislocalization](https://arxiv.org/abs/2612.29218)
- **Abstract:** MisLocus is a single-cell imaging benchmark with about 3.3 million images of 250 reference proteins and 1,291 variants for evaluating representations on protein mislocalization and related annotation tasks.
- **Authors:** Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan, Anne E. Carpenter, Shantanu Singh, Runxi Shen
- **arXiv:** `2612.29218v1` (published 2026-12-17T17:33:38Z; categories: `cs.CV`, `cs.AI`, `cs.LG`, `q-bio.QM`, `q-bio.SC`)
- **Evidence for ranking:** Collector score 1.00, entirely 4 cross-lists (0.25 each); no per-paper HF, HN or citation component was recorded. This is category breadth, not measured popularity.
- **Claimed contribution:** The authors compare 19 image representations across detection, agreement with variant annotations and localization tasks. They report no single representation leads every axis; fine-tuned SubCell performs best in direct embedding retrieval, while supervised classifiers are more similar across representations.
- **Caveat:** The benchmark uses one cell line (U2OS), microscope configuration and overexpression assay; the paper also notes incomplete and imperfect clinical and visual reference labels. It is not a clinical variant-classification validation.
- **Announcement type:** new submission, 2026-12-18
- **Themes:** Molecular & cell biology; Omics & single-cell methods

### 2. [FragBART: fragment-masked denoising for molecular generation with SAFE](https://arxiv.org/abs/2612.17958)
- **Abstract:** FragBART pretrains an encoder-decoder molecular generator on fragment-based SAFE strings, testing whether masking whole chemical fragments improves generation and fragment completion.
- **Authors:** Ajay MNV Penmatsa, Neerav Kaushal
- **arXiv:** `2612.17958v1` (published 2026-12-11T04:19:23Z; categories: `cs.LG`, `cs.CE`, `cs.CL`, `q-bio.BM`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 1.00, entirely 4 cross-lists (0.25 each); no per-paper HF, HN or citation component was recorded. Daily continuity: featured once on 2026-12-14 at rank 5.
- **Claimed contribution:** Across a 75-model, 25-corruption-setting comparison, the authors report 21% more genuinely novel molecules and 61% fewer reproduced training molecules than a matched SAFE decoder-only model, with no detectable corrected FCD difference.
- **Caveat:** The full-text reconstruction tests find withheld fragments recovered only 5–19% of the time and complete molecules almost never reconstructed; the authors conclude the objective acts more like a whole-molecule prior than reliable fragment infilling. This is computational generation, not experimentally tested molecular activity.
- **Announcement type:** new submission, 2026-12-14
- **Themes:** Biochemistry & proteins; Quantitative methods

### 3. [Continual evolution of TCR-pMHC binding prediction with a multi-agent virtual dry-wet loop](https://arxiv.org/abs/2612.19276)
- **Abstract:** Agentic-TPH links literature curation, predictor updates and candidate recommendation in a continually updated computational workflow for T-cell receptor–peptide-MHC binding.
- **Authors:** Yuyan Zhang, Yiling Zhou, Xinyuan Zhu, Jiadong Lu, Xinting Hu, Fuli Feng
- **arXiv:** `2612.19276v1` (published 2026-12-11T19:05:25Z; categories: `cs.AI`, `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Collector score 0.50, entirely 2 cross-lists (0.25 each); no per-paper HF, HN or citation component was recorded. Daily continuity: featured 2026-12-15 at rank 1.
- **Claimed contribution:** The authors report a cross-species paired TCR-pMHC dataset 3.15 times the largest published comparator, relative AUROC gains of 13.2% on an external benchmark and 22–29% on closely related unseen peptides, plus 44.3% mean top-100 target recall in researchers’ subsequent studies.
- **Caveat:** The PDF discussion says sequence-only predictions remain near chance when test peptides differ by three or more residues from training examples. The reported benchmarks and target-recall analysis do not establish prospective, blinded functional validation of predicted T-cell responses.
- **Announcement type:** new submission, 2026-12-15
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine

### 4. [PeptSol: An Open Benchmark for Organic-Solvent Solubility of Protected Peptide Intermediates](https://arxiv.org/abs/2612.22369)
- **Abstract:** PeptSol is a benchmark of 1,388 protected-peptide solubility observations for evaluating molecular models relevant to liquid-phase peptide synthesis.
- **Authors:** Alexander Arjun Lobo, Marc Saouda, Urvi Awasthi, Leonid Zhukov
- **arXiv:** `2612.22369v1` (published 2026-12-14T14:39:31Z; categories: `cs.LG`, `physics.chem-ph`, `q-bio.BM`)
- **Evidence for ranking:** Collector score 0.50, entirely 2 cross-lists (0.25 each); no per-paper HF, HN or citation component was recorded.
- **Claimed contribution:** The authors report parent-peptide-held-out macro-F1 values of 0.843 and 0.824 for PeptideCLM-2 on two corpus variants; under a shared XGBoost head, no tested encoder established an improvement over fingerprints with explicit descriptors.
- **Caveat:** 92.5% of observations come from one historical research programme, limiting evidence for transfer to other sources, chemistries or laboratory protocols.
- **Announcement type:** new submission, 2026-12-15
- **Themes:** Biochemistry & proteins; Quantitative methods

### 5. [Inferring cell-cell signaling interaction by integrating spatiotemporal dynamics of gene expression and cell morphology](https://arxiv.org/abs/2612.18157)
- **Abstract:** A computational framework combines single-cell expression, spatial constraints and 3D morphology to infer candidate ligand-receptor signaling events during C. elegans embryogenesis.
- **Authors:** Yixuan Chen, Hongli Wang, Guoye Guan
- **arXiv:** `2612.18157v1` (published 2026-12-11T08:33:41Z; categories: `q-bio.QM`, `q-bio.CB`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.50, entirely 2 cross-lists (0.25 each); no per-paper HF, HN or citation component was recorded. Daily continuity: featured 2026-12-14 at rank 2.
- **Claimed contribution:** The authors identify 126 putative signaling pairs involving 29 candidate receptor cells, combining reporter profiles covering 412 genes with a transcriptomic dataset covering more than 20,000 genes.
- **Caveat:** These are computationally inferred candidates in a developmental case study, not experimentally confirmed ligand-receptor interactions; the paper frames them as targets for verification.
- **Announcement type:** new submission, 2026-12-14
- **Themes:** Molecular & cell biology; DNA & genomics; Omics & single-cell methods

### 6. [Statistical mechanics of the Krebs cycle reversal](https://arxiv.org/abs/2612.18089)
- **Abstract:** An open autocatalytic-ring model analyzes whether reversal of Krebs-cycle current is a nonequilibrium phase transition or a smooth crossover.
- **Authors:** Sahraoui Chaieb, Romain Attal
- **arXiv:** `2612.18089v2` (published 2026-12-11T07:25:24Z; revised 2026-12-15T04:34:05Z; categories: `cond-mat.stat-mech`, `physics.bio-ph`, `q-bio.MN`)
- **Evidence for ranking:** Collector score 0.50, entirely 2 cross-lists (0.25 each); no per-paper HF, HN or citation component was recorded. The supplied daily rollup featured it twice (2026-12-14 and 2026-12-16), best daily rank 7; this recurrence is continuity evidence, not a popularity measure.
- **Claimed contribution:** Under the specified model, the authors prove a unique steady state at fixed drive and report no coexistence or hysteresis; the modeled current reversal is a smooth crossover.
- **Caveat:** This is a theoretical and numerical result under particular network and rate assumptions, not a new measurement of metabolic flux in cells. It should not be read as resolving all biological contexts of Krebs-cycle reversal.
- **Announcement type:** revision, 2026-12-16
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

### 7. [Vibrational Probe-Enabled Metabolic Imaging with MIP](https://arxiv.org/abs/2612.23112)
- **Abstract:** This review-style overview describes mid-infrared photothermal imaging with isotope and bioorthogonal vibrational probes for following metabolic processes in space and time.
- **Authors:** Sydney O. Shuster, Caitlin M. Davis
- **arXiv:** `2612.23112v1` (published 2026-12-14T18:37:00Z; categories: `q-bio.BM`, `physics.bio-ph`, `q-bio.SC`)
- **Evidence for ranking:** Collector score 0.50, entirely 2 cross-lists (0.25 each); no per-paper HF, HN or citation component was recorded.
- **Claimed contribution:** The authors summarize prior MIP applications to isotope-labeled lipogenesis and protein synthesis, as well as bioorthogonal probes for enzyme activity, and outline extensions to nucleic-acid and carbohydrate metabolism.
- **Caveat:** The abstract presents a field overview of prior studies and future possibilities rather than a new comparative experiment or systematic evidence synthesis; its examples are not new validation from this preprint.
- **Announcement type:** new submission, 2026-12-16
- **Themes:** Molecular & cell biology; Biochemistry & proteins

### 8. [Frozen RNA Foundation Models Already Generalize: On-Policy Iterative Refinement with Vizsla](https://arxiv.org/abs/2612.25654)
- **Abstract:** Vizsla combines frozen RNA foundation-model representations, thermodynamic pairing probabilities and on-policy refinement to predict RNA secondary structure.
- **Authors:** Qunbo Zhou
- **arXiv:** `2612.25654v1` (published 2026-12-16T00:02:34Z; categories: `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Collector score 0.25, entirely 1 cross-list (0.25); no per-paper HF, HN or citation component was recorded.
- **Claimed contribution:** On 18,718 RNAs from held-out CHANRG families, authors report that on-policy distillation improves F1 as refinement rounds increase; on longer RNAs, the abstract reports a 28-fold reduction in pseudoknot false-positive rate and gains over named baselines in family-held-out tests.
- **Caveat:** Evidence is benchmark-based computational structure prediction; the abstract does not report new biochemical structure determination or experimental validation of predicted folds.
- **Announcement type:** new submission, 2026-12-17
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis

### 9. [Dynamic survival modelling of live-cell imaging data: time-varying effects of syntaxin on the residence time of insulin granules at the membrane](https://arxiv.org/abs/2612.25521)
- **Abstract:** A dynamic time-to-event analysis of live-cell imaging estimates how syntaxin levels vary with insulin-granule docking and undocking over time.
- **Authors:** Giuliana Cortese, Huong T. Phan, Fabio Scarpa, Nikhil R. Gandasi, Sebastian Barg, Morten Gram Pedersen
- **arXiv:** `2612.25521v1` (published 2026-12-15T21:34:32Z; categories: `q-bio.QM`, `stat.AP`)
- **Evidence for ranking:** Collector score 0.25, entirely 1 cross-list (0.25); no per-paper HF, HN or citation component was recorded.
- **Claimed contribution:** The authors report a time-varying stabilizing association between syntaxin and granule undocking, strongest in the first minute after granules appear at the membrane, and robustness to image-analysis parameter choices.
- **Caveat:** The abstract does not give cell/event counts or an independent replication cohort; this is a live-cell analysis, not evidence of clinical outcomes or a demonstrated therapeutic effect.
- **Announcement type:** new submission, 2026-12-17
- **Themes:** Molecular & cell biology; Biochemistry & proteins; Quantitative methods

### 10. [Accelerated Yeast Hybridization Platform](https://arxiv.org/abs/2612.24103)
- **Abstract:** A capillarity-assisted micro-patterning platform pairs yeast spores to promote cross-mating and automate hybrid isolation.
- **Authors:** Matthias Le Bec, Eleonora Secchi, Lucio Isa
- **arXiv:** `2612.24103v1` (published 2026-12-15T09:43:23Z; categories: `physics.bio-ph`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.25, entirely 1 cross-list (0.25); no per-paper HF, HN or citation component was recorded. Daily continuity: featured 2026-12-16 at rank 5.
- **Claimed contribution:** The authors report more than 1,000 spore pairs per square millimetre and 96% hybridization among viable, compatible pairs; PCR confirmed outbred hybrids from a homothallic parental line.
- **Caveat:** This is a laboratory platform demonstration; the abstract does not establish industrial-strain performance, long-term phenotype stability or scale-up in production settings.
- **Announcement type:** new submission, 2026-12-16
- **Themes:** Molecular & cell biology; Biochemistry & proteins

### 11. [Scalable and universal biomolecular inverse folding with ComplexMPNN](https://arxiv.org/abs/2612.27676)
- **Abstract:** ComplexMPNN is a joint inverse-folding model for protein, RNA and DNA sequences in complexes, with the authors reporting both benchmark improvements and selected experimental tests.
- **Authors:** Yijie Zhang, Pengcheng Li, Yanyi Wang, Lingdong Shen, Tongyue Xu, Wenjie Yan, Qi Liu, Dongxu Zhang, Jue Wang, Tang Liu, Shaohua Ma, Asher Qin, Odin Zhang, Conghui He, Hongmei Wang, Jinren Ni, Mathieu Blanchette, Cheng Tan
- **arXiv:** `2612.27676v1` (published 2026-12-17T17:33:38Z; categories: `q-bio.BM`)
- **Evidence for ranking:** Collector score 0.00 with no recorded score components or cross-lists. This is not evidence of low scientific value: the paper is directly relevant to biomolecular design and the supplied daily rollup featured it on 2026-12-18 at rank 1. Daily placement is continuity context, not a weekly attention signal.
- **Claimed contribution:** The authors report improved sequence recovery and refolding across monomer and complex benchmarks; experimental tests identified rhodopsin designs with pigmentation and zinc-finger designs with DNA-binding activity.
- **Caveat:** The abstract reports selected experimental tests but does not establish broad performance across biomolecular families or prospective utility for designed protein-nucleic-acid recognition pairs.
- **Announcement type:** new submission, 2026-12-18
- **Themes:** Biochemistry & proteins; DNA & genomics; RNA & transcriptomics

## Trending Research Themes

- **Representations and inverse folding span molecules, proteins and nucleic acids.** FragBART tests fragment-level molecular generation; PeptSol supplies a narrow solubility benchmark; Vizsla addresses RNA folds; ComplexMPNN jointly designs protein/RNA/DNA sequences; and Agentic-TPH targets TCR-pMHC recognition. These methods use distinct tasks and benchmarks, so they do not constitute a single validated design pipeline.
- **Cellular imaging is being paired with richer biological context.** MisLocus benchmarks variant-linked localization phenotypes; the C. elegans signaling work combines expression, lineage and morphology; the insulin-granule study uses time-varying survival analysis; and the MIP review surveys vibrational-probe imaging. Evidence ranges from a curated image benchmark to inferred interactions and prior-study review, not interchangeable forms of experimental validation.
- **Molecular models are being checked against experiments, but within bounded settings.** Yeast hybridization reports direct mating and PCR checks; ComplexMPNN reports selected rhodopsin and zinc-finger tests; MisLocus includes replicated microscopy; and the Krebs-cycle paper is theoretical. The corpus therefore mixes laboratory observations with computational and mathematical claims rather than indicating one field-wide shift.

## Open Problems and Research Directions

- **Test transfer beyond narrow datasets and assays (limitations stated by the authors, with proposed synthesis).** MisLocus identifies its single-cell-line, microscope and overexpression scope; PeptSol notes that 92.5% of its records come from one historical programme; Vizsla is evaluated on specified RNA family benchmarks. A follow-up could hold out imaging laboratories and instruments, collect protected-peptide solubility from independent synthesis programmes, and test RNA predictions on newly solved structures with family- and length-stratified splits.
- **Measure design success prospectively rather than relying on proxy scores (author-stated limits plus synthesis).** FragBART's weak fragment reconstruction and Agentic-TPH's near-chance sequence-only results for more distant peptides expose limits of benchmark generalization, while ComplexMPNN reports encouraging but selected experimental checks. A blinded prospective panel could pre-register targets, include sequence- and structure-distant cases, and compare predicted sequences with measured binding, expression, fold or activity using matched negative controls.
- **Turn inferred cellular mechanisms into perturbation tests (synthesis).** The 126 C. elegans signaling pairs remain putative, and the Krebs reversal result is model-based. Targeted ligand/receptor perturbations with lineage-resolved reporters could test selected signaling edges; controlled isotope-tracing or flux measurements across redox and carbon-dioxide conditions could test whether observed cellular flux follows the Krebs model's predicted smooth crossover.

## Takeaway

This week's arXiv biology/biomedicine pool offers useful benchmark, modeling and experimental-platform work, but the attention data do not support a genuine popularity ranking. The clearest next step is broader, independent validation: across cell lines and chemical sources for benchmarks, and in blinded experiments for designed molecular interactions.

## Method and sources

- **Window:** weekly submissions or revisions from 2026-12-10T19:00:00Z (inclusive) to 2026-12-17T19:00:00Z (exclusive). The closing arXiv announcement batch was 2026-12-18 at 01:00:00Z. Signals snapshot generated 2026-12-19T02:13:29Z.
- **Candidate corpus:** supplied signals file reports 89 candidates from the configured query `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`; its arXiv lookup count was 86. The 11 selected records were each checked against their arXiv abstract page; the top three PDFs were also extracted and read for results/discussion limitations.
- **Ranking:** all 11 signal scores and components were checked in the supplied candidate file. `with_attention` was 0: the score values used here derive only from the collector's cross-list component (weight 0.25 per additional arXiv category). Thus score 1.00 means four cross-lists, 0.50 two, and 0.25 one; none is an engagement or citation count. Within those ties, selection and ordering emphasize direct relevance and the evidence reported. A zero score is not proof of low importance.
- **Unavailable signals:** Hugging Face collection failed (HTTP 400); Semantic Scholar collection failed (HTTP 429), so citation totals and influential-citation metrics were unavailable, not zero. Hacker News collection completed (86 records), but the selected candidates had no per-paper HN points/comments attached in the supplied signal entries. No independent technical discussion was used to rank these papers.
- **Daily continuity:** the supplied rollup covers daily report dates 2026-12-14, 15, 16 and 18. Of these selections, daily editions already featured FragBART (Dec 14, rank 5), the cell-cell signaling paper (Dec 14, rank 2), TCR-pMHC (Dec 15, rank 1), the Krebs-cycle paper (Dec 14 and 16, best rank 7), yeast hybridization (Dec 16, rank 5) and ComplexMPNN (Dec 18, rank 1). Krebs-cycle reversal was the only selected paper to recur. The other five selected papers were absent from the rollup. These appearances are continuity context; weekly ordering uses this window's signals and relevance.
- **Sources:** primary signal file `/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2026-12-17.signals.json`; continuity rollup `/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2026-12-19.rollup.json`; primary arXiv abstract pages linked in each entry. Semantic Scholar and Hugging Face were unavailable for this snapshot; no citation totals or per-paper HF signals are asserted.
