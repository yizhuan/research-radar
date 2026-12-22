# arXiv Biology & Biomedicine — Daily — 2026-12-22

## Headline

Six relevant papers fall in the 2026-12-18 19:00–2026-12-21 19:00 UTC window for the 2026-12-22 announcement batch (announced 01:00 UTC; this is not a prior-batch fallback). The shared practical pattern is computational tooling aimed at faster biological imaging and biomedical workflows, with separate work on protein-design privacy and environmental DNA. We cover those methods, their test settings, and the validation still needed. This is a relevance-ranked “Notable recent papers” list, not a measured popularity chart: arXiv has no official trending chart, and its biomedical coverage is incomplete relative to bioRxiv, medRxiv, and the wider medical literature.

## Notable recent papers (ranked by demonstrated relevance)

### 1. [A Fold Within a Fold: Protecting Sensitive Biomolecular Designs via Protein Steganography](https://arxiv.org/abs/2612.32021)
- **Abstract:** ProHider encodes a backbone or sequence payload through small geometric changes to a cover protein backbone; the authors report lower cover and recovery RMSD on CAMEO and CASP and preservation of fold-level semantics after computational refolding.
- **Authors:** Lixin Chen, Jiale Zhou, Xun Lin, Zhenchao Tang, Yidong Song, Yizhong Liu, Zitong Yu, Yefeng Zheng
- **arXiv:** `2612.32021v1` (published 2026-12-19T06:52:12Z; categories: `cs.AI` primary, `q-bio.BM` cross-list)
- **Evidence for ranking:** Strong fit to biomolecular design; the supplied signals snapshot has no candidate row or paper-level attention score for this item.
- **Claimed contribution:** The authors propose a protein-native representation for low-visibility transfer of protein-design backbones or sequences, evaluated computationally on CAMEO/CASP with ProteinMPNN–AlphaFold3 refolding and downstream semantic checks.
- **Caveat:** The reported evidence is computational; the abstract reports no wet-lab test of folding, binding, or biological activity of recovered designs.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 2. [Superprocess model for eDNA dynamics in river networks coupled with an observation system: uncertainty analysis and application](https://arxiv.org/abs/2612.32149)
- **Abstract:** This paper models stochastic environmental-DNA concentration dynamics and observation error in river networks, then applies the framework to fish upstream-migration data.
- **Authors:** Hidekazu Yoshioka
- **arXiv:** `2612.32149v1` (published 2026-12-19T13:35:08Z; categories: `math.PR` primary, `math.OC`, `q-bio.QM` cross-lists)
- **Evidence for ranking:** Direct biological application to environmental DNA; the supplied signals snapshot has no candidate row or paper-level attention score for this item.
- **Claimed contribution:** The author presents a superprocess-based stochastic PDE with a semi-closed-form Laplace functional and uses it to formulate robust uncertainty analysis for eDNA observations.
- **Caveat:** The abstract names one real-world fish-migration application but does not specify its sample size or demonstrate independent validation across rivers or species.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** DNA & genomics; Quantitative methods

### 3. [Snapshot 3D Fluorescence Microscopy by PSF Engineering](https://arxiv.org/abs/2612.32532)
- **Abstract:** genZ reconstructs a 16-plane fluorescence z-stack from one or two 2D frames using engineered point-spread functions and a learned reconstructor, including a live-cell time-lapse demonstration without z-scanning.
- **Authors:** Danielle Sapir, Ori Refael Cohen, Leen Ileimi, Noam Zoref, Onit Alalouf, Yoav Shechtman
- **arXiv:** `2612.32532v1` (published 2026-12-19T19:44:47Z; categories: `eess.IV` primary, `q-bio.QM` cross-list)
- **Evidence for ranking:** Direct experimental biological-imaging application; the supplied signals snapshot has no candidate row or paper-level attention score for this item.
- **Claimed contribution:** The authors report reconstruction from paired experimental data, a physics-informed PSF consistency constraint, learned phase masks evaluated in simulation, and retraining on a second microscope.
- **Caveat:** The second-microscope demonstration uses retraining; performance across independent laboratories, instruments, and broader specimen types is not established by the abstract.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** Molecular & cell biology; Medical physics & imaging; Quantitative methods

### 4. [pricu: a Python interface to harmonized intensive care data](https://arxiv.org/abs/2612.31738)
- **Abstract:** pricu ports and extends harmonized clinical concepts across six ICU databases, validates against a corrected ricu reference implementation, and reports faster processing with eight threads.
- **Authors:** Manuel Burger, Gunnar Rätsch
- **arXiv:** `2612.31738v1` (published 2026-12-18T23:10:08Z; categories: `cs.DB` primary, `cs.LG`, `q-bio.QM` cross-lists)
- **Evidence for ranking:** Direct biomedical data-infrastructure application; the supplied signals snapshot has no candidate row or paper-level attention score for this item.
- **Claimed contribution:** The authors add harmonized definitions from 121 to 208 clinical concepts across six ICU databases and three demo datasets; 1,878 of 1,882 concept–source pairs met predefined agreement criteria against the corrected reference, with reported 1.9–20× speedups using eight threads.
- **Caveat:** This is implementation agreement against a corrected software reference, not validation against an independent clinical gold standard; four concept–source pairs needed explanation.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 5. [SegLite-CT: Resource-Efficient Whole-Body CT Segmentation](https://arxiv.org/abs/2612.32524)
- **Abstract:** SegLite-CT is a compact model for segmenting 117 CT structures; in retrospective tests it approached a comparator on Dice while running faster on GPU, CPU, and a mobile browser.
- **Authors:** Alan B. McMillan
- **arXiv:** `2612.32524v1` (published 2026-12-19T19:20:37Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Direct medical-imaging method with public and local evaluation cohorts; the supplied signals snapshot has no candidate row or paper-level attention score for this item.
- **Claimed contribution:** The author reports testing on 1,228 public CT examinations (89 held out) and 489 local examinations; the 3 mm model was non-inferior to TotalSegmentator on Dice in the reported comparisons and ran without a GPU.
- **Caveat:** Non-inferiority was not shown for normalized surface Dice; the local-cohort comparison used TotalSegmentator output as the reference rather than independent manual labels.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

### 6. [From anatomy to spot maps: physics-informed deep learning for proton therapy plan generation in prostate SBRT](https://arxiv.org/abs/2612.11528)
- **Abstract:** Version 2 presents two physics-informed workflows that generate proton spot maps for prostate SBRT from a single-institution cohort of 259 plans, reporting dose agreement and plan-generation times without patient-specific clinical dose input.
- **Authors:** Xueyan Tang, Hok Wan Chan Tseung, Mark Pepin, Satomi Shiraishi, Brandon Reber, Jiasen Ma, David M. Routman, Jed E. Johnson, Jing Qian
- **arXiv:** `2612.11528v2` (first published 2026-12-07T17:23:14Z; revised 2026-12-18T21:34:34Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Substantive v2 revision inside the window and direct medical-physics relevance; the supplied signals snapshot has no candidate row or paper-level attention score for this item.
- **Claimed contribution:** The authors report a 207/26/26 training/validation/test split; selected plan criteria were met in 22/26 and 24/26 test cases for the two workflows, versus 24/26 clinical plans, with generation times of about 49 seconds and 312 seconds before Monte Carlo recalculation.
- **Caveat:** The study is retrospective and single-institution; the authors say clinical use still requires further validation, routine review, and quality assurance.
- **Announcement type:** revision, 2026-12-22 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

## Trending Research Themes

Within this small, attention-unranked slice, several papers emphasize throughput and efficient computational workflows: genZ compresses volumetric imaging into one or two frames; SegLite-CT targets fast, CPU/browser-capable segmentation; pricu speeds clinical-data harmonization; and the proton-planning revision generates spot maps before Monte Carlo recalculation. These papers span distinct tasks, so they support a practical engineering theme in this selection, not a field-wide shift.

A second shared concern is evaluation against imperfect or task-specific references. The eDNA paper models observation error; pricu checks agreement with a corrected implementation; SegLite-CT reports both Dice and boundary metrics and notes the latter's weaker result; and the proton-planning study compares generated plans with clinical references and robustness scenarios. genZ adds experimental paired imaging data and a second-microscope retraining test. ProHider is a distinct molecular-design security contribution rather than evidence of a recurring topic in this batch.

## Open Problems and Research Directions

The selected studies leave concrete validation work. For ProHider, test recovery and biological function of hidden designs experimentally, and assess detectability under stronger adaptive steganalysis and across different protein-design pipelines; its reported evidence is benchmark and computational refolding based. For genZ, evaluate acquisition speed, phototoxicity, and reconstruction errors prospectively across independently operated microscopes and a wider range of live-cell specimens, including settings where retraining data are limited. For eDNA, apply the observation-error model to multiple river systems and species with independent concentration assays and report the sampling design so uncertainty calibration can be checked.

For clinical workflow tools, validate pricu's harmonized concepts with independent data dictionaries, unit/missingness audits, and reproducible cohort extracts across the six databases. For SegLite-CT, compare against expert annotations on external scanners and assess boundary errors by structure, not only aggregate Dice. For proton spot-map generation, conduct multicentre shadow-mode evaluation with dosimetrists and physicists, independent plan review, and prespecified robustness and QA criteria before any clinical deployment. These are follow-up directions inferred from the reported evidence boundaries, not claims of clinical readiness.

## Takeaway

The most coherent pattern is practical computational efficiency across biological imaging and clinical pipelines, paired with explicit evaluation against experimental, software, or clinical references. The six papers offer methods and testable hypotheses, not practice-changing clinical evidence. With no per-paper attention signals available in the supplied snapshot, this list is ranked by relevance and evidence fit rather than measured popularity.

## Method and sources

- **Window:** Daily; exact arXiv time window 2026-12-18T19:00:00Z through 2026-12-21T19:00:00Z. The supplied snapshot marks the batch announced 2026-12-22T01:00:00Z; therefore this is today's batch, not a prior-batch fallback. Snapshot time: 2026-12-22T03:12:44Z.
- **Scope/query:** `q-bio.BM OR q-bio.GN OR q-bio.MN OR q-bio.SC OR q-bio.CB OR q-bio.TO OR q-bio.QM OR cs.BI OR physics.med-ph`, queried through `https://export.arxiv.org/api/query?search_query=cat:q-bio.BM+OR+cat:q-bio.GN+OR+cat:q-bio.MN+OR+cat:q-bio.SC+OR+cat:q-bio.CB+OR+cat:q-bio.TO+OR+cat:q-bio.QM+OR+cat:cs.BI+OR+cat:physics.med-ph&sortBy=submittedDate&sortOrder=descending&start=0&max_results=200`. The first 200 results extended back to 2026-12-05, before the window; seven records matched the timestamp window, and six were retained as directly relevant. The generic robotics/perception cross-list was excluded as outside the requested biological/biomedical focus. Selected primary abstract pages were individually checked at the linked arXiv URLs.
- **Ranking:** The supplied signal file `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-22.signals.json` had `pool_size: 0`, `with_attention: 0`, and an empty `candidates` array. Its arXiv source status was `error` (HTTP 429); HF and HN collection statuses were `ok` with 99 and 29 aggregate records, respectively, but no paper-level values were attached to candidates. `arxiv_lookup` was `ok` with 128 records; Semantic Scholar was `ok` with count 0, so per-paper citation data were unavailable (not treated as zero citations). The snapshot's log1p-damped score weights were HF upvotes 3.0, HN points 1.5, HN comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25; no candidate scores could be quoted. I retried the broad arXiv API query, verified abstract pages, and ranked the six selected papers by demonstrated relevance and evidence fit. No downloads, views, or popularity claims are inferred.
- **Sources:** Primary arXiv abstract pages are linked above. The arXiv listing/API supplied dates, versions, categories, authors, and abstracts. The arXiv attention collector returned HTTP 429 in the supplied snapshot; no candidate-level HF, HN, or Semantic Scholar signal was available. This report covers arXiv only, not bioRxiv, medRxiv, or biomedical research as a whole.
