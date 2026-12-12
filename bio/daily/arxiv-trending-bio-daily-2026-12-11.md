# Biology and biomedicine on arXiv — 2026-12-11 announcement batch

**Notable recent papers: 6 selected from a 14-paper candidate pool.** The batch spans quantum-informed molecular modeling, peptide simulation, cell phenotyping, developmental prediction, and genomic/protein language models. Today’s agenda: look at what these methods predict, what evidence supports them, and where their validation stops. arXiv has no official trending chart; with no matched HF/HN attention and unavailable citation data, this is an inferred relevance-led ranking, not a popularity list. arXiv also covers only part of biomedical research; much experimental and clinical work appears on bioRxiv, medRxiv, or elsewhere.

## Notable recent papers

### 1. [Learning Electron Densities for Quantum-Informed Modeling of Biological Systems](https://arxiv.org/abs/2612.17340)
- **Abstract:** RhoVER predicts molecular electron densities from atomic coordinates and the authors use them for electronic-structure calculations, interaction analysis, and refinement against experimental diffraction data.
- **Authors:** Alejandro J. Garza; Duccio Malinverni; Nidhin Thomas; Franco Pellegrini; Debojyoti Das; Ishan Nadkarni; Mario Geiger; Mohammad Ghazi-Vakili; Roman Zubatyuk; Darcie Miller; M. Madan Babu; Emine Kucukbenli; Christoph Gorgulla
- **arXiv:** `2612.17340v1` (published 2026-12-10 18:59:51 UTC; categories: `physics.chem-ph`, `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Candidate-pool score 0.50, entirely from two cross-lists (0.25 each); no matched Hugging Face or Hacker News attention. Selected for direct biomolecular and protein-structure relevance. Cross-listing is not popularity evidence.
- **Claimed contribution:** The preprint reports chemical-accuracy energies on over 99% of equilibrium structures and demonstrates predicted-density applications including quantum-informed structure refinement and analysis of HIV capsid–lenacapavir interactions. The authors also report refinement findings against X-ray and electron-diffraction data; these are computational analyses using experimental structures/data, not biological outcome studies.
- **Caveat:** The authors state that the current model covers closed-shell densities and 15 elements, and learns typical peptide-moiety charges rather than arbitrary charge states. These bounds limit generalization beyond the tested chemical domain.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 2. [Massively Parallel Simulation of Peptide Interactions](https://arxiv.org/abs/2612.17267)
- **Abstract:** Replix uses GPU-based replica-exchange molecular dynamics to create ReplixDB, a large implicit-solvent simulation collection of peptide monomers and dimers.
- **Authors:** Charlie B. Tan; Sebastian Pujalte Ojeda; Alex Abrudan; Saifuddin Syed; Michele Vendruscolo; Tuomas P. J. Knowles; Michael M. Bronstein; Alexander Tong
- **arXiv:** `2612.17267v1` (published 2026-12-10 18:38:44 UTC; categories: `q-bio.BM`, `physics.bio-ph`, `physics.chem-ph`)
- **Evidence for ranking:** Candidate-pool score 0.50, entirely from two cross-lists; no matched HF/HN attention. Selected for direct peptide biophysics relevance.
- **Claimed contribution:** The authors report 277,886 simulations of 233,179 systems, including 127,340 dimers, at an estimated 93% lower cost than equivalent OpenMM/OpenMMTools simulations. Force-field comparisons produce materially different predicted compaction and association.
- **Caveat:** These are simulations, not experimental measurements. The authors explicitly note force-field/implicit-solvent approximations and that their fixed compute budget favors broad coverage over confirmed equilibration of every system; sampling uncertainty can remain even when trajectory blocks agree.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 3. [ADAPT: Aggregate, Defer, and Align for Reliable Phenotype Screening under Treatment and Experiment Shift](https://arxiv.org/abs/2612.16337)
- **Abstract:** ADAPT combines replicate-well averaging, prediction, and confidence-based deferral to screen cell-morphology responses under held-out treatment and experiment conditions.
- **Authors:** Junsu Lim; Kyeonghun Kim; Jieun Lee; Sewon Park; Youngung Han; Eunseob Choi; Ken Ying-Kai Liao; Hyuk-Jae Lee; Nam-Joon Kim
- **arXiv:** `2612.16337v1` (published 2026-12-10 08:27:26 UTC; categories: `cs.LG`, `cs.CV`, `q-bio.QM`)
- **Evidence for ranking:** Candidate-pool score 0.50, entirely from two cross-lists; no matched HF/HN attention. The arXiv comment says accepted to IEEE ICCE 2027. Included for direct quantitative cell-phenotyping relevance; neither signal is a popularity measure.
- **Claimed contribution:** On RxRx2 HUVEC Cell Painting data covering 37 immune and vascular stimuli, the authors report that averaging six replicate wells raises balanced accuracy by 0.049 under treatment shift, while confidence-based deferral raises accepted-prediction balanced accuracy by 0.100 at 53% coverage. Under experiment shift, untreated-control centering helps, but aggregation benefits largely disappear.
- **Caveat:** The evidence is benchmark-specific, based on HUVEC images and two experiments; the authors say larger panels and independently acquired systems remain to be tested. They frame the policy as screening/re-measurement prioritization, not diagnosis or definitive mechanism annotation.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Molecular & cell biology; Omics & single-cell methods; Quantitative methods

### 4. [CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis](https://arxiv.org/abs/2612.15808)
- **Abstract:** CellDev-LLM combines cell-history measurements and optional images with frozen Gemma 3 4B embeddings to predict cell fate, division timing, and future measurements.
- **Authors:** Jingfeng Pan; Manuel Schürch; Guoye Guan
- **arXiv:** `2612.15808v1` (published 2026-12-09 21:28:54 UTC; categories: `q-bio.QM`, `cs.LG`)
- **Evidence for ranking:** Candidate-pool score 0.25 from one cross-list; no matched HF/HN attention. Selected for quantitative developmental-biology relevance.
- **Claimed contribution:** In cell-level train/test splits from one wild-type *C. elegans* embryo, the authors report 73.9% seven-class fate accuracy versus 73.0% for a matched conventional baseline, and 5.50 versus 5.55 time points mean absolute error for division timing. Adding segmented images raised fate accuracy to 79.3% within the reported pipeline.
- **Caveat:** All data come from one embryo and splits are by cell, not by embryo, so generalization to a new embryo is untested. The authors also report that conventional methods outperform their model on multistep forecasting.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Molecular & cell biology; Quantitative methods

### 5. [Task Adaptation Preferentially Improves Shared Regulatory-Effect Prediction in Genomic Language Models](https://arxiv.org/abs/2612.15732)
- **Abstract:** The authors compare adapted and frozen genomic language models on enhancer activity and measured sequence-perturbation effects, separating effects shared across cell contexts from context-specific effects.
- **Authors:** Nirjhor Datta; Adnan Arefeen; Swakkhar Shatabda; M Sohel Rahman
- **arXiv:** `2612.15732v1` (published 2026-12-09 19:49:23 UTC; categories: `q-bio.GN`)
- **Evidence for ranking:** Candidate-pool score 0.00; no cross-lists and no matched HF/HN attention. Retained for direct DNA-regulation relevance. Zero means no external attention was found, not that the paper is unimportant.
- **Claimed contribution:** In matched DeepSTARR tests, the preprint reports improved enhancer-activity correlations after adapting DNABERT-2 and NT-100M; across tested settings, gains were larger for effects shared between HepG2 and K562 than for their differences. The paper also evaluates against measured Drosophila and human sequence-perturbation assays.
- **Caveat:** The controlled assays cover a limited set of cell contexts; the main matched DeepSTARR adaptation comparison uses one training seed. The authors caution that these predictive associations do not establish causal mechanisms and that endpoint reliability differs.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** DNA & genomics; Gene regulation & epigenetics; Bioinformatics & sequence analysis

### 6. [Diagnosing and Correcting Structural Deficiencies in Protein Language Model-Based Mutation Stability Predictions](https://arxiv.org/abs/2612.16089)
- **Abstract:** The authors diagnose mutation classes where ESM-2 stability predictions err and test a lightweight correction that adds five structural features to its raw score.
- **Authors:** Krish Gopalan; Sanjay Balaji
- **arXiv:** `2612.16089v1` (published 2026-12-10 04:22:27 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Candidate-pool score 0.00; no cross-lists and no matched HF/HN attention. The arXiv comment says accepted at IEEE MedAI 2026. Included for direct protein-biochemistry relevance; zero is not evidence of low importance.
- **Claimed contribution:** The preprint reports higher ESM-2 errors for charge-changing mutations and improved stability-prediction metrics from a correction model using five structural features. It evaluates separation on 598 ClinVar/gnomAD variants, but that computational analysis is not clinical validation.
- **Caveat:** The authors flag reliance on gnomAD benign proxies, limited clinical-gene/structure coverage, and a training-domain versus clinical-protein size mismatch. The subgroup result (84 variants, including only 3 benign-proxy examples) is explicitly suggestive rather than a robust standalone result.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine

## Trending Research Themes

- **Protein and peptide computation:** RhoVER (2612.17340), Replix (2612.17267), and the ESM-2 mutation study (2612.16089) use distinct approaches—electron-density prediction, molecular simulation, and structure-aware sequence-model correction. Their coexistence is a pattern in this small selected set, not evidence of a field-wide shift or shared validation.
- **Prediction under biological context shifts:** ADAPT (2612.16337), CellDev-LLM (2612.15808), and the genomic-model study (2612.15732) test different forms of context: treatment/experiment, developmental time, and cell-type regulatory effects. They do not independently validate one another.
- **Benchmarking model boundaries:** The genomic-model and ESM-2 papers examine when predictive gains vary by target or mutation type; ADAPT and CellDev-LLM compare against task-specific baselines. These are computational prediction studies, with assay evidence in some cases, not clinical evidence.

## Open Problems and Research Directions

- **Generalization across cell contexts:** The genomic-model paper notes limited cell contexts and assay reliability; ADAPT reports performance loss under experiment shift; CellDev-LLM uses one embryo. A concrete follow-up would pre-register tests across independently acquired experiments, additional cell lines and embryos, with experiment- or embryo-level holdouts and matched assay-specific baselines.
- **Experimental calibration of molecular predictions:** Replix identifies force-field and sampling limits, while RhoVER notes restricted element, spin, and charge coverage. Follow-up work could compare selected peptide ensembles against independent experimental observables and extend density-model tests to additional chemistries and open-shell systems.
- **Protein-variant coverage:** The ESM-2 paper identifies limited clinical-gene and structural coverage and a small subgroup analysis. A follow-up could use a broader, independently measured stability panel and prespecified variant cohorts, with protein-level separation between training and evaluation; clinical utility would require separate prospective validation.

## Takeaway

The batch’s strongest pattern is methodological: papers probe where computational predictions generalize across molecules, mutations, cells, and experiments. Most evidence is computational or benchmark-based, and the experimental-data analyses do not establish clinical utility. The measured-attention signals were sparse, so “notable recent papers” is a more defensible description than “hottest.”

## Method and sources

- **Window:** daily announcement interval 2026-12-09 19:00:00 UTC to 2026-12-10 19:00:00 UTC; announcement at 2026-12-11 01:00:00 UTC. This uses the prior latest batch dated 2026-12-11; the daily signal snapshot on 2026-12-12 contained no newer announcement. Snapshot: 2026-12-12 03:09:18 UTC.
- **Candidate categories:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`. The supplied collector pool contained 14 papers and is not exhaustive for very large category listings.
- **Ranking evidence:** Primary source was `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-11.signals.json`. All 14 candidates had `with_attention: 0`; Hugging Face and Hacker News collection both succeeded but produced no candidate-level attention matches. The selected pool scores (0.00–0.50) came only from cross-list breadth (0.25 per cross-list), not engagement, quality, or popularity. Candidates were selected as notable papers by direct biological relevance, with score and cross-list values disclosed per entry. Semantic Scholar collection failed with HTTP 429, so citation and influential-citation counts are unavailable, not zero. Web searches surfaced arXiv listings/abstract mirrors rather than independent technical discussion; no independent discussion was used.
- **Verification:** All six selected papers were checked against their arXiv abstract pages. HTML full text was read for the first three ranked papers, including introduction/results/discussion or limitations; other claims above are abstract-level unless noted. Every paper is a new submission in the stated batch; no selected item is a revision.
- **Coverage caveat:** arXiv is not a representative index of biomedical research, and this report does not cover bioRxiv, medRxiv, or the broader medical literature. It is not a systematic review, clinical guideline, or patient-specific advice.
