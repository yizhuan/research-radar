# arXiv Trending Biology and Biomedicine — Daily, 2026-12-25

## Headline

Biology and biomedicine, arXiv announcement batch 2026-12-25: 10 recent papers, led by methods for robust human single-cell inference and metabolomics-aware limits on metabolic-engineering validation. This briefing covers atlas controls, image–omics supervision, metagenomic scaling, AI-assisted analysis, molecular models, and medical physics. The daily window is 2026-12-23T19:00:00Z to 2026-12-24T19:00:00Z; because 2026-12-26 has no batch in the supplied signals, this uses the prior batch. Agenda: what the papers claim, what evidence they report, and where validation is missing. arXiv has no official trending chart, and this is an inferred relevance ranking from an incomplete biomedical preprint index; it does not cover bioRxiv, medRxiv, or biomedical literature as a whole.

## Notable recent papers (ranked by relevance)

### 1. [Endogenous negative controls resolve missing-control bias in human atlases](https://arxiv.org/abs/2612.40173)
- **Abstract:** The paper proposes Evidence-Constrained Neural Reference Learning (ENRL), which uses co-sampled non-target cell types as internal negative controls to estimate disease-associated expression changes in human single-cell atlases.
- **Authors:** Kai Guo
- **arXiv:** `2612.40173v1` (published 2026-12-24T02:02:41Z; categories: `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.00; no score components or HF/HN/citation signals were recorded for this candidate. It is highly relevant to human atlas inference, but the zero score is not evidence of unimportance.
- **Claimed contribution:** The author reports that, across more than 2,000 donors in six organs, external-reference analyses generated substantial null discoveries and direction reversals; ENRL reduced null false positives across five organs and was applied to multi-organ and brain-donor cohorts. These are retrospective analyses of existing human datasets, not prospective clinical validation.
- **Caveat:** The paper reports residual false-discovery rates of 24–62% in active-disease analyses and states that transfer depends on assumptions such as at least three suitable bystander cell types and compatible capture protocols. Its analyses use secondary open cohorts; prospective validation is still needed.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Omics & single-cell methods, Biomedical & translational medicine

### 2. [What Single-Deletion Metabolomics Can and Cannot Validate in a Growth-Coupling Gene-Deletion Database](https://arxiv.org/abs/2612.40985)
- **Abstract:** Using metabolomics from single-gene-deletion strains, the authors test which limited properties of predicted growth-coupling multi-gene deletion strategies can be assessed without measuring the multi-deletion strains themselves.
- **Authors:** Y-h. Taguchi, Takeyuki Tamura
- **arXiv:** `2612.40985v1` (published 2026-12-24T13:45:32Z; categories: `stat.AP`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.25, entirely from one cross-list (q-bio.GN); no HF/HN/citation score component was recorded. The score reflects cross-list breadth, not measured attention.
- **Claimed contribution:** The authors analyze 3,784 strains and 945 predicted deletion gene sets: their stronger additive-prediction test fails for all 166 tested targets after multiple-testing correction, while a weaker non-cancellation/coherence criterion is elevated relative to size-matched random sets (median percentile 0.965). They explicitly do not claim validation of production predictions.
- **Caveat:** No multi-gene-deletion strain measurements are available at this scale, so the metabolomics can test only the additive component, not actual production. Isomer resolution and the choice of negative comparison sets also constrain interpretation.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Molecular & cell biology, Quantitative methods

### 3. [Towards Image-Oriented Supervision via Gene Expression Deconvolution](https://arxiv.org/abs/2612.40632)
- **Abstract:** This method uses spatial-transcriptomics and single-cell RNA-sequencing deconvolution as weak supervision to estimate morphology-oriented cell-type proportions from H&E whole-slide image patches.
- **Authors:** Emanuele Carelli, Kazuya Nishimura, Hajime Nagahara
- **arXiv:** `2612.40632v1` (published 2026-12-24T09:07:21Z; categories: `cs.CV`, `q-bio.GN`, `q-bio.TO`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists (q-bio.GN and q-bio.TO); no HF/HN/citation components were recorded. The two-category breadth supports relevance, not popularity.
- **Claimed contribution:** The authors report improved performance over adapted baselines on three public datasets, using a gene-to-image category mapping and a proportion-aware ensemble. Their full-text evaluation includes cutaneous squamous-cell carcinoma (12 samples from 4 patients), HER2ST (27 samples from 6 patients), and STNet (68 samples from 23 patients); the breast-cancer single-cell references were not patient-matched.
- **Caveat:** Both training targets and evaluation rely on deconvolution-derived proportions rather than independent expert cell-level annotations. The authors identify cell-level expert-annotated validation as future work, so the reported results do not establish clinical pathology performance.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Omics & single-cell methods, Bioinformatics & sequence analysis, Biomedical & translational medicine

### 4. [Metalign-on-Steroids: Scalable Database Construction and High-Throughput Taxonomic Profiling](https://arxiv.org/abs/2612.41242)
- **Abstract:** The authors parallelize database construction and taxonomic profiling in Metalign, preserving its alignment consumer while reducing single-core bottlenecks and memory-heavy scratch-file use.
- **Authors:** Ritesh Yadav, Nayeem Uddin Mohammed, David Koslicki, Serghei Mangul, Alex Zelikovsky, Mohammed Alser
- **arXiv:** `2612.41242v1` (published 2026-12-24T16:46:26Z; categories: `cs.GT`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.25 from one q-bio.GN cross-list; no HF/HN/citation components were recorded.
- **Claimed contribution:** On a 64-core, 256-GB node, the authors report building a 199,807-genome database in 6 hours 48 minutes rather than 12 hours 9 minutes, and profiling the CAMI high-complexity sample in 34.4 rather than 68.1 minutes. For that sample, OPAL reported the same true positives and fewer false positives (797 versus 833) than the baseline.
- **Caveat:** The reported performance comparison is tied to the specified hardware and benchmark sample; broader dataset and hardware testing is needed before assuming the speed or accuracy differences generalize.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Bioinformatics & sequence analysis, Omics & single-cell methods

### 5. [CellScientist: Grounding Autonomous Scientific Discovery in Biological Knowledge and Data](https://arxiv.org/abs/2612.39806)
- **Abstract:** CellScientist is an autonomous analysis agent for single-cell and spatial-omics data that aligns research questions with estimands and study designs, injects biological priors, and links manuscript claims to recorded analyses.
- **Authors:** Yuyang Sun, Tianjie Ju, Xiaotian Wang, Hao Fei
- **arXiv:** `2612.39806v1` (published 2026-12-23T19:00:11Z; categories: `q-bio.GN`, `cs.MA`)
- **Evidence for ranking:** Collector score 0.25 from one q-bio.GN cross-list; no HF/HN/citation components were recorded.
- **Claimed contribution:** The authors report that one blinded automated reviewer scored 300 generated manuscripts across 20 topics; against OpenScientist using the same GPT backbone, CellScientist had a higher composite score on 19 topics and a mean difference of 0.81 points on a 1–10 scale.
- **Caveat:** The evaluation relies on a single automated reviewer and manuscript-level ratings, not independent experimental replication or expert consensus. Higher rubric scores do not demonstrate that generated biological findings are correct.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Omics & single-cell methods, Bioinformatics & sequence analysis, Quantitative methods

### 6. [Dynamic catalysis is the opposite of kinetic proofreading](https://arxiv.org/abs/2612.39970)
- **Abstract:** A stochastic model proposes that random catalyst conformational transitions can enhance microscopic-catalyst turnover without external oscillatory drive, at the cost of greater energy dissipation, while not exceeding equilibrium selectivity limits.
- **Authors:** James B Wang, Akshit Goyal, Avi I. Flamholz
- **arXiv:** `2612.39970v1` (published 2026-12-23T21:05:15Z; categories: `q-bio.MN`, `cond-mat.dis-nn`, `cond-mat.stat-mech`, `physics.chem-ph`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists (cond-mat.dis-nn, cond-mat.stat-mech, physics.chem-ph); no HF/HN/citation components were recorded. Cross-list breadth alone is not attention.
- **Claimed contribution:** The authors derive a speed–energy trade-off for dynamic catalysis and contrast its predicted speed gain without selectivity gain with kinetic proofreading. The abstract connects this theoretical mechanism to possible biochemical energy use and motor-protein coupling, but does not report a new experimental assay.
- **Caveat:** This is a theoretical stochastic model; the proposed mechanism and speed–energy relationship require biochemical or single-molecule experimental tests before being treated as an observed property of catalysts.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Biochemistry & proteins, Quantitative methods

### 7. [Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers](https://arxiv.org/abs/2612.41316)
- **Abstract:** The authors combine deterministic disproportionality screening, multidimensional evidence profiling, and two LLM agents to investigate drug–event signals in the FDA Adverse Event Reporting System (FAERS).
- **Authors:** Hossein Sholehrasa, Xuan Xu, Shahzad Raza, Doina Caragea, Muhammad Talha Shaukat, Faiz Anwer, Majid Jaberi-Douraki
- **arXiv:** `2612.41316v1` (published 2026-12-24T17:42:26Z; categories: `q-bio.QM`, `cs.AI`)
- **Evidence for ranking:** Collector score 0.25 from one cs.AI cross-list; no HF/HN/citation components were recorded.
- **Claimed contribution:** The paper reports processing about 20.7 million FAERS reports and investigating 5,223 candidate signals across myeloma, leukemia, and lymphoma; 5,220 passed automated validation, and external evidence supported 41.3–43.5% of core drug–event associations.
- **Caveat:** FAERS is a spontaneous-reporting system: associations do not establish causation, incidence, or comparative risk. Automated validation and external evidence integration do not substitute for clinical or epidemiologic confirmation.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Biomedical & translational medicine, Quantitative methods

### 8. [Beezy: A Hybrid DNA Storage Architecture for Strand Order Recovery](https://arxiv.org/abs/2612.40309)
- **Abstract:** Beezy combines payload-sequence features, short headers, and digital position mapping to recover the order of DNA-storage strands without headers that grow with archive scale.
- **Authors:** Guanjin Qu, Tao Han, Huaming Wu
- **arXiv:** `2612.40309v1` (published 2026-12-24T04:46:54Z; categories: `cs.IR`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.25 from one q-bio.GN cross-list; no HF/HN/citation components were recorded.
- **Claimed contribution:** The authors report simulation recovery under strand loss and sequence errors, plus in-vitro recovery of an image file at 7× sequencing depth; they calculate 45.45% fewer nucleotides than explicit indexing for a 1-PB design under a 48-nt strand budget, excluding primers and error-correction redundancy.
- **Caveat:** The large-scale storage result is a calculation, while the in-vitro demonstration is a proof of concept on an image file. Generalization to diverse data, larger physical archives, and realistic synthesis/sequencing error profiles remains unestablished.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** DNA & genomics, Bioinformatics & sequence analysis

### 9. [Autocatalytic persistent subspaces as drivers of complexity in chemical flow networks](https://arxiv.org/abs/2612.41023)
- **Abstract:** The authors define a persistent-subspace measure for chemical reaction-network complexity and analyze its relationship to autocatalytic cores and organizations under flow conditions.
- **Authors:** Deza Amistas, Irma Lozada-Chávez, Richard Golnik, Christoph Flamm, Bashar Ibrahim, Peter Dittrich
- **arXiv:** `2612.41023v1` (published 2026-12-24T14:09:53Z; categories: `q-bio.MN`)
- **Evidence for ranking:** Collector score 0.00 with no score components or external attention signals recorded. Included for direct molecular-network relevance, not because zero implies low importance.
- **Claimed contribution:** The paper reports that non-trivial persistent subspaces are stoichiometrically autocatalytic and examines abstract and known networks, including a model of prebiotic adenine synthesis in which HCN and formamidine produce at most second-order persistent subspaces through three ammonia-activated autocatalytic cores.
- **Caveat:** The findings are mathematical analyses of reaction-network models, not experimental demonstrations of prebiotic synthesis or measured biochemical dynamics.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Quantitative methods, Molecular & cell biology

### 10. [Stochastic analysis of spatio-temporal proximity in particle beams at ultra-high dose rate irradiation and interplay with radiation chemistry scales](https://arxiv.org/abs/2612.40823)
- **Abstract:** The study models when particle tracks from ultra-high-dose-rate irradiation overlap in space and time, combining a stochastic delivery model with radiation-chemistry simulations in a cell-like medium.
- **Authors:** Lorenzo Castelli, Daniele Micheletti, Igor Bodrenko, Daria Boscolo, Emanuele Scifoni, Valentina Tozzini
- **arXiv:** `2612.40823v1` (published 2026-12-24T11:35:14Z; categories: `physics.med-ph`)
- **Evidence for ranking:** Collector score 0.00 with no score components or external attention signals recorded. Included for biomedical radiation-chemistry relevance, not as a popularity claim.
- **Claimed contribution:** The authors derive track-neighbour and isolation statistics and report simulated chemical-stage overlap patterns across electrons, protons, helium, and carbon ions; they conclude that proximity is necessary but not sufficient for intertrack chemistry.
- **Caveat:** The work is model-based, and the authors state that the biological medium remains poorly characterized; it does not directly establish a biological FLASH effect or patient outcome.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Medical physics & imaging, Quantitative methods

## Trending Research Themes

The strongest recurring cluster is computational interpretation of biological measurements. ENRL addresses cohort and processing shifts in human atlases; image-oriented supervision links histology to deconvolved cell proportions; CellScientist tries to make analysis plans and claims traceable; and Metalign-on-Steroids targets the throughput bottleneck in metagenomic profiling. These are distinct contributions, not independent validation of a single framework.

A second thread is explicit boundaries between models and biological validation. The growth-coupling metabolomics paper finds a limited coherence signal but rejects a stronger validation claim; dynamic catalysis and chemical-flow-network complexity are theoretical; and the radiation-track paper simulates chemistry in a cell-like medium. Their evidence types differ and should not be conflated. Beezy is the sole DNA-storage architecture in this selected set, with an in-vitro proof of concept plus simulations and scale calculations. The FAERS paper applies computational agents to safety-signal review, not causal clinical inference.

## Open Problems and Research Directions

1. Validate atlas controls prospectively. ENRL’s authors identify residual disease-analysis false discoveries and propose a powered lung-tissue study with paired tumor/adjacent tissue, healthy donors, and chronic-inflammation controls. A follow-up should preregister the estimands and compare ENRL against matched local controls using orthogonal spatial or protein measurements; this tests, rather than presumes, transfer beyond retrospective cohorts.

2. Separate metabolite co-response from production. The single-deletion study cannot validate multi-deletion production predictions. Construct a stratified subset of predicted multi-gene deletion strains, measure growth and target-metabolite flux with isotope tracing, and compare observed combinations with both additive predictions and the paper’s coherence ranking. Include negative strategies matched on deletion-set size and subsystem.

3. Establish independent histology ground truth. The image-supervision paper’s authors call for cell-level expert annotation. Test on a held-out, patient-level cohort with blinded pathologist labels, report uncertainty and calibration by tissue/cell class, and compare the deconvolution-derived labels with spatial molecular measurements.

4. Stress-test computational claims across settings. For Metalign, vary hardware, reference composition, read depth, and taxonomic novelty; for CellScientist, use multiple independent domain experts and factual claim checks; for FAERS, assess reproducibility across reporting periods and compare investigated associations with independent epidemiologic evidence. These proposals are grounded in the reported benchmark and evaluation limits, not clinical recommendations.

## Takeaway

The set is notable for methods that make biological data analysis more scalable or more explicit about controls, but this batch has no measured external-attention leaders: every candidate’s collector score is driven only by cross-list breadth, if at all. The most consequential evidence boundary is that impressive computational or retrospective results do not equal experimental or clinical validation. Prioritize prospective, independent validation where the papers themselves identify gaps.

## Method and sources

Daily window: 2026-12-23T19:00:00Z–2026-12-24T19:00:00Z UTC; arXiv announcement batch: 2026-12-25 (announced 2026-12-25T01:00:00Z). Snapshot: 2026-12-26T03:09:52Z. Today’s date is 2026-12-26 UTC; the supplied daily signals have no 2026-12-26 batch, so this report uses the prior announcement batch. First-submission dates are retained; all ten selected records are v1 new submissions, not revisions.

Candidate pool: 14 papers from the supplied daily signals file `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-25.signals.json`; `with_attention` was 0. All configured signal sources reported status `ok` (arXiv 14, Hugging Face 140, Hacker News 18, arXiv lookup 155, Semantic Scholar 14). For these selected papers no candidate had HF upvote, HN point/comment, or Semantic Scholar citation components; available citation and influential-citation values were zero. The collector scores are log1p-damped weighted sums; the configured weights are HF upvotes 3, HN points 1.5, HN comments 1, citations 2, influential citations 1, code stars 0.5, and cross-lists 0.25. The listed paper scores range 0.00–0.75 and are entirely attributable to cross-list components. A zero score means no external attention was found, not that a paper is unimportant. Because no candidate had attention signals, the entries are titled Notable recent papers and ordered by relevance rather than inferred popularity.

Metadata and abstracts were checked on each linked primary arXiv abstract page and cross-checked against one arXiv API id-list response. The configured category query was: `cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph`. Selected paper URLs are linked above. Full text (introduction/results/limitations) was extracted for the three leading relevance entries (2612.40173, 2612.40985, 2612.40632); remaining summaries are based on verified abstracts. Claims and caveats are attributed to the authors, and computational, biochemical, and clinical evidence are distinguished.

Coverage is incomplete: arXiv does not index most biomedical preprints, and this report does not cover bioRxiv, medRxiv, or the broader clinical literature. No source in the supplied deterministic-signal record was unavailable.
