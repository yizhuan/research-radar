# arXiv Biology and Biomedicine — 11 December 2026

## Headline
The latest available biology/biomedicine announcement batch was announced on 11 December 2026 and contains ten notable papers in this digest, with a strong computational-methods thread spanning biomolecular modelling, genomic prediction and biomedical imaging. Spoken agenda: peptide simulations and electron-density learning, then sequence and cell-phenotype models, followed by patient-oriented imaging methods. Today is 13 December and there is no newer batch in the supplied signals, so this uses the prior batch. arXiv has no official trending chart; this is an inferred relevance ranking from an incomplete candidate pool, not a measured popularity list, and arXiv omits much biomedical preprint research, including most bioRxiv and medRxiv work.

## Notable recent papers
The deterministic signals file found no candidate-level Hugging Face or Hacker News attention. Semantic Scholar was unavailable, so no citation corroboration is claimed. The list is therefore ordered by biological/biomedical relevance, with the collector score and cross-list evidence shown where available. A zero score means no external attention signal was found, not that a paper is unimportant.

### 1. [Learning Electron Densities for Quantum-Informed Modeling of Biological Systems](https://arxiv.org/abs/2612.17340)
- **Abstract:** RhoVER learns continuous molecular electron densities from atomic coordinates and applies them to molecular properties, experimental-structure refinement and large biomolecular assemblies.
- **Authors:** Alejandro J. Garza, Duccio Malinverni, Nidhin Thomas, Franco Pellegrini, Debojyoti Das, Ishan Nadkarni, Mario Geiger, Mohammad Ghazi-Vakili, Roman Zubatyuk, Darcie Miller, M. Madan Babu, Emine Kucukbenli, Christoph Gorgulla
- **arXiv:** `2612.17340v1` (published 2026-12-10T18:59:51Z; categories: `physics.chem-ph`, `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Collector score 0.50, entirely from two cross-listings (0.25 each); no candidate-level HF/HN attention was recorded. Semantic Scholar was unavailable (HTTP 429), so citations could not be checked.
- **Claimed contribution:** The authors report chemical accuracy for energies on over 99% of equilibrium structures and density-based refinement results on diffraction data; they also demonstrate inference on very large assemblies. These are computational and structure-refinement results, not clinical evidence.
- **Caveat:** The model was trained for closed-shell densities covering 15 elements; arbitrary charge states and open-shell systems remain outside the demonstrated scope. Billion-atom inference is not a full-assembly DFT-accuracy validation.
- **Announcement type:** new submission, 2026-12-11
- **Themes:** Biochemistry & proteins, Quantitative methods

### 2. [Massively Parallel Simulation of Peptide Interactions](https://arxiv.org/abs/2612.17267)
- **Abstract:** Replix uses GPU-batched replica-exchange molecular dynamics to generate ReplixDB, 277,886 implicit-solvent simulations across 233,179 peptide systems, including 127,340 dimers.
- **Authors:** Charlie B. Tan, Sebastian Pujalte Ojeda, Alex Abrudan, Saifuddin Syed, Michele Vendruscolo, Tuomas P. J. Knowles, Michael M. Bronstein, Alexander Tong
- **arXiv:** `2612.17267v1` (published 2026-12-10T18:38:44Z; categories: `q-bio.BM`, `physics.bio-ph`, `physics.chem-ph`)
- **Evidence for ranking:** Collector score 0.50, entirely from two cross-listings (0.25 each); no candidate-level HF/HN attention was recorded. Semantic Scholar was unavailable (HTTP 429), so citations could not be checked.
- **Claimed contribution:** The authors estimate a 93% simulation-cost reduction against OpenMM/OpenMMTools for the dataset-generation workload and report substantial force-field sensitivity for the 19% of systems simulated with two force fields.
- **Caveat:** This is an in-silico resource using implicit solvent and approximate force fields. The authors explicitly note that, prioritizing breadth, not every system reached equilibrium.
- **Announcement type:** new submission, 2026-12-11
- **Themes:** Biochemistry & proteins, Quantitative methods

### 3. [ADAPT: Aggregate, Defer, and Align for Reliable Phenotype Screening under Treatment and Experiment Shift](https://arxiv.org/abs/2612.16337)
- **Abstract:** ADAPT chooses whether to accept a cell-morphology prediction, average more replicate wells or defer a sample for remeasurement when treatments or experiments shift.
- **Authors:** Junsu Lim, Kyeonghun Kim, Jieun Lee, Sewon Park, Youngung Han, Eunseob Choi, Ken Ying-Kai Liao, Hyuk-Jae Lee, Nam-Joon Kim
- **arXiv:** `2612.16337v1` (published 2026-12-10T08:27:26Z; categories: `cs.LG`, `cs.CV`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.50, entirely from two cross-listings (0.25 each); no candidate-level HF/HN attention was recorded. Semantic Scholar was unavailable (HTTP 429), so citations could not be checked.
- **Claimed contribution:** On 37 immune and vascular stimuli in RxRx2 HUVEC Cell Painting, with whole treatments held out, the authors report that confidence-based deferral raises balanced accuracy among accepted predictions by 0.100 at 53% coverage. They also report that experiment-level shift erodes much of the benefit.
- **Caveat:** This is an evaluation on public cell-imaging data, not a validated assay for screening new biological treatments; performance dropped when training and test experiments differed.
- **Announcement type:** new submission, 2026-12-11
- **Themes:** Molecular & cell biology, Bioinformatics & sequence analysis

### 4. [Task Adaptation Preferentially Improves Shared Regulatory-Effect Prediction in Genomic Language Models](https://arxiv.org/abs/2612.15732)
- **Abstract:** The study compares adapted and frozen genomic language models across enhancer activity and measured sequence-perturbation tasks, finding stronger gains for regulatory effects shared across cell contexts than for cell-specific differences.
- **Authors:** Nirjhor Datta, Adnan Arefeen, Swakkhar Shatabda, M Sohel Rahman
- **arXiv:** `2612.15732v1` (published 2026-12-09T19:49:23Z; categories: `q-bio.GN`)
- **Evidence for ranking:** Collector score 0; no cross-list or candidate-level HF/HN signal was recorded. Zero is not evidence of low importance. Semantic Scholar was unavailable (HTTP 429), so citations could not be checked.
- **Claimed contribution:** The authors report improved DeepSTARR enhancer correlations after adaptation and a consistent larger gain for effects shared between HepG2 and K562 than for cell-specific differences across six backbone-seed combinations; the asymmetry is weaker for NT-100M.
- **Caveat:** Evidence comes from computational evaluations on measured perturbation datasets. Cell-specific regulatory effects remain harder to predict, and these results do not establish in-vivo regulatory consequences.
- **Announcement type:** new submission, 2026-12-11
- **Themes:** DNA & genomics, Gene regulation & epigenetics, Bioinformatics & sequence analysis

### 5. [Diagnosing and Correcting Structural Deficiencies in Protein Language Model-Based Mutation Stability Predictions](https://arxiv.org/abs/2612.16089)
- **Abstract:** The authors analyze where ESM-2 stability predictions err and test a lightweight correction that combines the model score with five structural features.
- **Authors:** Krish Gopalan, Sanjay Balaji
- **arXiv:** `2612.16089v1` (published 2026-12-10T04:22:27Z; categories: `q-bio.BM`)
- **Evidence for ranking:** Collector score 0; no cross-list or candidate-level HF/HN signal was recorded. Zero is not evidence of low importance. Semantic Scholar was unavailable (HTTP 429), so citations could not be checked.
- **Claimed contribution:** The authors report larger errors for charge-changing mutations and that the correction closes much of the gap to a structure-aware comparator. On an independent set of 598 clinical variants, the authors report an AUC near 0.94 for pathogenic/benign separation.
- **Caveat:** The clinical-variant analysis is not a clinical validation study: gene coverage and structural availability are limited, some variants were excluded, and gnomAD frequency is used as a benign proxy. AUC does not establish diagnostic performance.
- **Announcement type:** new submission, 2026-12-11
- **Themes:** Biochemistry & proteins, DNA & genomics

### 6. [CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis](https://arxiv.org/abs/2612.15808)
- **Abstract:** CellDev-LLM uses frozen multimodal-model embeddings and lightweight predictors to forecast cell fate and division timing from cell histories, gene-expression reporters and optional images.
- **Authors:** Jingfeng Pan, Manuel Schürch, Guoye Guan
- **arXiv:** `2612.15808v1` (published 2026-12-09T21:28:54Z; categories: `q-bio.QM`, `cs.LG`)
- **Evidence for ranking:** Collector score 0.25, from one cross-listing; no candidate-level HF/HN attention was recorded. Semantic Scholar was unavailable (HTTP 429), so citations could not be checked.
- **Claimed contribution:** Using cell-resolved time-lapse data from one wild-type embryo and five cell-level splits, the authors report 73.9% seven-class fate accuracy against a 73.0% conventional baseline; adding segmented images raises the reported accuracy to 79.3%.
- **Caveat:** The evaluation uses one embryo and cell-level rather than embryo-level held-out splits, so independent-embryo generalization is not established.
- **Announcement type:** new submission, 2026-12-11
- **Themes:** Molecular & cell biology, Quantitative methods

### 7. [Multi-step activation in network-level signalling models:node reduction, orientability and travelling fronts](https://arxiv.org/abs/2612.16014)
- **Abstract:** A three-state model of sequential phosphorylation is reduced to a two-state network node to examine what the simplification preserves or loses.
- **Authors:** Chathranee Jayathilaka, Mark B. Flegg
- **arXiv:** `2612.16014v1` (published 2026-12-10T02:42:40Z; categories: `q-bio.MN`, `math.DS`)
- **Evidence for ranking:** Collector score 0.25, from one cross-listing; no candidate-level HF/HN attention was recorded. Semantic Scholar was unavailable (HTTP 429), so citations could not be checked.
- **Claimed contribution:** The authors derive a quasi-steady-state reduction and report, including a Latin-hypercube study of 10,000 parameter sets, that copied two-state parameters can over-activate the node; fitted parameters and resulting pathway dynamics depend on the intermediate phosphorylation state.
- **Caveat:** This is a mathematical and model-based analysis rather than a biochemical validation of a particular signalling pathway or kinase system.
- **Announcement type:** new submission, 2026-12-11
- **Themes:** Biochemistry & proteins, Molecular & cell biology, Quantitative methods

### 8. [Characterising localised discreteness of disease progression in multiple sclerosis through guided perturbation](https://arxiv.org/abs/2612.17275)
- **Abstract:** dPRO perturbs patient subsets to test whether phases in a disease-state model recur robustly or are more consistent with a continuum.
- **Authors:** Susanne Weber, Clemens Schächter, Sibylle Frase, Emiel van den Hoven, Martin Wolkewitz, Dieter A. Häring, Harald Binder, Heinz Wiendl
- **arXiv:** `2612.17275v1` (published 2026-12-10T18:42:50Z; categories: `stat.ME`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.25, from one cross-listing; no candidate-level HF/HN attention was recorded. Semantic Scholar was unavailable (HTTP 429), so citations could not be checked.
- **Claimed contribution:** Calibrated on simulated discrete and continuous courses, dPRO was applied to 2,310 people with MS; the authors report that relapse most resembled a discrete state, while other phases fell between the simulation benchmarks.
- **Caveat:** This is observational trajectory analysis, not proof that disease progression consists of discrete biological stages or that the model changes clinical decisions.
- **Announcement type:** new submission, 2026-12-11
- **Themes:** Biomedical & translational medicine, Quantitative methods

### 9. [Information Matching For Optimal Experiment Design of Pre-Therapeutic Scans](https://arxiv.org/abs/2612.15706)
- **Abstract:** Information matching selects scan and blood-sampling schedules based on whether the resulting data can constrain patient-specific radiopharmaceutical dose predictions to a target precision.
- **Authors:** Jackson Pond, Christian N. K. Anderson, Tahir Yusufaly, Mark K. Transtrum
- **arXiv:** `2612.15706v1` (published 2026-12-09T19:21:04Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Collector score 0; no cross-list or candidate-level HF/HN signal was recorded. Zero is not evidence of low importance. Semantic Scholar was unavailable (HTTP 429), so citations could not be checked.
- **Claimed contribution:** Reanalyzing eleven published datasets from eight patients with a DOTATATE dosimetry model, the authors report that the published protocol cannot reach their nominal 10% uncertainty target; some proposed schedules still cannot constrain dose to unimaged metastases.
- **Caveat:** These are model-based design results on a very small set of existing patient datasets, not a prospective study showing improved treatment planning or patient outcomes.
- **Announcement type:** new submission, 2026-12-11
- **Themes:** Biomedical & translational medicine, Quantitative methods

### 10. [Numerical evaluation of extended phase graph simulations of bulk motion in single-shot turbo spin echo against a Bloch reference](https://arxiv.org/abs/2612.10053)
- **Abstract:** The revised paper extends extended-phase-graph simulation to prescribed bulk motion and compares the outputs with isochromat-ensemble Bloch simulations in digital phantoms.
- **Authors:** Chenguang Zhao, Zachary Barr, George Koberlein
- **arXiv:** `2612.10053v2` (published 2026-12-06T22:17:43Z; categories: `cs.CV`, `physics.med-ph`)
- **Evidence for ranking:** Not present in the supplied 14-paper attention pool; added after the full category API sweep identified a v2 revision inside this window. No candidate-level attention score is available for this revision, and Semantic Scholar was unavailable (HTTP 429).
- **Claimed contribution:** The authors report close EPG/Bloch agreement for translation and rotation in five-voxel and BrainWeb digital phantoms, with EPG simulations about 2.3–15.9 times faster for the tested 64×64 cases.
- **Caveat:** This is numerical validation against a simulation reference, not a patient imaging study; the rigid-body rotation treatment uses voxel-center approximations.
- **Announcement type:** revision (v2), 2026-12-11; originally submitted 2026-12-06
- **Themes:** Medical physics & imaging, Quantitative methods

## Trending Research Themes
Within these selected papers, three method clusters recur. First, scalable molecular modelling appears in Replix and RhoVER: one expands implicit-solvent peptide sampling, while the other learns electron density for downstream quantum-informed computations. Second, model adaptation and reliability recur in ADAPT, the genomic-language-model study, the ESM-2 correction paper and CellDev-LLM; their evidence is benchmark-based and repeatedly exposes limits under context, experiment or embryo shift. Third, uncertainty and imaging-method design appear in dPRO, information matching and the revised EPG paper, spanning patient trajectories, radiopharmaceutical dosimetry and MRI simulation. These are patterns among ten selected papers, not evidence of a field-wide change; computational performance claims should not be conflated with experimental or clinical validation.

## Open Problems and Research Directions
Author-stated limitations include incomplete equilibration and force-field dependence in Replix; RhoVER’s current closed-shell, 15-element training scope; weak genomic-model performance on cell-specific effects; ADAPT’s degradation under experiment shift; and missing independent-embryo validation for CellDev-LLM. The two imaging papers also expose a gap between model-based schedule or simulation results and prospective patient data. Follow-up synthesis: benchmark a subset of ReplixDB systems against independent peptide-conformation and binding measurements, while separating force-field and sampling errors; extend RhoVER to open-shell and broader charge/element regimes and validate density-derived observables on held-out experimental structures; test genomic and cell-phenotype methods in entirely held-out cell types, experiments and embryos with calibration reported; and prospectively evaluate information-matched sampling schedules against measured dosimetry, including metastases, while testing EPG motion predictions on acquired data and independent Bloch implementations. These are proposed research directions, not evidence of clinical utility.

## Takeaway
The batch’s strongest common thread is computational biology and medical-physics methodology: larger molecular representations, models that expose where predictions fail, and designs for more informative imaging data. The signals do not support a claim that any paper is especially popular. Treat the reported results as author claims with the evidence boundaries noted above; this report is neither a systematic biomedical review nor clinical guidance.

## Method and sources
Window: daily announcement window from 2026-12-09 19:00:00 UTC through 2026-12-10 19:00:00 UTC; the batch was announced 2026-12-11 01:00:00 UTC. At snapshot 2026-12-13 03:09:24 UTC, there was no newer supplied daily batch, so this report uses the latest prior announcement. The candidate signal file was generated 2026-12-13T03:07:44Z.

Category query: `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`, plus relevant cross-listed work. The supplied pool contains 14 new submissions; an arXiv API sweep of the same categories returned 17 records updated in the window, including those 14 new submissions and three revisions. The API page of 200 results extended well beyond the window. The revision on MRI simulation included above was verified on its arXiv abstract page. Every selected paper was verified against its primary arXiv abstract page.

Ranking: the signal collector’s score is a weighted, log1p-damped sum; its weights are HF upvotes 3.0, Hacker News points 1.5, comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. Scores used here range from 0 to 0.50; each nonzero selected-candidate score came entirely from cross-listing (one cross-list = 0.25; two = 0.50). The collector found zero candidates with external attention. Hugging Face (174 records) and Hacker News (28 records) collectors were available but yielded no candidate-level attention in this pool. Semantic Scholar was unavailable with HTTP 429; citation totals and influential citation counts are therefore not reported. Zero score is not interpreted as unimportance. The list is ordered by relevance, not a measured popularity ranking.

Primary sources: linked arXiv abstract pages above; full-text HTML was reviewed for the top three papers where available (Replix, RhoVER, and the ESM-2 mutation paper), including their results and limitations. Signal source: `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-11.signals.json`. This report covers arXiv only, not bioRxiv, medRxiv or biomedical literature comprehensively. Computational prediction, simulation, experiments and clinical evidence are distinguished; no patient-specific advice is offered.
