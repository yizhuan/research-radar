# Notable biology and biomedicine papers — arXiv announcement batch, 16 December 2026

This batch contains 16 relevant new submissions or revisions. The strongest recurring pattern is computational modeling and interpretable data methods alongside experimental platforms for molecular and cellular measurement. Agenda: sequence/structure prediction and omics tools, then experimental cell biology and biomedical applications. arXiv has no official trending chart; this is an inferred, relevance-ranked selection from incomplete biomedical coverage, not a readership ranking. No candidate had a recorded Hugging Face or Hacker News attention hit in the supplied signal pool.

## Top papers (ranked)

### 1. [Physics-informed diffusion model for reconstructing spatio-temporal cardiovascular flow](https://arxiv.org/abs/2612.23830)
- **Abstract:** CardioFlowGen uses a physics-informed diffusion model to generate distributions of flow fields in moving cardiovascular geometries from sparse velocity data and physical constraints.
- **Authors:** Dana Lavacot, Yuxuan Xu, Fanwei Kong
- **arXiv:** `2612.23830v1` (published 2026-12-15 06:18:53 UTC; categories: `physics.comp-ph`, `cs.LG`, `physics.flu-dyn`, `q-bio.QM`)
- **Evidence for ranking:** Supplied signal score 0.75, entirely from 3 cross-lists; strongest cross-list breadth in the pool. No HF/HN attention hit or citation evidence was recorded.
- **Claimed contribution:** The authors report reconstruction experiments in stationary and deforming vessels and anatomically realistic moving left ventricles, including held-out anatomies; their PDF describes comparisons with CFD references and sparse/synthetic measurements.
- **Caveat:** This is computational validation against reference simulations, not a patient study or validation against clinical outcomes; performance depends on available conditioning and boundary information.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 2. [BRUSH: Bottleneck Retrieval Using Stain-level Human-interpretable concepts](https://arxiv.org/abs/2612.23259)
- **Abstract:** BRUSH links chemical fragments to interpretable Cell Painting concepts to make molecule–cell-image retrieval inspectable and steerable.
- **Authors:** Sebastian Musiał, Michał Szymocha, Matthias Zeppelzauer, Bartosz Zieliński, Tomasz Danel, Dawid Rymarczyk
- **arXiv:** `2612.23259v1` (published 2026-12-14 19:58:16 UTC; categories: `cs.CV`, `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Supplied signal score 0.50, entirely from 2 cross-lists. No HF/HN attention hit or citation evidence was recorded.
- **Claimed contribution:** The authors report improved cross-modal retrieval against their baselines and concept-level attribution; on the synthetic FunnyCells benchmark with predefined causes, BRUSH recovers the planted fragment–phenotype links. The PDF reports results across three random seeds for retrieval metrics.
- **Caveat:** Synthetic causal recovery and interpretable retrieval do not establish that a retrieved fragment causes a real biological mechanism; validation is bounded by the evaluated screens and benchmarks.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Molecular & cell biology; Bioinformatics & sequence analysis

### 3. [Estimating counts and their uncertainty with generalized adjusted probabilistic classify and count](https://arxiv.org/abs/2612.23455)
- **Abstract:** GAPCC estimates class counts and uncertainty for score-defined subgroups under prior-probability shift by combining local estimates with a globally adjusted prevalence.
- **Authors:** Andrew Baumgartner, Jared C. Roach, Alexandra Ralevski, Sevda Molani, Qi Wei, Trust Odia, Noa Rappaport, Lance Pflieger, Leroy Hood, Peter Tarczy-Hornoch, Jennifer Hadlock
- **arXiv:** `2612.23455v1` (published 2026-12-14 23:39:40 UTC; categories: `stat.ME`, `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Supplied signal score 0.50, entirely from 2 cross-lists. No HF/HN attention hit or citation evidence was recorded.
- **Claimed contribution:** The authors report experiments on simulated and real data, with up to 15-fold lower RMSE on targeted subsets than comparison methods and near-nominal interval coverage for moderate-to-large subsets.
- **Caveat:** The authors' PDF reports degraded interval performance for smaller expected counts; the method estimates population counts and is not itself a diagnostic or a clinical decision rule.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Quantitative methods; Biomedical & translational medicine

### 4. [VesiBlot: Label-free proteoform profiling of individual extracellular vesicles](https://arxiv.org/abs/2612.23235)
- **Abstract:** VesiBlot combines microscale electrophoresis and surface-enhanced Raman spectroscopy to distinguish protein forms in individual extracellular vesicles.
- **Authors:** Yanjun Yang, Luyao Zhao, Yingchuan Zhang, Yaochao Zheng, Pouria Fattahi, Yao Yao, Wenxuan Zhong, Ping Ma, Leidong Mao, Kenan Song, Yong Teng, Yiping Zhao, Yang Liu
- **arXiv:** `2612.23235v1` (published 2026-12-14 19:37:25 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** No recorded HF/HN attention or citation signal (score 0.00); ranked for direct experimental relevance to single-vesicle protein measurements. Zero score is not evidence of low scientific importance.
- **Claimed contribution:** The authors profile proteins in small vesicles and large oncosomes from four head-and-neck cancer cell lines and report agreement for selected measurements with nanoflow cytometry.
- **Caveat:** The evidence is from a limited set of cell lines and analytes; the reported agreement for selected protein measurements does not establish performance in patient samples.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Biomedical & translational medicine

### 5. [Accelerated Yeast Hybridization Platform](https://arxiv.org/abs/2612.24103)
- **Abstract:** A micro-patterned spore-pairing and sorting workflow aims to increase throughput in non-GMO Saccharomyces cerevisiae hybridization.
- **Authors:** Matthias Le Bec, Eleonora Secchi, Lucio Isa
- **arXiv:** `2612.24103v1` (published 2026-12-15 09:43:23 UTC; categories: `physics.bio-ph`, `q-bio.QM`)
- **Evidence for ranking:** Supplied signal score 0.25, entirely from 1 cross-list; selected for direct experimental relevance. No HF/HN attention hit or citation evidence was recorded.
- **Claimed contribution:** The authors report over a thousand spore pairs per square millimetre and 96% hybridization among viable, compatible pairs, with microscopy, FACS sorting, and PCR used in the workflow.
- **Caveat:** The 96% denominator is viable, compatible pairs, not all spores; the abstract does not establish scale-up performance across diverse industrial strains.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Molecular & cell biology; Quantitative methods

### 6. [Redefining Sequencing Data Representation Enables Efficient Storage and Scalable Computational Omics](https://arxiv.org/abs/2612.23375)
- **Abstract:** FASTR losslessly couples nucleotide calls with quality scores to improve genomic sequencing data storage and processing efficiency.
- **Authors:** Adrian Tkachenko, Sepehr Salem, Zulal Bingol, Mohammed Nayeem Uddin, Ayotomiwa Ezekiel Adeniyi, Akshat Prasanna, Alexander Zelikovsky, Gagandeep Singh, Serghei Mangul, Can Alkan, Mohammed Alser
- **arXiv:** `2612.23375v1` (published 2026-12-14 22:09:22 UTC; categories: `cs.PF`, `q-bio.GN`)
- **Evidence for ranking:** Supplied signal score 0.25, entirely from 1 cross-list. No HF/HN attention hit or citation evidence was recorded.
- **Claimed contribution:** The authors report up to 4.42× smaller files without compression, up to 10× faster compression, and up to 3.33× faster round trips across eight compression tools and genomic formats.
- **Caveat:** These are benchmark claims; the abstract does not specify how representative the tested platforms and workloads are of production sequencing pipelines.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 7. [EPIC: Epitope-Paratope Interleaved Contact Learning for Antibody-Antigen Interface Prediction](https://arxiv.org/abs/2612.23929)
- **Abstract:** EPIC jointly predicts antibody–antigen residue contacts, paratopes, and epitopes from sequences using learned representations and predicted geometric features.
- **Authors:** Yijingxiu Lu, Yin Li, Wuyu Yang, Xinyu Chen, Tianyuan Wang
- **arXiv:** `2612.23929v1` (published 2026-12-15 07:34:47 UTC; categories: `cs.CE`, `q-bio.BM`)
- **Evidence for ranking:** Supplied signal score 0.25, entirely from 1 cross-list; arXiv comment says accepted by NeurIPS 2026 AI4DD. No HF/HN attention hit or citation evidence was recorded.
- **Claimed contribution:** The authors report best contact AUROC and recall on SAbDab2, an additional AsEP evaluation, and performance on paratope AUROC comparable to a sequence-only predictor.
- **Caveat:** EPIC trails methods using experimental structures in epitope ranking; outputs are computational predictions, not experimentally verified binding interfaces.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 8. [Free-Energy-Inspired Tokenization of Antibody-Antigen Complexes](https://arxiv.org/abs/2612.23719)
- **Abstract:** A structure tokenizer adds sequence- and structure-compatibility objectives intended to preserve antibody–antigen binding information in discrete representations.
- **Authors:** Junseok Lee, Yunhak Oh, Namkyeong Lee, Hyunchul Kim, Chanyoung Park
- **arXiv:** `2612.23719v1` (published 2026-12-15 04:43:27 UTC; categories: `q-bio.BM`, `cs.LG`)
- **Evidence for ranking:** Supplied signal score 0.25, entirely from 1 cross-list; arXiv comment says accepted by AAAI-27. No HF/HN attention hit or citation evidence was recorded.
- **Claimed contribution:** On the Rosetta AntibodyDesign benchmark, the authors report improvements in Binding-lDDT and DockQ, lower I-RMSD, and transfer of the learned tokens to downstream antibody modeling.
- **Caveat:** Benchmark improvements do not demonstrate experimentally improved antibody binding or therapeutic performance.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 9. [Traveling Wave Analysis of a Data-Informed Model of Tumor Invasion with Cell-Cell Interaction Mediated Phenotypic Switching](https://arxiv.org/abs/2612.23713)
- **Abstract:** A three-phenotype reaction–diffusion model explores how phenotype switching changes predicted tumor invasion waves, informed by time-course single-cell RNA-seq.
- **Authors:** Mubasher Rashid, Sabira Ali, B V Rathish Kumar, Malay Banerjee, Gopinath Sadhu, Mohit Kumar Jolly
- **arXiv:** `2612.23713v1` (published 2026-12-15 04:35:08 UTC; categories: `q-bio.CB`)
- **Evidence for ranking:** No recorded HF/HN attention or citation signal (score 0.00); included for its direct cancer-cell modeling and single-cell data connection. Zero score is not evidence of low scientific importance.
- **Claimed contribution:** The authors derive invasion-speed expressions for switching regimes and report agreement with numerical estimates, using single-cell time-course data from lung, prostate, and ovarian cancer cell lines to inform the model.
- **Caveat:** The invasion findings are mathematical-model results, not direct measurements of tumor invasion or clinical progression.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Molecular & cell biology; Omics & single-cell methods; Quantitative methods

### 10. [Identifying non-autonomous dynamics via hierarchical Koopman representations: Dynamical reorganization during sleep-state transitions](https://arxiv.org/abs/2612.23696)
- **Abstract:** KIND models time-varying dynamics and is applied to mouse EEG recordings to examine nonlinear reorganization across sleep-state transitions.
- **Authors:** Geonhee Ryu, Hyunmin Lee, Hiromasa Funato, Masashi Yanagisawa, Staci J. Kim, Hyukpyo Hong, Dae Wook Kim
- **arXiv:** `2612.23696v1` (published 2026-12-15 04:13:29 UTC; categories: `math.DS`, `q-bio.QM`, `stat.ML`)
- **Evidence for ranking:** Supplied signal score 0.50, entirely from 2 cross-lists. No HF/HN attention hit or citation evidence was recorded; ranked lower because the application is physiological/neuroscience rather than molecular biology.
- **Claimed contribution:** The authors report lower reconstruction error than baselines on simulated systems and a recurring non-autonomous pattern across two independent mouse EEG cohorts.
- **Caveat:** The sleep result is a computational analysis of mouse EEG and does not establish a clinical marker or a molecular mechanism.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Quantitative methods; Biomedical & translational medicine

### 11. [Statistical mechanics of the Krebs cycle reversal](https://arxiv.org/abs/2612.18089)
- **Abstract:** An open autocatalytic-ring model of the Krebs cycle predicts a smooth switch between reductive and oxidative circulation rather than a phase transition.
- **Authors:** Sahraoui Chaieb, Romain Attal
- **arXiv:** `2612.18089v2` (published 2026-12-11 07:25:24 UTC; categories: `cond-mat.stat-mech`, `physics.bio-ph`, `q-bio.MN`)
- **Evidence for ranking:** Added from the paginated arXiv last-updated query; v2 was revised inside the window. It was not scored in the supplied signal file; no candidate-level attention evidence is available.
- **Claimed contribution:** The authors use analytical arguments and a numerical parameter sweep to report a unique steady state and no hysteresis in this model, with reversal set by feed and leakage rates.
- **Caveat:** The conclusion is specific to a simplified theoretical reaction-cycle model; it is not experimental evidence that the biochemical Krebs cycle behaves this way in cells.
- **Announcement type:** revision, 2026-12-16 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 12. [Reclassification Is All You Missed: Surfacing Variant Reinterpretation Need in Online Health Communities at Population Scale](https://arxiv.org/abs/2611.07054)
- **Abstract:** PRISM screens public health-community posts for discussion of genetic variants later reclassified in ClinVar and drafts disclaimer-bearing outreach messages in a no-contact study.
- **Authors:** Kamalakkannan Ravi, Mengshu Nie, Annapurna Poduri, Cong Liu
- **arXiv:** `2611.07054v2` (published 2026-11-04 19:13:45 UTC; categories: `cs.CL`, `cs.AI`, `cs.CY`, `q-bio.GN`)
- **Evidence for ranking:** Added from the paginated arXiv last-updated query; v2 was revised inside the window and its arXiv comment reports acceptance at AAAI-27 AI for Social Impact. It was not scored in the supplied signal file; no candidate-level attention evidence is available.
- **Claimed contribution:** Across 3.9 million posts from 32 communities, the authors report 123 candidate classification differences; on 30 held-out message drafts, a clinician judged 27 factually grounded and 15 fit to send.
- **Caveat:** This was a no-contact dry run; a small draft-review set does not show that outreach is safe, effective, or appropriate in real clinical care.
- **Announcement type:** revision, 2026-12-16 batch
- **Themes:** DNA & genomics; Biomedical & translational medicine; Bioinformatics & sequence analysis

### 13. [The AKT1-MMP9 self-reinforcing pathological loop in neurological Long COVID](https://arxiv.org/abs/2612.23153)
- **Abstract:** A literature review proposes an AKT1–MMP9 molecular network for neurological Long COVID and adds exploratory analysis of a public PBMC transcriptomic dataset.
- **Authors:** Suvojit Hazra, Nilkanta Chakrabarti
- **arXiv:** `2612.23153v1` (published 2026-12-14 19:00:07 UTC; categories: `q-bio.MN`, `q-bio.NC`)
- **Evidence for ranking:** Supplied signal score 0.25, entirely from 1 cross-list. No HF/HN attention hit or citation evidence was recorded.
- **Claimed contribution:** The authors synthesize proposed signaling links and report preliminary peripheral transcriptomic support for an AKT1-associated inflammation-to-BBB/matrix pathway pattern.
- **Caveat:** The authors note that much supporting mechanistic evidence comes from non-CNS and non-COVID models; the PBMC analysis is hypothesis-generating and does not validate a CNS mechanism or treatment.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Molecular & cell biology; RNA & transcriptomics; Biomedical & translational medicine

### 14. [Cerebral Artery Wall Displacement and Strain from 4D MRI](https://arxiv.org/abs/2610.37253)
- **Abstract:** A registration-based kinematic pipeline estimates cerebral artery wall displacement and circumferential strain from 7 T 4D phase-contrast MRI.
- **Authors:** Anika Paul, Sjoerd B. Vos, Mostafa Jamshidian, Adam Wittek, Karol Miller
- **arXiv:** `2610.37253v2` (published 2026-10-27 13:52:06 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Added from the paginated arXiv last-updated query; v2 was revised inside the window. It was not scored in the supplied signal file; no candidate-level attention evidence is available.
- **Claimed contribution:** Across 17 datasets, the authors report sub-millimetre wall-normal displacement and estimate circumferential strain after correcting for bulk vessel motion.
- **Caveat:** The authors state that results are sensitive to segmentation, resampling, and registration choices and require future ground-truth verification.
- **Announcement type:** revision, 2026-12-16 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine; Quantitative methods

### 15. [A Differentiable Framework for Simultaneous Optimization of Catheter Positioning, Trajectory Curvature, and Dwell Times in HDR Brachytherapy](https://arxiv.org/abs/2612.23602)
- **Abstract:** A differentiable optimization framework jointly adjusts catheter paths and dwell times for high-dose-rate brachytherapy plans.
- **Authors:** Joseph B. Schulz, Bryan P. Bednarz, John M. Floberg, Kristin A. Bradley, Jordan M. Slagowski
- **arXiv:** `2612.23602v1` (published 2026-12-15 02:38:23 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** No recorded HF/HN attention or citation signal (score 0.00); included for direct relevance to treatment-planning methods. Zero score is not evidence of low scientific importance.
- **Claimed contribution:** In a proof-of-principle comparison using one prostate and one gynecologic case, the authors report fewer moving catheters at matched target coverage in the gynecologic case and changes in organ-at-risk dose metrics.
- **Caveat:** Two planning cases are insufficient to establish robustness, clinical benefit, or generalizability; this is not a treatment recommendation.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 16. [Experimental evaluation of silicon tracers as a method of online proton therapy monitoring](https://arxiv.org/abs/2612.23280)
- **Abstract:** A phantom experiment tests prompt-gamma detection from a silicon tracer as a possible monitor of proton-beam range shifts.
- **Authors:** Magdalena Kołodziej, Stephan Brons, Barbara Kołodziej-Czubacka, Katarzyna Rusiecka, Aleksandra Wrońska
- **arXiv:** `2612.23280v1` (published 2026-12-14 20:16:17 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** No recorded HF/HN attention or citation signal (score 0.00); included for direct experimental medical-physics relevance. Zero score is not evidence of low scientific importance.
- **Claimed contribution:** In a PMMA phantom with a tumour-mimicking insert, the authors report detecting a nominal 4-mm range shift as 2.65 ± 0.72 mm using the silicon prompt-gamma line.
- **Caveat:** This is a phantom experiment; the authors identify required count statistics and detector rate capability as limitations, and no patient monitoring performance is shown.
- **Announcement type:** new submission, 2026-12-16 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

## Trending Research Themes

- **Interpretable computational methods tied to biological measurements:** BRUSH connects molecular fragments with cell-image phenotypes; FASTR targets sequencing-data handling; EPIC and Free-Energy-Inspired Tokenization learn antibody–antigen representations. These are distinct modeling and infrastructure contributions, not evidence of a single validated pipeline.
- **From sparse signals to inferred biological states:** CardioFlowGen reconstructs flow fields from sparse measurements and constraints; GAPCC estimates subgroup counts under distribution shift; KIND models time-varying EEG dynamics. Each is an inference method with domain-specific validation boundaries.
- **Experimental resolution of molecular heterogeneity:** VesiBlot reports proteoform differences among individual vesicles, while the yeast platform measures hybridization and develops a higher-throughput sorting workflow. Both report laboratory experiments, but in different biological systems.
- **Translational physics remains preclinical:** The silicon-tracer work uses a phantom, and the brachytherapy optimizer uses two planning cases. Neither establishes patient benefit.

## Open Problems and Research Directions

- **External validation of inferred states:** CardioFlowGen could be tested on independently acquired patient 4D-flow MRI or other measured velocity fields across sites, with prespecified sparse-data conditions and calibration of uncertainty. GAPCC could be assessed on additional labeled datasets with small subgroup counts and strong distribution shift, reporting interval coverage by subgroup.
- **Test interpretability experimentally:** For BRUSH, prospectively perturb predicted chemical fragments and measure the corresponding cell phenotypes across replicate plates and laboratories. This would test whether concept-level explanations predict causal effects rather than only retrieval structure.
- **Establish single-vesicle assay robustness:** For VesiBlot, compare proteoform calls with orthogonal assays across more vesicle sources and donors, quantify detection limits and repeatability, and assess whether sample preparation changes apparent molecular-mass distributions.
- **Test generalization beyond benchmarks:** FASTR needs end-to-end evaluation across sequencing platforms and downstream tools; EPIC and the antibody tokenizer could be assessed on independent complexes with prospective biochemical binding assays. These would distinguish computational benchmark performance from practical biological utility.
- **Separate models from biology and care:** The Krebs-cycle reversal model invites direct biochemical measurements of cycle currents across controlled feed/leakage and CO₂ conditions. PRISM would require larger, independently adjudicated draft reviews and governance/consent work before any contact study; the current work is explicitly no-contact. These are research proposals, not clinical guidance.

## Takeaway

This batch is more notable for methods than for demonstrated external popularity: computational reconstruction, interpretable molecular–cell links, and data-efficient assays recur, while much of the strongest translational evidence remains in silico, benchmark-based, or phantom/preclinical. Treat the rankings as an evidence-limited reading list, not a measure of readership or clinical readiness.

## Method and sources

- **Window:** daily announcement batch; announcement at 2026-12-16 01:00 UTC. The selected batch covers submissions/updates from 2026-12-14 19:00 UTC through 2026-12-15 19:00 UTC. This is the latest batch, not a prior-day fallback. Snapshot: 2026-12-16 03:09:29 UTC.
- **Scope/query:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, `physics.med-ph`, plus cross-listed papers with a clear molecular, genomic, or biomedical contribution. The arXiv API was paginated by submission date and last-updated date; first 200 results in each query extended beyond the window. The update-date query added three in-window revisions missing from the supplied candidate file.
- **Pool and ranking:** 13 new submissions from the supplied signal pool plus 3 revisions found by API pagination; all 16 abstract pages were checked. HF and HN sources were available in the supplied collector, but no candidate had a recorded HF/HN attention hit. The supplied scores (0.75, 0.50, 0.25, or 0.00) are transparent weighted scores; for the scored papers in this batch their only component was cross-list breadth (3, 2, or 1). They are not readership measures. Zero means no external attention signal was found, not that a paper is unimportant. The three added revisions had no score in the supplied file. Semantic Scholar was unavailable (API returned HTTP 400), so citation totals and influential citations could not be checked. This is a relevance-ranked “Notable recent papers” list, not an official arXiv ranking.
- **Primary sources:** Each linked arXiv abstract page is the metadata and abstract source. PDF text for the top three was also examined for methods/results and evidence limits. The abstracts and papers are preprints; acceptance comments are reproduced only where arXiv lists them.
- **Coverage caveat:** arXiv is not representative of biomedical preprints; many experimental and clinical studies appear on bioRxiv or medRxiv. This report does not cover those repositories or the medical literature as a whole, and no purely clinical claim here should be read as practice-changing evidence.
