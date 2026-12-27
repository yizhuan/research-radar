# arXiv Trending Biology and Biomedicine — Daily, 2026-12-25

## Headline

Biology and biomedicine, arXiv announcement batch 2026-12-25: 9 notable recent papers, spanning DNA data storage, human single-cell atlas analysis, transcriptomics-guided pathology, metagenomics, and theoretical molecular networks. The supplied signal pool shows no measured external-attention leaders, so these are relevance-ranked papers, not a popularity chart. Agenda: what each method claims, what was actually tested, and where independent validation remains absent. arXiv has no official trending chart, and this is an inferred ranking from incomplete biomedical coverage; it does not cover bioRxiv, medRxiv, or biomedical literature as a whole. Today is 2026-12-27 UTC, so this report uses the prior available announcement batch.

## Notable recent papers (ranked by relevance)

### 1. [Beezy: A Hybrid DNA Storage Architecture for Strand Order Recovery](https://arxiv.org/abs/2612.40309)
- **Abstract:** Beezy combines payload-sequence features and short headers with a digital position map to recover the order of DNA-storage strands without headers that grow with archive scale.
- **Authors:** Guanjin Qu, Tao Han, Huaming Wu
- **arXiv:** `2612.40309v1` (published 2026-12-24T04:46:54Z; categories: `cs.IR`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.25, entirely from one q-bio.GN cross-list; Semantic Scholar reported 0 citations and 0 influential citations. No HF/HN attention was recorded for this candidate. Ranked for direct DNA relevance and an in-vitro test, not popularity.
- **Claimed contribution:** The authors report simulation recovery under strand loss and sequence errors, plus in-vitro recovery of an image file at 7× sequencing depth. They calculate 45.45% fewer nucleotides than explicit indexing for a 1-PB design with a 48-nt strand budget, excluding primers and error-correction redundancy.
- **Caveat:** The large-scale result is a calculation; the in-vitro demonstration is a proof of concept on an image file. Generalization to diverse data and larger physical archives remains unestablished.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** DNA & genomics, Bioinformatics & sequence analysis

### 2. [Endogenous negative controls resolve missing-control bias in human atlases](https://arxiv.org/abs/2612.40173)
- **Abstract:** Evidence-Constrained Neural Reference Learning (ENRL) uses co-sampled non-target cell types as internal negative controls to estimate disease-associated expression changes in human single-cell atlases.
- **Authors:** Kai Guo
- **arXiv:** `2612.40173v1` (published 2026-12-24T02:02:41Z; categories: `q-bio.QM`)
- **Evidence for ranking:** Collector score 0.00 with no score components; Semantic Scholar reported 0 citations and 0 influential citations. No HF/HN attention was recorded. Included for direct relevance to human atlas inference; zero is not evidence of unimportance.
- **Claimed contribution:** The author reports that, across six organs and more than 2,000 donors, external-reference analyses produced biological-null false discoveries and disease-direction reversals. Across five organs, ENRL reportedly reduced null false positives 3.8–4.4-fold; a brain-donor analysis included 1,228 donors and proteomic confirmation.
- **Caveat:** These are analyses of existing datasets, not prospective clinical validation. The abstract does not establish how well the approach transfers to cohorts with different tissues, assays, or disease composition.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Omics & single-cell methods, Quantitative methods, Biomedical & translational medicine

### 3. [Towards Image-Oriented Supervision via Gene Expression Deconvolution](https://arxiv.org/abs/2612.40632)
- **Abstract:** The method uses spatial-transcriptomics and single-cell RNA-sequencing deconvolution as weak supervision to estimate morphology-oriented cell-type proportions from H&E image patches.
- **Authors:** Emanuele Carelli, Kazuya Nishimura, Hajime Nagahara
- **arXiv:** `2612.40632v1` (published 2026-12-24T09:07:21Z; categories: `cs.CV`, `q-bio.GN`, `q-bio.TO`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists (q-bio.GN and q-bio.TO); Semantic Scholar reported 0 citations and 0 influential citations. No HF/HN attention was recorded. Cross-list breadth supports relevance, not popularity.
- **Claimed contribution:** The authors report that a gene-to-image category mapping and robust training scheme outperformed adapted baselines on three public datasets. The full text describes cSCC data from 4 patients, HER2ST from 6 patients, and STNet from 23 patients; breast-cancer single-cell references were not patient-matched.
- **Caveat:** Training targets and evaluation rely on deconvolution-derived proportions rather than independent expert cell-level labels. The authors identify expert-annotated validation as future work; the results do not establish clinical pathology performance. The preprint comments that it is under review at IEEE ISBI 2027.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Omics & single-cell methods, Bioinformatics & sequence analysis, Biomedical & translational medicine

### 4. [Metalign-on-Steroids: Scalable Database Construction and High-Throughput Taxonomic Profiling](https://arxiv.org/abs/2612.41242)
- **Abstract:** The authors parallelize database construction and taxonomic profiling in Metalign while preserving its alignment consumer and reducing single-core bottlenecks.
- **Authors:** Ritesh Yadav, Nayeem Uddin Mohammed, David Koslicki, Serghei Mangul, Alex Zelikovsky, Mohammed Alser
- **arXiv:** `2612.41242v1` (published 2026-12-24T16:46:26Z; categories: `cs.GT`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.25 from one q-bio.GN cross-list; Semantic Scholar reported 0 citations and 0 influential citations. No HF/HN attention was recorded.
- **Claimed contribution:** On a 64-core, 256-GB node, the authors report building a 199,807-genome database in 6 h 48 min rather than 12 h 9 min, and profiling a high-complexity CAMI sample in 34.4 rather than 68.1 min. On that sample, OPAL reported the same true positives and fewer false positives (797 vs. 833) than the baseline.
- **Caveat:** The performance comparison is tied to one hardware configuration and benchmark sample; broader hardware, samples, and reference compositions are needed to assess generality.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Bioinformatics & sequence analysis, DNA & genomics

### 5. [What Single-Deletion Metabolomics Can and Cannot Validate in a Growth-Coupling Gene-Deletion Database](https://arxiv.org/abs/2612.40985)
- **Abstract:** Using single-gene-deletion metabolomics, the authors test which limited properties of predicted multi-gene growth-coupling strategies can be evaluated without measuring the multi-deletion strains.
- **Authors:** Y-h. Taguchi, Takeyuki Tamura
- **arXiv:** `2612.40985v1` (published 2026-12-24T13:45:32Z; categories: `stat.AP`, `q-bio.GN`)
- **Evidence for ranking:** Collector score 0.25 from one q-bio.GN cross-list; Semantic Scholar reported 0 citations and 0 influential citations. No HF/HN attention was recorded.
- **Claimed contribution:** The authors analyze metabolomics from 3,784 strains and 945 predicted deletion gene sets. No target among 166 passes correction for the stronger additive-prediction test, while a weaker coherence criterion reaches a median 0.965 percentile against size-matched random sets.
- **Caveat:** No multi-gene-deletion strain measurements are available at this scale, so the analysis does not validate actual target-metabolite production. The paper is submitted to IEEE Transactions on Computational Biology and Bioinformatics, not reported as accepted.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** DNA & genomics, Quantitative methods

### 6. [Dynamic catalysis is the opposite of kinetic proofreading](https://arxiv.org/abs/2612.39970)
- **Abstract:** A stochastic model proposes that random catalyst conformational transitions can increase microscopic-catalyst turnover without external oscillatory drive, at the cost of energy dissipation and without exceeding equilibrium selectivity limits.
- **Authors:** James B Wang, Akshit Goyal, Avi I. Flamholz
- **arXiv:** `2612.39970v1` (published 2026-12-23T21:05:15Z; categories: `q-bio.MN`, `cond-mat.dis-nn`, `cond-mat.stat-mech`, `physics.chem-ph`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists; Semantic Scholar reported 0 citations and 0 influential citations. No HF/HN attention was recorded. This is the highest collector score in this set, but it is entirely cross-list breadth, not measured attention.
- **Claimed contribution:** The authors model a speed–energy trade-off for dynamic catalysis and contrast the predicted speed gain without selectivity gain with kinetic proofreading. The proposed connection to biochemical energy use is theoretical, not a new experimental assay.
- **Caveat:** The stochastic-model predictions require biochemical or single-molecule experiments before they can be treated as observed catalyst behavior.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Biochemistry & proteins, Quantitative methods

### 7. [Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers](https://arxiv.org/abs/2612.41316)
- **Abstract:** The authors combine deterministic disproportionality screening, multidimensional evidence profiling, and two LLM agents to investigate drug–event signals in FDA adverse-event reports.
- **Authors:** Hossein Sholehrasa, Xuan Xu, Shahzad Raza, Doina Caragea, Muhammad Talha Shaukat, Faiz Anwer, Majid Jaberi-Douraki
- **arXiv:** `2612.41316v1` (published 2026-12-24T17:42:26Z; categories: `q-bio.QM`, `cs.AI`)
- **Evidence for ranking:** Collector score 0.25 from one cross-list; Semantic Scholar reported 0 citations and 0 influential citations. No HF/HN attention was recorded. The arXiv comment states acceptance at IEEE BigData 2026; that is publication-status evidence, not popularity.
- **Claimed contribution:** The paper reports processing about 20.7 million FAERS reports and investigating 5,223 candidate signals across myeloma, leukemia, and lymphoma; 5,220 passed automated validation, and external evidence supported 41.3–43.5% of core drug–event associations.
- **Caveat:** FAERS spontaneous-report associations do not establish causation, incidence, or comparative risk. Automated validation is not clinical or epidemiologic confirmation.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Biomedical & translational medicine, Quantitative methods

### 8. [Autocatalytic persistent subspaces as drivers of complexity in chemical flow networks](https://arxiv.org/abs/2612.41023)
- **Abstract:** The authors define a persistent-subspace measure for chemical reaction-network complexity and analyze its relation to autocatalytic cores under flow conditions.
- **Authors:** Deza Amistas, Irma Lozada-Chávez, Richard Golnik, Christoph Flamm, Bashar Ibrahim, Peter Dittrich
- **arXiv:** `2612.41023v1` (published 2026-12-24T14:09:53Z; categories: `q-bio.MN`)
- **Evidence for ranking:** Collector score 0.00 with no score components; Semantic Scholar reported 0 citations and 0 influential citations. No HF/HN attention was recorded. Included for direct molecular-network relevance; a zero score does not imply low importance.
- **Claimed contribution:** The authors report that non-trivial persistent subspaces are stoichiometrically autocatalytic and analyze known and abstract networks, including a model of prebiotic adenine synthesis.
- **Caveat:** These are mathematical analyses of reaction-network models, not experimental demonstrations of prebiotic synthesis or measured biochemical dynamics.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Biochemistry & proteins, Quantitative methods

### 9. [CellScientist: Grounding Autonomous Scientific Discovery in Biological Knowledge and Data](https://arxiv.org/abs/2612.39806)
- **Abstract:** CellScientist is an autonomous analysis agent for single-cell and spatial-omics data that aligns research questions with estimands and study design, injects biological priors, and links manuscript claims to recorded analyses.
- **Authors:** Yuyang Sun, Tianjie Ju, Xiaotian Wang, Hao Fei
- **arXiv:** `2612.39806v1` (published 2026-12-23T19:00:11Z; categories: `q-bio.GN`, `cs.MA`)
- **Evidence for ranking:** Collector score 0.25 from one q-bio.GN cross-list; Semantic Scholar reported 0 citations and 0 influential citations. No HF/HN attention was recorded.
- **Claimed contribution:** One blinded automated reviewer rated 300 generated manuscripts across 20 topics; with the same GPT backbone, CellScientist had a higher composite score than OpenScientist on 19 topics, with a mean difference of 0.81 points on a 1–10 scale.
- **Caveat:** A single automated reviewer and manuscript-level ratings do not establish correctness of generated biological findings or independent experimental replication.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Omics & single-cell methods, Bioinformatics & sequence analysis, Quantitative methods

## Trending Research Themes

- **Computational interpretation of molecular and tissue data:** ENRL addresses cohort shifts in human single-cell atlases; image-oriented supervision maps spatial-transcriptomics-derived cell proportions to histology; Metalign-on-Steroids scales metagenomic profiling. These papers tackle distinct stages and are not independent validations of one method.
- **DNA/data systems with biological substrates:** Beezy combines DNA strand sequencing with a digital retrieval key and reports an in-vitro proof of concept. Its projected petabyte-scale savings remain calculations, not a demonstrated physical archive.
- **Mechanistic models versus experimental evidence:** Dynamic catalysis and autocatalytic persistent subspaces are theoretical network/modeling contributions. The selected set does not report experimental confirmation of those proposed mechanisms.
- **Validation boundaries in biomedical computation:** The metabolomics paper distinguishes a weak coherence observation from validation of metabolite production; the pathology paper still needs expert cell-level ground truth; FAERS associations remain signal-detection results rather than causal clinical evidence.

## Open Problems and Research Directions

1. **Validate atlas correction against matched controls.** ENRL’s retrospective results could be tested on a prespecified, multi-site cohort with paired local controls and independent spatial or protein measurements. Compare calibrated error rates against external-reference and matched-control baselines, stratified by assay and tissue.
2. **Test image-derived cell proportions against direct labels.** For the H&E supervision method, evaluate on a held-out patient-level cohort with blinded expert annotations and report class-wise calibration alongside errors against deconvolution-derived labels.
3. **Stress-test physical DNA storage.** Replicate Beezy across data types, synthesis/sequencing batches, strand lengths, and independently prepared libraries; report recovery and error rates separately from the petabyte-scale overhead calculations.
4. **Move model predictions toward experimental tests.** For dynamic catalysis, measure turnover and energy dissipation under controlled conformational switching, with a matched equilibrium condition. For chemical-flow networks, compare predicted autocatalytic structures with biochemical assays only where specific, experimentally testable reaction systems can be defined. These are proposed tests, not established mechanisms.
5. **Broaden validation of computational performance and safety signals.** Evaluate Metalign across diverse samples and hardware; compare FAERS agent-generated assessments with blinded expert adjudication and independent epidemiologic evidence. Neither would make spontaneous reports causal evidence on their own.

## Takeaway

The batch offers useful methods, but no candidate had a positive external-attention score. DNA-storage lab results, retrospective atlas analyses, and benchmark improvements are distinct kinds of evidence; the strongest next step across the set is independent validation against measurements not used to train or score the methods.

## Method and sources

Window: daily arXiv announcement batch 2026-12-25, covering submissions from 2026-12-23T19:00:00Z through 2026-12-24T19:00:00Z (UTC); announced 2026-12-25T01:00:00Z. Snapshot: 2026-12-27T03:11:28Z. This is the prior available batch for Sunday 2026-12-27; recent q-bio.GN and q-bio.BM listings show Friday 2026-12-25 as the newest displayed submission group. The supplied signal pool contains 14 candidates from the configured categories: `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`. Selected entries were deduplicated by arXiv ID and verified on their linked primary abstract pages; all nine are v1 new submissions, not revisions.

Ranking evidence comes first from `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-25.signals.json`. The collector reports `with_attention: 0`. Source statuses were all `ok`: arXiv 14, Hugging Face 140, Hacker News 25, arXiv lookup 161, Semantic Scholar 14. For selected candidates, Semantic Scholar citation and influential-citation totals are both 0; no HF or HN attention was recorded. Reported non-zero candidate scores are entirely cross-list components (0.25 per cross-list in this pool): Beezy 0.25 (1); ENRL 0; image-oriented supervision 0.50 (2); Metalign 0.25 (1); metabolomics 0.25 (1); dynamic catalysis 0.75 (3); FAERS 0.25 (1); autocatalytic networks 0; CellScientist 0.25 (1). A zero means no external attention was found, not that a paper is unimportant. Since the pool contains no measured attention leader, the list is ranked by biological relevance and the type of evidence reported, not implied popularity. No independent technical discussion was found in targeted web search.

All nine linked arXiv abstract pages were checked for version, submission timestamp, authors, categories, and abstract. Full HTML text was available and read for Beezy and the image-supervision paper; arXiv HTML was unavailable for ENRL, so its claims are limited to the verified abstract. The arXiv comment reports that the FAERS paper was accepted at IEEE BigData 2026 and that the image-supervision preprint was under review at IEEE ISBI 2027. No Semantic Scholar citation gains are inferred from the zero current totals.

Coverage is incomplete: arXiv is not a representative index of clinical or experimental biomedical preprints. This report does not cover bioRxiv, medRxiv, or the medical literature as a whole. No signal source was marked unavailable in the supplied collection.