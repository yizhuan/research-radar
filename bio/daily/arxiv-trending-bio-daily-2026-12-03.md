# Biology & biomedicine — arXiv announcement batch 2026-12-03

10 notable papers from today's batch, with work spanning sequence design, protein–DNA search, genome-scale computing, biosensing and medical imaging. The spoken agenda: what these methods actually tested, and where external or experimental validation is still missing. arXiv has no official trending chart; this is an inferred, relevance-ranked selection using incomplete attention signals and incomplete biomedical coverage (much biology and clinical preprinting appears on bioRxiv or medRxiv instead).

## Notable recent papers (ranked)

### 1. [One-Step Self-Assembling Lipopolymer Coatings Enable Direct Longitudinal Biosensing in Native Biological Matrices](https://arxiv.org/abs/2611.27422)
- **Abstract:** The authors describe a self-assembling antifouling coating for optofluidic immunoassays and report time-resolved extracellular-vesicle measurements in 2D and 3D lung-cancer cell models.
- **Authors:** Pascal Rüedi, Sarina Seiter, Stephan Handschin, Chiara Lombardo, Jaime Ortega Arroyo, Romain Quidant
- **arXiv:** `2611.27422v2` (first submitted 2026-11-20T10:24:01Z; revised 2026-12-02T11:20:35Z; categories: `q-bio.QM`, `cond-mat.mtrl-sci`, `physics.chem-ph`)
- **Evidence for ranking:** Relevant molecular/biomedical assay; revision is in the announcement window. Not in the supplied 10-candidate signal pool, so no candidate-level score or attention value is available.
- **Claimed contribution:** The preprint reports direct label-free assays in native matrices, including extracellular-vesicle secretion measurements from cell models using 50 μL in 10 minutes.
- **Caveat:** The abstract describes cell-model assays, not clinical validation; it does not provide cohort-level or independent-site validation details.
- **Announcement type:** revision, 2026-12-03 batch (v2 posted 2026-12-02)
- **Themes:** Biomedical & translational medicine; Molecular & cell biology

### 2. [HydraFlow: A Controlled Comparison of Guidance Mechanisms for 5'UTR Design](https://arxiv.org/abs/2612.03343)
- **Abstract:** HydraFlow compares six guidance mechanisms for generating mRNA 5′UTRs, evaluating target attainment alongside how well generated sequences preserve measured and computed property distributions.
- **Authors:** Jae-Won Lee, Sang-Heon Lee, Seungjin Choi, Hyunjin Shin
- **arXiv:** `2612.03343v1` (published 2026-12-02T07:51:21Z; categories: `q-bio.QM`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Signal score `0.50`, entirely from `cross_lists: 2`; no HF upvotes, HN points/comments, or citation values were recorded for this candidate. Relevance-ranked, not a claim of measured popularity.
- **Claimed contribution:** In its MPRA-based evaluation, predictor-guided methods had 27–30% mean normalized Wasserstein-1 distances across MRL, MFE and GC content, versus about 43% for classifier-free methods; authors also report a toy benchmark and exact-posterior analysis.
- **Caveat:** The authors note that differing training objectives, networks and budgets complicate isolating guidance effects, and call for validation across lengths, datasets and cellular contexts. MRL partly relies on learned predictors and MFE is computed, not a direct functional assay of newly designed sequences.
- **Announcement type:** new submission, 2026-12-03 batch
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis; Quantitative methods

### 3. [EbX: Explanation-Guided Acquisition for Active Learning under Expensive Oracles](https://arxiv.org/abs/2612.03643)
- **Abstract:** EbX uses learned Shapley-based residue attribution to choose protein-design candidates for costly oracle evaluation, replacing an alanine-scan component in a benchmarked active-learning method.
- **Authors:** Yannick Vogt, Kiana Farhadyar, Mehdi Naouar, Maria Kalweit, Gabriel Kalweit
- **arXiv:** `2612.03643v1` (published 2026-12-02T11:26:58Z; categories: `q-bio.BM`)
- **Evidence for ranking:** Signal score `0` with no score components; the collector found no external attention for this candidate. Ranked for direct protein-design relevance, not as an unimportant paper.
- **Claimed contribution:** Across 8 protein environments, 11 baselines and 20 paired replicates, the authors report significant improvement over SILO in 3 environments and no significant deterioration, for both best proposed fitness and top-100 mean fitness.
- **Caveat:** The evaluation uses in-silico oracles and benchmark datasets, not new wet-lab experiments; oracle architecture and training seed can affect method rankings.
- **Announcement type:** new submission, 2026-12-03 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis; Quantitative methods

### 4. [Intermittent Target Search on DNA with Broad Sliding-Time Distributions](https://arxiv.org/abs/2612.03103)
- **Abstract:** A first-passage/renewal model analyzes how protein sliding, detachment and rebinding combine to determine target-search times on DNA, including anomalous sliding dynamics.
- **Authors:** Jitin Rajoria, Arnab Pal
- **arXiv:** `2612.03103v1` (published 2026-12-02T04:01:32Z; categories: `cond-mat.stat-mech`, `cond-mat.soft`, `physics.bio-ph`, `physics.chem-ph`, `q-bio.QM`)
- **Evidence for ranking:** Signal score `1.00`, entirely from `cross_lists: 4`; no HF/HN attention or citation values were recorded for this candidate. This is breadth of cross-listing, not readership.
- **Claimed contribution:** The authors derive general search-time and fluctuation expressions and report that intermittent unbinding can yield a finite optimal detachment rate for sub-diffusive sliding; conclusions for ordinary diffusion depend on reattachment rate and DNA length.
- **Caveat:** This is a theoretical model, not a new molecular experiment. It assumes target recognition occurs during sliding and models independent random reattachment, among other simplifying conditions.
- **Announcement type:** new submission, 2026-12-03 batch
- **Themes:** DNA & genomics; Biochemistry & proteins; Quantitative methods

### 5. [When Does a GPU Shorten All-Pairs Genome Comparison? End-to-End Modelling and Scaling with cuDDL](https://arxiv.org/abs/2612.02693)
- **Abstract:** cuDDL benchmarks GPU and CPU stages for large all-pairs microbial-genome comparisons and models when compute, decompression or durable storage limits end-to-end runtime.
- **Authors:** Tim Dortmann, Markus Vieth, Bertil Schmidt
- **arXiv:** `2612.02693v1` (published 2026-12-01T20:03:41Z; categories: `cs.DC`, `q-bio.GN`)
- **Evidence for ranking:** Signal score `0.25`, entirely from `cross_lists: 1`; no HF/HN attention or citation values were recorded for this candidate.
- **Claimed contribution:** Evaluations on an RTX 5090 workstation, GH200 and A100 nodes report that GPU advantage depends on the end-to-end critical path; a calibrated model predicts in-domain GPU runs within 2.5% total error, and output reduction can change whether compute or I/O dominates.
- **Caveat:** Performance depends on hardware, storage and workload; these results do not imply a general GPU speedup for genome analysis.
- **Announcement type:** new submission, 2026-12-03 batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 6. [Making Scientific Decisions Explicit in Agent-Driven Bioinformatics](https://arxiv.org/abs/2612.03627)
- **Abstract:** VerioBench measures workflow selection and failure recovery in agent-driven bioinformatics, separating decision errors from execution barriers and scoring mismatches.
- **Authors:** Zhenyu He, Xihao Piao, Lingwei Zhu, Zheng Chen
- **arXiv:** `2612.03627v1` (published 2026-12-02T11:10:46Z; categories: `cs.AI`, `q-bio.QM`)
- **Evidence for ranking:** Signal score `0.25`, entirely from `cross_lists: 1`; no HF/HN attention or citation values were recorded for this candidate.
- **Claimed contribution:** The authors evaluate five agent configurations on 290 reviewed cases from 66 Snakemake workflows, and separately report 97 of 121 tasks completing submitted targets and 92 meeting the whole-task criterion in a Verio cohort.
- **Caveat:** The evaluations cover a finite workflow set and reviewed task contexts; these scores do not establish reliable autonomous bioinformatics across labs or scientific domains.
- **Announcement type:** new submission, 2026-12-03 batch
- **Themes:** Bioinformatics & sequence analysis; Quantitative methods

### 7. [ORCHID: A Semantic Extension of mCODE for Radiomics and Dosiomics in Radiotherapy](https://arxiv.org/abs/2611.41590)
- **Abstract:** ORCHID extends the mCODE oncology data model with imaging, radiomics and dosiomics concepts, then checks ontology consistency and queries synthetic patient records.
- **Authors:** Odette Rios-Ibacache, Gaetan Butault, Amal Zouaq, John Kildea
- **arXiv:** `2611.41590v2` (first submitted 2026-11-30T16:42:21Z; revised 2026-12-02T01:38:59Z; categories: `physics.med-ph`)
- **Evidence for ranking:** The revision falls in the batch window, but the paper is not in the supplied candidate pool; no candidate-level score or attention value is available. The arXiv comment says v2 fixed a typo and added supplementary material.
- **Claimed contribution:** The authors report an ontology with 99 imaging/radiomics/dosiomics data elements and no logical inconsistencies; ten synthetic mCODE-based records were queried with SPARQL.
- **Caveat:** Validation is ontology consistency and information retrieval on synthetic instances, not clinical adoption or validation on real patient cohorts.
- **Announcement type:** revision, 2026-12-03 batch (v2 posted 2026-12-02)
- **Themes:** Biomedical & translational medicine; Medical physics & imaging

### 8. [Leveraging a fine-tuned time-series foundation model for respiratory signal prediction with a limited number of patients: a feasibility study](https://arxiv.org/abs/2612.02886)
- **Abstract:** The study compares respiratory-signal prediction methods on RespDB, testing Chronos-2 fine-tuning and other approaches across patient-separated train, validation and test sets.
- **Authors:** Changhwan Kim, Min Cheol Han, Chae-Seon Hong, Hojin Kim, Ho Lee, Dong Wook Kim, Jin Sung Kim
- **arXiv:** `2612.02886v1` (published 2026-12-01T23:18:49Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score `0` with no score components; no external attention was found for this candidate in the collector. Ranked for direct medical-physics relevance.
- **Claimed contribution:** On the stated split (215 training, 84 validation and 117 test patients), the authors report the fine-tuned model had the lowest RMSE among 12 methods at 480, 920 and 1360 ms prediction horizons.
- **Caveat:** This is a feasibility study on one public database; external-institution and prospective workflow validation are not established by the abstract.
- **Announcement type:** new submission, 2026-12-03 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 9. [Inside the Sphere: The Role of Intracellular Structure in Diffusion MRI Cell-Size Estimation](https://arxiv.org/abs/2612.02798)
- **Abstract:** Simulated diffusion-MRI signals test how nuclei and organelle-like inclusions affect cell-radius estimates from a homogeneous-sphere model.
- **Authors:** Erick J. Canales-Rodríguez, Ekin Taskin, Juan Manuel Górriz, Jean-Philippe Thiran, Jonathan Rafael-Patiño
- **arXiv:** `2612.02798v1` (published 2026-12-01T21:28:32Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score `0` with no score components; no external attention was found for this candidate in the collector.
- **Claimed contribution:** In simulations, radius errors were generally below 5% for examined 3–5 μm cells with multiple diffusion times, but approached 40% in some larger-cell, single-time configurations; permeability and fitting assumptions changed the error.
- **Caveat:** The results are simulation-based and conditional on the modeled geometries, permeabilities and acquisition settings; they are not validation on patient images.
- **Announcement type:** new submission, 2026-12-03 batch
- **Themes:** Medical physics & imaging; Molecular & cell biology

### 10. [TorchBeam: Cone Beam CT projection simulation in PyTorch](https://arxiv.org/abs/2612.02790)
- **Abstract:** TorchBeam is a PyTorch/CUDA framework for cone-beam CT projection and scatter simulation, intended to support reconstruction-method development.
- **Authors:** Nikita Moriakov, Efstratios Gavves, Jonathan H. Mason, Carmen Seller-Oria, Jonas Teuwen, Jan-Jakob Sonke
- **arXiv:** `2612.02790v1` (published 2026-12-01T21:22:54Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score `0` with no score components; no external attention was found for this candidate in the collector.
- **Claimed contribution:** The preprint describes a quasi-Monte Carlo scatter simulator with per-voxel water/bone mixtures, implemented as a CUDA extension and tested against Geant4.
- **Caveat:** Agreement with Geant4 is a simulation comparison; the abstract does not report validation against physical scanner measurements.
- **Announcement type:** new submission, 2026-12-03 batch
- **Themes:** Medical physics & imaging; Quantitative methods

## Trending Research Themes

- **Sequence design with explicit fidelity checks:** HydraFlow evaluates target attainment against side-property distributions for RNA 5′UTRs, while EbX uses residue-level attribution in protein-design active learning. The endpoints and evidence differ; HydraFlow's MPRA-based benchmark and EbX's in-silico oracles are not independent wet-lab validations of generative design.
- **Biomedical data infrastructure and model evaluation:** cuDDL examines end-to-end genome-comparison bottlenecks; VerioBench audits agent decisions in existing bioinformatics workflows; ORCHID formalizes oncology imaging data. These are separate engineering contributions, not evidence of a unified field-wide shift.
- **Measurement and imaging methods:** the biosensor preprint measures vesicle signals in cell models; the respiratory paper benchmarks prediction on RespDB; the MRI study is simulated; TorchBeam compares simulated projections with Geant4. Their validation levels should not be conflated.
- **Molecular search theory:** the DNA target-search paper extends a theoretical framework to non-Markovian sliding, without adding experimental measurements.

## Open Problems and Research Directions

- **Test sequence-design results beyond model-based benchmarks.** HydraFlow's authors call for validation across sequence lengths, datasets and cellular contexts, and EbX relies on in-silico oracles. Follow-up work could synthesize a blinded, matched set of generated and baseline 5′UTRs/protein variants, measure translation or protein fitness with independent assays, and report uncertainty and distributional fidelity across held-out contexts.
- **Establish biosensing robustness and imaging transfer.** The lipopolymer study reports cell-model assays, while the imaging papers rely on a public respiratory dataset, simulated MRI signals or Geant4 comparisons. Replication across independent labs and sample matrices, physical phantoms or scanner measurements, and external patient-separated datasets would clarify which gains transfer beyond the reported settings.
- **Audit decision failures in broader bioinformatics use.** VerioBench identifies workflow-choice and recovery errors in reviewed cases. A follow-up benchmark could add independently authored pipelines, varied biological questions and tool versions, then test whether decision traces and recovery checks improve correctness without silently changing the intended analysis.

## Takeaway

Today's selected work is method-heavy: sequence-design benchmarks, analysis infrastructure, biosensing and imaging tools. The candidate signals offer little direct evidence of audience attention, so this is a relevance-ranked “notable papers” digest—not a popularity chart. Several authors report promising benchmark or simulation results, but independent experimental and external-setting validation remains the main boundary.

## Method and sources

- **Window:** daily arXiv announcement batch announced 2026-12-03. The batch covers submissions or revisions from `2026-12-01T19:00:00Z` through `2026-12-02T19:00:00Z`; this report was snapshotted at `2026-12-03T03:09:19Z`. It uses today's batch, not a prior batch.
- **Candidate corpus:** the supplied signals file `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-03.signals.json` (10 new candidates; arXiv/Hugging Face/Hacker News collectors reported `ok`) plus a broad arXiv API query for `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`. The first 200 results extended back to 2026-11-17 and contained 12 new submissions/revisions in the batch; the 10 submissions in the signal pool and two newly verified v2 revisions were checked. Two peripheral candidates (acoustic biodiversity sampling and general decision certification with only a secondary protein-engineering application) were not selected.
- **Ranking:** No candidate had recorded HF upvotes, HN points/comments, or Semantic Scholar citation values in the supplied pool. Nonzero scores here reflect cross-list breadth only: `2612.03103` score `1.00` / 4 cross-lists; `2612.03343` `0.50` / 2; `2612.02693` and `2612.03627` each `0.25` / 1. Other selected pool candidates scored `0` with no components; zero is not evidence of unimportance. The two revisions were absent from the signal pool and have no candidate-level score. Semantic Scholar retrieval was unavailable (`HTTP 400`), so citation totals and velocity could not be corroborated. The score is not treated as a popularity measure; ordering prioritizes relevance and the evidence reported by the papers.
- **Primary sources:** every listed abstract and version history was verified on its linked arXiv page. Full HTML text was also checked for the three leading molecular papers (`2611.27422v2`, `2612.03343v1`, `2612.03643v1`); for the latter two, the reported limitations include need for independent biological validation and dependence on in-silico oracles, respectively.
- **Coverage caveat:** arXiv is not a representative index of biomedical research. This report does not cover bioRxiv, medRxiv, journal literature or all clinical and experimental biology preprints. No medical advice or practice-changing clinical claim is intended.
