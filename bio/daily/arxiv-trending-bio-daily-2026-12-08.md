# arXiv biology & biomedicine — 8 December 2026

Eight notable papers from the 8 December announcement batch span DNA-language-model efficiency, antibody and molecular-glue design, cell-data reproducibility, and physical models of proteins and blood cells. The clearest recurring thread is computational methods that make biological sequence or structure more actionable, but the candidate pool produced no candidate-level Hugging Face or Hacker News attention and no usable citation signal. This is therefore a relevance-ranked “Notable recent papers” list, not a measured popularity chart: arXiv has no official trending chart, and its coverage is incomplete for biomedical research.

## Notable recent papers

### 1. [NucEngram: Conditional n-gram Memory for DNA Language Models](https://arxiv.org/abs/2612.08990)
- **Abstract:** Adds a conditional n-gram lookup memory to a bidirectional DNA encoder and reports improved benchmark performance over matched no-memory backbones, especially in limited-label settings.
- **Authors:** Ke Ding, Brian Parker, Jiayu Wen
- **arXiv:** `2612.08990v1` (published 2026-12-05 15:50:51 UTC; categories: `q-bio.GN`)
- **Evidence for ranking:** Direct genomics contribution and controlled comparisons across four model sizes and 18 Nucleotide Transformer tasks; signal score 0.00 (no external attention found; not evidence of low importance).
- **Claimed contribution:** The authors report mean MCC gains of 8–15% over matched no-memory baselines on most of 18 tasks when fine-tuned with 0.5–10% of training data, and competitive results on three benchmark suites. The paper says the memory adds more than twice the parameters but about 2% arithmetic per token.
- **Caveat:** Benchmark results are computational, not experimental evidence of biological function; model and task generalization beyond the evaluated protocols remains to be established.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 2. [Bridging Scoring and Generation: Trajectory-Balance Learning for Antibody Affinity Maturation](https://arxiv.org/abs/2612.08387)
- **Abstract:** Trains protein-language-model adapters on measured antibody affinities to learn both variant ranking and mutation proposals for computational affinity-maturation search.
- **Authors:** Xinyan Zhao, Getu T. Fellek, Ashwin Kumar Ramesh, Zhiqiang An, Xiaoqian Jiang, Yejin Kim
- **arXiv:** `2612.08387v1` (published 2026-12-04 22:46:10 UTC; categories: `q-bio.BM`, `cs.AI`)
- **Evidence for ranking:** Nine held-out affinity assays and three maturation tasks provide a direct biomolecular evaluation; one cross-list, signal score 0.25. No candidate-level HF/HN attention was found.
- **Claimed contribution:** On 95,627 variants in nine held-out assays, the authors report improved affinity ranking for three of four backbones (ESM-2 macro-average Spearman correlation 0.001 to 0.196). New candidates in the maturation tasks are assessed using predicted binding and developability-related properties.
- **Caveat:** The newly generated candidates are computational predictions; the authors explicitly say experimental validation is needed to establish improved binding and developability. Performance also varied by backbone.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine; Bioinformatics & sequence analysis

### 3. [Generative sampling with physics scoring reconstructs non-canonical glue interfaces and predicts degrader resistance](https://arxiv.org/abs/2612.09095)
- **Abstract:** Combines generative conformational sampling with explicit-solvent physics scoring to model molecular-glue degrader interfaces and computationally prioritize resistance substitutions.
- **Authors:** Michele Ronco
- **arXiv:** `2612.09095v1` (published 2026-12-05 18:18:11 UTC; categories: `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Molecular interface and degrader-resistance focus; one cross-list, signal score 0.25. No candidate-level HF/HN attention was found.
- **Claimed contribution:** The author reports recovery of nine of ten tested multi-E3 complexes, CAPRI Medium accuracy on eight, and DockQ 0.776 for a modeled ALK degrader complex. Resistance claims, including the predicted ALK R1382 substitutions, are computational predictions.
- **Caveat:** The findings do not demonstrate experimentally that the proposed resistance variants occur or that the modeled interfaces predict drug response in patients. The arXiv HTML full text was unavailable; this summary is limited to the verified abstract.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine; Bioinformatics & sequence analysis

### 4. [KQE-FM: a training-free quantum foundation model for reproducible single-cell discovery](https://arxiv.org/abs/2612.08567)
- **Abstract:** Presents a training-free cell representation method and evaluates reproducibility and zero-shot cell-label performance across three new atlases.
- **Authors:** Henry Han
- **arXiv:** `2612.08567v1` (published 2026-12-05 04:43:08 UTC; categories: `cs.AI`, `q-bio.GN`, `q-bio.QM`)
- **Evidence for ranking:** Single-cell genomics contribution with evaluation on three atlases; two cross-lists, signal score 0.50. No candidate-level HF/HN attention was found.
- **Claimed contribution:** The author reports identical neighbors, clusters, and markers across repeated KQE-FM runs and adjusted mutual information of 0.81–0.95 on the three atlases; a comparison found instability for a trained-model baseline.
- **Caveat:** The abstract does not establish independent replication or robustness across a broader range of tissues, platforms, and preprocessing choices; the comparison is computational, not a biological validation study.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Omics & single-cell methods; Bioinformatics & sequence analysis; Quantitative methods

### 5. [The Mechanical Signature of Energetic Frustration in Proteins](https://arxiv.org/abs/2612.09026)
- **Abstract:** Defines an elastic-mismatch measure from normal modes and reports an association between protein mechanical response and atomistic energetic frustration across more than 1,000 structures.
- **Authors:** Yuxiang Zheng, Yang-Yang Zhang, Haoda Ren, Jian Wang, Guannan Wang, Weitong Ren, Wenfei Li, Qian-Yuan Tang
- **arXiv:** `2612.09026v1` (published 2026-12-05 16:51:50 UTC; categories: `q-bio.BM`, `physics.bio-ph`, `physics.comp-ph`)
- **Evidence for ranking:** Protein biophysics study with a reported dataset of over 1,000 structures; two cross-lists, signal score 0.50. No candidate-level HF/HN attention was found.
- **Claimed contribution:** The authors report that elastic mismatch tracks atomistic frustration beyond local packing and that the association remains stronger after packing adjustment than the compared language-model and inverse-folding pseudo-energy measures.
- **Caveat:** This is a structural/computational association, not evidence that the metric predicts protein function or experimentally measured folding behavior across systems.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 6. [Polymerization kinetics and the shape of sickled red cells](https://arxiv.org/abs/2612.08288)
- **Abstract:** Couples hemoglobin-S polymerization kinetics to a deformable-cell simulation to examine how polymer domains and fiber growth can produce sickled-cell shapes.
- **Authors:** Zhaojie Chai, Jianlu Zheng, He Li, Ming Dao, George Em Karniadakis
- **arXiv:** `2612.08288v1` (published 2026-12-04 20:23:08 UTC; categories: `physics.bio-ph`, `cond-mat.soft`, `cs.LG`, `q-bio.CB`, `q-bio.SC`)
- **Evidence for ranking:** Strong cross-listing (four cross-lists; signal score 1.00) and direct relation to sickle-cell biology. The score reflects cross-listing only; no candidate-level HF/HN attention was found.
- **Claimed contribution:** The authors' model links polymer-domain number and fiber growth to cell shape, and compares simulated changes with patient-blood-cell behavior in a microfluidic device.
- **Caveat:** The domain counts are uncertain in the cited nucleation data; agreement with observed cell-shape changes does not by itself validate the proposed mechanism or predict patient outcomes.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Molecular & cell biology; Biomedical & translational medicine; Quantitative methods

### 7. [SuspensionNet: Inferring Hidden Concentration and Stress Fields with Physics-Informed Neural Networks](https://arxiv.org/abs/2612.08616)
- **Abstract:** Uses a physics-informed neural framework to infer hidden concentration and stress fields from sparse observations in suspension flows, with blood-flow simulations as an application.
- **Authors:** Z. Leonardo Liu, Michael K. Davis III, Hugo A. Castillo Sánchez, Xiaopo Cheng, Like Li, Rekha R. Rao
- **arXiv:** `2612.08616v1` (published 2026-12-05 06:26:46 UTC; categories: `physics.flu-dyn`, `math-ph`, `physics.comp-ph`, `q-bio.QM`)
- **Evidence for ranking:** Blood rheology application and explicit withheld-concentration/noise tests; three cross-lists, signal score 0.75. No candidate-level HF/HN attention was found.
- **Claimed contribution:** In the authors' simulated steady tests, withheld local concentration was reconstructed with relative errors of 0.30–5.28%; a 60-run noise study retained sub-percent error for the wall-lift exponent under the stated noise conditions.
- **Caveat:** This is an inference framework evaluated with modeled flow conditions and prescribed constitutive closures, not a clinically validated measurement method or evidence of performance on prospective patient data.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Quantitative methods; Biomedical & translational medicine

### 8. [Dynamical Response of the Cell Nucleus to Osmotic Shock](https://arxiv.org/abs/2612.09109)
- **Abstract:** Develops a minimal analytical model for coupled water permeation, nuclear proteins, and elastic stresses during relaxation after an osmotic shock.
- **Authors:** Biplab Mandal, Dan Deviri, Samuel Safran
- **arXiv:** `2612.09109v1` (published 2026-12-05 18:35:08 UTC; categories: `cond-mat.soft`, `physics.bio-ph`, `q-bio.CB`)
- **Evidence for ranking:** Direct cell-biophysics question and cross-listing in cell behavior; two cross-lists, signal score 0.50. No candidate-level HF/HN attention was found.
- **Claimed contribution:** The authors derive scaling relations for multiple relaxation times and their dependence on steady-state nuclear size, intended to inform experiments on isolated nuclei.
- **Caveat:** This is a minimal theoretical model; the proposed scaling needs testing against time-resolved osmotic-shock measurements.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Molecular & cell biology; Quantitative methods

## Trending Research Themes

- **Sequence-memory designs for biological models:** NucEngram explores whether recurring local DNA patterns can be stored explicitly rather than recomputed by dense layers. Its reported benchmark gains are a computational result, not a claim of new biological mechanism.
- **Learning to rank and generate molecular candidates:** The antibody study uses measured affinity data to inform both scores and mutation proposals; the molecular-glue study combines generated interface geometry with physical scoring. Both propose prioritization strategies, but experimental follow-up remains essential.
- **Mechanics as an inference or explanatory layer:** The protein-frustration and sickled-cell papers connect molecular interactions or polymerization to mechanical behavior; SuspensionNet and the nuclear-shock model address hidden or time-dependent physical states. Their evidence ranges from structural calculations and simulations to a theoretical model, not clinical validation.
- **Reproducibility of cell-scale computation:** KQE-FM puts run-to-run stability alongside accuracy in single-cell atlas analysis; broader independent tests would be needed to establish how general the reported result is.

## Open Problems and Research Directions

- **Test transfer beyond benchmark protocols.** For NucEngram, compare matched memory and no-memory models on held-out organisms, cell types, and functional assays, and separate effects of additional parameters from the lookup mechanism through parameter-matched controls.
- **Close the design-to-experiment loop.** For the antibody and molecular-glue papers, synthesize blinded, pre-registered top-ranked variants and measure affinity, selectivity, developability, complex formation, and resistance against prospective baselines. This would test computational predictions, not provide patient-level conclusions.
- **Probe reproducibility across data pipelines.** For KQE-FM, repeat comparisons across independent atlas releases, sequencing platforms, preprocessing choices, and random seeds, with fixed label definitions and external replication.
- **Connect mechanical models to measurements.** For the sickled-cell, SuspensionNet, and nuclear-shock work, pair model predictions with controlled perturbation/time-series experiments and quantify uncertainty in polymer domains, constitutive closures, and relaxation parameters.

## Takeaway

This batch is notable for computational tools aimed at biological sequence, molecular design, and cell mechanics. The strongest reported evidence is benchmark-based or model-based, with the antibody paper also grounding its ranking component in measured affinity assays. None of these abstracts establishes clinical effectiveness; the available attention signals do not support calling any paper “trending” by popularity.

## Method and sources

- **Window:** Daily arXiv announcement batch announced 2026-12-08 01:00 UTC, covering submissions from 2026-12-04 19:00 UTC through 2026-12-07 19:00 UTC. This uses the current day's batch, not a prior batch. Signal snapshot generated 2026-12-08 03:07:39 UTC.
- **Candidate pool:** Pre-collected file `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-08.signals.json`; 15 arXiv listing candidates. The collector notes that the listing is capped and not exhaustive for very large categories. Every selected record was checked on its arXiv abstract page; HTML full text was also consulted for NucEngram and the antibody paper. Molecular-glue HTML was unavailable, so its summary is based on the abstract.
- **Categories:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`, with cross-listed biologically relevant papers retained. This daily signal pool also contains cross-listed papers from other arXiv categories.
- **Ranking:** No candidate had recorded HF upvotes, HN points/comments, citation totals, or influential citations; the signal set reports 0 candidates with attention. The listing score is a log1p-damped weighted sum, but for the selected records the nonzero score components are cross-list breadth only (e.g. sickle-cell model: 4 cross-lists, score 1.00; SuspensionNet: 3, 0.75; KQE-FM and protein-frustration: 2, 0.50; antibody and molecular-glue: 1, 0.25). Zero-score NucEngram is included for relevance, not penalized as unimportant. Ordering therefore reflects demonstrated relevance and reported evaluation rather than popularity.
- **Source availability:** The collector's arXiv, Hugging Face, and Hacker News sources returned `ok` (15, 139, and 34 records respectively); no candidate-level HF/HN attention was recorded. Semantic Scholar retrieval failed with HTTP 400, so citation counts and citation velocity are unavailable, not zero. No official arXiv trend ranking exists.
- **Primary sources:** [arXiv:2612.08990](https://arxiv.org/abs/2612.08990), [2612.08387](https://arxiv.org/abs/2612.08387), [2612.09095](https://arxiv.org/abs/2612.09095), [2612.08567](https://arxiv.org/abs/2612.08567), [2612.09026](https://arxiv.org/abs/2612.09026), [2612.08288](https://arxiv.org/abs/2612.08288), [2612.08616](https://arxiv.org/abs/2612.08616), [2612.09109](https://arxiv.org/abs/2612.09109).
- **Coverage caveat:** arXiv is not a representative index of biomedical research; many experimental and clinical preprints appear on bioRxiv or medRxiv. This report is not a comprehensive biomedical survey or clinical guidance.
