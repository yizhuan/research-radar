# Notable recent biology and biomedical arXiv papers — 1 January 2027

Twelve papers from the 1 January announcement batch span protein–ligand modeling, genome and single-cell methods, molecular transport, and medical imaging/therapy. The strongest repeated thread is computational methods being tested against biological data or physical measurements; attention signals themselves are sparse. This is a relevance-ranked “Notable recent papers” list, not an official or measured popularity chart: arXiv has no official trending chart, and its biomedical coverage is incomplete, with much clinical and experimental biology appearing on bioRxiv or medRxiv instead.

## Notable recent papers (ranked)

### 1. [Deep generative modeling of protein-ligand induced fit with Riemannian diffusion bridges](https://arxiv.org/abs/2612.49822)
- **Abstract:** Rifit predicts a protein–ligand bound complex from unbound partner structures without a supplied binding site, jointly adjusting ligand pose and receptor conformation.
- **Authors:** Hyeongwoo Kim, Seokhyun Moon, Woo Youn Kim
- **arXiv:** `2612.49822v1` (published 2026-12-31 05:29:29 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Signal score 0.00; 0 cross-lists and no candidate-level HF/ HN attention values. Zero means no external attention signal was found, not low scientific value. Ranked first for direct protein/biochemistry relevance, not popularity.
- **Claimed contribution:** The authors report top-pose success within 2 Å of the experimental pose for 53.6% of PoseBusters complexes and 50.5% of the Runs N’ Poses single-chain subset; on 53 single-chain PoseBusters cases, joint success was 71.7% versus 69.8% for AlphaFold 3. These are retrospective structural benchmarks, not prospective drug-discovery results.
- **Caveat:** The paper notes both evaluation panels informed model development; independent complex evaluation is needed. A pose passing the reported checks does not establish active-compound enrichment or a fully accurate binding pocket.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 2. [Supervised Machine Learning Enables Portable, Reference-Free Imputation of Common Structural Variants](https://arxiv.org/abs/2612.49451)
- **Abstract:** SNP2SV uses per-variant LightGBM or chromosome-level CNNs to impute common structural variants from surrounding short variants without a reference panel at inference.
- **Authors:** Dat Thanh Nguyen, Alexey A. Shadrin, Ole A. Andreassen, Oleksandr Frei
- **arXiv:** `2612.49451v1` (published 2026-12-30 22:56:44 UTC; categories: `cs.LG`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.25; 1 cross-list; no candidate-level HF/HN attention values. Ranked for direct genomic-method relevance; the score is cross-list evidence only.
- **Claimed contribution:** In cross-validation on an 888-sample multi-ancestry long-read SV panel, tuned LightGBM mean r² was 0.612/0.617 on chromosomes 1/2 for common SVs (MAF ≥5%), versus 0.577/0.579 for Beagle and 0.537/0.539 for Minimac4. The authors report lower performance than Beagle for rare and low-frequency SVs.
- **Caveat:** This is computational validation on one panel and two chromosomes, not external-cohort validation. Accuracy differed across ancestry groups, and rare/low-frequency SVs remain a weak point.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 3. [CellExam: Evaluating Large Language Models Across Five Single-Cell Tasks](https://arxiv.org/abs/2612.49864)
- **Abstract:** CellExam benchmarks LLMs, single-cell foundation models, and linear baselines on five single-cell analyses using 6,803 questions derived from 18 public human and mouse datasets.
- **Authors:** Zehong Wang, Xiaoguang Guo, Ziming Li, Ziyu Zeng, Weixiang Sun, Fang Wu, Zheyuan Zhang, Kyrie Zhao, Chuxu Zhang, Yanfang Ye
- **arXiv:** `2612.49864v1` (published 2026-12-31 06:08:25 UTC; categories: `cs.AI`, `cs.LG`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.50; 2 cross-lists; no candidate-level HF/HN attention values. Cross-listing, not readership, is the only positive score component.
- **Claimed contribution:** Across cell annotation, cell–cell interaction, perturbation, microenvironment, and lineage tasks, the authors report that a linear model outperformed every tested LLM in 9 of 13 subtasks; LLMs often relied more on gene names than measured expression. Full-paper results and limitations were checked.
- **Caveat:** The authors flag possible dataset memorization, prompts containing only 20–30 genes, and limited dataset/task diversity (18 datasets, with some small cohorts and subtasks). The benchmark measures computational task performance, not biological discovery.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Omics & single-cell methods; Bioinformatics & sequence analysis

### 4. [Toward knowledge-informed dynamics inference: Incorporating lineage knowledge into single-cell dynamics modeling via coupled optimal transport](https://arxiv.org/abs/2612.49772)
- **Abstract:** Coupled OT Flow Matching incorporates partial lineage-barcode correspondences into continuous-time inference of cell dynamics from snapshots.
- **Authors:** Junda Ying, Zhiwei Zeng, Siyi Song, Muxin Hu, Peijie Zhou, Lei Zhang
- **arXiv:** `2612.49772v1` (published 2026-12-31 04:32:54 UTC; categories: `cs.LG`, `math.OC`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.50; 2 cross-lists; no candidate-level HF/HN attention values. Ranked for relevance to lineage-aware single-cell modeling.
- **Claimed contribution:** The authors introduce a shared-deformation approach to guide transport couplings and continuous-time dynamics and report experiments with generalization to unseen clonal lineages.
- **Caveat:** The abstract reports computational experiments but does not specify validation datasets, sample sizes, or biological confirmation; inferred dynamics should not be treated as direct observation of cell fate.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Omics & single-cell methods; Quantitative methods

### 5. [GeneScholar: an LLM-driven gene summarization tool for biomedical research](https://arxiv.org/abs/2612.49539)
- **Abstract:** GeneScholar uses a multi-step LLM pipeline to generate literature-linked gene summaries and embeddings, applied to 19,323 human genes.
- **Authors:** Wuchao Liu, Jihong Guan, Shuigeng Zhou
- **arXiv:** `2612.49539v1` (published 2026-12-31 01:25:04 UTC; categories: `cs.CL`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.25; 1 cross-list; no candidate-level HF/HN attention values. Ranked for genomics relevance, not measured popularity.
- **Claimed contribution:** The authors compare LLM-generated summaries with NCBI Gene and UniProt summaries and report stronger LLM-graded overall quality and downstream embedding performance on interaction, disease-survival, and single-cell tasks.
- **Caveat:** The abstract describes automated evaluations and downstream prediction benchmarks, not expert-validated biological conclusions. LLM-based quality judgments and source selection can propagate errors even when statements are linked to literature.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 6. [First-passage times for chaperone-assisted protein delivery](https://arxiv.org/abs/2612.49320)
- **Abstract:** A mathematical dimer model analyzes how chaperone size, bond strength, and target affinity affect first-passage delivery times for client proteins.
- **Authors:** Radek Erban, Alan E. Lindsay
- **arXiv:** `2612.49320v1` (published 2026-12-30 20:26:58 UTC; categories: `math.AP`, `cond-mat.stat-mech`, `q-bio.SC`)
- **Evidence for ranking:** Signal score 0.50; 2 cross-lists; no candidate-level HF/HN attention values. Ranked for molecular transport relevance.
- **Claimed contribution:** The authors derive/analyze one- and two-dimensional first-passage models and report numerical confirmation of their theoretical results; model predictions include faster delivery when the chaperone binds the target under specified conditions.
- **Caveat:** This is mathematical modeling, not a biochemical or cellular experiment; the simplified dimer and target geometry may not capture cellular transport complexity.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

### 7. [From Shape to Signaling in Cellular Nanodomains: Voltage and Ionic Transport Regulation](https://arxiv.org/abs/2612.49460)
- **Abstract:** This review synthesizes measurement, signal-processing, and biophysical-modeling work on local voltage and ion transport in confined cellular nanodomains.
- **Authors:** Frederic Paquin-Lefebvre, Daria Mozheiko, Zelai Xu, Nathalie Rouach, Juergen Reingruber, Thibault Lagache, David Holcman
- **arXiv:** `2612.49460v1` (published 2026-12-30 23:05:49 UTC; categories: `cond-mat.mes-hall`, `math.AP`, `q-bio.SC`)
- **Evidence for ranking:** Signal score 0.50; 2 cross-lists; no candidate-level HF/HN attention values. Cross-listing is the only positive signal.
- **Claimed contribution:** The authors review nanopipette and fluorescent-indicator measurements, denoising/reconstruction, and Poisson–Nernst–Planck-based models, relating geometry and electrodiffusion to subcellular signaling.
- **Caveat:** This is a review and theoretical synthesis rather than a new unified experimental validation; measurement trade-offs and model assumptions remain central.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Molecular & cell biology; Biochemistry & proteins

### 8. [Sparse-ILT Densities for Spectroscopy: Recovering Lifetime Distributions in Standard-FOV Clinical PET](https://arxiv.org/abs/2612.49470)
- **Abstract:** A continuous-density inverse-Laplace method estimates positron-annihilation lifetime distributions from simulated and clinical PET data acquired on a standard scanner.
- **Authors:** Aleix Boquet-Pujadas, Lars Gerchow, Carlos Vigo, Irene A. Burger, Mirja C. Nolff, Patricia Beer, Valerie Treyer, Benjamín Béjar
- **arXiv:** `2612.49470v1` (published 2026-12-30 23:12:41 UTC; categories: `eess.IV`, `physics.ins-det`, `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.50; 2 cross-lists; no candidate-level HF/HN attention values. Ranked as a biomedical imaging method.
- **Claimed contribution:** The authors report feasibility of recovering lifetime distributions across anatomical regions using simulated and clinical PET data, with censoring correction and sparse timescale selection.
- **Caveat:** The abstract does not give cohort size, acquisition details, or external validation results; feasibility in clinical data is not evidence of diagnostic utility or improved patient outcomes.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Biomedical & translational medicine; Medical physics & imaging; Quantitative methods

### 9. [Transcranial Ultrasound Focus Localization Using the Parametric Array Effect](https://arxiv.org/abs/2612.49962)
- **Abstract:** HASPA/iHASPA models use a low-frequency nonlinear difference-frequency field to estimate lateral focus displacement through a human skull model.
- **Authors:** Pradosh Pritam Dash, Scott Schoen Jr., Costas D. Arvanitis
- **arXiv:** `2612.49962v1` (published 2026-12-31 07:20:27 UTC; categories: `physics.med-ph`, `math-ph`, `physics.app-ph`)
- **Evidence for ranking:** Signal score 0.50; 2 cross-lists; no candidate-level HF/HN attention values. Ranked for potential medical-physics relevance, not demonstrated clinical traction.
- **Claimed contribution:** In simulations anchored to nonlinear full-wave calculations through a micro-CT human skull, the authors report a focus estimate within 0.15 mm for simulated 2–4 mm lateral steering.
- **Caveat:** This is simulation-based method evaluation; the authors say experimental validation is still needed. It does not establish safe or effective clinical targeting.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Medical physics & imaging; Quantitative methods

### 10. [Should I Drill or Should I Scan? Optimal Visual Search Strategies in Volumetric Medical Images](https://arxiv.org/abs/2612.49638)
- **Abstract:** Three human-observer experiments and foveated models compare scrolling (“drilling”) with within-slice eye movements (“scanning”) for 3D target localization.
- **Authors:** Anqi Zhang, Miguel P. Eckstein
- **arXiv:** `2612.49638v1` (published 2026-12-31 02:53:00 UTC; categories: `q-bio.NC`, `cs.CV`, `eess.IV`, `eess.SP`, `physics.med-ph`)
- **Evidence for ranking:** Signal score 1.00; 4 cross-lists; no candidate-level HF/HN attention values. The highest pool score is still cross-list-only, not evidence of audience attention.
- **Claimed contribution:** Authors report that the better search strategy depends on target size and background contrast, with model predictions broadly matching observer performance.
- **Caveat:** Controlled observer experiments and computational models do not establish improved radiologist performance or diagnostic accuracy in clinical practice; the abstract does not state participant counts.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Medical physics & imaging; Quantitative methods

### 11. [Enabling Photon Minibeam Radiation Therapy on a Modern Clinical Linear Accelerator: Technical Development and Dosimetric Characterization](https://arxiv.org/abs/2612.49680)
- **Abstract:** A tray-mounted multi-slit collimator is developed and dosimetrically characterized for photon minibeam delivery on a clinical linac.
- **Authors:** Xingyu Lu, Wenqiang Gu, Kai Jiang, Lixiang Guo, Fardous Reaz, Andrew Godley, Yang Kyun Park, Ken Kang Hsin Wang, Hao Gao, Yuting Lin
- **arXiv:** `2612.49680v1` (published 2026-12-31 03:24:24 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.00; 0 cross-lists; no candidate-level HF/HN attention values. Retained for direct biomedical-technology relevance; zero is not evidence of lack of merit.
- **Claimed contribution:** Dosimetric measurements characterize peak spacing, beam width, and peak-to-valley dose ratio across field, depth, air-gap, and orientation settings; authors present the system as a technical basis for further translation.
- **Caveat:** This is technical/dosimetric characterization, not a biological efficacy or clinical-outcome study; clinical translation remains prospective.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

### 12. [Robust proton lattice therapy using translation-invariant optimization functions](https://arxiv.org/abs/2612.49338)
- **Abstract:** Translation-invariant optimization is tested in treatment replanning to preserve proton lattice dose patterns under simulated setup and range uncertainty.
- **Authors:** Albin Fredriksson, Erik Engwall, Johan Sundström, Gian Guyer, Rémy Kinj, David Patin, Agnes Angerud
- **arXiv:** `2612.49338v1` (published 2026-12-30 20:44:27 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.00; 0 cross-lists; no candidate-level HF/HN attention values. Included as a directly relevant medical-physics methods paper, not as a popularity claim.
- **Claimed contribution:** In replans of two previously treated abdominal cases across 21 simulated setup/density scenarios, the authors report improved worst-case vertex coverage and peak-to-valley dose ratios relative to conventional robust IMPT and VMAT comparators.
- **Caveat:** Only two retrospective planning cases and simulated uncertainty scenarios are reported; no prospective treatment or patient outcome evidence is presented.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine; Quantitative methods

## Trending Research Themes

- **Models that use biological context rather than only static labels:** CellExam finds that LLMs often rely on gene names more than measured expression; COT-FM adds lineage correspondences to dynamic single-cell inference. These are distinct computational tasks, not independent biological validation.
- **Scalable genomic interpretation:** SNP2SV explores reference-free inference for common structural variants, while GeneScholar turns literature into gene-level summaries and embeddings. Both report computational benchmarks; neither establishes clinical utility.
- **Molecular structure and transport:** Rifit predicts induced-fit protein–ligand structures; the chaperone paper studies delivery with a mathematical first-passage model; the nanodomain review connects local geometry and ionic transport to signaling. Evidence ranges from retrospective structure benchmarks to theory and review, rather than a single convergent experimental result.
- **Medical physics methods moving toward translation:** PET lifetime reconstruction, transcranial-ultrasound focus localization, photon minibeam dosimetry, proton lattice replanning, and 3D image-search experiments address measurement or treatment-planning constraints. Most evidence is simulation, controlled observer testing, or technical dosimetry—not clinical efficacy.

## Open Problems and Research Directions

- **Independent evaluation of structure prediction:** Rifit’s authors call for independent complexes; follow-up work could test prospectively held-out targets and measure both structural recovery and enrichment of experimentally active compounds, alongside pocket-conformation accuracy.
- **Cell-state grounding and leakage-resistant benchmarks:** CellExam’s authors identify possible memorization, truncated gene inputs, and limited dataset diversity. Extend the released benchmark with unseen studies, tissues and perturbations; test full expression inputs and explicit dataset-leakage controls, while retaining strong linear baselines.
- **Population portability of SV imputation:** SNP2SV’s 888-sample panel shows ancestry-linked accuracy differences and weaker rare-variant performance. Validate on independently collected cohorts and broader ancestry/variant-frequency strata, and report calibration and uncertainty as well as mean r².
- **From medical-physics prototypes to real-world performance:** The PET, ultrasound, minibeam and proton-planning papers leave different validation gaps. Prospective phantom/measurement studies and, where justified, carefully designed clinical feasibility studies should test robustness under realistic acquisition, skull, motion, and delivery variation before any clinical-performance claim.

## Takeaway

This batch is notable for methods papers rather than a single dominant discovery. Protein-complex prediction and computational genomics have concrete benchmark results; single-cell tools highlight the gap between literature-derived knowledge and measured cell state. Medical-physics proposals remain at simulation, observer-study, or dosimetric stages. The attention data do not support calling these the day’s “hottest” by readership: the list is an inferred, relevance-ranked snapshot, not a popularity ranking or a survey of all biomedical preprints.

## Method and sources

- **Window:** daily; exact arXiv announcement window 2026-12-30 19:00:00 UTC through 2026-12-31 19:00:00 UTC; announcement batch 2027-01-01 01:00:00 UTC. This uses the 1 January batch, not a prior batch. Snapshot compiled 2027-01-01 03:09:46 UTC.
- **Candidate pool:** the supplied signal file `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2027-01-01.signals.json` reports 12 arXiv candidates and 12 retained here; all 12 selected records were checked against their arXiv abstract pages. Pool query categories: `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, `physics.med-ph`, plus directly relevant cross-listed papers.
- **Ranking:** Hugging Face and Hacker News collection both reported `ok`, but none of the 12 candidates carried candidate-level HF upvotes or HN points/comments. The pool reports `with_attention: 0`. Semantic Scholar collection failed (HTTP 400), so citations and influential-citation counts are unavailable, not zero. Candidate scores here (0.00–1.00) are the signal file’s log1p-damped weighted sums; for every selected item the only recorded component was cross-list breadth (0–4 lists, weight 0.25 each). Therefore the list is titled “Notable recent papers” and ordered primarily by relevance, not by score or claimed popularity. A zero score is not proof of unimportance.
- **Verification and evidence:** titles, author order, abstract text, version, publication timestamp, and categories were checked on the linked arXiv abstract pages. The introduction, results, and discussion/limitations were also inspected for the first three papers where PDF extraction was available. Author claims are identified as such; computational predictions, models, observer experiments, imaging measurements, and clinical evidence are kept distinct. This is not a systematic review or clinical guidance.
- **Coverage caveat:** arXiv is not a representative biomedical index; many clinical and experimental preprints are on bioRxiv or medRxiv. The 12-paper candidate pool is not exhaustive of those repositories or biomedical research overall.
