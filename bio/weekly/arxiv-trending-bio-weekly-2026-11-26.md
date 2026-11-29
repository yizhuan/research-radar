# arXiv Biology and Biomedicine — weekly window ending 2026-11-26

Ten notable recent papers from the 2026-11-19 19:00 to 2026-11-26 19:00 UTC window, announced through the 2026-11-27 batch. Molecular binding kinetics and computational RNA/genomics methods dominate this relevance-ranked selection. Spoken agenda: DNA–protein binding, RNA design, perturbation models, and translational tissue methods. arXiv has no official trending chart, and its biomedical coverage is incomplete; this is an inferred ranking from a limited arXiv-only corpus, not a popularity chart.

## Notable recent papers

Attention evidence was sparse: the selected candidates had no recorded per-paper Hugging Face or Hacker News engagement and zero cached Semantic Scholar citations. The list is ordered by the collector’s cross-list score, then by biology/biomedicine relevance.

### 1. [Exclusion and internal structure in the association/dissociation kinetics of DNA-binding proteins in the fast diffusion limit](https://arxiv.org/abs/2611.33740)
- **Abstract:** The authors develop a coarse-grained stochastic model of nonspecific DNA–protein binding in the fast-diffusion regime, incorporating protein footprint size and conformational switching, and fit it to previously measured Replication Protein A (RPA) binding dynamics on single-stranded DNA.
- **Authors:** Xiangting Li, Tom Chou
- **arXiv:** `2611.33740v1` (published 2026-11-25T04:01:12Z; categories: q-bio.BM, cond-mat.soft, cond-mat.stat-mech, q-bio.QM)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Featured in 2 daily editions (2026-11-26 and 2026-11-27), best daily rank 1.
- **Claimed contribution:** The preprint reports an effective Markov model and mean-field approximation that reproduce tested full-lattice kinetics and capture facilitated exchange through multisegment binding states, linking high affinity with rapid remodeling.
- **Caveat:** The reduction depends on fast positional diffusion relative to binding and conformational transitions; it is a model fitted to prior RPA measurements, not a new experimental study, and sequence-specific or slow-diffusion settings remain outside its demonstrated scope.
- **Announcement type:** new submission, 2026-11-26
- **Themes:** Biochemistry & proteins, DNA & genomics, Molecular & cell biology

### 2. [How Far Can Linear Go? BiPert, a Unified Framework for Single-Cell Perturbation Modelling](https://arxiv.org/abs/2611.31227)
- **Abstract:** BiPert uses a shared linear decomposition of transcriptional responses for both forward prediction of genetic-perturbation effects in unseen cell lines and inverse identification of perturbed genes from single-cell expression profiles.
- **Authors:** Abhishek Sharma, Aleksej Zelezniak
- **arXiv:** `2611.31227v1` (published 2026-11-23T18:58:32Z; categories: cs.LG, q-bio.CB, q-bio.GN, q-bio.QM)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Not listed in the supplied daily-edition rollup.
- **Claimed contribution:** The authors report that BiPert outperforms tested methods without external biological knowledge on unseen-line prediction, that BiPert-FS adapts with as few as ten measured perturbations, and that BiPert-ID outperforms tested deep-learning baselines on held-out cell lines and donors.
- **Caveat:** These are benchmark results on existing perturbation data, not prospective experiments. On the full 34-view ExPert benchmark, ExPert slightly leads overall (top-10 recall 0.482 versus 0.449); BiPert’s clearer gains are concentrated in genuinely new cell-line or donor contexts, so transfer depends on how closely the test context resembles training data.
- **Announcement type:** new submission, 2026-11-24
- **Themes:** RNA & transcriptomics, Gene regulation & epigenetics, Bioinformatics & sequence analysis

### 3. [Receptor Abundance Alone Underpredicts Red Blood Cell Adhesion in Gaucher Disease](https://arxiv.org/abs/2611.27960)
- **Abstract:** A stochastic red-cell adhesion model calibrated on controls predicts that the 1.3-fold increase in Lutheran/BCAM receptor abundance in Gaucher disease is insufficient to explain reported adhesion, pointing instead to the receptor’s binding-competent state.
- **Authors:** Zhaojie Chai, Pierre A. Buffet, Melanie Franco, George Em Karniadakis
- **arXiv:** `2611.27960v1` (published 2026-11-20T18:39:09Z; categories: physics.bio-ph, cond-mat.soft, physics.med-ph, q-bio.CB)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Featured in 1 daily edition (2026-11-23), best daily rank 1.
- **Claimed contribution:** The preprint compares modeled adhesion with measurements on laminin and endothelium, reports a 1.6–1.7-fold prediction shortfall, and finds that a higher active-receptor fraction can reconcile the data; its sickle-cell application is also a model prediction.
- **Caveat:** This is a model-based interpretation compared with previously collected measurements from 12–23 donors per group, not a clinical outcome study or validated treatment marker; no blood was collected for this work, and the active-receptor explanation remains model-supported.
- **Announcement type:** new submission, 2026-11-23
- **Themes:** Biomedical & translational medicine, Molecular & cell biology, Biochemistry & proteins

### 4. [PHM-ensemble: Scalable and Stable Probabilistic Multiresolution Clustering via Ensemble Density Estimation](https://arxiv.org/abs/2611.32945)
- **Abstract:** PHM-ensemble pools mixture-density estimates to build multiresolution clusters; on 1.82 million peripheral blood cells from the Human Immune Health Atlas, the authors report higher agreement with expert-curated major cell types than the original Leiden clustering.
- **Authors:** Ali Turfah, Xiaoquan Wen
- **arXiv:** `2611.32945v1` (published 2026-11-24T16:47:39Z; categories: stat.ML, cs.LG, q-bio.QM, stat.ME)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Not listed in the supplied daily-edition rollup.
- **Claimed contribution:** The preprint reports an adjusted Rand index of 0.965 versus 0.789 for Leiden on that atlas, with half the computing time, alongside stability and ground-truth comparisons on simulations and MNIST.
- **Caveat:** The immune-cell result is an evaluation on one atlas against its expert-curated annotations; it does not establish that finer clusters are independently validated biological cell states or generalize across cohorts.
- **Announcement type:** new submission, 2026-11-25
- **Themes:** Omics & single-cell methods, Quantitative methods, Bioinformatics & sequence analysis

### 5. [KnitNet: Learning to Search at Inference Time for Exact RNA Inverse Design](https://arxiv.org/abs/2611.33812)
- **Abstract:** KnitNet uses folding-verifier feedback and adaptive joint sequence repair to search for RNA sequences whose predicted folds exactly match target structures, reporting improved exact-solve rates across five secondary-structure benchmarks.
- **Authors:** Antonia Panescu, Xin Wang, Haoran Xu, Qingyu Chen, Carlos Oliver, Rex Ying
- **arXiv:** `2611.33812v1` (published 2026-11-25T05:42:56Z; categories: q-bio.BM, cs.AI, cs.LG)
- **Evidence for ranking:** Collector score 0.50, entirely from 2 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Featured in 2 daily editions (2026-11-26 and 2026-11-27), best daily rank 1.
- **Claimed contribution:** The authors report an average 21-percentage-point gain over continued sampling with 70% less time-to-solve, and 57/57 exact computational matches on OpenKnot57 in one run (56.3/57 averaged over three seeds); they also report improved 3D fold-back self-consistency.
- **Caveat:** The successes are computational fold-back and self-consistency evaluations, not wet-lab structural or functional validation; the authors identify long-RNA scaling and preserving functional motifs as open issues.
- **Announcement type:** new submission, 2026-11-26
- **Themes:** RNA & transcriptomics, Bioinformatics & sequence analysis, Quantitative methods

### 6. [From the Deterministic Hook Effect to Stochastic Reliability in Ternary Complex Formation](https://arxiv.org/abs/2611.33753)
- **Abstract:** Deterministic and stochastic models of a minimal ternary-binding network show how a dose that maximizes average complex formation can still fail to produce a required copy number reliably in small compartments.
- **Authors:** Deepak K. Agrawal
- **arXiv:** `2611.33753v1` (published 2026-11-25T04:12:08Z; categories: math.DS, q-bio.BM, q-bio.MN)
- **Evidence for ranking:** Collector score 0.50, entirely from 2 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Featured in 2 daily editions (2026-11-26 and 2026-11-27), best daily rank 3.
- **Claimed contribution:** The preprint reports that reliability depends on mediator dose, compartment volume, copy-number threshold, and binding kinetics; a catalytic extension also predicts that product output depends on when productive complexes form.
- **Caveat:** The model assumes a well-mixed mass-action system, omits spatial transport and competing partners, and uses selected rates and success thresholds rather than experimentally measured parameters; the stochastic reliability boundaries have finite-simulation uncertainty.
- **Announcement type:** new submission, 2026-11-26
- **Themes:** Biochemistry & proteins, Quantitative methods

### 7. [Bayesian Learning of Spatially Heterogeneous Causal Structure in Spatial Transcriptomics](https://arxiv.org/abs/2611.33094)
- **Abstract:** SpaDAG is a Bayesian method for spatially varying causal directed acyclic graphs that can represent regulatory edges whose direction changes across regions of a tissue.
- **Authors:** Kyungwook Back, Junsouk Choi
- **arXiv:** `2611.33094v1` (published 2026-11-24T18:28:56Z; categories: stat.ME, q-bio.GN, stat.AP)
- **Evidence for ranking:** Collector score 0.50, entirely from 2 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Not listed in the supplied daily-edition rollup.
- **Claimed contribution:** The authors report identifiability and stronger results than competing methods in simulations; in one spatial section spanning renal cell carcinoma and adjacent kidney, the method infers different regional relationships and a tumor-boundary direction reversal between two genes.
- **Caveat:** The tissue example is a single section and the inferred graph is a model-based hypothesis, not causal confirmation by intervention; the cancer associations require replication across samples and orthogonal experiments.
- **Announcement type:** new submission, 2026-11-25
- **Themes:** Omics & single-cell methods, Gene regulation & epigenetics, Quantitative methods

### 8. [Tempering and few-shot calibration of pathology foundation models improve digital biomarker reproducibility across slide scanners](https://arxiv.org/abs/2611.31536)
- **Abstract:** A foundation-model fine-tuning method called tempering is reported to reduce scanner-associated prediction differences across HPV, colorectal MSI, prostate grading, and breast histology tasks.
- **Authors:** Frank T Wen, Kyler Rosen, Siddhi Ramesh, Michael Koo, Sara Kochanny, Sasha Jain-Liu, Emma Dyer, Alexander T Pearson, James M Dolezal
- **arXiv:** `2611.31536v1` (published 2026-11-23T20:44:41Z; categories: q-bio.QM, cs.AI, cs.CV)
- **Evidence for ranking:** Collector score 0.50, entirely from 2 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Featured in 1 daily edition (2026-11-25), best daily rank 2.
- **Claimed contribution:** The preprint reports 67.5% and 69.3% reductions in cross-scanner differences for HPV and MSI, respectively, and raises prostate-grade agreement from 42.5% to 92.7%; in a fully scanner-confounded HPV setting, AUROC falls from 0.86 to 0.84 with tempering versus 0.80 to 0.68 without it.
- **Caveat:** The outcomes are retrospective benchmark reproducibility measures, not prospective clinical utility or patient benefit; the abstract does not specify external cohort sizes for each task.
- **Announcement type:** new submission, 2026-11-25
- **Themes:** Biomedical & translational medicine, Bioinformatics & sequence analysis

### 9. [General-purpose language models are neurosymbolic reasoners able to annotate proteins from sequence](https://arxiv.org/abs/2611.28529)
- **Abstract:** The authors test general-purpose language models on protein-sequence annotation tasks including Pfam domains, catalytic-residue loss, and structure or activity prediction, reporting above-chance results.
- **Authors:** Christopher J. Mungall, Marcin P. Joachimiak
- **arXiv:** `2611.28529v1` (published 2026-11-21T03:32:51Z; categories: q-bio.GN, cs.AI, q-bio.BM)
- **Evidence for ranking:** Collector score 0.50, entirely from 2 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Featured in 1 daily edition (2026-11-24), best daily rank 1.
- **Claimed contribution:** The preprint argues that generalist models can contribute symbolic reasoning to sequence-based protein annotation, while also documenting confident hallucination errors.
- **Caveat:** The authors did not compare the models with specialized annotation tools, and model predictions are not experimental validation of protein function.
- **Announcement type:** new submission, 2026-11-24
- **Themes:** Biochemistry & proteins, Bioinformatics & sequence analysis

### 10. [A multimodal foundation model for tissue proteomics and morphology in cancer](https://arxiv.org/abs/2611.31451)
- **Abstract:** VirTues-M2 jointly models H&E histology and spatial proteomics; the authors report tissue signatures that stratify overall survival in a cohort of 1,053 treatment-naive non-small-cell lung cancer patients and an independent validation cohort.
- **Authors:** Benedikt von Querfurth, Lukas Klein, Cédric Vincent-Cuaz, Eeshaan Jain, Yexiang Cheng, Johann Wenckstern, Phil F. Cheng, Petros Liakopoulos, Olivier Michielin, Martina Haberecker, Andreas Wicki, Pascal Frossard, Charlotte Bunne
- **arXiv:** `2611.31451v1` (published 2026-11-23T19:25:07Z; categories: q-bio.QM, cs.CV)
- **Evidence for ranking:** Collector score 0.25, entirely from 1 cross-lists; cached Semantic Scholar counts were 0 citations and 0 influential citations, with no per-paper HF upvotes or HN points/comments recorded. Featured in 1 daily edition (2026-11-25), best daily rank 1.
- **Claimed contribution:** The preprint presents a multimodal model designed to handle missing or imperfectly paired modalities and variable protein marker panels, with applications including tissue phenotyping, segmentation, virtual staining, biomarker discovery, and marker-panel selection.
- **Caveat:** This is a preprint-reported retrospective stratification result in NSCLC cohorts, not evidence that the model improves clinical decisions or outcomes; cohort details and external prospective utility require scrutiny beyond the abstract.
- **Announcement type:** new submission, 2026-11-25
- **Themes:** Biomedical & translational medicine, Omics & single-cell methods, Molecular & cell biology

## Trending Research Themes

### Stochastic molecular binding and reliability
The DNA–RPA study (2611.33740) and ternary-complex study (2611.33753) both show why equilibrium or deterministic averages can hide the effect of footprint, conformational state, diffusion, molecule number, and compartment size. The former fits prior RPA binding measurements; the latter uses a minimal stochastic model. Their common signal is methodological, not evidence of one experimentally established mechanism across systems.

### Adaptive sequence and perturbation computation
KnitNet (2611.33812) allocates inference-time search using folding feedback for RNA design, while BiPert (2611.31227) tests linear shared/perturbation-specific components for prediction and inverse identification in single-cell perturbation data. Both report benchmark improvements, but neither establishes functional RNA activity or prospective perturbation performance in new wet-lab settings.

### Spatial and multimodal tissue analysis
SpaDAG (2611.33094), PHM-ensemble (2611.32945), VirTues-M2 (2611.31451), and pathology tempering (2611.31536) address different aspects of tissue heterogeneity: regional gene relationships, immune-cell clustering, paired morphology/proteomics, and scanner robustness. The first three exploit spatial or high-dimensional tissue context; only the reported NSCLC application includes an independent validation cohort, and none alone establishes clinical utility.

## Open Problems and Research Directions

The authors of KnitNet explicitly note the need for wet-lab structural and functional validation, preservation of functional motifs, and longer RNA design beyond the evaluated range. A concrete next step is to synthesize a preregistered set of designs, test structure by chemical probing and function in an assay matched to each RNA, and stratify success by sequence length and motif constraints. For the DNA-binding model, measure RPA association, dissociation, and exchange over controlled diffusion and occupancy regimes to test where its fast-diffusion approximation breaks down. For ternary-complex reliability, use a thermodynamically balanced reaction system with measured rates and copy-number thresholds, then compare replicate small-volume outcomes against stochastic predictions. SpaDAG’s one-section renal-cancer example could be tested across independent spatial-transcriptomics cohorts and targeted perturbations; until then, inferred edge reversals remain hypotheses. Finally, external multi-site and scanner-stratified cohorts would clarify whether pathology tempering and multimodal tissue signatures replicate beyond the reported evaluations. These are evidence-linked follow-up proposals, not clinical recommendations.

## Takeaway

This week’s strongest cross-list signals cluster around molecular binding and computational sequence or cell-state inference, but they are not accompanied by high per-paper engagement or citation counts in the supplied snapshot. Repeated placement in daily editions adds continuity, not proof of popularity. The most consequential boundary is validation: most claims are computational, model-based, or retrospective, so experimental and independent-cohort tests remain decisive.

## Method and sources

Window: weekly, 2026-11-19T19:00:00Z through 2026-11-26T19:00:00Z (UTC); arXiv announcement batch date 2026-11-27T01:00:00Z; snapshot time 2026-11-29T02:21:06Z. The report filename date is the window end date, 2026-11-26. The supplied signal file was generated at 2026-11-29T02:14:29Z and contains 79 candidates. The configured category query was `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`; the collector also includes cross-listed biology/medicine papers.

Ranking: the signal file reports source-wide collection status `ok` for arXiv (79), Hugging Face (342), Hacker News (77), arXiv lookup (414), and Semantic Scholar (79). Among selected papers, the stored score is entirely cross-list breadth: 0.75 for three cross-lists, 0.50 for two, and 0.25 for one (the score weight is 0.25 per cross-list). Selected cached Semantic Scholar counts are zero citations and zero influential citations; these are current snapshot totals, not weekly gains. No per-paper Hugging Face upvotes or Hacker News points/comments were recorded. A direct Graph API recheck during report preparation returned HTTP 429, so current citation details could not be independently refreshed; the collector snapshot was used. A zero score means no attention signal was detected, not that a paper is unimportant.

Primary-page verification: all ten selected papers were checked against their canonical arXiv abstract pages. For the top three, the available arXiv HTML introduction, results/discussion, and conclusion/limitations were also reviewed. A search surfaced a third-party review page for 2611.33740 (https://www.themoonlight.io/fr/review/exclusion-and-internal-structure-in-the-associationdissociation-kinetics-of-dna-binding-proteins-in-the-fast-diffusion-limit); it was not used as ranking evidence because it was a secondary review, not an independently verifiable discussion or attention metric. No clinical recommendation is made. The candidate pool was the supplied collector file; this report did not run a separate fresh crawl of every category listing.

Daily-edition continuity (rollup covers editions dated 2026-11-23 through 2026-11-27): DNA–RPA kinetics, KnitNet, and the ternary hook-effect paper each appeared twice (best daily ranks 1, 1, and 3 respectively). Gaucher RBC adhesion appeared once (Nov 23, rank 1); pathology tempering once (Nov 25, rank 2); VirTues-M2 once (Nov 25, rank 1); and protein annotation once (Nov 24, rank 1). BiPert, PHM-ensemble, and SpaDAG were absent from the supplied rollup. These appearances are continuity evidence only and did not add to the weekly signal scores.

arXiv sources: https://arxiv.org/abs/2611.33740, https://arxiv.org/abs/2611.31227, https://arxiv.org/abs/2611.27960, https://arxiv.org/abs/2611.32945, https://arxiv.org/abs/2611.33812, https://arxiv.org/abs/2611.33753, https://arxiv.org/abs/2611.33094, https://arxiv.org/abs/2611.31536, https://arxiv.org/abs/2611.28529, https://arxiv.org/abs/2611.31451.
Signal and continuity files: `/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2026-11-26.signals.json` and `/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2026-11-29.rollup.json`.
