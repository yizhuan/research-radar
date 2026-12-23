# Biology & biomedicine on arXiv — 23 December 2026

Seven notable papers from today’s announcement batch, led by RNA-context modeling and computational methods for molecular and biomedical data. This is a relevance-ranked selection rather than a measured popularity chart: arXiv has no official trending chart, the attention signals were sparse, and arXiv covers only part of biomedical research (many clinical and experimental preprints appear on bioRxiv or medRxiv).

Window: 2026-12-21 19:00–2026-12-22 19:00 UTC; batch announced 2026-12-23 01:00 UTC. This is today’s batch, not a prior announcement batch. Snapshot: 2026-12-23 03:08:33 UTC.

## Notable recent papers (ranked by relevance)

### 1. [OligoBench: Benchmarking Foundation Models for Biological Feature Discovery in Oligonucleotide Design](https://arxiv.org/abs/2612.36282)
- **Abstract:** OligoBench tests whether foundation models can discover useful target-transcript context for predicting ASO and siRNA activity, reporting improved downstream test-set correlations over oligonucleotide-only baselines across four datasets.
- **Authors:** Pedram Hosseini; Alexander J. Kral; Poorya Hosseini
- **arXiv:** `2612.36282v1` (published 2026-12-22 05:01:23 UTC; categories: `cs.AI` (primary), `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Signal-file score 0.50, entirely from two cross-lists (0.25 each); no Hugging Face or Hacker News candidate match. This indicates category breadth, not measured popularity.
- **Claimed contribution:** The authors introduce an executable-feature benchmark in which models see an oligonucleotide and its full target transcript, then return features evaluated by fixed predictors; their four-dataset results improve on oligonucleotide-only baselines.
- **Caveat:** The main comparisons use random splits, where measurements of a gene can occur in both train and test; the authors identify gene-disjoint evaluation as a needed comparison. This is predictive benchmarking, not wet-lab validation of newly designed molecules.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis; Quantitative methods

### 2. [Exploring multicellular regulatory networks with a multi-agent AI system](https://arxiv.org/abs/2612.35868)
- **Abstract:** MCRN-agent combines paired imaging-based spatial transcriptomics and scRNA-seq with multiple imputations, spatial signaling models, curated resources, and literature reasoning to prioritize ligand–receptor links associated with target programs in breast cancer and Alzheimer’s disease.
- **Authors:** Xiao Xiao; Jiashu He; Sizhuang He; Shiyang Zhang
- **arXiv:** `2612.35868v1` (published 2026-12-21 21:18:32 UTC; categories: `q-bio.QM` (primary))
- **Evidence for ranking:** Signal-file score 0.00; no external-attention or cross-list component was recorded. A zero score is not evidence of low importance.
- **Claimed contribution:** The authors report a workflow that tests candidate interactions across imputation and signaling-model combinations, then assembles database and literature evidence for two disease case studies.
- **Caveat:** These are computationally prioritized associations, not causal findings. The authors note imputation uncertainty, possible correlated errors, uneven literature/database coverage, and the need for spatially resolved perturbation experiments.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Omics & single-cell methods; Molecular & cell biology; Bioinformatics & sequence analysis

### 3. [Investigation on the radiobiological effects of BNCT for the construction of an accelerator-based BNCT facility](https://arxiv.org/abs/2612.36520)
- **Abstract:** The study uses Geant4-DNA simulations to estimate boron-neutron-capture-therapy-related DNA double-strand breaks and compares weighted damage estimates with available experimental data.
- **Authors:** Laura Bagnale; Ian Postuma; Silva Bortolussi; Francesca Fede; Lorenzo Manti; Valerio Vercesi; Dimitris Visvikis; Serena Fattori; Konstantinos P. Chatzipapas
- **arXiv:** `2612.36520v1` (published 2026-12-22 08:15:20 UTC; categories: `physics.med-ph` (primary))
- **Evidence for ranking:** Signal-file score 0.00; no external-attention or cross-list component was recorded. A zero score is not evidence of low importance.
- **Claimed contribution:** The authors model separate radiation components and cellular source regions, report minimal contribution from extracellularly generated particles and a moderate secondary-proton contribution, and state that weighted damage estimates agree with available experimental data.
- **Caveat:** This is radiobiological modeling with experimental comparison, not evidence of patient benefit or treatment effectiveness; predictions depend on the modeled radiation field and boron distribution.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** DNA & genomics; Medical physics & imaging; Biomedical & translational medicine

### 4. [Sparse Triangular Solves on the Genotype Representation Graph at Wafer Scale](https://arxiv.org/abs/2612.36239)
- **Abstract:** Kakuro maps compressed genotype-graph traversals and PCA to a Cerebras wafer-scale processor, with the authors reporting 11.5–18.3× faster computation of 30 principal components than an NVIDIA GH200 baseline on evaluated graphs.
- **Authors:** Arman Margarian; Jefferson Zhou; Zenchang Sun; Yifan Li; Qingyao Sun; Luk Burchard; Max Xiaohang Zhao; Giulia Guidi
- **arXiv:** `2612.36239v1` (published 2026-12-22 04:02:43 UTC; categories: `cs.DC` (primary), `q-bio.GN`)
- **Evidence for ranking:** Signal-file score 0.25, from one cross-list; no Hugging Face or Hacker News candidate match. This is category breadth, not popularity evidence.
- **Claimed contribution:** The authors co-design graph traversal and a Lanczos PCA eigensolver for wafer-resident data; evaluation covers simulated genotype graphs and Chromosome 1 of the public 1000 Genomes panel, while a cycle model predicts held-out-graph solve times with at most 1.5% error.
- **Caveat:** The speedups are hardware- and workload-specific computational results, not a biological discovery. The evaluation uses simulated cohorts and public 1000 Genomes data rather than operational private biobank workloads.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Quantitative methods

### 5. [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086)
- **Abstract:** MicroAgent uses physics-informed, reinforcement-guided configuration search to adapt self-supervised diffusion-MRI quantification, with reported improvements across accelerated acquisition settings and a phantom evaluation.
- **Authors:** Jialan Zheng; Zihan Li; Xun Yuan; Mingxuan Liu; Ziang Wang; Kasidit Annmahapong; Hongjia Yang; Yifei Chen; Rui Li; Yi Liao; Haibo Qu; Ziyu Li; Qiyuan Tian
- **arXiv:** `2612.36086v1` (published 2026-12-22 01:18:18 UTC; categories: `physics.med-ph` (primary), `cs.LG`)
- **Evidence for ranking:** Signal-file score 0.25, from one cross-list; no Hugging Face or Hacker News candidate match. This is category breadth, not popularity evidence.
- **Claimed contribution:** The authors report lower DTI metric errors across four heterogeneous accelerated settings, lower evaluated NODDI errors on CHCP, a qualitative fivefold-accelerated tumor-data result, and over 70% lower phantom DTI errors than their skill-free agent.
- **Caveat:** The tumor result is qualitative and the paper evaluates reconstruction/quantification metrics, not diagnosis, prognosis, or clinical outcomes.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Biomedical & translational medicine; Medical physics & imaging; Quantitative methods

### 6. [Anatomical--Functional Perforator Correspondence Measurement by Multimodal DIRT--CTA Fusion in DIEP Flap Planning](https://arxiv.org/abs/2612.36212)
- **Abstract:** In a prospective 20-patient cohort, the authors map dynamic infrared thermography (DIRT) rewarming hotspots to CT-angiography perforators, reporting 65.2% mean patient-level sensitivity at a 30 mm correspondence tolerance and expert-review agreement in 75 of 83 evaluations.
- **Authors:** Warre Clarys; Jeroen Elegeert; Roanne Van Steen; Simon Verspeek; Filip Thiessen; Gunther Steenackers
- **arXiv:** `2612.36212v1` (published 2026-12-22 03:35:17 UTC; categories: `physics.med-ph` (primary))
- **Evidence for ranking:** Signal-file score 0.00; no external-attention or cross-list component was recorded. The arXiv comment says accepted for IEEE Transactions on Instrumentation and Measurement and identifies this as an extended version of arXiv:2611.20545; neither is an attention metric.
- **Claimed contribution:** The authors define a reproducible shared-coordinate measurement framework for anatomical–functional correspondence and report the prospective cohort results above.
- **Caveat:** The cohort is small, sensitivity depends on the selected 30 mm tolerance, and the authors explicitly present DIRT as complementary to—not a replacement for—CTA. This is an extended version of an earlier arXiv preprint.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Biomedical & translational medicine; Medical physics & imaging

### 7. [Analytical Modeling of Effective Aperture in Implanted Antennas for Wireless Powering Assessment](https://arxiv.org/abs/2612.36164)
- **Abstract:** The authors derive an effective-aperture model for implanted antennas that accounts for tissue near-field coupling and report agreement with numerical and measurement baselines across three implantable wireless-power systems.
- **Authors:** Mingxiang Gao; Zvonimir Sipus; Cindy Karina; Jiajun Li; Myles Capstick; Niels Kuster; Anja K. Skrivervik
- **arXiv:** `2612.36164v1` (published 2026-12-22 02:56:51 UTC; categories: `physics.bio-ph` (primary), `physics.app-ph`, `physics.med-ph`)
- **Evidence for ranking:** Signal-file score 0.50, entirely from two cross-lists (0.25 each); no Hugging Face or Hacker News candidate match. This indicates category breadth, not measured popularity.
- **Claimed contribution:** The authors propose a transmitter-only estimate of implant received power and report validation against rigorous transmitter–receiver baselines in numerical simulations and measurements for three systems.
- **Caveat:** The reported validation is for the modeling and power-assessment method; the abstract does not establish in-vivo performance, safety, or clinical benefit.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Medical physics & imaging; Quantitative methods

## Trending Research Themes

- **Context-rich computational biology:** OligoBench tests transcript-level context for oligonucleotide feature discovery, while MCRN-agent combines spatial/single-cell data with multiple inference models and external biological evidence. Both are computational methods; neither establishes a new mechanism experimentally.
- **Scaling analysis of complex biomedical data:** Kakuro targets genotype-graph PCA at wafer scale, and MicroAgent automates configuration search for diffusion-MRI quantification. These are distinct systems and imaging applications, not evidence of a single field-wide shift.
- **Measurement and model validation against physical or clinical references:** BNCT damage modeling is compared with available experimental data; the DIRT–CTA study uses a prospective patient cohort and CTA-derived references; implanted-antenna estimates are checked against simulations and measurements. The validation designs and strength differ substantially across these papers.

## Open Problems and Research Directions

- **Test generalization beyond shared-gene splits:** OligoBench’s authors flag gene-disjoint evaluation as a planned comparison. Run its existing gene-disjoint protocol alongside the random split, then prospectively assay selected ASO/siRNA designs on transcripts and target sites held out from training.
- **Establish causal value for inferred cell signaling:** MCRN-agent’s authors call for spatially resolved perturbation datasets. Perturb prioritized ligand/receptor pairs in matched cell-type and donor settings, then measure downstream target programs; separately quantify how often consensus fails when imputation methods share assumptions.
- **Strengthen biomedical validation:** For MicroAgent, test reconstruction stability across independent sites, scanners, and acquisition protocols, with prespecified quantitative and tumor-data endpoints. For DIRT–CTA, evaluate the same correspondence tolerance and segmentation rules in a larger independent cohort. For BNCT, compare predicted lesion distributions with DNA-damage assays across measured boron distributions and radiation components. These proposals extend the reported computational, cohort, and experimental comparisons; they are not clinical recommendations.

## Takeaway

Today’s relevant batch is strongest in computational tools that contextualize molecular or biomedical data, with smaller studies on DNA-damage modeling and physiological measurement. The attention file found no candidate-level Hugging Face or Hacker News matches, and Semantic Scholar citation data were unavailable, so the ranking reflects relevance and limited category-breadth signals—not demonstrated popularity or quality.

## Method and sources

- **Window:** arXiv announcement window 2026-12-21 19:00:00–2026-12-22 19:00:00 UTC; announced 2026-12-23 01:00:00 UTC. Snapshot 2026-12-23 03:08:33 UTC. The latest batch for the current date was available; no prior-batch substitution was needed.
- **Candidate corpus:** the configured categories `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`, including cross-listed papers. The prepared signal file reported nine candidates. Seven were selected after excluding a neuronal circuit model that did not materially concern molecular/biomedical research and a bee heat-balance model outside this report’s molecular/biomedical focus.
- **Ranking:** the signal file reported `with_attention: 0`. Its Hugging Face (97 records) and Hacker News (14 records) collection sources were available, but no candidates matched those attention sources. Scores therefore contain only cross-list breadth for the nonzero entries: 0.50 for two cross-lists; 0.25 for one; and 0.00 where no component was recorded. A zero score is not a judgment of importance. With external attention sparse, papers are ordered by demonstrated relevance to the requested biology/biomedicine scope, not by inferred popularity. Semantic Scholar returned HTTP 429, so citation totals, citation velocity, and influential-citation signals were unavailable. No independent technical discussion was used as a ranking signal.
- **Primary metadata and abstracts:** each selected record was checked against its arXiv abstract page linked above; version, submission timestamp, author order, categories, abstract, and comments were checked against the arXiv page and the prepared candidate record. The first three papers were also read in source form for introduction, results, discussion/conclusion, or stated limitations where available.
- **Coverage caveat:** arXiv is not a representative index of biomedical research; this report does not cover bioRxiv, medRxiv, or the medical literature as a whole. None of these preprints alone should be interpreted as practice-changing clinical evidence.
- **Signal source:** `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-23.signals.json`.
