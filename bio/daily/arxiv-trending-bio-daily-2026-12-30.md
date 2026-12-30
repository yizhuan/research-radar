# Bio arXiv daily — 30 December 2026: 8 notable papers on biological knowledge systems, peptide/protein modeling, and biomedical methods

Eight relevant new submissions appear in the 30 December announcement batch. The strongest recurring thread is computational: structured biological knowledge retrieval, peptide-property sampling, and cold-start protein-interaction prediction, alongside protein/epitope design and two small-scope biomedical modeling/imaging studies. Spoken agenda: what these methods claim, what evidence supports them, and where computational results stop short of biological or clinical validation. arXiv has no official trending chart; this is an inferred, relevance-ranked selection from an incomplete biomedical corpus, and the available attention signals were sparse.

## Notable recent papers (ranked)

### 1. [How the storage format of methylation knowledge affects the accuracy and efficiency of AI agents](https://arxiv.org/abs/2612.46034)
- **Abstract:** The authors compare five storage formats for DNA-methylation question answering and introduce MethylGraph, a 131,000-entity knowledge graph evaluated on 701 benchmark questions.
- **Authors:** Daanish Aleem Qureshi, Syed Asad Rizvi, Jenel Armstrong, Aakash Patel, Shiyang Zhang, Sizhuang He, Peiwen Li, Albert Higgins-Chen, David van Dijk
- **arXiv:** `2612.46034v1` (published 2026-12-29 06:33:06 UTC; categories: `cs.CL` [primary], `cs.AI`, `cs.DB`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.75, comprising 3 cross-lists (including `q-bio.GN`); no HF/HN attention surfaced for this candidate. Cross-list breadth is not readership evidence.
- **Claimed contribution:** The authors report that, with facts held fixed, MethylGraph matched SQL on ordinary questions (97.7% vs. 98.3%) while using 32% fewer tokens, and scored 100% vs. 47.7% on their long-path questions with 83% fewer tokens. These are benchmark results, not evidence of improved biological discovery.
- **Caveat:** Their stated limits include one subject domain, templated questions (with only two templates for multi-relation paths), possible errors in source facts, and one main model run; results may depend on schema and query-language choices.
- **Announcement type:** new submission, 2026-12-30 batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Quantitative methods

### 2. [Fast Algebraic Uniform Design and Data-Driven Inverse-Response Double Sampling for Tetrapeptide and Pentapeptide Property Prediction](https://arxiv.org/abs/2612.45901)
- **Abstract:** The paper develops faster, duplicate-free sequence sampling and a response-aware double-sampling method to predict physicochemical properties across complete tetrapeptide and pentapeptide sequence spaces.
- **Authors:** Haojin Zhou, Jiaqi Wang
- **arXiv:** `2612.45901v1` (published 2026-12-29 04:16:43 UTC; categories: `cs.LG` [primary], `q-bio.QM`, `stat.AP`, `stat.ME`)
- **Evidence for ranking:** Collector score 0.75, comprising 3 cross-lists (including `q-bio.QM`); no HF/HN attention surfaced for this candidate. Cross-list breadth is not readership evidence.
- **Claimed contribution:** The authors report sub-50-ms sampling constructors and lower surrogate-model error from response-aware sampling, including tail-error reductions on a 3.2-million-sequence pentapeptide space. This is computational sampling and prediction evidence.
- **Caveat:** The reported work is based on full-universe computational evaluations and surrogate property values; the paper does not establish experimentally measured properties or biological activity for newly selected peptides.
- **Announcement type:** new submission, 2026-12-30 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 3. [SALF: A Similarity-Aware Association Learning Framework for Cold-Start Protein--Protein Interaction Prediction](https://arxiv.org/abs/2612.45780)
- **Abstract:** SALF combines multimodal knowledge-graph representations with similarity-guided retrieval to predict protein interactions for proteins with little or no recorded interaction evidence.
- **Authors:** Wenbo Zhang, Qingxu Xian
- **arXiv:** `2612.45780v1` (published 2026-12-29 02:13:17 UTC; categories: `q-bio.QM` [primary], `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Collector score 0.50, comprising 2 cross-lists; no HF/HN attention surfaced for this candidate. Cross-list breadth is not readership evidence.
- **Claimed contribution:** The authors report better overall performance than six representative baselines on two human PPI datasets, including cold-start tasks.
- **Caveat:** This is retrospective computational evaluation on two datasets; it does not validate predicted interactions experimentally, and the paper itself notes that known PPI data are incomplete and biased toward well-studied proteins.
- **Announcement type:** new submission, 2026-12-30 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 4. [EpiFlow: Preference-Aligned Discrete Flow Matching for Target-Conditioned Epitope Design](https://arxiv.org/abs/2612.46350)
- **Abstract:** EpiFlow uses discrete flow matching and preference alignment to generate MHC-conditioned peptide epitopes, with structural-model evaluation across 100 HLA alleles.
- **Authors:** Gufeng Yu, Letian Chen, Zhenran Xiao, Junkun Guo, Francesca Grisoni, Yang Yang
- **arXiv:** `2612.46350v1` (published 2026-12-29 10:28:39 UTC; categories: `q-bio.BM` [primary])
- **Evidence for ranking:** Collector score 0, with no external attention signals found; the arXiv comment says “Accepted at KDD 2027.” A zero score is not evidence of low importance.
- **Claimed contribution:** The authors report a mean predicted binding free energy of -46.14 REU across 100 HLA alleles and favorable structural/interface and diversity metrics.
- **Caveat:** The abstract describes computational structural evaluation; it does not report peptide synthesis, binding assays, cell experiments, or clinical evidence. Acceptance status does not substitute for those validations.
- **Announcement type:** new submission, 2026-12-30 batch
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine

### 5. [TalkFold: Steering Pretrained Co-folding Models with Frontier Language Models](https://arxiv.org/abs/2612.45825)
- **Abstract:** TalkFold translates natural-language constraints into distance clauses that steer frozen biomolecular co-folding predictors at inference time.
- **Authors:** Taewon Kim, Hyosoon Jang, Sungsoo Ahn
- **arXiv:** `2612.45825v1` (published 2026-12-29 02:59:18 UTC; categories: `q-bio.BM` [primary])
- **Evidence for ranking:** Collector score 0, with no external attention signals found. A zero score is not evidence of low importance.
- **Claimed contribution:** The authors report that the method outperforms supervised adapters on monomers and enables multi-chain switching and geometric control in their computational comparisons.
- **Caveat:** These are predicted-structure/task-control results; the abstract reports no experimental determination of the generated complexes or biological function.
- **Announcement type:** new submission, 2026-12-30 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 6. [Classification of minimal zero-one reaction networks admitting nondegenerate Hopf bifurcations](https://arxiv.org/abs/2612.45461)
- **Abstract:** The authors combine algebraic criteria and computation to classify minimal four-species, five-reaction zero-one mass-action networks that admit nondegenerate Hopf bifurcations.
- **Authors:** Kaizhang Wang, Bican Xia
- **arXiv:** `2612.45461v1` (published 2026-12-28 19:16:27 UTC; categories: `math.DS` [primary], `q-bio.MN`)
- **Evidence for ranking:** Collector score 0.25, comprising 1 cross-list (`q-bio.MN`); no HF/HN attention surfaced for this candidate. Cross-list breadth is not readership evidence.
- **Claimed contribution:** The paper reports that 73,552 of 3,213,813 eligible minimal networks have a transverse Hopf point and classifies attainable criticalities for most of them.
- **Caveat:** This is a mathematical/computational classification of abstract mass-action networks, not an experimental result about a particular biochemical pathway.
- **Announcement type:** new submission, 2026-12-30 batch
- **Themes:** Molecular & cell biology; Quantitative methods

### 7. [The equitable head coil: adaptive 108-channel receive-only coil for improved 3-T MRI cortical imaging](https://arxiv.org/abs/2612.46044)
- **Abstract:** The authors compare an anatomy-adaptive 108-channel receive coil with a standard 64-channel coil using head phantoms and three human volunteers.
- **Authors:** William Mathieu, Charbel Matta, Jorge Campos Pazmiño, Evan McNabb, Marcus J. Couch, Ives R. Levesque, Milica Popović, Reza Farivar
- **arXiv:** `2612.46044v1` (published 2026-12-29 06:42:33 UTC; categories: `physics.med-ph` [primary])
- **Evidence for ranking:** Collector score 0, with no external attention signals found. The arXiv comment says submitted to *Magnetic Resonance in Medicine* and not peer reviewed. A zero score is not evidence of low importance.
- **Claimed contribution:** The authors report up to 2.9-fold average phantom SNR improvement and +55.4% ± 7.8% in-vivo average SNR improvement (n=3), versus the product coil.
- **Caveat:** Three volunteers provide only preliminary feasibility evidence; the study does not establish performance across a broad population or clinical benefit.
- **Announcement type:** new submission, 2026-12-30 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

### 8. [Image-Based Modeling of Viscoelastic Effects in Human Lung Mechanics](https://arxiv.org/abs/2612.45754)
- **Abstract:** A CT-derived finite-element lung model compares elastic and viscoelastic tissue assumptions during simulated respiration and predicts different dissipation and pressure-volume behavior.
- **Authors:** Emilio A. Mendiola, Sunder Neelakantan, Kyle J. Myers, Rahim Rizi, Reza Avazmohammadi
- **arXiv:** `2612.45754v1` (published 2026-12-29 01:46:17 UTC; categories: `q-bio.TO` [primary])
- **Evidence for ranking:** Collector score 0, with no external attention signals found. The arXiv record lists DOI `10.1109/EMBC60369.2026.11836798`. A zero score is not evidence of low importance.
- **Claimed contribution:** The authors' simulations show that a purely elastic model omits time-dependent energy dissipation and differs from the viscoelastic model in pressure-volume hysteresis and volume-time response.
- **Caveat:** This is a computational mechanics comparison; the abstract does not report validation against measured respiratory data or clinical outcomes.
- **Announcement type:** new submission, 2026-12-30 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

## Trending Research Themes

- **Representations and retrieval for biological prediction.** MethylGraph tests how a DNA-methylation knowledge graph affects question-answering accuracy and token use; SALF uses biomedical graph neighborhoods to support cold-start PPI inference. Both are computational evaluations, not new biological measurements.
- **Generative and sampling methods for molecular design.** The peptide-property study targets more efficient coverage of sequence space; EpiFlow generates MHC-conditioned epitope candidates; TalkFold controls predicted complexes through language-derived constraints. These papers support a methods trend in this small corpus, not evidence that designed molecules bind or function in vivo.
- **Biomedical models need broader validation.** The MRI coil includes phantom comparisons and three volunteers, whereas the lung paper is simulation-based. Their evidence types and maturity differ; neither alone supports a clinical-effectiveness claim.

## Open Problems and Research Directions

- **Test generalization of biological knowledge agents.** MethylGraph's authors identify a single domain, templated questions, and fact-quality dependence as limitations. A follow-up could evaluate held-out methylation sources, scientist-written multi-hop questions, additional LLMs, and another biological knowledge domain while auditing answer provenance.
- **Move peptide/protein predictions toward measured evidence.** The peptide-property and EpiFlow papers rely on computational property or structure metrics, while SALF and TalkFold report computational interaction/structure tasks. Prospective, blinded assays on held-out peptide sequences and predicted PPI/complex pairs, with negative controls and independent replication, would test whether ranking improvements transfer to biochemical measurements.
- **Quantify robustness in translational modeling.** The MRI coil authors' n=3 in-vivo sample and the lung model's lack of reported measurement validation motivate larger, diverse volunteer studies for imaging and independent CT/physiology datasets for lung-model calibration. These are research directions, not clinical recommendations.

## Takeaway

Today's candidate set is methods-heavy: better biological data representations and computational protein/peptide modeling lead the relevance-ranked list, but little independent attention or citation evidence was available. The most concrete empirical validation is the MRI coil's phantom and three-volunteer comparison; most other claims are benchmark, surrogate, or simulation results. Treat the ordering as a snapshot, not a popularity measurement.

## Method and sources

- **Window:** daily announcement batch covering 2026-12-28 19:00:00 UTC through 2026-12-29 19:00:00 UTC; batch announced 2026-12-30 01:00:00 UTC. No prior-batch substitution. Snapshot: 2026-12-30 03:09:56 UTC; signals file generated 03:07:05 UTC.
- **Candidate corpus:** `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-30.signals.json`; 9 candidates from the configured arXiv listing plus papers surfaced on Hugging Face or Hacker News. Selected 8 after excluding one active hard-core particle clustering paper whose abstract did not establish a direct biological application. The pool is capped and not exhaustive.
- **Categories:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`; cross-lists retained where relevant.
- **Category query:** `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`.
- **Ranking:** because no Hugging Face upvotes or Hacker News points/comments were recorded for these selected candidates and Semantic Scholar citation data were unavailable, this is titled “Notable recent papers” and ordered by demonstrated biological/biomedical relevance, with the collector's score and cross-list count shown as breadth evidence. Scores are collector-reported values: 0.75 (3 cross-lists) for `2612.46034` and `2612.45901`; 0.50 (2) for `2612.45780`; 0.25 (1) for `2612.45461`; 0 for the remaining four. Zero means no external attention signal was found, not that a paper is unimportant. No citation momentum or citation totals are inferred.
- **Verification:** all eight selected arXiv abstract pages and current metadata were checked; the top three signal-backed papers' full-text HTML introductions, results/conclusions, and stated limitations (where present) were read. A Semantic Scholar API lookup was unavailable (collector request failed and retry was rate-limited). HF/HN collection completed without a source error, but yielded no detected attention for these selected entries.
- **Sources:** [arXiv API query for selected IDs](https://export.arxiv.org/api/query?id_list=2612.46034,2612.45901,2612.45780,2612.45461,2612.46350,2612.45825,2612.46044,2612.45754); all paper-level citations above link to canonical arXiv abstract pages. DOI for the lung-model paper: [10.1109/EMBC60369.2026.11836798](https://doi.org/10.1109/EMBC60369.2026.11836798).
