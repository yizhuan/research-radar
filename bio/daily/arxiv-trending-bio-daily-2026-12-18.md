# Notable biology and biomedicine papers — arXiv announcement batch, 18 December 2026

Eight relevant new submissions appear in this batch. The clearest pattern is methodological: biomolecular sequence design, network and drug–target prediction, and model-informed drug development are paired with new optical and medical imaging measurements. Spoken agenda: start with molecular design and prediction reliability, move to microbiome and pharmacology methods, then review imaging and biomedical measurement. This is an inferred relevance ranking, not an official arXiv trend chart; biomedical coverage on arXiv is incomplete and much biology and clinical preprint research appears elsewhere.

## Top papers (ranked)

### 1. [Scalable and universal biomolecular inverse folding with ComplexMPNN](https://arxiv.org/abs/2612.27676)
- **Abstract:** ComplexMPNN designs protein, RNA, and DNA sequences jointly in specified molecular complexes, with sequence- and chemistry-aware context.
- **Authors:** Yijie Zhang, Pengcheng Li, Yanyi Wang, Lingdong Shen, Tongyue Xu, Wenjie Yan, Qi Liu, Dongxu Zhang, Jue Wang, Tang Liu, Shaohua Ma, Asher Qin, Odin Zhang, Conghui He, Hongmei Wang, Jinren Ni, Mathieu Blanchette, Cheng Tan
- **arXiv:** `2612.27676v1` (published 2026-12-17 00:18:21 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Signal score 0.00, with no external attention recorded; zero is not a measure of importance. Ranked for direct protein/RNA/DNA design relevance and reported experimental tests. No citation signal was available.
- **Claimed contribution:** The authors report improved sequence recovery/refolding on monomer and complex benchmarks and context-sensitive predictions. In experiments, 5 of 20 rhodopsin designs showed pigmentation consistent with expression, and two zinc-finger designs retained detectable DNA binding. The full arXiv HTML reports repeated rhodopsin assays and EMSA-based zinc-finger testing.
- **Caveat:** The assays are narrow functional checks, not broad validation of designed complexes or a demonstration of useful synthetic gene circuits; benchmark performance is computational evidence.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Biochemistry & proteins; DNA & genomics; Bioinformatics & sequence analysis

### 2. [Supervised Calibration of Microbiome Network Scores with Partial Experimental Measurements](https://arxiv.org/abs/2612.27901)
- **Abstract:** LENS combines existing microbial network rankings with a small number of measured interaction labels to recalibrate which organism pairs rank as likely interactions.
- **Authors:** Daniel Agyapong
- **arXiv:** `2612.27901v1` (published 2026-12-17 04:50:05 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.00; no external attention recorded, which does not imply low importance. Ranked for a direct microbiome-method contribution. Full arXiv HTML was reviewed; no citation signal was available.
- **Claimed contribution:** The author reports stratified five-fold evaluation across three real microbial systems, with test pairs fixed across measurement budgets. With 10 measured interaction labels, LENS had higher mean AUPRC and AUROC than the unsupervised OneNet comparator in the tested systems; reported relative AUPRC gains ranged from 9.0% to 39.9%.
- **Caveat:** The folds reuse taxa, abundance data, and experimental settings, so they are not independent biological replications. Labels represent effects under specific conditions, and measured pairs do not establish general interaction behavior across environments.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Molecular & cell biology; Quantitative methods

### 3. [Mechanism or Memorisation? Stress-Testing Relational Generalisation in Drug-Target Interaction Prediction](https://arxiv.org/abs/2612.28193)
- **Abstract:** This study tests whether drug–target prediction models generalize to supported relationships, rather than merely to familiar drugs and targets.
- **Authors:** Favour O. Igwezeke, Mary A. Adewunmi
- **arXiv:** `2612.28193v1` (published 2026-12-17 08:43:36 UTC; categories: `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.25 from one cross-list, with no HF/HN attention hit. The NeurIPS 2026 ICBINB workshop page independently lists the work as a poster; this corroborates discussion, not scientific validity. Semantic Scholar citations were unavailable.
- **Claimed contribution:** Using a BindingDB-derived set of 1,584,215 positive interactions and an 80,094-pair warm/warm holdout, the authors report higher matched average precision for high- versus low-relational-support positives across three model families, with model-level bootstrap intervals above zero. They also find a small high-confidence error tail concentrated in low-support regions.
- **Caveat:** This is an observational analysis on one constructed BindingDB split, not a prospective screening test. Its negative examples are primarily unobserved pairs, and the authors say practical screening benefit remains unestablished.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis; Quantitative methods

### 4. [Calibrated Bounds for Virtual Population Predictions in Model-Informed Drug Development](https://arxiv.org/abs/2612.27632)
- **Abstract:** The method bounds predictions across reweighted virtual populations that fit calibration data, exposing how much an extrapolated drug-development prediction depends on modeling choices.
- **Authors:** Lin Wang, Nan Miles Xi
- **arXiv:** `2612.27632v1` (published 2026-12-16 23:11:51 UTC; categories: `stat.ME`, `q-bio.QM`, `stat.AP`)
- **Evidence for ranking:** Signal score 0.50, entirely from two cross-lists; no HF/HN attention hit was recorded. Ranked for direct quantitative pharmacology relevance. Citation data were unavailable.
- **Claimed contribution:** The authors report calibrated bounds containing 11 of 12 held-out outcomes from six alirocumab trials and all 7 outcomes from four trials not used by the model. In a separate atopic-dermatitis systems-pharmacology model, they show that calibration targets leave a wide 0–43.8% range for response to combined IL-13/IL-22 blockade among dupilumab nonresponders under their specified setup.
- **Caveat:** These are analyses of existing models and trial outcomes, not prospective treatment evidence. The authors find that the calibration targets barely constrain the dermatitis prediction, illustrating rather than resolving limited data support.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 5. [Optimising isotropic and polarisation Fourier ptychography microscopy through open-source simulation and physics-informed deep learning](https://arxiv.org/abs/2612.28415)
- **Abstract:** Open-source Fourier ptychography software combines calibration, vectorial reconstruction, and physics-informed refinement for isotropic and anisotropic biological imaging.
- **Authors:** Fraser Eadie, Lewis D. Walker, Dylan Fowler, Matthew P. Gibbins, Carsten Schulte, Gail McConnell, Giuseppe Di Caprio, Akhil Kallepalli
- **arXiv:** `2612.28415v1` (published 2026-12-17 11:11:28 UTC; categories: `physics.optics`, `physics.bio-ph`, `physics.comp-ph`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.75 from three cross-lists, the highest cross-list component in this pool; no HF/HN attention hit was recorded. The score is not a popularity measure. No citation data were available.
- **Claimed contribution:** The authors report experimental validation of the Python tools, measuring retardance and slow-axis orientation in gelatin fibres and detecting hemozoin-related anisotropy in *P. falciparum*-infected red blood cells.
- **Caveat:** The abstract describes demonstrations on selected specimens, not a clinical diagnostic study or broad multi-laboratory validation; the hemozoin result is an imaging measurement rather than evidence of diagnostic accuracy.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Medical physics & imaging; Molecular & cell biology

### 6. [Does the Pulse Know Your Age? A Subject-Level, Covariate-Controlled Re-analysis of a Public TCM Pulse-Diagnosis Dataset](https://arxiv.org/abs/2612.27769)
- **Abstract:** A re-analysis of a public wrist-pulse dataset tests whether age prediction survives subject-level splits and adjustment for basic covariates.
- **Authors:** Chi-Sheng Chen, Yi-Wei Liao, Kang-Lin Hsieh, Wei-An Hou, Sheng-Chieh Huang
- **arXiv:** `2612.27769v1` (published 2026-12-17 02:22:03 UTC; categories: `eess.SP`, `cs.CE`, `q-bio.TO`)
- **Evidence for ranking:** Signal score 0.50 from two cross-lists; no HF/HN attention hit was recorded. Ranked as a biomedical data-quality and evaluation study, not as evidence for TCM diagnostic performance. Citation data were unavailable.
- **Claimed contribution:** The authors report that a mean-beat template added to blood pressure, BMI, and sex improves age estimation under subject-level evaluation. Their abstract also describes how cycle-level splitting inflates apparent performance and reports release inconsistencies, including a waveform shared across two differently labelled subjects.
- **Caveat:** Several result values in the arXiv abstract are unresolved LaTeX macros, so exact errors and effect sizes could not be verified from the abstract. The work reanalyzes one public dataset and does not validate a clinical pulse diagnosis.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 7. [First imaging characterization of a 160-crystal dual-panel cross-strip CZT PET system](https://arxiv.org/abs/2612.27725)
- **Abstract:** A dual-panel cadmium-zinc-telluride PET prototype is characterized with detector measurements, a point source, and an FDG-filled image-quality phantom.
- **Authors:** Greyson Shoop, Gregory R. Romanchek, Praveen G. Bharathi, Max Teicheira, Ryan Herbst, Shiva Abbaszadeh
- **arXiv:** `2612.27725v1` (published 2026-12-17 01:22:35 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.00; no external attention recorded, not evidence of low importance. Included for direct biomedical imaging relevance. No citation signal was available.
- **Claimed contribution:** The authors report energy resolution across 4,682 anode channels and improved coincidence-time resolution after calibration, with 2 mm and larger hot rods resolved in the NEMA phantom. They describe the results as a feasibility demonstration and an experimental baseline for optimization.
- **Caveat:** The phantom reconstruction omitted attenuation and scatter correction, and the study characterizes a prototype rather than patient imaging or clinical performance.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

### 8. [Benchmarking the Upright CT in the World First Clinical Ultra-Compact Upright Proton Therapy System](https://arxiv.org/abs/2612.28021)
- **Abstract:** Commissioning tests evaluate an upright CT integrated into an operating compact proton-therapy system, including image quality, alignment, and proton-range surrogates.
- **Authors:** Zhuoran Jiang, Samuel Graham, Adam Johansson, Veng Jean Heng, Xianjin Dai, Susan M Hiniker, Yuan James Rao, Billy W Loo, Lei Xing, Murat Surucu, Yong Yang, Cynthia Fu-Yu Chuang, Serdar Charyyev
- **arXiv:** `2612.28021v1` (published 2026-12-17 06:38:53 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.00; no external attention recorded, not evidence of low importance. Included for direct translational imaging relevance. No citation data were available.
- **Claimed contribution:** The authors report mechanical performance meeting AAPM TG-66 criteria, small imaging-to-radiation isocenter offsets, and agreement of CT-derived water-equivalent thickness with 227-MeV proton measurements within 3% for ex-vivo tissues and bone-like phantoms.
- **Caveat:** Low-contrast detectability was slightly worse and lung-like phantom WET differences reached 8.27%; the authors call for more evaluation. This commissioning work does not establish patient outcomes or clinical benefit.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

## Trending Research Themes

The most direct biological-method contributions fall into computational design and measurement. ComplexMPNN spans protein and nucleic-acid sequence design and includes limited experimental checks; LENS uses partial experimental labels to calibrate microbiome interaction rankings; the DTI paper examines relationship-level support in an existing interaction database. Together they point to methods that make context, labels, and evaluation design explicit, but they are distinct studies rather than evidence of one field-wide shift. A second cluster is instrumentation: Fourier ptychography, CZT PET, and upright CT each report experimental or phantom-based imaging characterization. Their evidence ranges from biological specimens to phantoms and ex-vivo materials and should not be conflated with clinical validation. The virtual-population paper adds a quantitative uncertainty perspective for drug-development models.

## Open Problems and Research Directions

Several papers identify concrete validation gaps. For ComplexMPNN, expand functional assays beyond selected rhodopsin and zinc-finger designs, testing diverse protein–RNA and protein–DNA complexes with blinded binding or activity assays and independent replicates. For LENS, prospectively select organism pairs from its ranking and compare against random selection at the same measurement budget, while keeping an untouched test set and recording experimental cost; the paper itself notes shared taxa and conditions across its folds. For DTI prediction, evaluate relational-support measures on independent databases and prospective assays with experimentally confirmed negatives, then measure whether they improve screening prioritization rather than only retrospective ranking. For calibrated virtual populations, test prediction bounds on new, held-out trial settings and identify which additional measurements would narrow the broad dermatitis response interval. For the imaging systems, replicate calibration and image-quality tests across sites and more representative specimens, particularly lung-equivalent materials and low-contrast targets. These are research proposals grounded in reported limitations, not clinical recommendations.

## Takeaway

This announcement batch is method-heavy: models for biomolecular design and interaction inference sit alongside early experimental characterization of imaging platforms. The most actionable scientific signal is not a popularity surge—none was measured—but a set of evaluation questions about context, limited labels, and uncertainty. Reported assays and phantom tests are useful beginnings; they do not establish broad biological function or clinical performance.

## Method and sources

- **Window:** daily arXiv announcement batch dated 2026-12-18; submissions from 2026-12-16 19:00:00 UTC through 2026-12-17 19:00:00 UTC; announcement at 2026-12-18 01:00:00 UTC. This is the latest batch, not a prior-day substitute. Snapshot: 2026-12-18 03:19:40 UTC.
- **Candidate collection:** the supplied signal file `arxiv-trending-bio-daily-2026-12-18.signals.json` was the primary ranking evidence. One broad arXiv API query over `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph` returned 8 submissions in the exact window; all 8 unique IDs were checked against their arXiv abstract pages and matched to the signal pool.
- **Ranking:** because the signal pool recorded zero candidates with external attention (`with_attention: 0`), this is titled “Notable recent papers” and ranked by direct relevance to biology/biomedicine, with cross-list breadth as a secondary tie-breaker. Signal scores are: ComplexMPNN 0.00 (0 cross-lists), LENS 0.00 (0), DTI 0.25 (1), calibrated bounds 0.50 (2), Fourier ptychography 0.75 (3), pulse re-analysis 0.50 (2), CZT PET 0.00 (0), and upright CT 0.00 (0). HF and Hacker News source queries completed without candidate attention hits. Zero score means no external attention was found, not that a paper is unimportant. Semantic Scholar was unavailable: the collector returned HTTP 400 and a direct per-paper retry returned HTTP 429, so no citation totals are used. An independent NeurIPS workshop listing for the DTI paper is cited as discussion evidence only.
- **Reading and scope:** abstracts were verified for every included paper. The full arXiv HTML was reviewed for the top three (ComplexMPNN, LENS, and DTI); other summaries are based on verified abstracts. This is an arXiv-only snapshot, not a systematic review: much experimental and clinical biomedical research is posted on bioRxiv or medRxiv. Clinical-use claims are not inferred.

**Sources:**
- https://arxiv.org/abs/2612.27676 and https://arxiv.org/html/2612.27676v1
- https://arxiv.org/abs/2612.27901 and https://arxiv.org/html/2612.27901v1
- https://arxiv.org/abs/2612.28193 and https://arxiv.org/html/2612.28193v1
- https://neurips.cc/virtual/2026/loc/sydney/169433
- https://arxiv.org/abs/2612.27632
- https://arxiv.org/abs/2612.28415
- https://arxiv.org/abs/2612.27769
- https://arxiv.org/abs/2612.27725
- https://arxiv.org/abs/2612.28021
