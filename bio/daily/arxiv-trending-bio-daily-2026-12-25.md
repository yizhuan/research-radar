# arXiv Trending Biology and Biomedicine — Daily, 2026-12-25

## Headline

Biology and biomedicine, latest arXiv announcement batch 2026-12-25: seven notable recent papers, led by methods for single-cell atlas correction, transcriptomics-guided pathology, metagenomic profiling, and biochemical inference. At the 2026-12-28 03:13 UTC snapshot, arXiv's deferred holiday batch had not yet been announced, so this uses the latest prior batch. The spoken agenda is what these methods claim, what they were tested on, and what validation is still missing. arXiv has no official trending chart; this is an inferred relevance ranking from incomplete biomedical coverage, not a popularity ranking or a survey of bioRxiv, medRxiv, or biomedical research as a whole.

## Notable recent papers (ranked by relevance)

### 1. [Endogenous negative controls resolve missing-control bias in human atlases](https://arxiv.org/abs/2612.40173)
- **Abstract:** Evidence-Constrained Neural Reference Learning (ENRL) uses co-sampled non-target cell types as internal negative controls to estimate cohort shifts in human single-cell atlases when matched healthy controls are missing.
- **Authors:** Kai Guo
- **arXiv:** `2612.40173v1` (published 2026-12-24T02:02:41Z; categories: `q-bio.QM`)
- **Evidence for ranking:** The requested 28 Dec signal file has no row for this or any paper. In the matching 25 Dec signal file this paper's score is 0.00 with no score components; Semantic Scholar reports 0 citations and 0 influential citations, with no HF/HN signal. Included for direct relevance and the reported multi-organ, >2,000-donor analysis; a zero score is not evidence of low importance.
- **Claimed contribution:** The author reports external-reference false discoveries across six organs and >2,000 donors; ENRL reduced biological-null false positives 3.8–4.4-fold across five organs. A brain analysis covered 1,228 donors and included proteomic confirmation.
- **Caveat:** This is analysis of existing cohorts, not prospective clinical validation. The paper says reliable use requires at least three bystander cell types, overlapping expression support, non-aneuploid targets, and consistent capture protocols; specialized models perform better for some full-embedding integration tasks.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Omics & single-cell methods, Bioinformatics & sequence analysis

### 2. [Towards Image-Oriented Supervision via Gene Expression Deconvolution](https://arxiv.org/abs/2612.40632)
- **Abstract:** The authors use spatial-transcriptomics and single-cell RNA-sequencing deconvolution as weak supervision to predict morphology-oriented cell proportions directly from H&E image patches.
- **Authors:** Emanuele Carelli, Kazuya Nishimura, Hajime Nagahara
- **arXiv:** `2612.40632v1` (published 2026-12-24T09:07:21Z; categories: `cs.CV`, `q-bio.GN`, `q-bio.TO`)
- **Evidence for ranking:** Matching 25 Dec signal score 0.50, entirely from two cross-lists; Semantic Scholar reports 0 citations and 0 influential citations, and there are no HF/HN signals. Cross-list breadth supports topical relevance, not readership.
- **Claimed contribution:** A gene-to-image category mapping and robust training scheme reportedly outperform adapted baselines on three public datasets. The full text describes cutaneous squamous cell carcinoma data from 4 patients, HER2ST from 6, and STNet from 23.
- **Caveat:** Targets and evaluations are derived from deconvolution rather than independent expert cell-level labels; the breast-cancer single-cell references were not patient-matched. The authors identify expert-annotated validation as future work. This does not establish clinical pathology performance.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** RNA & transcriptomics, Omics & single-cell methods, Biomedical & translational medicine

### 3. [Metalign-on-Steroids: Scalable Database Construction and High-Throughput Taxonomic Profiling](https://arxiv.org/abs/2612.41242)
- **Abstract:** Metalign-on-Steroids parallelizes database construction and taxonomic profiling in the Metalign metagenomics pipeline while retaining its alignment consumer.
- **Authors:** Ritesh Yadav, Nayeem Uddin Mohammed, David Koslicki, Serghei Mangul, Alex Zelikovsky, Mohammed Alser
- **arXiv:** `2612.41242v1` (published 2026-12-24T16:46:26Z; categories: `cs.GT`, `q-bio.GN`)
- **Evidence for ranking:** Matching 25 Dec signal score 0.25 from one q-bio.GN cross-list; Semantic Scholar reports 0 citations and 0 influential citations, with no HF/HN signal. Ranked for direct genomics relevance and an evaluated performance comparison.
- **Claimed contribution:** On a 64-core, 256-GB node, the authors report building a 199,807-genome database in 6 h 48 min rather than 12 h 9 min, and profiling a high-complexity CAMI sample in 34.4 rather than 68.1 min. On that sample, OPAL reported the same true positives and fewer false positives (797 vs. 833) than the baseline.
- **Caveat:** The headline performance result uses one hardware configuration and one high-complexity sample; broader samples, reference collections, and machines are needed to assess generality.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Bioinformatics & sequence analysis, DNA & genomics

### 4. [Dynamic catalysis is the opposite of kinetic proofreading](https://arxiv.org/abs/2612.39970)
- **Abstract:** A stochastic model proposes that random catalyst conformational transitions can raise turnover without external oscillatory drive, trading increased speed for energy dissipation without exceeding equilibrium selectivity limits.
- **Authors:** James B Wang, Akshit Goyal, Avi I. Flamholz
- **arXiv:** `2612.39970v1` (published 2026-12-23T21:05:15Z; categories: `q-bio.MN`, `cond-mat.dis-nn`, `cond-mat.stat-mech`, `physics.chem-ph`)
- **Evidence for ranking:** Matching 25 Dec signal score 0.75 from three cross-lists—the highest in this selected set, but entirely category-breadth signal. Semantic Scholar reports 0 citations and 0 influential citations; no HF/HN signal. It is included for direct biochemical relevance, not as a measured popularity leader.
- **Claimed contribution:** The authors model microscopic dynamic catalysis as a speed–energy trade-off and argue that energy dissipation can raise turnover without the selectivity gains associated with kinetic proofreading.
- **Caveat:** This is a theoretical stochastic model, not an experimental demonstration of catalyst behavior. Biochemical or single-molecule tests are needed to establish whether the proposed coupling occurs in a specific system.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Biochemistry & proteins, Quantitative methods

### 5. [What Single-Deletion Metabolomics Can and Cannot Validate in a Growth-Coupling Gene-Deletion Database](https://arxiv.org/abs/2612.40985)
- **Abstract:** The authors test which properties of predicted multi-gene growth-coupling strategies can—and cannot—be assessed from single-gene-deletion metabolomics when the combined deletion strains have not been measured.
- **Authors:** Y-h. Taguchi, Takeyuki Tamura
- **arXiv:** `2612.40985v1` (published 2026-12-24T13:45:32Z; categories: `stat.AP`, `q-bio.GN`)
- **Evidence for ranking:** Matching 25 Dec signal score 0.25 from one q-bio.GN cross-list; Semantic Scholar reports 0 citations and 0 influential citations, with no HF/HN signal. The paper is notable for making the validation boundary explicit.
- **Claimed contribution:** Using metabolomics from 3,784 strains, the authors analyze 945 predicted deletion gene sets. No target among 166 passed correction for the stronger additive-prediction test, while a weaker coherence criterion reached a median 0.965 percentile against size-matched random sets.
- **Caveat:** Single-deletion measurements do not validate metabolite production by the predicted multi-deletion strains. The paper is submitted to IEEE Transactions on Computational Biology and Bioinformatics; it is not reported as accepted.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Biochemistry & proteins, Quantitative methods

### 6. [Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers](https://arxiv.org/abs/2612.41316)
- **Abstract:** The authors combine deterministic disproportionality screening, multidimensional evidence profiling, and two language-model agents to investigate drug–event signals in FDA adverse-event reports.
- **Authors:** Hossein Sholehrasa, Xuan Xu, Shahzad Raza, Doina Caragea, Muhammad Talha Shaukat, Faiz Anwer, Majid Jaberi-Douraki
- **arXiv:** `2612.41316v1` (published 2026-12-24T17:42:26Z; categories: `q-bio.QM`, `cs.AI`)
- **Evidence for ranking:** Matching 25 Dec signal score 0.25 from one cross-list; Semantic Scholar reports 0 citations and 0 influential citations, with no HF/HN signal. The arXiv comment says accepted at IEEE BigData 2026; that is publication-status evidence, not attention.
- **Claimed contribution:** The authors report processing about 20.7 million FAERS reports and investigating 5,223 candidate signals across myeloma, leukemia, and lymphoma; 5,220 passed automated validation, and external evidence supported 41.3–43.5% of core drug–event associations.
- **Caveat:** Spontaneous-report associations do not establish causation, incidence, or comparative risk. Passing automated validation is not clinical or epidemiologic confirmation.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** Biomedical & translational medicine, Quantitative methods

### 7. [Beezy: A Hybrid DNA Storage Architecture for Strand Order Recovery](https://arxiv.org/abs/2612.40309)
- **Abstract:** Beezy combines payload-sequence features and short headers with a digital position map to recover the order of DNA-storage strands without headers that grow with archive scale.
- **Authors:** Guanjin Qu, Tao Han, Huaming Wu
- **arXiv:** `2612.40309v1` (published 2026-12-24T04:46:54Z; categories: `cs.IR`, `q-bio.GN`)
- **Evidence for ranking:** Matching 25 Dec signal score 0.25 from one q-bio.GN cross-list; Semantic Scholar reports 0 citations and 0 influential citations, with no HF/HN signal. Selected for direct DNA-strand relevance, not as a popularity leader.
- **Claimed contribution:** The authors report simulated strand-order recovery after strand loss and sequencing errors, plus in-vitro recovery of an image file at 7× sequencing depth. They calculate 45.45% fewer nucleotides than explicit indexing for a 1-PB design with a 48-nt strand budget, excluding primers and error-correction redundancy.
- **Caveat:** The petabyte-scale comparison is a calculation; the in-vitro demonstration is a proof of concept on an image file. Generalization to diverse payloads and larger physical archives remains unestablished.
- **Announcement type:** new submission, 2026-12-25
- **Themes:** DNA & genomics, Bioinformatics & sequence analysis

## Trending Research Themes

- **Reference-aware inference in single-cell and tissue data:** ENRL treats co-sampled bystanders as internal controls, while the image-supervision paper maps transcriptomic labels to visually coherent categories. Both address mismatches between available molecular references and the biological or morphological question; neither establishes a general solution for all tissues or protocols.
- **Scaling and connecting molecular data workflows:** Metalign-on-Steroids targets throughput in metagenomics, and Beezy links DNA sequence payloads to a digital ordering map. These are distinct engineering problems, not evidence of one shared field-wide shift.
- **Validation boundaries are central:** The metabolomics paper shows why single-deletion data cannot prove multi-deletion production; the catalysis paper is theoretical; and FAERS signals are not causal clinical evidence. ENRL and image-oriented supervision also rely on retrospective or deconvolution-derived benchmarks that need independent validation.

## Open Problems and Research Directions

- **Test ENRL's operating assumptions prospectively:** Evaluate it on a prespecified multi-site cohort with matched controls, at least three bystander cell types, and protocol-matched capture; measure error against independent spatial or protein assays, including diseases likely to affect bystander populations.
- **Validate image-derived cell proportions against direct labels:** Test on held-out patients with blinded expert annotations, patient-matched molecular references where possible, and class-wise calibration reported separately from agreement with deconvolution targets.
- **Broaden metagenomic performance testing:** Compare Metalign-on-Steroids across independent CAMI-like samples, reference-set compositions, and CPU/memory/filesystem configurations; report accuracy as well as runtime.
- **Move biochemical claims to direct experiments:** Measure turnover and ATP/energy dissipation under controlled conformational switching for a defined catalyst. For growth-coupling predictions, assay the actual multi-gene-deletion strains and target metabolites rather than inferring them from single deletions.
- **Separate safety-signal triage from causal assessment:** Compare FAERS agent-generated classifications with blinded expert adjudication and independent epidemiologic or trial evidence. For Beezy, replicate recovery across payload types, synthesis/sequencing batches, and independently prepared libraries, reporting physical results separately from scale calculations.

## Takeaway

The batch is strongest in computational methods that expose or reduce uncertainty in biological data, with a smaller theoretical catalysis contribution and a DNA-storage proof of concept. The deterministic signals show no measured external attention: the nonzero scores are entirely cross-list breadth. Treat these as notable, relevance-ranked papers; the next decisive evidence would be independent validation against measurements not used to build or score the methods.

## Method and sources

**Window and snapshot:** Daily announcement batch 2026-12-25, covering first submissions or revisions from 2026-12-23T19:00:00Z through 2026-12-24T19:00:00Z; announced at 2026-12-25T01:00:00Z. Snapshot: 2026-12-28T03:13:23Z. There was no completed batch for the current calendar day at snapshot time. The arXiv holiday notice says submissions accepted from 2026-12-24 14:00 ET through 2026-12-28 14:00 ET would be announced at 20:00 ET on Dec 28 (2026-12-29T01:00:00Z), after this snapshot. The latest category listings showed the Dec 25 group.

**Candidate corpus:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`. The broad arXiv API query was sorted by submitted date, fetched 200 results, and extended back to Dec 11—past the selected window. It returned 15 category matches in the actual window, including one q-bio.QM-cross-listed retrosynthesis revision that was not retained because its primary contribution was general retrosynthesis/AI rather than clearly biological or biomedical. The matching Dec 25 signals pool had 14 candidates; seven relevant papers are summarized here.

**Signals and ranking:** The specifically supplied `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-28.signals.json` has `pool_size: 0`, `with_attention: 0`, and `candidates: []`; it describes 2026-12-24T19:00Z–2026-12-25T19:00Z and labels the announcement 2026-12-28T01:00Z, which does not match the official holiday schedule or the latest listing batch. Its sources are all marked `ok` (arXiv 0, Hugging Face 84, Hacker News 18, arXiv lookup 99, Semantic Scholar 0); no source was marked unavailable, but it provides no per-paper scores. For paper-level signals on the actual latest batch, I used the matching `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-25.signals.json`: `pool_size: 14`, `with_attention: 0`; source statuses were all `ok` (arXiv 14, Hugging Face 140, Hacker News 25, arXiv lookup 161, Semantic Scholar 14). Every selected candidate had 0 Semantic Scholar citations and 0 influential citations, and none had recorded HF votes or HN points/comments. Scores used above are exactly those in that file: ENRL 0.00 (no components), image-oriented supervision 0.50 (two cross-lists), Metalign 0.25 (one), dynamic catalysis 0.75 (three), metabolomics 0.25 (one), FAERS 0.25 (one), and Beezy 0.25 (one). Nonzero scores here are cross-list breadth only, not measured attention; zero does not imply unimportance. The list is therefore titled Notable recent papers and ranked by biological relevance and evidence reported, not popularity. Citation totals are current totals, not period gains.

**Verification and sources:** Each selected entry was checked against its arXiv abstract page. Introduction, results, and limitations were read from extracted PDFs for the top three. Official sources: [arXiv holiday announcement schedule](https://blog.arxiv.org/2026/11/25/holiday-announcement-schedule/), [arXiv availability and normal schedule](https://info.arxiv.org/help/availability.html), [q-bio.GN recent listings](https://arxiv.org/list/q-bio.GN/recent?show=50), [q-bio.QM recent listings](https://arxiv.org/list/q-bio.QM/recent?show=50), and the [configured-category arXiv API query](https://export.arxiv.org/api/query?search_query=cat:q-bio.BM+OR+cat:q-bio.GN+OR+cat:q-bio.MN+OR+cat:q-bio.SC+OR+cat:q-bio.CB+OR+cat:q-bio.TO+OR+cat:q-bio.QM+OR+cat:cs.BI+OR+cat:physics.med-ph&sortBy=submittedDate&sortOrder=descending&start=0&max_results=200). The arXiv corpus does not represent all clinical or experimental preprints; this report does not cover bioRxiv, medRxiv, or the broader medical literature.
