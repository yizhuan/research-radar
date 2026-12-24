# Daily biology & biomedicine — 24 Dec 2026 announcement batch

10 notable recent papers. The recurring pattern is computational methods for protein provenance and design, perturbation retrieval, genomic model evaluation, and MRI-free PET staging; the spoken agenda is to separate benchmark performance from biological or clinical validation. arXiv has no official trending chart: this is an inferred, relevance-ranked selection from an incomplete biomedical corpus. No external-attention signal was recorded for any candidate, so this is not a measured popularity ranking.

## Notable recent papers

### 1. [Post-hoc detection of AI-generated proteins from sequence alone](https://arxiv.org/abs/2612.38435)
- **Abstract:** ALIBI is an ensemble that classifies protein sequences as AI-generated, reporting high held-out detection rates across several design-model families and some cross-family tests.
- **Authors:** Jonathan R. Ouyang
- **arXiv:** `2612.38435v1` (published 2026-12-23 06:46:41 UTC; categories: `q-bio.BM`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** In the candidate pool: score 0.50, 2 cross-lists; no Hugging Face or Hacker News attention signal. Score reflects cross-list breadth only here, not readership.
- **Claimed contribution:** The preprint reports ALIBI detects held-out ProteinMPNN and ESM-IF designs at 98.8% and 97.5% at 1% FPR, with additional tests on other design systems and 225 natural controls.
- **Caveat:** These are computational sequence-classification evaluations on selected design/control sets; the paper does not demonstrate wet-lab validation or operational biosecurity-screening effectiveness.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 2. [CREST: Contrastive Metric Learning for Perturbation Modeling and Retrieval](https://arxiv.org/abs/2612.38195)
- **Abstract:** CREST learns a shared contrastive space to rank perturbation-response matches and retrieve expression responses across unseen cellular contexts.
- **Authors:** An Wang, David Richmond, Meena Subramanian, Alexander P. Wu
- **arXiv:** `2612.38195v1` (published 2026-12-23 02:38:59 UTC; categories: `q-bio.QM`, `cs.AI`)
- **Evidence for ranking:** In the candidate pool: score 0.25, 1 cross-list; no Hugging Face or Hacker News attention signal. Relevant to perturbation transcriptomics and target discovery.
- **Claimed contribution:** The preprint reports improved retrieval under cell-line holdout on LINCS L1000 and a multi-context Perturb-seq benchmark, where it outperforms 12 of 13 baselines; these are computational benchmark results.
- **Caveat:** Authors note context features use baseline expression, retrieval is limited by reference-atlas coverage, and single-cell tests use condition-level pseudobulks rather than modeling individual cells. No experimental follow-up is reported.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** RNA & transcriptomics; Omics & single-cell methods; Quantitative methods

### 3. [Tau2Braak: MRI-Free Tau-PET Braak Staging via Discrete Flow Matching for Alzheimer's Disease](https://arxiv.org/abs/2612.38638)
- **Abstract:** Tau2Braak predicts Braak stage from a single Tau-PET scan by sampling plausible anatomy and aggregating stage predictions, flagging uncertain cases for MRI.
- **Authors:** Saurav Dosi, Wanbin Tan, Hassan Rivaz, Gloria Chiang, Amir H. Goldan
- **arXiv:** `2612.38638v1` (published 2026-12-23 09:06:13 UTC; categories: `cs.CV`, `cs.LG`, `physics.med-ph`)
- **Evidence for ranking:** In the candidate pool: score 0.50, 2 cross-lists; no Hugging Face or Hacker News attention signal. A direct medical-imaging application with validation reported on multiple datasets.
- **Claimed contribution:** The preprint reports 84.9% seven-stage and 89.6% four-class accuracy in five-fold cross-validation on 167 scans from two sites, plus no-retraining evaluations on ADNI4 and NACC.
- **Caveat:** Authors state the scans use one tracer and two sites, some stages are rare, PET staging only approximates post-mortem stages, and motion/native-space testing remains open. This is retrospective model evaluation, not evidence of clinical utility.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Biomedical & translational medicine; Medical physics & imaging; Quantitative methods

### 4. [StrandXAI: Motif Localization, Spacing Generalization, and Strand Robustness in Genomics](https://arxiv.org/abs/2612.37993)
- **Abstract:** StrandXAI tests whether genomic models that localize sequence motifs also generalize to motif spacing and reverse-complement changes.
- **Authors:** Sepehr Salem Ghahfarokhi, Mohammed Nayeem Uddin, M. Moein Esfahani, Amir Sabbaghziarani, Armin Mikler, Raj Sunderraman, Murray Patterson, Mohammed Alser
- **arXiv:** `2612.37993v1` (published 2026-12-22 22:16:31 UTC; categories: `q-bio.GN`, `cs.LG`)
- **Evidence for ranking:** In the candidate pool: score 0.25, 1 cross-list; no Hugging Face or Hacker News attention signal. Relevance is its direct evaluation of DNA-model explanations and generalization.
- **Claimed contribution:** Across 12 matched configurations, the preprint reports that increasing receptive field improved incorrect-spacing rejection from 19.0% to 89.0%; in a separate evaluation of 7,949 country-held-out rifampicin-resistance isolates, reverse-complement augmentation raised prediction agreement from 38.09% to 97.60% with little forward-AUROC change.
- **Caveat:** The work evaluates model behavior on specified synthetic/model tasks and a particular resistance-isolate dataset; it does not establish a general biological mechanism or clinical decision benefit.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Biomedical & translational medicine

### 5. [Surface geometry and mechanochemical feedback in models of gastrulation](https://arxiv.org/abs/2612.38740)
- **Abstract:** The paper combines surface-patterning and tissue-folding models with Drosophila invagination experiments to examine how geometry and myosin feedback affect gastrulation dynamics.
- **Authors:** Alexander V. Spirov
- **arXiv:** `2612.38740v1` (published 2026-12-23 09:54:29 UTC; categories: `q-bio.TO`)
- **Evidence for ranking:** Candidate score 0.00 and 0 cross-lists; no external attention signal was found. Included for direct tissue/molecular biology relevance, not because zero denotes low importance.
- **Claimed contribution:** The preprint reports model predictions about surface geometry and mechanochemical feedback, with experimental perturbations showing broader myosin profiles and slower invagination under the tested conditions.
- **Caveat:** The attachment kinetics remain unresolved, and modeled responses depend on contour and observation window; the conclusions are bounded to the reported Drosophila/model setup.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Molecular & cell biology; Quantitative methods

### 6. [BG-AGT: Natural Language Driven Agentic Orchestration for End to End Bacterial Comparative Genomics](https://arxiv.org/abs/2612.38052)
- **Abstract:** BG-AGT maps natural-language requests to fixed bacterial-genomics pipelines rather than generating analysis code dynamically.
- **Authors:** Amlan Audri, Sakib Abrar Hossain, Md. Shaheenur Islam Sumon, Maqsud Hossain, Susu M. Zughaier, Muhammad E. H. Chowdhury
- **arXiv:** `2612.38052v1` (published 2026-12-22 23:27:03 UTC; categories: `cs.AI`, `q-bio.GN`)
- **Evidence for ranking:** In the candidate pool: score 0.25, 1 cross-list; no Hugging Face or Hacker News attention signal. The arXiv record says the manuscript was submitted to Bioinformatics for consideration, not accepted.
- **Claimed contribution:** The authors report that the four-tool v0.1 release handled 631 of 750 model-case combinations correctly on all three trials; v1.0 adds further pipeline functions.
- **Caveat:** Evaluation described is on v0.1, while the abstract also describes later v1.0 additions; testing covers scripted cases, not end-to-end expert use or clinical microbiology outcomes.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 7. [Higher-order Lie group solvers for protein backbone generative models](https://arxiv.org/abs/2612.37989)
- **Abstract:** The authors evaluate higher-order Lie-group ODE solvers as a way to reduce network evaluations when sampling protein backbones from flow-matching models.
- **Authors:** Barbora Barancikova, Cristopher Salvi
- **arXiv:** `2612.37989v1` (published 2026-12-22 22:11:58 UTC; categories: `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** In the candidate pool: score 0.25, 1 cross-list; no Hugging Face or Hacker News attention signal. Relevant to the computational efficiency of protein-generation methods.
- **Claimed contribution:** Across five pretrained models, the preprint reports that selected Adams–Bashforth and exponential methods often match converged sample distributions with several-fold fewer function evaluations than first-order Lie-Euler steps on the trained ODE.
- **Caveat:** The speed advantage is smaller under inference-time rotation annealing, which the authors say is currently used to reach competitive designability; the evaluation is computational and distribution-based.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 8. [GenZ: Universal Compression of FASTA, FASTQ, and FASTR representations](https://arxiv.org/abs/2612.37945)
- **Abstract:** GenZ losslessly preserves IUPAC symbols and formatting while preprocessing or compressing common genomic sequence-file formats.
- **Authors:** Anushka Ravishankar Venkatdas, Adrian Tkachenko, Allison Kim, Aman Syed, Farah Silk, Jood Jumah, Isaiah Bryant, Mohammed Alser
- **arXiv:** `2612.37945v1` (published 2026-12-22 21:24:38 UTC; categories: `cs.DC`, `q-bio.GN`)
- **Evidence for ranking:** In the candidate pool: score 0.25, 1 cross-list; no Hugging Face or Hacker News attention signal. Included for direct genomics data-integrity relevance.
- **Claimed contribution:** The preprint evaluates three reference genomes and six FASTQ datasets; it reports lossless round trips for cases where five tested tools were lossy, with bounded runtime/compression-ratio overhead, and reports standalone compression ratios.
- **Caveat:** Results cover selected datasets and compressor implementations; relative gains depend on data composition and pipeline, and the paper does not assess downstream biological-analysis effects.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Quantitative methods

### 9. [The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses](https://arxiv.org/abs/2612.38860)
- **Abstract:** The authors compare a minimal coding-agent setup with specialized and classical planners for computational retrosynthesis on drug-like and held-out molecule benchmarks.
- **Authors:** Alejandro Flores Sepúlveda, Jean-Louis Reymond
- **arXiv:** `2612.38860v1` (published 2026-12-23 11:18:34 UTC; categories: `cs.LG`, `cs.AI`, `q-bio.QM`)
- **Evidence for ranking:** In the candidate pool: score 0.50, 2 cross-lists; no Hugging Face or Hacker News attention signal. Relevance is computational chemistry for drug-like synthesis planning.
- **Claimed contribution:** The preprint reports that its minimal Freehand agent exceeded AOT* first-route plausibility by 16–29 percentage points on a 100-target benchmark, with a further 100-target set and cross-checking by two forward predictors.
- **Caveat:** These are predicted route-plausibility benchmarks, not laboratory syntheses; the claimed API-cost comparison is an estimate and should not be read as experimental feasibility.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Quantitative methods

### 10. [REEF: Self-Configuring Laboratories for Autonomous Scientific Discovery](https://arxiv.org/abs/2612.38216)
- **Abstract:** REEF simulates how laboratory equipment layouts and movable modules affect reconstructed iPS-cell and CRISPR-Cas9 discovery programmes.
- **Authors:** Sucheendra K. Palaniappan, Ayako Yachie, Yukiko Matsuoka, Samik Ghosh, Hiroaki Kitano
- **arXiv:** `2612.38216v1` (published 2026-12-23 03:01:50 UTC; categories: `cs.CE`, `cs.AI`, `q-bio.QM`)
- **Evidence for ranking:** In the candidate pool: score 0.50, 2 cross-lists; no Hugging Face or Hacker News attention signal. Included for its explicit biotechnology-laboratory application; rank reflects relevance, not attention.
- **Claimed contribution:** In 30 paired simulations per reconstructed path, the authors report that a fixed core with mobile modules shortened simulated completion times under some move-time assumptions; results varied with path predictability and move duration.
- **Caveat:** Timings are planning estimates from simulations, not physical laboratory trials; the authors explicitly leave real execution and self-improving configuration policies for future testing.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Quantitative methods

## Trending Research Themes

- Computational prioritization and protein-design infrastructure: ALIBI evaluates sequence provenance, the Lie-group solver targets faster backbone sampling, and the retrosynthesis study compares planning architectures. These are separate computational tasks; none alone demonstrates laboratory performance.
- Perturbation and genome-model evaluation: CREST prioritizes transcriptional responses across contexts, while StrandXAI tests whether motif attribution tracks relational generalization. Both underline that benchmark choice can change what “good” model performance means.
- Genomic data and workflow tooling: BG-AGT fixes pipeline execution behind natural-language orchestration; GenZ addresses lossless handling of ambiguous nucleotide symbols. They solve different operational layers and are not evidence of biological discovery.
- Biomedical and tissue-scale modeling: Tau2Braak evaluates MRI-free Tau-PET staging retrospectively; the gastrulation paper links mechanochemical models to perturbation observations. Neither establishes clinical utility or a universal mechanism.

## Open Problems and Research Directions

- **Prospective validation beyond benchmarks:** ALIBI, CREST, the retrosynthesis comparison, BG-AGT, and REEF rely mainly on computational or simulated evaluations. Follow-up work could test blinded sequences with independent design families, prospectively synthesize a subset of ranked routes, and run fixed pipelines or equipment policies in independent laboratories with predeclared success criteria.
- **Generalization across data and contexts:** Tau2Braak authors call for additional readers, cohorts, and tracers; CREST identifies limited context features and reference-atlas coverage; StrandXAI tests a specific model/task suite. Useful next steps include multi-site, multi-tracer evaluations with stage-balanced samples, held-out biological contexts and perturbation modalities, and independent genomic tasks where attribution and relational generalization are scored separately.
- **Connect engineering metrics to downstream biology:** GenZ reports compression and round-trip behavior, while protein-generation solvers report sampling efficiency/distribution metrics. A concrete follow-up is to test whether these engineering gains preserve downstream analysis outputs or experimentally measured design quality under controlled, matched compute budgets.

## Takeaway

This announcement batch is strongest in computational tools and evaluation methods, not new experimentally established therapeutic findings. The clearest cross-paper lesson is to measure the intended downstream task—retrieval, generalization, staging, or experimental execution—rather than treating a convenient proxy as validation. Attention evidence is too sparse to justify calling these the most popular papers.

## Method and sources

- **Window:** daily announcement batch for 2026-12-24; arXiv submission window 2026-12-22 19:00:00 UTC through 2026-12-23 19:00:00 UTC; announced 2026-12-24 01:00 UTC. Snapshot: 2026-12-24 03:10:42 UTC.
- **Candidate scope:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`, including cross-listed work with clear biomedical or molecular relevance. The collector returned 12 candidates; 10 were selected, with marginally relevant general biomechanics and population/evolution theory excluded.
- **Ranking:** the supplied signal file was primary; it recorded 0 candidates with external attention. HF and HN collection statuses were `ok`, but selected candidates had no corresponding upvote, point, or comment values; Semantic Scholar citation data were unavailable. Candidate scores were 0.50 (2 cross-lists), 0.25 (1 cross-list), or 0.00 (no recorded cross-lists or external attention). Because these scores did not measure attention here, papers are titled and ordered as notable recent papers by direct relevance and evidence reported, not as a popularity ranking. A zero score is not evidence of unimportance.
- **Signal availability:** the signal collector reported 115 Hugging Face and 17 Hacker News items checked; no corresponding attention signals appeared among these candidates. Semantic Scholar was unavailable (HTTP 429), so citation totals and influential-citation evidence could not be checked. No independent technical-discussion signal was used in the ranking.
- **Metadata verification:** each selected record was checked against its arXiv abstract page for version, authors, date, categories, and abstract. Full-text HTML was available and consulted for Tau2Braak and CREST; ALIBI had no arXiv HTML conversion, and local PDF text-extraction tools were unavailable, so its abstract page alone supported the summary. Claims and caveats above are attributed to the preprints; computational, simulation, retrospective cohort, and experimental evidence are distinguished.
- **Collector source:** `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-24.signals.json`.
- **Primary records:** https://arxiv.org/abs/2612.38435 ; https://arxiv.org/abs/2612.38195 ; https://arxiv.org/abs/2612.38638 ; https://arxiv.org/abs/2612.37993 ; https://arxiv.org/abs/2612.38740 ; https://arxiv.org/abs/2612.38052 ; https://arxiv.org/abs/2612.37989 ; https://arxiv.org/abs/2612.37945 ; https://arxiv.org/abs/2612.38860 ; https://arxiv.org/abs/2612.38216
- **Category query:** `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`.

arXiv is not a representative index of biomedical work; many clinical and experimental preprints appear on bioRxiv or medRxiv. This report does not cover those repositories or the biomedical literature as a whole, and none of these preprints is practice-changing clinical evidence.
