# arXiv biology and biomedicine — monthly window ending 2026-12-31

Ten notable papers cluster around RNA/genome foundation models, molecular simulation, and biomedical evaluation tools. This report's agenda is to separate attention signals from technical relevance, then compare what the papers actually validate. arXiv has no official trending chart; this is an inferred ranking from incomplete biomedical coverage, and much experimental and clinical biology appears on bioRxiv, medRxiv, or elsewhere.

## Notable recent papers (attention signals sparse)

### 1. [RiboLoop: A parameter-efficient and interpretable RNA foundation Model](https://arxiv.org/abs/2612.12434)
- **Abstract:** RiboLoop reuses Transformer weights to build RNA sequence representations and reports competitive results across mutation-effect, structure, binding, classification, and splicing benchmarks, alongside feature analyses.
- **Authors:** Jiahao Zhang, Shiyu Jiang, Xinyue Xu, Jiayuan Ding, Hao Wang, Mohsen Guizani, Fakhreddine (Fakhri) Karray, Le Song, Chenglong Li, Adrian Weller, Yanjun Li, Lijie Hu
- **arXiv:** `2612.12434v1` (published 2026-12-08 03:55:40 UTC; first submitted 2026-12-08; categories: `q-bio.BM`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Highest candidate score, 11.556; Hugging Face Papers recorded 23 upvotes and the linked project had 20 GitHub stars; two cross-list categories. The signal components were 9.534 for HF upvotes, 1.522 for code stars, and 0.5 for cross-lists. The daily rollup also featured it once (2026-12-09, best daily rank 1).
- **Claimed contribution:** The authors report that their looped models ranked first and second across 31 non-coding RNA mutation assays; the paper also reports best secondary-structure performance on three of four test sets and leading results on 22 protein-binding datasets. Full-text discussion describes sequence-only pretraining on 47.65 million ncRNA sequences and says experimentally unresolved RNA conformational heterogeneity remains an open question.
- **Caveat:** These are computational benchmark results, not experimental confirmation that predicted features or designs function in cells. The authors explicitly leave the relation between learned iterative representations and RNA conformational heterogeneity for future work.
- **Announcement type:** new submission, 2026-12-08
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis; Molecular & cell biology

### 2. [LQ-Molecule: Modeling all-atom biomolecular dynamics](https://arxiv.org/abs/2612.11317)
- **Abstract:** LQ-Molecule is a non-Markovian generative model for all-atom protein, protein–ligand, and nucleic-acid dynamics, evaluated on matched simulation and experimental-observable benchmarks.
- **Authors:** Yi Wang, Xincheng Zeng, Sihao Yuan, Shimian Li, Tianyu Zhao, Yilin Han, Zhixiang Ren
- **arXiv:** `2612.11317v1` (published 2026-12-07 15:35:14 UTC; first submitted 2026-12-07; categories: `q-bio.BM`)
- **Evidence for ranking:** Score 9.303; 13 Hugging Face Papers upvotes and 15 GitHub stars. Signal components: 7.917 for HF upvotes and 1.386 for code stars. This was the second-highest score in the candidate pool.
- **Claimed contribution:** The authors report first-place point estimates across five matched benchmarks (262 systems) and over 100-fold acceleration versus explicit-solvent enhanced sampling in their single-GPU comparison. Full-text discussion qualifies the monomer gains over BioKinema as small, with paired confidence intervals including zero, and describes a held-out transition test of only six complexes.
- **Caveat:** Results primarily compare generated trajectories with simulation-derived references; they do not establish general experimental or clinical predictive validity. The authors note that explicit water is needed to resolve water occupancy and some solvent-mediated transitions, and that nucleic-acid validation covered 30 structured RNAs without explicit Mg²⁺.
- **Announcement type:** new submission, 2026-12-07
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

### 3. [Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome](https://arxiv.org/abs/2612.44391)
- **Abstract:** Codar-DNA-Bench tests whether DNA language models can distinguish, locate, and compare homologous gene copies, rearrangements, haplotypes, and tandem repeats in human DNA.
- **Authors:** Zhuoxiao Yang, Yifan Fu, Yuen Zeng, Wenhao Fang, Peilin Li, Junye Zhang, Zhangchi Feng, Yangyifei Luo, Yuanlong Yan, Richong Zhang, Jianxin Li
- **arXiv:** `2612.44391v1` (published 2026-12-28 07:19:35 UTC; first submitted 2026-12-28; categories: `q-bio.GN`, `cs.AI`)
- **Evidence for ranking:** Score 7.687, third-highest in the pool; Hugging Face Papers recorded 7 upvotes and the linked project had 10 GitHub stars, with one cross-list category. Components: 6.238 for HF upvotes, 1.199 for code stars, and 0.25 for cross-lists. The daily rollup did not list this paper.
- **Claimed contribution:** Across 555 controlled items, the authors report DNA language model scores of 9.41–42.42/100 versus 82.52 for task-specific algorithms. In their test set, none of the models exactly recovered copy boundaries in any of 100 windows, while alignment did so in 81; the authors use this to distinguish sequence similarity recognition from copy localization and variant resolution.
- **Caveat:** This is a benchmark, not a clinical variant-calling evaluation. The authors note that some sequence histories are not identifiable from sequence alone, and that the haplotype task uses eight 4-kb windows; several sensitivity analyses and margins were post hoc.
- **Announcement type:** new submission, 2026-12-28
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 4. [MisLocus: A single-cell imaging benchmark for protein mislocalization](https://arxiv.org/abs/2612.29218)
- **Abstract:** MisLocus provides a replicated single-cell microscopy benchmark for assessing image representations on variant-induced protein mislocalization.
- **Authors:** Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan, Anne E. Carpenter, Shantanu Singh, Runxi Shen
- **arXiv:** `2612.29218v1` (published 2026-12-17 17:33:38 UTC; first submitted 2026-12-17; categories: `cs.CV`, `cs.AI`, `cs.LG`, `q-bio.QM`, `q-bio.SC`)
- **Evidence for ranking:** Collector score 1.0 from four cross-list categories (score component 1.0); no external attention value was recorded for this candidate. The daily rollup featured it once (2026-12-18, best rank 3).
- **Claimed contribution:** The authors introduce a dataset of about 3.3 million single-cell images covering 250 reference proteins and 1,291 variants, and report that no representation dominates all axes; fine-tuned SubCell embeddings perform best in their untrained nearest-neighbor comparisons.
- **Caveat:** Benchmark performance and agreement with expert or clinical variant labels do not show that the method is a validated diagnostic or that image embeddings explain variant mechanisms.
- **Announcement type:** new submission, 2026-12-17
- **Themes:** Omics & single-cell methods; Molecular & cell biology; Bioinformatics & sequence analysis

### 5. [Shoal: Hundreds of docked ligands per second on a single GPU](https://arxiv.org/abs/2612.07960)
- **Abstract:** Shoal is a GPU docking engine whose authors benchmark throughput, enrichment, pose recovery, and flexible-receptor docking against existing tools.
- **Authors:** AkshatKumar Nigam, Jeffry Setiadi, Christoph Gorgulla
- **arXiv:** `2612.07960v2` (latest version published 2026-12-23 18:55:31 UTC; first submitted 2026-12-04 18:51:28 UTC; categories: `q-bio.BM`, `cs.DC`, `physics.chem-ph`, `physics.comp-ph`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 1.0 from four cross-list categories (component 1.0); no HF or HN attention value was recorded. The December 23 revision is a substantive in-window update signal.
- **Claimed contribution:** The authors report similar mean early enrichment to Uni-Dock detailed over 101 DUD-E targets, comparable pose recovery on CASF-2016 and Astex, and 5.3–10.1× throughput over Uni-Dock fast in tested GPU configurations; an RTX 4090 run reached 463 ligands/second.
- **Caveat:** These are retrospective computational benchmarks. Docking throughput and benchmark pose/enrichment performance do not demonstrate experimentally confirmed binding or prospective drug efficacy.
- **Announcement type:** revision, 2026-12-23
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis; Quantitative methods

### 6. [Sparse Autoencoder Features Causally Influence Active-Site Token Predictions](https://arxiv.org/abs/2612.07896)
- **Abstract:** The authors use probing, sparse autoencoders, and feature ablation to study enzyme-related representations in ESM-2 and their relation to annotated active sites.
- **Authors:** Amartya Hatua, Ashley Nicole Babjac, Adrienne Hoarfrost
- **arXiv:** `2612.07896v1` (published 2026-12-04 18:02:32 UTC; first submitted 2026-12-04; categories: `cs.LG`, `cs.AI`, `cs.CL`, `q-bio.BM`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 1.0 from four cross-list categories (component 1.0); no independent attention measure was recorded for this candidate.
- **Claimed contribution:** The authors report that active-site residues rank in the top 5% of feature activations in 97.1% of cases and that ablating selected features degrades active-site predictions more than matched random controls.
- **Caveat:** The intervention concerns model predictions, not biochemical perturbation or enzyme activity; the reported analysis is specific to ESM-2 and its selected layer/features.
- **Announcement type:** new submission, 2026-12-04
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 7. [How the storage format of methylation knowledge affects the accuracy and efficiency of AI agents](https://arxiv.org/abs/2612.46034)
- **Abstract:** A controlled benchmark compares knowledge-storage formats for an AI agent answering DNA-methylation questions while holding the underlying facts fixed.
- **Authors:** Daanish Aleem Qureshi, Syed Asad Rizvi, Jenel Armstrong, Aakash Patel, Shiyang Zhang, Sizhuang He, Peiwen Li, Albert Higgins-Chen, David van Dijk
- **arXiv:** `2612.46034v1` (published 2026-12-29 06:33:06 UTC; first submitted 2026-12-29; categories: `cs.CL`, `cs.AI`, `cs.DB`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.75 from three cross-list categories (component 0.75). The daily rollup featured it once (2026-12-30, best rank 1); that continuity signal is not counted as an independent attention metric.
- **Claimed contribution:** On the authors' 701-question MethylForms benchmark, the MethylGraph condition was close to SQL on ordinary questions and substantially better on long-path questions, with reported reductions in token use.
- **Caveat:** This evaluates retrieval on one domain benchmark, not biological discovery or the general reliability of autonomous agents; results depend on the tested models, questions, and data representation.
- **Announcement type:** new submission, 2026-12-29
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Quantitative methods

### 8. [Dynamic catalysis is the opposite of kinetic proofreading](https://arxiv.org/abs/2612.39970)
- **Abstract:** A stochastic catalyst model proposes that random conformational transitions can raise turnover at an energy-dissipation cost without exceeding equilibrium selectivity limits.
- **Authors:** James B Wang, Akshit Goyal, Avi I. Flamholz
- **arXiv:** `2612.39970v1` (published 2026-12-23 21:05:15 UTC; first submitted 2026-12-23; categories: `q-bio.MN`, `cond-mat.dis-nn`, `cond-mat.stat-mech`, `physics.chem-ph`)
- **Evidence for ranking:** Collector score 0.75 from three cross-list categories (component 0.75); no independent attention value was recorded. The daily rollup featured it once (2026-12-25, best rank 4).
- **Claimed contribution:** The authors' theoretical stochastic model links turnover enhancement to uncoordinated conformational switching and futile-cycle dissipation, contrasting its speed/energy trade-off with kinetic proofreading's speed/selectivity trade-off.
- **Caveat:** The abstract describes a model-based result, not an experimental demonstration that a biological catalyst exhibits the proposed behavior.
- **Announcement type:** new submission, 2026-12-23
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

### 9. [Statistical mechanics of the Krebs cycle reversal](https://arxiv.org/abs/2612.18089)
- **Abstract:** An open autocatalytic-ring model finds a smooth change in the modeled Krebs-cycle current rather than a nonequilibrium phase transition under its stated assumptions.
- **Authors:** Sahraoui Chaieb, Romain Attal
- **arXiv:** `2612.18089v2` (latest version published 2026-12-15 04:34:05 UTC; first submitted 2026-12-11 07:25:24 UTC; categories: `cond-mat.stat-mech`, `physics.bio-ph`, `q-bio.MN`)
- **Evidence for ranking:** Collector score 0.5 from two cross-list categories (component 0.5); this is not a measured attention signal. It recurred in two daily editions (2026-12-14 and 2026-12-16; best rank 7).
- **Claimed contribution:** The authors prove uniqueness of the modeled steady state at fixed drive and report no hysteresis in their parameter sweep, interpreting cycle reversal as a crossover in this model.
- **Caveat:** The conclusion is conditional on a simplified theoretical model and its parameterization; it does not establish the behavior of all cellular Krebs-cycle regimes experimentally.
- **Announcement type:** revision, 2026-12-15
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

### 10. [Platform-Independent Virtual Monoenergetic Imaging for Spectral CT and Virtual Imaging Trials](https://arxiv.org/abs/2612.14353)
- **Abstract:** An open-source processing chain generates virtual monoenergetic images for spectral CT and compares simulations with physical scans of three clinical CT systems and a phantom.
- **Authors:** Dale Black, Surya Naidu, Sabee Molloi
- **arXiv:** `2612.14353v2` (latest version published 2026-12-11 03:43:34 UTC; first submitted 2026-12-09 05:12:45 UTC; categories: `eess.IV`, `physics.med-ph`)
- **Evidence for ranking:** Collector-missed add-in: no score or candidate attention value was present in the supplied monthly pool, so no attention is inferred. It recurred in two daily editions (2026-12-10 and 2026-12-14; best rank 4), which is continuity evidence only.
- **Claimed contribution:** The authors report that simulated-versus-physical phantom comparisons across three systems differed on average by 5% in MTF50, 3% in NPS centroid, and 10 HU in 70-keV CT numbers; their denoising reduced 40-keV noise by 83% in the reported setting.
- **Caveat:** This is image-formation and phantom validation, not a patient study or evidence of improved diagnostic outcomes.
- **Announcement type:** revision, 2026-12-11
- **Themes:** Medical physics & imaging; Quantitative methods

## Trending Research Themes

- Sequence models are being tested beyond broad prediction accuracy. RiboLoop analyzes how RNA features emerge during iterative computation; Codar-DNA-Bench stresses exact localization and identifiability in homologous DNA; the ESM-2 sparse-autoencoder study intervenes on latent features. These papers address different biological tasks and do not independently validate one another.
- Molecular-scale modeling emphasizes dynamics and evaluation boundaries. LQ-Molecule generates trajectories across proteins, complexes, and RNA; the Krebs-cycle reversal and dynamic-catalysis papers study reaction-network behavior through theory. Only the first reports broad simulation benchmarks, and none by itself confirms a new cellular mechanism experimentally.
- Benchmarking and reproducibility infrastructure is prominent in this selected corpus. MisLocus supplies replicated single-cell images, Shoal reports docking throughput and retrospective benchmarks, MethylGraph tests knowledge retrieval, and the spectral-CT paper compares virtual images with physical phantom scans. Their evidence types range from real microscopy data to simulated or computational comparisons, so they should not be read as equivalent clinical validation.

## Open Problems and Research Directions

- Can RiboLoop's predicted structure/function features predict experimentally measured RNA behavior across conformations? The authors identify RNA heterogeneity as unresolved; a concrete next step would pair predictions with structural probing and perturbation assays on a held-out set of RNAs, including conditions that shift conformational ensembles.
- How robust are LQ-Molecule's transition and solvent-sensitive claims beyond its current benchmarks? The authors note that water occupancy requires explicit water and that the small transition test did not distinguish temporal order from a shuffled control. Follow-up could compare predicted pathways against time-resolved experiments and explicit-solvent trajectories on a preregistered, diverse complex panel.
- Do DNA language models generalize to independently assembled, haplotype-resolved homologous loci? Codar-DNA-Bench reports limited windows and sequence-identifiability constraints. A follow-up could evaluate the same tasks on independent long-read assemblies and label ambiguous cases separately from model errors.
- For MisLocus and spectral CT, prospective robustness remains a separate question from benchmark agreement. Replication across laboratories, microscopes or scanners, acquisition protocols, and held-out biological samples would clarify where the reported performance transfers; this would still not by itself establish clinical utility.

## Takeaway

The strongest external attention signal in this month's supplied pool went to RiboLoop, LQ-Molecule, and Codar-DNA-Bench, but Semantic Scholar citation evidence was unavailable. The technical story is broader: sequence-model interpretability and hard genomic controls sit alongside fast molecular simulation and better biomedical benchmarks. Treat performance claims as preprint results tied to their datasets and validation settings, not as established clinical or mechanistic evidence.

## Method and sources

Window: monthly; arXiv window 2026-11-30 19:00:00 UTC through 2026-12-30 19:00:00 UTC. The announcement batch was dated 2026-12-31 and announced at 01:00 UTC. Signal snapshot generated 2026-12-31 03:13:25 UTC; this report was checked at 2026-12-31 03:16 UTC. The report date is the monthly window end/announcement date, 2026-12-31. This is a 30-day window; it is not a daily report using an earlier batch.

Candidate corpus: 441 results from the paginated arXiv category listing for `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`; 150 candidates were retained in the supplied signal file. Every selected arXiv abstract page was checked. The report includes one collector-missed addition, the virtual monoenergetic CT paper, verified on its arXiv page and surfaced by the supplied daily-rollup file.

Ranking: the collector's score and its disclosed components were the primary attention evidence; scores were not recomputed. Only three of the 150 candidate records had independent external attention entries, all from Hugging Face Papers and linked project stars. The file's score weights are HF upvotes 3.0, HN points 1.5, HN comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. Cross-list/relevance evidence and substantive revisions were used after attention signals. A zero or missing score is not evidence of low importance. Semantic Scholar returned HTTP 429, so citation and influential-citation fields were unavailable, not zero. Hugging Face and Hacker News collection status was `ok`; no HN score component was recorded for these selected entries. Current citations were therefore not used.

Continuity: the supplied daily rollup covers 21 daily editions dated 2026-12-02 through 2026-12-31 and 150 entries. Among selected papers, daily editions had already featured RiboLoop (Dec 9, rank 1), MisLocus (Dec 18, rank 3), MethylGraph (Dec 30, rank 1), dynamic catalysis (Dec 25, rank 4), Krebs-cycle reversal, and virtual monoenergetic CT. Krebs-cycle reversal and virtual monoenergetic CT each recurred twice (Krebs: Dec 14 and 16; CT: Dec 10 and 14), best daily rank 7 and 4 respectively. This recurrence is continuity evidence; it did not determine this monthly ranking.

Sources: arXiv abstract pages linked in each entry; Hugging Face Papers pages for [RiboLoop](https://huggingface.co/papers/2612.12434), [LQ-Molecule](https://huggingface.co/papers/2612.11317), and [Codar-DNA-Bench](https://huggingface.co/papers/2612.44391); linked code repositories are listed from those candidate records. The monthly signal file is `/home/yizhuan/.research/bio/monthly/arxiv-trending-bio-monthly-2026-12-30.signals.json`; the continuity rollup is `/home/yizhuan/.research/bio/monthly/arxiv-trending-bio-monthly-2026-12-31.rollup.json`. This is not a systematic review and does not cover bioRxiv, medRxiv, or the biomedical literature as a whole.
