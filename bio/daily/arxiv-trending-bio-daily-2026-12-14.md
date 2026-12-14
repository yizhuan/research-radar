# Biology & biomedicine — 14 December 2026 announcement batch

## Headline

Eight verified papers from the 14 December batch span circadian blood-aging measurements, inferred developmental signaling, seizure-network modeling, molecular-generation methods, and medical imaging. The report ranks notable recent work by demonstrated biological/biomedical relevance because the supplied pool detected no candidate-level external attention beyond cross-listing. ArXiv has no official trending chart, and its biomedical coverage is incomplete; this agenda highlights methods and evidence boundaries rather than measured popularity.

Window: 10 December 2026 19:00 UTC–11 December 2026 19:00 UTC; announcement batch: 14 December 2026 01:00 UTC (today's batch, not a prior-day batch). Report snapshot: 14 December 2026 03:13:20 UTC.

## Notable recent papers (ranked by relevance)

### 1. [Circadian immune rhythms shape daily oscillations in human biological age](https://arxiv.org/abs/2612.17687)
- **Abstract:** Analysis of 34 blood aging clocks across more than 2,000 serial samples from multiple cohorts found daily rhythms associated with changing leukocyte composition and naive-T-cell transcripts, with sampling time shifting predicted age by several years.
- **Authors:** Su Young Lim, Wei Qiu
- **arXiv:** `2612.17687v1` (published 2026-12-10 21:22:21 UTC; categories: `q-bio.GN`)
- **Evidence for ranking:** Signal score 0 (no external attention found; not evidence of unimportance), 0 cross-lists. Ranked for direct genomics and human blood-clock relevance and reported multi-cohort dataset size.
- **Claimed contribution:** The authors report that epigenetic-clock rhythms largely track leukocyte proportions, while transcriptomic-clock rhythms align with naive-T-cell-associated transcripts; they argue sampling time and circadian phase should be controlled in longitudinal studies (arXiv abstract and full text).
- **Caveat:** Clock analyses are observational and draw on heterogeneous cohorts; the results do not establish that clock shifts correspond to changes in underlying biological aging or intervention benefit.
- **Announcement type:** new submission, 14 December 2026 batch
- **Themes:** DNA & genomics; RNA & transcriptomics; Omics & single-cell methods

### 2. [Inferring cell-cell signaling interaction by integrating spatiotemporal dynamics of gene expression and cell morphology](https://arxiv.org/abs/2612.18157)
- **Abstract:** A computational framework combines single-cell gene expression, spatial constraints, and 3D cell morphology to infer candidate ligand–receptor signaling during *C. elegans* embryogenesis, reporting 126 putative pairs involving 29 candidate receptor cells.
- **Authors:** Yixuan Chen, Hongli Wang, Guoye Guan
- **arXiv:** `2612.18157v1` (published 2026-12-11 08:33:41 UTC; categories: `q-bio.QM`, `q-bio.CB`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.5, entirely from 2 cross-lists (score component `cross_lists: 0.5`); no attention-source matches were recorded. Ranked for direct molecular/cellular relevance and complementary reporter and transcriptomic evidence.
- **Claimed contribution:** The authors say their framework identifies testable candidate signaling pairs and links them to developmental processes, using fluorescent reporter profiles for 412 genes and a single-cell transcriptomic dataset covering more than 20,000 genes (arXiv abstract).
- **Caveat:** The 126 pairs are computationally inferred candidates, not experimentally confirmed ligand–receptor interactions; functional validation remains necessary. Full-text HTML was unavailable, so claims here are limited to the verified abstract.
- **Announcement type:** new submission, 14 December 2026 batch
- **Themes:** Molecular & cell biology; RNA & transcriptomics; Quantitative methods

### 3. [Estimation of Internodal Connectivity from Seizure Progression](https://arxiv.org/abs/2612.18426)
- **Abstract:** A three-state Markov/Potts model estimates directed sEEG-channel couplings from seizure progression; simulations test recovery and an exploratory application traces spread in three patients.
- **Authors:** Gerald K. Cooray
- **arXiv:** `2612.18426v1` (published 2026-12-11 12:33:06 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Signal score 0 (no external attention found; not evidence of unimportance), 0 cross-lists. Ranked for direct biomedical relevance and the combination of simulations with patient-recording applications.
- **Claimed contribution:** The author reports ROC AUC of at least 0.97 for distinguishing true from absent links in a simulated setting at 80 seizures; in three patients, 7–19 hand-marked seizures per patient were analyzed under feed-forward coupling restrictions (arXiv abstract and full text).
- **Caveat:** The patient application is very small and constrained; weak inter-network links required 500 simulated seizures for recovery. This is a methods study, not evidence of improved surgical outcomes or a validated clinical tool.
- **Announcement type:** new submission, 14 December 2026 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 4. [Platform-Independent Virtual Monoenergetic Imaging for Spectral CT and Virtual Imaging Trials](https://arxiv.org/abs/2612.14353)
- **Abstract:** An open-source processing chain generates virtual monoenergetic spectral-CT images across scanner platforms and compares simulated scans with physical scans of phantoms on three clinical systems.
- **Authors:** Dale Black, Surya Naidu, Sabee Molloi
- **arXiv:** `2612.14353v2` (first submitted 2026-12-09 05:12:45 UTC; revised 2026-12-11 03:43:34 UTC; categories: `eess.IV`, `physics.med-ph`)
- **Evidence for ranking:** The v2 revision falls inside the announcement window; this paper was missed by the supplied signal candidates and no candidate-level attention score is available. Ranked for direct medical-physics relevance and phantom comparisons across three scanner technologies.
- **Claimed contribution:** The authors report an open pipeline compared with physical scans from rapid-kV-switching, dual-source, and photon-counting systems; on the tested phantom, mean MTF50 and NPS-centroid differences were 5% and 3%, respectively (arXiv abstract).
- **Caveat:** Evaluation is based on phantoms and a simulated XCAT heart, not patient diagnostic outcomes; it does not establish clinical equivalence or utility.
- **Announcement type:** revision, 14 December 2026 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

### 5. [FragBART: fragment-masked denoising for molecular generation with SAFE](https://arxiv.org/abs/2612.17958)
- **Abstract:** FragBART pretrains an encoder–decoder molecular generator by masking whole SAFE chemical fragments; benchmark results show higher novelty than a matched decoder-only model but weak recovery of withheld fragments.
- **Authors:** Ajay MNV Penmatsa, Neerav Kaushal
- **arXiv:** `2612.17958v1` (published 2026-12-11 04:19:23 UTC; categories: `cs.LG`, `cs.CE`, `cs.CL`, `q-bio.BM`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 1.0, entirely from 4 cross-lists (`cross_lists: 1.0`); no candidate-level Hugging Face, Hacker News, or citation signal was recorded. This is the strongest supplied score, but it is cross-list evidence, not measured readership.
- **Claimed contribution:** Across 75 models and 25 corruption settings, the authors report 21% more genuinely novel molecules and 61% fewer training-molecule reproductions than a matched SAFE decoder-only baseline, with no detectable corrected difference in raw FCD (arXiv abstract).
- **Caveat:** Results are computational benchmarks, not biochemical validation; withheld-fragment recovery was only 5–19%, limiting claims that the model has reliable fragment-infilling competence.
- **Announcement type:** new submission, 14 December 2026 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 6. [Lightweight Transformer Autoencoders Efficiently Compress 3D Molecular Structures](https://arxiv.org/abs/2612.17576)
- **Abstract:** The study ablates a transformer VAE for molecular structures and reports that an 8-fold smaller 6.5M-parameter backbone retains near-perfect reconstruction and nearly matches baseline crystal-generation validity on QM9 and MP20 benchmarks.
- **Authors:** Alex Souza Carvalho, Alessandro S. Nascimento
- **arXiv:** `2612.17576v1` (published 2026-12-10 19:20:04 UTC; categories: `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Signal score 0.25, entirely from 1 cross-list (`cross_lists: 0.25`); no external attention signal was recorded. Ranked for computational molecular-structure relevance.
- **Claimed contribution:** The authors report that compact transformer-based VAEs can efficiently represent 3D molecules in their tested generative pipeline (arXiv abstract).
- **Caveat:** Evidence is benchmark-based and in silico; it does not show that generated molecules can be synthesized or have desired experimental properties.
- **Announcement type:** new submission, 14 December 2026 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 7. [Statistical mechanics of the Krebs cycle reversal](https://arxiv.org/abs/2612.18089)
- **Abstract:** A driven open-ring model of the Krebs cycle predicts a smooth switch between oxidative and reductive circulation, rather than a phase transition, under the assumptions studied.
- **Authors:** Sahraoui Chaieb, Romain Attal
- **arXiv:** `2612.18089v1` (published 2026-12-11 07:25:24 UTC; categories: `cond-mat.stat-mech`, `physics.bio-ph`, `q-bio.MN`)
- **Evidence for ranking:** Signal score 0.5, entirely from 2 cross-lists (`cross_lists: 0.5`); no attention-source matches were recorded. Ranked for direct biochemical and molecular-network relevance.
- **Claimed contribution:** The authors prove uniqueness of the model's steady state at fixed drive and report a numerical parameter sweep without hysteresis; their analysis gives a crossover scaling with reducing drive (arXiv abstract).
- **Caveat:** This is a theoretical model result, not an experimental observation of Krebs-cycle reversal in cells or organisms.
- **Announcement type:** new submission, 14 December 2026 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 8. [Canine extrahepatic portosystemic shunt attenuation modeled with one-dimensional computational fluid dynamics](https://arxiv.org/abs/2612.17899)
- **Abstract:** A 1D computational-fluid-dynamics model compares complete occlusion with gradual attenuation of canine extrahepatic portosystemic shunts and simulates vascular adaptation under gradual flow redirection.
- **Authors:** Schuyler Brennan, Nathan C. Nelson, Sohee Bae, Mette S. Olufsen
- **arXiv:** `2612.17899v1` (published 2026-12-11 02:52:08 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Signal score 0 (no external attention found; not evidence of unimportance), 0 cross-lists. Ranked for a direct biomedical modeling application; the candidate has no measured external attention signal.
- **Claimed contribution:** The authors' simulations predict severe portal hypertension after instantaneous occlusion and a smaller pressure rise with gradual attenuation; they propose that the coupled growth-and-remodeling model could support future patient-specific planning (arXiv abstract).
- **Caveat:** Predictions are model-based and the authors explicitly call for further validation; they do not establish treatment safety or clinical benefit.
- **Announcement type:** new submission, 14 December 2026 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

## Trending Research Themes

- **Blood composition and time-of-day confounding:** Lim and Qiu report distinct daily patterns in methylation- and RNA-based aging clocks across serial cohorts. Their findings motivate circadian-aware sampling, but do not show that a clock's within-day movement is a change in underlying aging.
- **Inference from high-dimensional biological or physiological data:** Chen et al. infer developmental signaling candidates by combining expression, spatial, and morphological information; Cooray infers directed seizure-network couplings from channel-state sequences. Both produce testable or interpretable network hypotheses, but only the seizure paper includes a small patient application and neither establishes general clinical validity.
- **Computational representations for molecular and imaging workflows:** Penmatsa and Kaushal test fragment-level denoising for molecule generation; Carvalho and Nascimento test smaller 3D molecular autoencoders; Black et al. revise a cross-platform spectral-CT processing chain. These papers report benchmark or phantom performance, not experimental molecular utility or patient outcomes.
- **Mechanistic and translational modeling:** Chaieb and Attal analyze cycle reversal in a mathematical metabolic model, while Brennan et al. simulate canine shunt hemodynamics. Both illustrate model-based reasoning whose biological or clinical implications depend on external validation.

## Open Problems and Research Directions

- **Validate inferred signaling pairs:** For Chen et al.'s highest-priority ligand–receptor pairs, perturb candidate ligands or receptors in *C. elegans* embryos and test predicted spatial and lineage-specific downstream responses. This would distinguish expression-compatible hypotheses from functional signaling.
- **Test network estimates beyond small and simulated settings:** For Cooray's method, evaluate prospectively or on larger retrospective sEEG cohorts with independent expert annotations, vary the feed-forward restriction, and quantify uncertainty and reproducibility when seizure counts are limited—especially for weak links.
- **Separate clock rhythms from meaningful aging change:** For Lim and Qiu's findings, use repeated, time-matched sampling with measured circadian phase and cell composition in longitudinal intervention cohorts to determine which clock changes persist after those factors are controlled.
- **Validate imaging and hemodynamic models against external data:** For Black et al., extend phantom comparisons across scanners and acquisition settings and assess image-quality effects in clinically representative tasks. For Brennan et al., compare predicted pressure and remodeling trajectories with longitudinal canine measurements before using the model to inform planning.
- **Connect molecular benchmarks to experiments:** For Penmatsa and Kaushal and Carvalho and Nascimento, evaluate generated structures with independent chemical validity checks and, where feasible, synthesis or assay-based tests; report whether benchmark gains transfer to experimentally measurable properties.

## Takeaway

This batch offers several relevant methods papers, but the supplied attention signals do not support a claim that any is genuinely popular or “hottest.” The most concrete biological signal is the reported sensitivity of blood aging clocks to immune-cell rhythms; the other leading results are computationally inferred, simulated, phantom-tested, or theoretical and need the forms of external validation noted above.

## Method and sources

- **Window and snapshot:** Latest arXiv batch announced 2026-12-14 01:00 UTC; submission window 2026-12-10 19:00–2026-12-11 19:00 UTC. Signal data generated 2026-12-14 03:08:51 UTC; report snapshot 2026-12-14 03:13:20 UTC. This is the announcement batch for today, not a prior batch.
- **Category query:** `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`, sorted by submitted date descending. A 200-entry API page extended back to 26 November, beyond the selected window; it contained eight first submissions in the batch and one in-window revision. Eight selected primary abstract pages were verified. The signal pool contained eight candidates; one (arXiv:2612.18360) was not found on its primary abstract page and was excluded. The signal pool is not exhaustive for large categories, so the category query was also checked.
- **Ranking:** Because the pool reported `with_attention: 0`, this report uses the title **Notable recent papers** and orders by demonstrated biological/biomedical relevance, not popularity. Signal scores are log1p-damped weighted sums; for these candidates the reported components were cross-list counts only: FragBART 1.0 (4 cross-lists), cell-signaling and Krebs papers 0.5 (2 each), molecular autoencoder 0.25 (1), and zero for the remaining selected signal-pool papers. A zero means no external attention was found, not that a paper is unimportant. The CT revision was found in the category query but was absent from the signal pool, so no attention score is available for it.
- **Sources and limits:** The dated signal file is `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-14.signals.json`. Its Hugging Face and Hacker News source collectors completed, but there were no candidate-level matches; Semantic Scholar data were unavailable, so no citation totals or influential-citation evidence are asserted. The signal file's arXiv lookup was unavailable; selected metadata were verified on the linked arXiv pages. The arXiv corpus is not representative of biomedical literature, and this report excludes bioRxiv, medRxiv, and other repositories. Full-text HTML was available for Lim and Qiu and Cooray; HTML conversion was unavailable for Chen et al., so that summary is abstract-limited.
