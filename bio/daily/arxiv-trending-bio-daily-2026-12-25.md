# Daily biology & biomedicine — 25 Dec 2026 announcement batch

9 notable recent papers. The batch spans single-cell atlas inference, computational pathology and research agents, alongside molecular catalysis, DNA storage and medical-physics methods. The agenda is to distinguish algorithmic or theoretical claims from experimental and clinical evidence. arXiv has no official trending chart; this is an inferred, relevance-ranked summary from a small, incomplete biomedical index, not a measured popularity ranking.

## Notable recent papers

### 1. [Endogenous negative controls resolve missing-control bias in human atlases](https://arxiv.org/abs/2612.40173)
- **Abstract:** Evidence-Constrained Neural Reference Learning (ENRL) uses co-sampled non-target cell types as internal negative controls to reduce cohort and processing confounding in human single-cell atlas comparisons.
- **Authors:** Kai Guo
- **arXiv:** `2612.40173v1` (published 2026-12-24 02:02:41 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.00, 0 cross-lists; no HF/HN attention or citation component was recorded. Ranked for direct relevance and the reported multi-organ human-atlas analysis, not popularity; zero does not imply unimportance.
- **Claimed contribution:** The preprint reports analyses spanning six organs and over 2,000 donors; across five organs ENRL reduced null false positives 3.8–4.4-fold, with additional analyses in 1,228 brain donors.
- **Caveat:** These are retrospective atlas analyses and method-specific results, not prospective clinical validation; Semantic Scholar citation evidence was unavailable.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Omics & single-cell methods; Quantitative methods; Biomedical & translational medicine

### 2. [Towards Image-Oriented Supervision via Gene Expression Deconvolution](https://arxiv.org/abs/2612.40632)
- **Abstract:** The method maps deconvolved spatial-transcriptomic cell proportions to visually coherent cell categories, then uses them as weak supervision to predict proportions from H&E image patches.
- **Authors:** Emanuele Carelli, Kazuya Nishimura, Hajime Nagahara
- **arXiv:** `2612.40632v1` (published 2026-12-24 09:07:21 UTC; categories: `cs.CV`, `q-bio.GN`, `q-bio.TO`)
- **Evidence for ranking:** Collector score 0.50, 2 cross-lists; no HF/HN attention or citation component was recorded. Relevance is computational pathology linked to gene-expression data.
- **Claimed contribution:** The preprint reports better proportion-estimation and classification metrics than adapted baselines on three public datasets, with ablations of the taxonomy mapping and robust-training components.
- **Caveat:** Both training and evaluation rely on deconvolution-derived targets; the authors identify expert cell-level annotations as a needed validation source. The arXiv comment says the preprint is under review at IEEE ISBI 2027, not accepted.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Omics & single-cell methods; Biomedical & translational medicine; Bioinformatics & sequence analysis

### 3. [CellScientist: Grounding Autonomous Scientific Discovery in Biological Knowledge and Data](https://arxiv.org/abs/2612.39806)
- **Abstract:** CellScientist couples checks on question–data–estimand alignment with retrieved biological priors to plan and execute computational analyses of single-cell and spatial-omics datasets.
- **Authors:** Yuyang Sun, Tianjie Ju, Xiaotian Wang, Hao Fei
- **arXiv:** `2612.39806v1` (published 2026-12-23 19:00:11 UTC; categories: `q-bio.GN`, `cs.MA`)
- **Evidence for ranking:** Collector score 0.25, 1 cross-list; no HF/HN attention or citation component was recorded. Ranked for direct computational-biology relevance and evaluation across 20 omics topics.
- **Claimed contribution:** In the preprint's benchmark, one blinded automated reviewer rated 300 generated manuscripts; with the same GPT backbone, CellScientist scored higher than OpenScientist on 19 of 20 topics, with a mean composite difference of 0.81 on a 1–10 scale.
- **Caveat:** The comparison uses a single automated reviewer and generated manuscripts, not independent expert review or experimental validation of the generated findings; significance scores did not uniformly improve.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Omics & single-cell methods; Bioinformatics & sequence analysis; Quantitative methods

### 4. [Dynamic catalysis is the opposite of kinetic proofreading](https://arxiv.org/abs/2612.39970)
- **Abstract:** A stochastic model proposes that random catalyst conformational transitions can increase turnover without external periodic drive, at the cost of energy dissipation, but do not improve selectivity beyond equilibrium limits.
- **Authors:** James B Wang, Akshit Goyal, Avi I. Flamholz
- **arXiv:** `2612.39970v1` (published 2026-12-23 21:05:15 UTC; categories: `q-bio.MN`, `cond-mat.dis-nn`, `cond-mat.stat-mech`, `physics.chem-ph`)
- **Evidence for ranking:** Collector score 0.75, 3 cross-lists—the highest in this pool, entirely from cross-list breadth; no HF/HN attention or citation component was recorded. Ranked for direct molecular-catalysis relevance.
- **Claimed contribution:** The preprint's theoretical model links enhanced turnover to stochastic conformational cycling and increased dissipation, distinguishing this speed–energy trade-off from proofreading's energy-linked selectivity improvement.
- **Caveat:** The abstract describes a model, not biochemical experimental validation; the proposed connection to observed motor-protein behavior remains an explanatory possibility.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

### 5. [Beezy: A Hybrid DNA Storage Architecture for Strand Order Recovery](https://arxiv.org/abs/2612.40309)
- **Abstract:** Beezy uses sequence features and short headers to reconstruct the order of DNA-storage strands while keeping a full position map digitally, reducing the need for long per-strand indices.
- **Authors:** Guanjin Qu, Tao Han, Huaming Wu
- **arXiv:** `2612.40309v1` (published 2026-12-24 04:46:54 UTC; categories: `cs.IR`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.25, 1 cross-list; no HF/HN attention or citation component was recorded. Included for direct DNA/genomics relevance and because the abstract reports both simulations and an in-vitro result.
- **Claimed contribution:** The preprint reports complete image-file recovery at 7× sequencing depth in vitro and at 11× depth under 10% insertion/deletion/substitution errors in simulation; its 1-PB nucleotide-saving estimate is a calculation under stated strand-budget assumptions.
- **Caveat:** The tested payload is an image file, and the storage-scale advantage is calculated rather than demonstrated at petabyte scale; the paper notes primers and error-correction redundancy are excluded from that estimate.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Quantitative methods

### 6. [Task-dependent costs of eye-hand coordination after stroke: temporal variability and reaching accuracy](https://arxiv.org/abs/2612.40081)
- **Abstract:** A small study compares eye–hand coordination tasks in eight controls and ten people with middle cerebral artery stroke, reporting greater timing variability and task-dependent effects on reaching.
- **Authors:** Todd E. Hudson, Mahya Beheshti, Raivardhan Gadde, Bethany Lum, John-Ross Rizzo
- **arXiv:** `2612.40081v1` (published 2026-12-23 23:36:23 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.00, 0 cross-lists; no HF/HN attention or citation component was recorded. Included for direct human biomedical relevance, not because zero denotes low importance.
- **Claimed contribution:** The preprint reports more variable relative timing in both stroke cohorts and increased reaching error in all five supported-reach participants during sequential execution; the reported association between error and initiation costs is exploratory.
- **Caveat:** The sample is small (10 stroke participants, with only five in the supported configuration), effects varied across individuals, and the authors do not establish prediction or causality.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 7. [Patient-CT-based Monte Carlo generation and evaluation of paired dose and local Cherenkov data](https://arxiv.org/abs/2612.40047)
- **Abstract:** Geant4 simulations on two patient CT-based stereotactic radiotherapy plans compare absorbed-dose distributions with local Cherenkov photon generation in heterogeneous anatomy.
- **Authors:** Xianghuan He, Changyu Sun, Yao Hao, Robert P. Thomen, Andy N. Wiles, Gregory B. Biedermann, Brian W. Pogue, Rongxiao Zhang
- **arXiv:** `2612.40047v1` (published 2026-12-23 22:35:28 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Collector score 0.00, 0 cross-lists; no HF/HN attention or citation component was recorded. Included for direct medical-physics relevance, not because zero denotes low importance.
- **Claimed contribution:** In simulations of two plans (prostate and lung), local Cherenkov production tracked dose more closely in soft tissue and bone than in aerated lung; the preprint identifies CT-derived air distribution as important to interpreting lung data.
- **Caveat:** This is a two-plan Monte Carlo study under stated optical-property assumptions, not an in-vivo validation or demonstration of clinical dose measurement.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine; Quantitative methods

### 8. [NeuRadon: A Three-Stage Neural Operator for Multi-Geometry Sparse-View CT Reconstruction](https://arxiv.org/abs/2612.40511)
- **Abstract:** NeuRadon learns geometry-conditioned projection and backprojection operators for two-dimensional sparse-view CT reconstruction across scan geometries.
- **Authors:** Hao Wang, Song Hou, Zhaoying Bian, Jianhua Ma, Dong Zeng
- **arXiv:** `2612.40511v1` (published 2026-12-24 07:45:15 UTC; categories: `eess.IV`, `physics.med-ph`)
- **Evidence for ranking:** Collector score 0.25, 1 cross-list; no HF/HN attention or citation component was recorded. Included for its direct medical-imaging application and reported unseen-geometry test.
- **Claimed contribution:** The preprint reports training on LDCT, LoDoPaB-CT and Mayo, and direct evaluation on an unseen DeepLesion scanning geometry without fine-tuning, with PSNR rising from 38.82 to 44.05 dB against the stated comparator.
- **Caveat:** These are reconstruction benchmark results; the abstract does not establish prospective clinical performance or diagnostic benefit.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Medical physics & imaging; Quantitative methods

### 9. [Transverse polarization in neuromodulation](https://arxiv.org/abs/2612.39977)
- **Abstract:** The paper compares transverse-polarization and cable-equation formalisms with full three-dimensional solutions to identify conditions under which their predictions for electrically stimulated membrane polarization converge or diverge.
- **Authors:** Santiago Osorio Jurado, Boshuo Wang, Marom Bikson
- **arXiv:** `2612.39977v1` (published 2026-12-23 21:11:41 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Collector score 0.00, 0 cross-lists; no HF/HN attention or citation component was recorded. Included for theoretical medical-physics relevance, not because zero denotes low importance.
- **Claimed contribution:** The preprint presents a theoretical comparison for passive membranes, relating agreement between the formalisms to cell geometry, morphology and stimulation conditions.
- **Caveat:** The reported conclusions are analytical/model-based; the abstract does not report experimental or clinical validation of neuromodulation outcomes.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Medical physics & imaging; Quantitative methods; Molecular & cell biology

## Trending Research Themes

- Single-cell data interpretation is a recurring methodological concern: ENRL targets cohort-shift confounding in atlas comparisons, the image-supervision paper translates expression-derived proportions into morphology-aligned labels, and CellScientist emphasizes alignment between biological questions, samples and estimands. These address distinct problems and do not independently validate one another.
- Biomedical measurement and reconstruction appear in two different imaging problems: the Cherenkov study tests dose–light correspondence in heterogeneous anatomy, while NeuRadon targets sparse-view CT reconstruction across geometries. Both are computationally evaluated and need broader validation before clinical claims.
- The rest of the pool is more diverse than a single trend: Beezy combines a DNA data-storage design with an in-vitro recovery result, while dynamic catalysis and transverse polarization are model/theory contributions. Their presence does not establish a field-wide shift.

## Open Problems and Research Directions

- **Independent validation of atlas and pathology methods:** For ENRL, CellScientist and image-oriented supervision, test on held-out institutions and processing pipelines; compare against matched controls or expert cell annotations where available, and assess calibration and failure cases before downstream biological conclusions are drawn.
- **Test model predictions against physical systems:** For dynamic catalysis, biochemical assays that vary conformational switching and energy supply could test the predicted turnover–dissipation trade-off. For Beezy, larger-scale synthesis/sequencing runs with controlled strand loss and error profiles could establish robustness beyond the reported image payload and depth settings.
- **Broaden biomedical imaging evidence:** Evaluate NeuRadon on additional scanner geometries and independent clinical datasets, and compare Cherenkov–dose correspondence across more patient plans with measured tissue optical properties, particularly in aerated lung.
- **Strengthen biological and clinical grounding:** Replicate the stroke task effects in a larger, prespecified cohort stratified by reaching support and lesion characteristics; compare transverse-polarization predictions with realistic neuronal morphologies and experimental membrane-polarization measurements.

## Takeaway

Today's pool contains useful methods for single-cell inference, computational pathology and biomedical imaging, but its attention signals are too sparse to support a popularity claim. Most reported results are computational, theoretical or small-sample; the clearest experimental component is Beezy's in-vitro recovery test, which does not establish large-scale storage performance. These are preprints, not practice-changing clinical evidence.

## Method and sources

- **Window:** daily arXiv announcement batch dated 2026-12-25; submission window 2026-12-23 19:00:00 UTC through 2026-12-24 19:00:00 UTC; announced 2026-12-25 01:00:00 UTC. Snapshot: 2026-12-25 03:10:54 UTC. This uses today's batch, not a prior batch.
- **Candidate scope:** the supplied collector returned 9 papers for `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`; cross-listed papers with clear biology or biomedical relevance were retained. No further papers were added.
- **Ranking:** the supplied signal file was the primary ranking evidence. All nine papers were verified against their arXiv abstract pages. Since it recorded no HF, HN or citation components for these candidates, this is titled and ordered as notable recent papers by demonstrated biology/biomedicine relevance rather than measured popularity. Scores and cross-list counts are given paper by paper; cross-list breadth is not a readership measure, and a zero score is not evidence of unimportance.
- **Signal availability:** Hugging Face (`ok`, 104 items) and Hacker News (`ok`, 13 items) collection ran, but no candidate had matching upvote, point or comment values. Semantic Scholar was unavailable (`HTTP 429`), so citation and influential-citation evidence could not be used. The arXiv listing and abstract lookup source reported `ok` (9 and 115, respectively); the collector notes its wider-category pool can be capped.
- **Metadata/full text:** titles, ordered authors, submission timestamps, versions, categories, comments and abstracts were checked on each primary arXiv page. HTML full text was available for CellScientist and the image-supervision paper; ENRL's arXiv HTML conversion was unavailable. Its PDF was downloaded, but local PDF text extraction was unavailable, so its abstract page supported the summary. Other summaries are based on verified abstracts. Experimental, in-vitro, computational, simulated and theoretical evidence are distinguished; no patient-specific advice is offered.
- **Category query:** `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`.
- **Signal source:** `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-25.signals.json`.
- **Primary records:** https://arxiv.org/abs/2612.40173 ; https://arxiv.org/abs/2612.40632 ; https://arxiv.org/abs/2612.39806 ; https://arxiv.org/abs/2612.39970 ; https://arxiv.org/abs/2612.40309 ; https://arxiv.org/abs/2612.40081 ; https://arxiv.org/abs/2612.40047 ; https://arxiv.org/abs/2612.40511 ; https://arxiv.org/abs/2612.39977

arXiv is not a representative index of biomedical research; many clinical and experimental preprints appear on bioRxiv or medRxiv. This report does not cover those repositories or the biomedical literature as a whole.
