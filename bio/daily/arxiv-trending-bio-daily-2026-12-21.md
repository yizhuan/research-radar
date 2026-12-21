# arXiv Biology & Biomedicine — 21 December 2026 announcement batch

## Headline

Five relevant papers from a seven-candidate arXiv pool, led by longitudinal tau-PET synthesis, AI perturbation benchmarking, and lower-rate ultrasound microscopy. The agenda moves from multimodal disease progression through perturbation and single-cell prediction to imaging constraints and validation. This is a notable-paper report rather than a measured popularity chart: arXiv has no official trending ranking, and none of the selected candidates had recorded per-paper external-attention or citation signals. The corpus is also incomplete for biomedical research; many clinical and experimental preprints appear on bioRxiv or medRxiv.

## Notable recent papers (ranked)

### 1. [pvDiT: A Plasma-Guided Vertex-Level Diffusion Transformer for Longitudinal Tau PET Synthesis](https://arxiv.org/abs/2612.30026)
- **Abstract:** The authors use a cortical-surface diffusion Transformer conditioned on baseline tau PET and longitudinal plasma p-tau217 to estimate follow-up tau-PET maps.
- **Authors:** Teng Zhang, Boxiao Yu, Wei Shao, Yi Su, Kuang Gong, for the Alzheimer's Disease Neuroimaging Initiative
- **arXiv:** `2612.30026v1` (published 2026-12-18 04:31:40 UTC; categories: `eess.IV`, `cs.CV`, `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.50, from 2 cross-lists (weighted component 0.50); no individual HF upvotes, HN points/comments, or citation value was recorded. Cross-list breadth only—not measured readership—supports its relative placement.
- **Claimed contribution:** The authors report 210 longitudinal scan pairs from 113 ADNI participants; test-set whole-cortex NRMSE was 0.118 versus 0.138 for Transformer regression and 0.124 for linear regression. Their paper presents this as a research-data augmentation approach, not a clinical substitute for follow-up scans.
- **Caveat:** The authors explicitly note remaining synthesis errors, a relatively small cohort, and no independent-cohort validation; they say synthesized maps should not replace acquired PET in clinical practice.
- **Announcement type:** new submission, 2026-12-21 batch (submitted 2026-12-18)
- **Themes:** Biomedical & translational medicine; Medical physics & imaging; Quantitative methods

### 2. [BioVirtualCellBench: Can LLM agents predict how cells respond to genetic perturbation?](https://arxiv.org/abs/2612.30162)
- **Abstract:** The paper introduces a benchmark testing whether code-writing LLM agents can predict quantitative single-cell expression responses to genetic perturbations from unperturbed controls.
- **Authors:** Junbo Wang, Jiaxin Hu, Wei Chu, Kuanye Li
- **arXiv:** `2612.30162v1` (published 2026-12-18 06:50:51 UTC; categories: `cs.AI`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.25, from 1 cross-list (weighted component 0.25); no per-paper HF, HN, or citation values were recorded. Ranked ahead of same-score candidates on direct genomics and perturbation relevance.
- **Claimed contribution:** Its benchmark covers 100 single- and two-gene tasks from 15 single-cell datasets across 9 studies and evaluates 11 models over three runs per task. The authors report the top agents around Pearson-delta 0.2, well below their mean baseline of 0.448, and substantially fewer predicted downstream differentially expressed genes than observed.
- **Caveat:** The authors say tasks are concentrated in K562 and the human genome, scoring uses programmatic metrics without independent external validation or manual review, and public training-data contamination cannot be ruled out. This is benchmark performance, not experimental validation of agent-generated biology.
- **Announcement type:** new submission, 2026-12-21 batch (submitted 2026-12-18)
- **Themes:** DNA & genomics; RNA & transcriptomics; Bioinformatics & sequence analysis

### 3. [Multiple-Hypothesis Tracking for Three-Dimensional Ultrasound Localization Microscopy at Reduced Volume Rates](https://arxiv.org/abs/2612.29993)
- **Abstract:** The authors present a tracker that compares trajectories across four ultrasound volumes to reduce microbubble-association errors when 3D acquisition rates are lower.
- **Authors:** Wenxuan Wang, Ou Hou, Rujie Xing, Qiaohui Yu, Siyu Li, Shiyuan Sun, Zijie Sun, Zeng Zhang
- **arXiv:** `2612.29993v1` (published 2026-12-18 03:57:10 UTC; categories: `eess.IV`, `physics.med-ph`)
- **Evidence for ranking:** Signal score 0.25, from 1 cross-list (weighted component 0.25); no individual HF, HN, or citation values were recorded. Relevance to biomedical imaging breaks the score tie.
- **Claimed contribution:** In eight simulated vascular trees and public awake-mouse-brain data, the authors report higher tracking purity/lower velocity error than two comparators in all simulated conditions, plus a smaller change in mean speed after downsampling to 62.5 Hz (about 9% versus 35% and 47%).
- **Caveat:** Simulations do not reproduce the full imaging/localization process or physiological pulsatility, and the in-vivo dataset has no ground-truth tracks; it supports consistency comparisons, not a clinical performance claim.
- **Announcement type:** new submission, 2026-12-21 batch (submitted 2026-12-18)
- **Themes:** Biomedical & translational medicine; Medical physics & imaging; Quantitative methods

### 4. [Integrative Analysis of Plasma Proteomics and Magnetic Resonance Imaging for Alzheimer's Disease and Cognitive Function](https://arxiv.org/abs/2612.29947)
- **Abstract:** A double-machine-learning method is applied to block-wise missing biomarker, imaging, and cognitive data to estimate associations with an Alzheimer's disease proxy and cognitive traits.
- **Authors:** Borui Tang, Yue Yang, Ting Li, Zehui Sun, Tengfei Li, Hongtu Zhu
- **arXiv:** `2612.29947v1` (published 2026-12-18 03:12:51 UTC; categories: `stat.AP`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.25, from 1 cross-list (weighted component 0.25); no individual HF, HN, or citation values were recorded. Ranked among tied candidates for its large biobank application and proteomics relevance.
- **Claimed contribution:** In 97,070 UK Biobank participants, the authors relate 402 biomarker features to an AD-proxy score and 11 cognitive traits; their method yields six AD-proxy discoveries versus two in complete cases. The paper reports observational associations, not causal or diagnostic findings.
- **Caveat:** An AD proxy and observational associations do not establish disease causation or individual-level diagnostic value; the abstract does not report independent-cohort validation.
- **Announcement type:** new submission, 2026-12-21 batch (submitted 2026-12-18)
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine; Quantitative methods

### 5. [MeCoGen: Mechanistically Conditioned Generative Forecasting of Single-Cell Dynamics](https://arxiv.org/abs/2612.29944)
- **Abstract:** MeCoGen combines a stochastic mechanistic model with generative modeling to forecast future single-cell transcriptomic profiles from sparse temporal snapshots.
- **Authors:** Yuming Zeng, Wei Xie, Xiaojun Lian
- **arXiv:** `2612.29944v1` (published 2026-12-18 03:11:39 UTC; categories: `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.00; the candidate record contains no external-attention components. Zero means no external attention was found in the collected signals, not that the paper is unimportant. It is included for direct genomics/single-cell relevance.
- **Claimed contribution:** The authors report evaluation on three temporal single-cell systems spanning differentiation and reprogramming, with performance above the temporal forecasting baselines tested and improved long-horizon predictions under mechanistic conditioning.
- **Caveat:** These are computational forecasting results; the abstract does not report experimental validation of forecasts or independent prospective validation.
- **Announcement type:** new submission, 2026-12-21 batch (submitted 2026-12-18)
- **Themes:** RNA & transcriptomics; Omics & single-cell methods; Gene regulation & epigenetics

## Trending Research Themes

- **Computational forecasting and evaluation of cellular or molecular change:** pvDiT synthesizes future tau-PET maps from plasma and imaging inputs; MeCoGen forecasts single-cell states; BioVirtualCellBench tests perturbation-response prediction. These are distinct modeling tasks, and the benchmark’s weak performance against its mean baseline cautions against treating model output as reliable biological prediction.
- **Biomedical imaging methods under data or acquisition constraints:** pvDiT targets unavailable repeat PET maps, while 3D-MHT targets reduced volumetric ultrasound rates. Both report computational improvements on retrospective/simulated or public datasets, not clinical validation.
- **Large observational and multimodal datasets:** the DML-BM analysis uses a large UK Biobank sample to address modality missingness and identify associations. These results remain observational and proxy-based.

## Open Problems and Research Directions

- **Validate synthetic tau-PET maps beyond ADNI.** The pvDiT authors identify cohort size and lack of independent validation as limitations. A concrete follow-up is locked-model evaluation in a separate longitudinal cohort, reporting regional errors and subgroup calibration against measured follow-up scans; the synthesized images should remain research outputs, not replacements for scans.
- **Test perturbation-agent generalization.** BioVirtualCellBench authors note K562/human concentration, public-data exposure, and metric limitations. Extend evaluation to primary cells and additional organisms, use perturbations withheld from model training cutoffs, and compare with human analysts and orthogonal biological metrics.
- **Establish realistic imaging robustness.** The 3D-MHT authors flag idealized simulation assumptions and the absence of in-vivo ground truth. Validate against independently annotated or experimentally controlled flow data and more realistic pulsatile, acquisition-level simulations before extrapolating to clinical use.
- **Check generalizability of biomarker associations and temporal forecasts.** The DML-BM findings need replication in an independent cohort using a clearly specified AD outcome rather than relying only on a proxy; MeCoGen’s reported gains could be assessed on held-out temporal systems and prospective perturbation or differentiation experiments. These are proposed tests, not claims of novelty or clinical utility.

## Takeaway

The strongest directly verifiable signals here are cross-list breadth, not external attention or citation momentum. The substantive common thread is computational modeling of hard-to-observe biological change—from perturbation response and single-cell trajectories to longitudinal imaging—paired with a clear need for out-of-cohort or experimental validation.

## Method and sources

- **Window:** latest daily arXiv announcement batch announced 2026-12-21 01:00 UTC; underlying submission window 2026-12-17 19:00 UTC through 2026-12-18 19:00 UTC. This uses the batch announced today, not an earlier announcement batch. Snapshot: 2026-12-21 03:13 UTC.
- **Candidate pool:** the supplied `arxiv-trending-bio-daily-2026-12-21.signals.json` lists 7 candidates across `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`. Five biology/biomedicine-relevant candidates are reported; the medical-physics teaching resource and collective-behavior modeling paper were not selected for this molecular/biomedical-focused summary.
- **Ranking:** the signal file defines log1p-damped weighted sums and reports cross-list components of 0.50 (two cross-lists), 0.25 (one), or zero. Rank is therefore titled “Notable recent papers”: no selected candidate had recorded HF upvotes, HN points/comments, or citation counts. Cross-lists contribute relevance/breadth, not proof of popularity; zero is not evidence of low importance. Ties were ordered by relevance to molecular, genomic, and biomedical methods.
- **Signal availability:** arXiv listing (7), Hugging Face source (104 records), and Hacker News source (31 records) were marked available in the supplied signal file, but none yielded a recorded per-paper HF/HN attention value for the five selected papers. The arXiv metadata lookup and Semantic Scholar citation source were unavailable in that collection (HTTP 429); citations and influential-citation momentum are therefore not treated as zero or used to rank. No independent discussion signal was verified.
- **Primary verification:** selected titles, authors, submission timestamps, categories, versions, and full abstracts verified on their arXiv pages. Full HTML text (including introduction, results, and discussion/limitations) was available and reviewed for the top three.
- **Primary sources:** [pvDiT](https://arxiv.org/abs/2612.30026); [BioVirtualCellBench](https://arxiv.org/abs/2612.30162); [3D-MHT](https://arxiv.org/abs/2612.29993); [DML-BM](https://arxiv.org/abs/2612.29947); [MeCoGen](https://arxiv.org/abs/2612.29944). Signal source: `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-21.signals.json`.
- This is a point-in-time scan of the configured arXiv corpus, not a representative survey of biomedicine or clinical guidance. Most clinical and experimental biology preprints may be published on bioRxiv or medRxiv instead.
