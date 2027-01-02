# Notable recent biology and biomedical arXiv papers — 1 January 2027

Eight papers from the 1 January announcement batch cover protein–ligand docking, RNA structure prediction, structural-variant genomics, plant hormone transport, single-cell inference, and transcriptomic aging. The strongest repeated pattern is computational modeling grounded in molecular or genomic structure, with evidence ranging from retrospective benchmarks to mathematical models. This is a relevance-ranked “Notable recent papers” list, not an official or measured popularity chart: arXiv has no official trending chart, and its biomedical coverage is incomplete; much experimental and clinical biology appears on bioRxiv or medRxiv.

## Notable recent papers (ranked)

### 1. [Deep generative modeling of protein-ligand induced fit with Riemannian diffusion bridges](https://arxiv.org/abs/2612.49822)
- **Abstract:** Rifit predicts a bound protein–ligand complex from unbound partner structures without a supplied binding site, jointly adjusting ligand pose and receptor conformation.
- **Authors:** Hyeongwoo Kim, Seokhyun Moon, Woo Youn Kim
- **arXiv:** `2612.49822v1` (published 2026-12-31 05:29:29 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Signal score 0.00; 0 cross-lists and 0 Semantic Scholar citations in the supplied snapshot; no candidate-level Hugging Face or Hacker News values. Zero is not proof of unimportance. Ranked for direct protein/biochemistry relevance.
- **Claimed contribution:** The authors report top-ranked poses within 2 Å of experimental structures, with correct ligand identity, for 53.6% of PoseBusters complexes and 50.5% of a single-chain Runs N’ Poses set. On 53 single-chain PoseBusters cases, joint success was 71.7% versus 69.8% for AlphaFold 3.
- **Caveat:** Both benchmark panels informed model development; the authors call for independent complex evaluation. Pose recovery does not establish active-compound enrichment, and the results are retrospective structure benchmarks, not prospective drug-discovery evidence.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 2. [A Structure-Aware Pre-trained Language Model Can Improve RNA Secondary Structure Prediction](https://arxiv.org/abs/2612.50359)
- **Abstract:** SSR-LM is a 650-million-parameter RNA language model trained on 1.1 billion sequences with a structure-aware masking task to improve RNA structure prediction.
- **Authors:** Hao Wu, Hongtai Jing, Tao Shen, Sheng Xu, Yu Cheng, Siqi Sun
- **arXiv:** `2612.50359v1` (published 2026-12-31 12:20:32 UTC; categories: `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Signal score 0.25; 1 cross-list, 0 Semantic Scholar citations in the supplied snapshot, and no candidate-level Hugging Face or Hacker News values. Ranked for direct RNA-method relevance; the score is cross-list breadth only.
- **Claimed contribution:** The authors report F1 0.754 on their PDB-derived secondary-structure benchmark and F1 0.635 on the CASP16 blind test; the full paper says the CASP16 evaluation contained 8 targets and reports cross-family evaluation across 290 Rfam families.
- **Caveat:** These are computational benchmarks, not biochemical validation. The new PDB benchmark’s test split and the eight-target CASP16 set limit how broadly the reported performance can be generalized.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis

### 3. [Supervised Machine Learning Enables Portable, Reference-Free Imputation of Common Structural Variants](https://arxiv.org/abs/2612.49451)
- **Abstract:** SNP2SV uses per-variant LightGBM or chromosome-level CNN models to impute common structural variants from nearby short variants without a reference panel at inference.
- **Authors:** Dat Thanh Nguyen, Alexey A. Shadrin, Ole A. Andreassen, Oleksandr Frei
- **arXiv:** `2612.49451v1` (published 2026-12-30 22:56:44 UTC; categories: `cs.LG`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.25; 1 cross-list and 0 Semantic Scholar citations in the supplied snapshot; no candidate-level Hugging Face or Hacker News values. Ranked for direct genomics-method relevance.
- **Claimed contribution:** In cross-validation on an 888-sample multi-ancestry long-read SV panel, tuned LightGBM mean r² was 0.612/0.617 on chromosomes 1/2 for common SVs, versus 0.577/0.579 for Beagle and 0.537/0.539 for Minimac4. The CNN scored 0.600/0.603.
- **Caveat:** All results come from cross-validation within one panel, not an independent cohort; the authors report weaker performance for rare and low-frequency SVs and ancestry-dependent accuracy.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 4. [Multiscale models for polar auxin transport in plants. Part 2. With-the-flux transport](https://arxiv.org/abs/2612.51191)
- **Abstract:** A discrete-to-continuum model examines how auxin-dependent PIN recruitment in the direction of outgoing auxin flux can produce polarized transport in plant tissues.
- **Authors:** Alexis Farman, Adriana T. Dawes, Benjamin J. Walker
- **arXiv:** `2612.51191v1` (published 2026-12-31 18:58:38 UTC; categories: `q-bio.TO`, `math.DS`)
- **Evidence for ranking:** Signal score 1.636: 1 Semantic Scholar citation (0 influential citations; citation total at collection, not a gain during this window) plus 1 cross-list. No candidate-level Hugging Face or Hacker News values. Ranked for molecular transport relevance.
- **Claimed contribution:** The authors’ model produces a threshold between weak diffusive and self-sustained directed transport; above threshold, predicted behavior includes steady polarity, circulating pulses, or reversals depending on domain boundaries. The analysis distinguishes behavior captured by continuum limits from cell-scale effects.
- **Caveat:** This is mathematical and numerical modeling, not a plant experiment; the proposed transport regimes need comparison with measured PIN localization and auxin dynamics.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Molecular & cell biology; Quantitative methods

### 5. [Multiscale models for polar auxin transport in plants. Part 1. Up-the-gradient transport](https://arxiv.org/abs/2612.50998)
- **Abstract:** A discrete auxin–PIN model studies pattern formation when cells place more PIN toward neighbors with higher auxin concentration.
- **Authors:** Alexis Farman, Adriana T. Dawes, Benjamin J. Walker
- **arXiv:** `2612.50998v1` (published 2026-12-31 17:52:08 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Signal score 1.386: 1 Semantic Scholar citation (0 influential citations; current total, not a window gain), 0 cross-lists, and no candidate-level Hugging Face or Hacker News values. Ranked for relevance to the companion auxin-transport model.
- **Claimed contribution:** The authors combine lattice analysis and discrete-to-continuum reduction, deriving a continuum description near pattern onset and a lattice spike profile and interaction law when patterns become localized.
- **Caveat:** The claims are theoretical results for a minimal model; the abstract does not report experimental validation of the assumed PIN-regulation mechanism.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Molecular & cell biology; Quantitative methods

### 6. [Toward knowledge-informed dynamics inference: Incorporating lineage knowledge into single-cell dynamics modeling via coupled optimal transport](https://arxiv.org/abs/2612.49772)
- **Abstract:** Coupled OT Flow Matching incorporates partial lineage-barcode correspondences into continuous-time inference of cell dynamics from snapshot data.
- **Authors:** Junda Ying, Zhiwei Zeng, Siyi Song, Muxin Hu, Peijie Zhou, Lei Zhang
- **arXiv:** `2612.49772v1` (published 2026-12-31 04:32:54 UTC; categories: `cs.LG`, `math.OC`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.50; 2 cross-lists and 0 Semantic Scholar citations in the supplied snapshot; no candidate-level Hugging Face or Hacker News values. Ranked for lineage-aware single-cell relevance.
- **Claimed contribution:** The authors introduce a shared-deformation approach that uses partial correspondences to guide transport couplings and continuous-time dynamics; their computational experiments report generalization to unseen clonal lineages.
- **Caveat:** The abstract does not specify sample sizes or independent biological confirmation. Inferred trajectories are model outputs, not direct observations of cell fate.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Omics & single-cell methods; Quantitative methods

### 7. [First-passage times for chaperone-assisted protein delivery](https://arxiv.org/abs/2612.49320)
- **Abstract:** A mathematical dimer model analyzes how chaperone size, bond strength, and target affinity affect delivery times for client proteins.
- **Authors:** Radek Erban, Alan E. Lindsay
- **arXiv:** `2612.49320v1` (published 2026-12-30 20:26:58 UTC; categories: `math.AP`, `cond-mat.stat-mech`, `q-bio.SC`)
- **Evidence for ranking:** Signal score 0.50; 2 cross-lists and 0 Semantic Scholar citations in the supplied snapshot; no candidate-level Hugging Face or Hacker News values. Ranked for molecular transport relevance.
- **Claimed contribution:** The authors analyze one- and two-dimensional first-passage models and report numerical confirmation of their analysis. In the model, target-binding chaperones can accelerate delivery under specified conditions.
- **Caveat:** This is mathematical modeling rather than a biochemical or cellular experiment; the simplified dimer and target geometry may not capture cellular transport complexity.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

### 8. [Transposons-endowed chromosome-naive initiation networks delineate transcriptomic identity signatures of development, aging, and aging-associated disorders across 21 human brain regions](https://arxiv.org/abs/2612.50318)
- **Abstract:** The author analyzes human brain-region gene-expression and regulatory datasets for transcriptomic identity patterns across development, aging, and disease-associated signatures.
- **Authors:** Gennadi Glinsky
- **arXiv:** `2612.50318v1` (published 2026-12-31 11:57:44 UTC; categories: `q-bio.BM`, `q-bio.MN`)
- **Evidence for ranking:** Signal score 0.25; 1 cross-list and 0 Semantic Scholar citations in the supplied snapshot; no candidate-level Hugging Face or Hacker News values. Included for transcriptomic relevance, not popularity.
- **Claimed contribution:** The author reports regional expression-pattern overlaps across 21 human brain regions and age-stratified signatures, with perturbation-linked expression patterns showing up to 55% resemblance in the oldest age groups.
- **Caveat:** These are analyses of expression and regulatory datasets; the abstract does not establish causal transposon activity, disease mechanisms, or therapeutic effects. Independent replication and functional experiments would be needed.
- **Announcement type:** new submission, 2027-01-01 announcement batch
- **Themes:** RNA & transcriptomics; Molecular & cell biology

## Trending Research Themes

- **Structure-informed prediction:** Rifit uses a generative bridge to model ligand and receptor rearrangement; SSR-LM encodes RNA pairing structure in pre-training. Their benchmarks are distinct and retrospective, so this small batch does not establish a general shift in structural modeling.
- **Multiscale and lineage-aware dynamics:** The two auxin papers compare discrete and continuum descriptions of PIN-mediated transport, while the coupled-OT paper incorporates lineage correspondences into single-cell trajectories. These are computational models; only the auxin pair specifies predicted molecular transport regimes, and neither provides experimental confirmation in this report.
- **Genomic and transcriptomic inference:** SNP2SV tests learned imputation for common structural variants, and the brain-region paper analyzes expression signatures across age and anatomy. The former has cross-validation within one panel; the latter reports observational/computational associations. Neither alone establishes broad portability or causality.
- **Molecular transport as a quantitative problem:** The chaperone paper and auxin pair model transport under different assumptions. This is a recurring topic in this selected batch, not evidence of a field-wide trend.

## Open Problems and Research Directions

- **Independent structure evaluation:** Rifit’s authors note that both benchmark panels informed development. Test on prospectively held-out complexes, and measure both structural recovery and enrichment for experimentally active ligands; report pocket conformation separately from ligand pose.
- **RNA structure generalization:** SSR-LM’s CASP16 test had eight targets. Evaluate on larger, temporally held-out structural sets and additional RNA families, with explicit sequence/structure leakage controls and results stratified by RNA class.
- **Portability of SV imputation:** SNP2SV’s authors identify the lack of an independent cohort and ancestry-dependent accuracy. Validate on separately collected cohorts, different array marker sets, and rare/common frequency strata; report calibration and per-ancestry performance.
- **Testing predicted transport dynamics:** The auxin and chaperone studies are models, not experiments. Compare their parameter-dependent predictions with PIN localization and auxin imaging in plant tissues, and with controlled in-vitro transport assays for chaperone size, bond strength, and target affinity.
- **Causality in aging-associated signatures:** The transcriptomic paper reports associations across brain regions and age groups. Replicate the signatures in independent datasets, control for cell composition and technical covariates, then use perturbation experiments before interpreting transposon-linked patterns mechanistically.
- **Lineage-informed cell dynamics:** COT-FM reports computational generalization to unseen clonal lineages. Test on independent lineage-tracing datasets and perturbations, comparing inferred trajectories with experimentally observed descendants and uncertainty estimates.

## Takeaway

This announcement batch is notable for methods that add structural or lineage information to computational biology, alongside explicit quantitative models of molecular transport. The strongest empirical results are still benchmark- or panel-bound; the auxin and chaperone papers are theoretical, and the brain-region work is associative. Available attention signals are too sparse to identify a readership-driven “hottest” paper ranking.

## Method and sources

- **Window:** daily; exact arXiv announcement window 2026-12-30 19:00:00 UTC through 2026-12-31 19:00:00 UTC. The latest batch available at the snapshot was announced 2027-01-01 01:00:00 UTC; this report uses that prior batch because there was no 2 January batch at snapshot time. Snapshot: 2027-01-02 03:09:07 UTC.
- **Candidate pool and coverage:** Started from `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2027-01-01.signals.json`, which lists 21 candidates across `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`, plus directly relevant cross-listed papers. A broad arXiv API query returned 200 newest records and all 21 papers in the announcement window; all eight selected entries were checked against their primary arXiv abstract pages and the metadata API. The highest-scoring pool candidate was excluded because its q-bio.NC work concerns neural information-theory models rather than the requested molecular or biomedical focus.
- **Ranking:** The signal collector reported status `ok` for arXiv (21), Hugging Face, Hacker News, arXiv lookup, and Semantic Scholar. Only three pool entries had nonzero scores; for the selected papers, scores ranged from 0.00 to 1.636. Candidate-level Hugging Face upvotes and Hacker News points/comments were absent. Semantic Scholar recorded one citation each for the two auxin papers and zero for the other selected entries; influential citations were zero. Citation counts are current totals at signal collection, not gains during this window. Since audience-attention evidence is sparse, this is titled “Notable recent papers” and ranked by relevance, not as measured popularity. Zero scores do not mean unimportant.
- **Verification and evidence:** arXiv abstract pages and the arXiv API confirmed titles, authors, v1 status, timestamps, categories, and abstracts. The introduction, results, and discussion/limitations were inspected in HTML for the first three ranked papers. Author claims are attributed; computational prediction, cross-validation, observational data analysis, and mathematical modeling are distinguished. No journal reference or DOI was listed in the arXiv API metadata for these eight records. This is not a systematic review or clinical guidance.
- **Coverage caveat:** The 21-paper arXiv pool is not a representative biomedical index. Many experimental and clinical preprints appear on bioRxiv or medRxiv, which are not covered here.
