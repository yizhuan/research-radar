# Notable recent biology and biomedical arXiv papers — week ending 2 January 2027

Eleven notable papers in the 27 December–2 January window cluster around biological-model evaluation: genome/omics benchmarks, molecular structure prediction, and knowledge-aware inference. Three materially updated preprints broaden the picture. Spoken agenda: where do learned biological priors help, where do they miss measured sequence or cell state, and what validation would close the gap? This is a relevance-ranked snapshot, not a popularity chart: arXiv has no official trending chart, external attention signals were sparse, and arXiv is incomplete biomedical coverage (much experimental and clinical biology appears on bioRxiv or medRxiv).

## Notable recent papers (ranked)

### 1. [How the storage format of methylation knowledge affects the accuracy and efficiency of AI agents](https://arxiv.org/abs/2612.46034)
- **Abstract:** MethylGraph stores DNA-methylation knowledge as a multilayer graph and is compared with SQL, JSON, Markdown, and vector search on 701 benchmark questions.
- **Authors:** Daanish Aleem Qureshi, Syed Asad Rizvi, Jenel Armstrong, Aakash Patel, Shiyang Zhang, Sizhuang He, Peiwen Li, Albert Higgins-Chen, David van Dijk
- **arXiv:** `2612.46034v1` (published 2026-12-29 06:33:06 UTC; categories: `cs.CL`, `cs.AI`, `cs.DB`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.75, entirely from 3 cross-lists (0.75); Semantic Scholar citations/influential citations 0/0 and no candidate-level HN attention value. The supplied Hugging Face source failed; no HF value is inferred. The supplied daily rollup featured it once (30 Dec, rank 1). The score reflects cross-list breadth, not readership.
- **Claimed contribution:** The authors report 97.7% versus SQL’s 98.3% accuracy on ordinary questions with 32% fewer tokens, and 100% versus 47.7% accuracy on a 44-question long-path subset with 83% fewer tokens. These are agent/database benchmark results, not evidence that the underlying methylation associations are experimentally validated.
- **Caveat:** The authors note the study covers one knowledge domain, uses templated questions and one main LLM, and that errors in source facts or LLM-extracted literature may carry into ground truth.
- **Announcement type:** new submission, 30 December 2026 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 2. [CellExam: Evaluating Large Language Models Across Five Single-Cell Tasks](https://arxiv.org/abs/2612.49864)
- **Abstract:** CellExam tests ten LLMs, two single-cell foundation models, and two linear models on five tasks using 6,803 questions from 18 public human and mouse datasets.
- **Authors:** Zehong Wang, Xiaoguang Guo, Ziming Li, Ziyu Zeng, Weixiang Sun, Fang Wu, Zheyuan Zhang, Kyrie Zhao, Chuxu Zhang, Yanfang Ye
- **arXiv:** `2612.49864v1` (published 2026-12-31 06:08:25 UTC; categories: `cs.AI`, `cs.LG`, `q-bio.GN`)
- **Evidence for ranking:** Signal score 0.50, from 2 cross-lists only; Semantic Scholar citations/influential citations 0/0 and no candidate-level HN attention value. Hugging Face was unavailable for the pool. The supplied rollup featured it once (1 Jan, rank 3); this is continuity, not this report’s popularity ranking.
- **Claimed contribution:** The authors report that a linear model exceeded every tested LLM in 9 of 13 subtasks, and that LLMs relied more on gene names than measured expression values. Full-text methods, results, and limitations were checked.
- **Caveat:** The authors flag possible dataset memorization, prompts that retain only 20–30 genes, and limited dataset/task diversity (18 datasets, with some small samples). This computational benchmark is not a biological discovery.
- **Announcement type:** new submission, 1 January 2027 announcement batch
- **Themes:** Omics & single-cell methods; Bioinformatics & sequence analysis

### 3. [Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome](https://arxiv.org/abs/2612.44391)
- **Abstract:** Codar-DNA-Bench evaluates DNA language models on paralog discrimination, copy localization, rearrangements, haplotype recombination, and tandem repeats with 555 controlled human-DNA items.
- **Authors:** Zhuoxiao Yang, Yifan Fu, Yuen Zeng, Wenhao Fang, Peilin Li, Junye Zhang, Zhangchi Feng, Yangyifei Luo, Yuanlong Yan, Richong Zhang, Jianxin Li
- **arXiv:** `2612.44391v1` (published 2026-12-28 07:19:35 UTC; categories: `q-bio.GN`, `cs.AI`)
- **Evidence for ranking:** Signal score 0.25 from 1 cross-list only; Semantic Scholar citations/influential citations 0/0 and no candidate-level HN attention value. Hugging Face was unavailable. The supplied daily rollup did not include this paper.
- **Claimed contribution:** The authors report six DNA language models scoring 9.41–42.42/100 overall versus 82.52 for task-specific algorithms; no DNA model exactly recovered every copy boundary in any of 100 windows, while alignment did so in 81. The authors distinguish sequence recognition from locating variants/copies.
- **Caveat:** Many items are controlled or simulated rather than natural clinical samples; the paper also notes post hoc analyses, only eight windows for one recombination task, and limits to comparisons involving proprietary models. These results do not establish clinical variant-calling performance.
- **Announcement type:** new submission, 29 December 2026 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 4. [Resolving superposition uncovers biological relationships encoded by deep learning models](https://arxiv.org/abs/2606.31394)
- **Abstract:** A representation-level method to resolve superposition improves biological retrieval and prediction across eight deep-learning models and four modalities.
- **Authors:** Jisung Park, Seohyeon Kang, Daeun Yoo, Eunsu Lee, Seoin Cho, Wooyeop Choi, Ian Choi, James R. Evan, Daesoo Kim, Sonia Gandhi, Minee L. Choi
- **arXiv:** `2606.31394v3` (first submitted 2026-06-30 09:22:35 UTC; updated 2026-12-29 05:34:17 UTC; categories: `cs.LG`, `cs.AI`, `cs.CV`, `q-bio.QM`)
- **Evidence for ranking:** This v3 revision is not in the supplied scored candidate pool, so no score is available (not a zero). The arXiv comment describes a substantial expansion with new theoretical and experimental analyses; revision date falls within the window.
- **Claimed contribution:** The authors report improved cell-viability prediction, protein retrieval by function/fold, cell-type retrieval across 14 human atlases, and exon-containing-region identification in seven species. Across 52 of 54 model–dataset comparisons, restoring superposition improved pretraining while reducing downstream gains.
- **Caveat:** These are representation and benchmark analyses, not new wet-lab validation; the paper reports that effects depend on model and dataset and should not be read as a universal correction.
- **Announcement type:** revision (v3), 30 December 2026 announcement batch
- **Themes:** Bioinformatics & sequence analysis; Omics & single-cell methods; Biochemistry & proteins

### 5. [Analysis of Quantized and Efficiently Adapted Protein Language Models](https://arxiv.org/abs/2610.00665)
- **Abstract:** The authors compare 4-bit quantization and low-rank adaptation across seven protein language models, protein-prediction tasks, and unconditional sequence generation.
- **Authors:** Ilan Yaniv Zeisler, Sebastian Clancy, Pouriya Bayat, Saaim Raad, Ivan Kraskov, Matthew Xie, Vivian White, Spencer Perkins, Serena Singh, Sepehr Bayat, Keith Pardee
- **arXiv:** `2610.00665v2` (first submitted 2026-09-30 20:02:41 UTC; updated 2026-12-27 21:07:31 UTC; categories: `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** This v2 major revision is not in the supplied scored candidate pool, so no score is available (not a zero). The arXiv comment explicitly says it adds experiments, analysis, figures, and methodological detail.
- **Claimed contribution:** Across evaluated model-task pairs, the authors report many retained 90–97% of full-finetuning performance, with peak GPU memory savings averaging 64% (median 76%) and approaching 90% for the largest models. Performance, speed, and energy effects varied by configuration.
- **Caveat:** Findings are task- and model-dependent; memory efficiency does not ensure equivalent downstream biological utility, and generation metrics can miss token-distribution shifts.
- **Announcement type:** revision (v2), 29 December 2026 announcement batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis; Quantitative methods

### 6. [M5: A Whole Genome Bacterial Encoder at Single Nucleotide Resolution](https://arxiv.org/abs/2407.03392)
- **Abstract:** M5 uses polynomial linear attention to extend a bacterial-genome encoder to very long nucleotide sequences; its latest version adds a symmetric feature-map construction and a bound on attention approximation error.
- **Authors:** Agust Egilsson, Agust Bjarki Agustsson
- **arXiv:** `2407.03392v3` (first submitted 2024-07-03 15:30:44 UTC; updated 2026-12-31 00:06:14 UTC; categories: `q-bio.QM`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** This updated version is absent from the supplied scored candidate pool, so no score is available (not a zero). The arXiv listing marks the v3 as a replacement in the 1 January batch; v2 had added substantive attention extensions.
- **Claimed contribution:** The authors report M5-small training to 196K nucleotides and testing to 2M on one A100. The revised method reduces polynomial feature counts without changing the attention output and gives degree-5/7 approximations with stated relative error below 1% on specified intervals.
- **Caveat:** The reported training/evaluation scale centers on M5-small and one GPU; the approximation guarantee is conditional on bounded query/key norms and does not by itself demonstrate biological downstream performance.
- **Announcement type:** revision (v3), 1 January 2027 announcement batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis; Quantitative methods

### 7. [A Structure-Aware Pre-trained Language Model Can Improve RNA Secondary Structure Prediction](https://arxiv.org/abs/2612.50359)
- **Abstract:** SSR-LM is a 650M-parameter RNA language model trained on 1.1 billion sequences with a structure-aware masking objective and evaluated on secondary-structure benchmarks.
- **Authors:** Hao Wu, Hongtai Jing, Tao Shen, Sheng Xu, Yu Cheng, Siqi Sun
- **arXiv:** `2612.50359v1` (published 2026-12-31 12:20:32 UTC; categories: `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Signal score 0.25 from 1 cross-list only; Semantic Scholar citations/influential citations 0/0 and no candidate-level HN attention value. Hugging Face was unavailable. Ranked for direct RNA-method relevance, not popularity.
- **Claimed contribution:** The authors report F1 0.754 on their PDB-derived benchmark and 0.635 on the CASP16 blind set; the CASP16 set contains eight targets after exclusions.
- **Caveat:** The CASP16 sample is small, several benchmark results rely on curated splits and predicted structures, and sequence/structure prediction is not equivalent to experimental structure determination or functional validation.
- **Announcement type:** new submission, 1 January 2027 announcement batch
- **Themes:** RNA & transcriptomics; Bioinformatics & sequence analysis

### 8. [Deep generative modeling of protein-ligand induced fit with Riemannian diffusion bridges](https://arxiv.org/abs/2612.49822)
- **Abstract:** Rifit predicts protein–ligand bound complexes from unbound partner structures without a supplied binding site, jointly adjusting ligand pose and receptor conformation.
- **Authors:** Hyeongwoo Kim, Seokhyun Moon, Woo Youn Kim
- **arXiv:** `2612.49822v1` (published 2026-12-31 05:29:29 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Signal score 0.00; no cross-lists, Semantic Scholar citations/influential citations 0/0, and no candidate-level HN attention value. Hugging Face was unavailable. Despite the zero score, the supplied daily rollup featured it once (1 Jan, rank 1); zero is not evidence of low importance.
- **Claimed contribution:** The authors report top-ranked poses within 2 Å of experimental poses for 53.6% of PoseBusters complexes and 50.5% of a Runs N’ Poses single-chain subset; on 53 single-chain PoseBusters cases, joint success was 71.7% versus 69.8% for AlphaFold 3. This is retrospective structural benchmarking, not prospective drug-discovery evidence.
- **Caveat:** Pose success on retrospective datasets does not establish prospective binding enrichment, biochemical activity, or performance across unseen target families.
- **Announcement type:** new submission, 1 January 2027 announcement batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 9. [Toward knowledge-informed dynamics inference: Incorporating lineage knowledge into single-cell dynamics modeling via coupled optimal transport](https://arxiv.org/abs/2612.49772)
- **Abstract:** Coupled OT Flow Matching uses partial lineage-barcode correspondences to guide continuous-time inference of cell dynamics from snapshots.
- **Authors:** Junda Ying, Zhiwei Zeng, Siyi Song, Muxin Hu, Peijie Zhou, Lei Zhang
- **arXiv:** `2612.49772v1` (published 2026-12-31 04:32:54 UTC; categories: `cs.LG`, `math.OC`, `q-bio.QM`)
- **Evidence for ranking:** Signal score 0.50 from 2 cross-lists only; Semantic Scholar citations/influential citations 0/0 and no candidate-level HN attention value. Hugging Face was unavailable. The rollup featured it once (1 Jan, rank 4).
- **Claimed contribution:** The authors introduce a shared-deformation formulation for lineage-aware transport and report computational experiments that generalize to unseen clonal lineages.
- **Caveat:** The abstract does not specify the datasets, sample sizes, or experimental confirmation; inferred continuous dynamics are not direct observation of cell fate.
- **Announcement type:** new submission, 1 January 2027 announcement batch
- **Themes:** Omics & single-cell methods; Quantitative methods

### 10. [SALF: A Similarity-Aware Association Learning Framework for Cold-Start Protein--Protein Interaction Prediction](https://arxiv.org/abs/2612.45780)
- **Abstract:** SALF combines multimodal knowledge-graph representations with similarity-guided retrieval to predict protein interactions for proteins with sparse or absent interaction records.
- **Authors:** Wenbo Zhang, Qingxu Xian
- **arXiv:** `2612.45780v1` (published 2026-12-29 02:13:17 UTC; categories: `q-bio.QM`, `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.50 from 2 cross-lists only; Semantic Scholar citations/influential citations 0/0 and no candidate-level HN attention value. Hugging Face was unavailable. The rollup featured it once (30 Dec, rank 3).
- **Claimed contribution:** The authors report higher overall performance than six representative baselines on two human PPI datasets under cold-start tasks.
- **Caveat:** This is computational prediction on two datasets; no new interaction assays are reported in the abstract, and generalization depends on graph coverage and evaluation splits.
- **Announcement type:** new submission, 30 December 2026 announcement batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 11. [First-passage times for chaperone-assisted protein delivery](https://arxiv.org/abs/2612.49320)
- **Abstract:** A mathematical dimer model studies how chaperone size, bond strength, and target affinity alter first-passage delivery times for client proteins.
- **Authors:** Radek Erban, Alan E. Lindsay
- **arXiv:** `2612.49320v1` (published 2026-12-30 20:26:58 UTC; categories: `math.AP`, `cond-mat.stat-mech`, `q-bio.SC`)
- **Evidence for ranking:** Signal score 0.50 from 2 cross-lists only; Semantic Scholar citations/influential citations 0/0 and no candidate-level HN attention value. Hugging Face was unavailable. The rollup featured it once (1 Jan, rank 6).
- **Claimed contribution:** The authors analyze one- and two-dimensional first-passage models and report numerical confirmation; their model predicts faster delivery when the chaperone binds the target under specified conditions.
- **Caveat:** This is mathematical modeling rather than biochemical or cell experimentation; the simplified dimer and target geometry may omit important transport mechanisms.
- **Announcement type:** new submission, 1 January 2027 announcement batch
- **Themes:** Biochemistry & proteins; Molecular & cell biology; Quantitative methods

## Trending Research Themes

- Biological-model evaluation is a strong recurring thread: MethylGraph tests structured retrieval, CellExam tests use of single-cell measurements, Codar-DNA-Bench separates sequence recognition from copy localization, and the superposition revision examines representation trade-offs across biological tasks. These benchmarks expose failure modes aggregate scores can hide.
- Protein-model efficiency and representation quality are under active scrutiny: the QLoRA revision measures memory/performance trade-offs, while the superposition revision shows that gains on pretraining objectives may not transfer to downstream biological inference.
- Sequence- and structure-aware learning spans bacterial genomes, RNA, and protein complexes: M5 expands long-context attention, SSR-LM builds RNA structure into pretraining, and Rifit predicts induced-fit complexes. These computational results do not establish biological function in cells.
- Knowledge and physical constraints are being built into inference: COT-FM uses lineage correspondences for cell dynamics, and SALF uses interaction graphs and similarity for cold-start PPI prediction. These are computational evaluations, not new lineage-tracing or interaction experiments.

## Open Problems and Research Directions

- Test whether the MethylGraph result transfers beyond DNA methylation and templated queries. The authors themselves note the single-domain and template limitations; a follow-up could compare alternative schemas and independently audited knowledge graphs across additional molecular domains, while checking extracted facts against source papers.
- Close the gap between language-model knowledge and measured cellular state. CellExam identifies this mismatch, but its 18 datasets and possible memorization leave uncertainty. Extend the benchmark to new tissues, perturbations, and held-out studies, with explicit dataset/sequence decontamination and more diverse samples.
- Move controlled genome benchmarks toward empirical variant evidence. Codar-DNA-Bench contains simulated and curated tasks, and its authors identify small panels and post hoc analyses as limitations. Evaluate on independent long-read phased assemblies and experimentally validated rearrangement/repeat loci, reporting uncertainty and ambiguous-origin cases separately.
- For structure prediction, test generalization on prospective or independently curated RNA structures and protein–ligand complexes. SSR-LM’s CASP16 test has eight targets and Rifit is evaluated retrospectively; blinded structural comparisons plus orthogonal biochemical assays would distinguish geometric fit from native binding or function.
- For protein and genome foundation models, measure whether efficiency and representation improvements persist across independent tasks and datasets. The QLoRA study reports configuration-dependent trade-offs, the superposition paper reports pretraining/downstream tension, and M5’s approximation bounds depend on query/key norms; follow-up evaluations could pair held-out functional assays with calibration, resource, and sequence-length stress tests.

## Takeaway

This week’s most defensible signal is not a verified popularity surge but a set of papers probing where computational biological systems do—and do not—use structural, sequence, graph, or cell-state evidence. The revised papers reinforce a second point: gains in efficiency or pretraining objectives may not transfer uniformly to biological tasks. Independent, held-out validation remains the shared next step.

## Method and sources

Window: 27 December 2026 through 2 January 2027 (UTC calendar dates); snapshot at 2027-01-02 02:14:53 UTC. The supplied weekly signal file spans 2026-12-24 19:00 to 2026-12-31 19:00 UTC and was announced in the 1 January batch; new submissions were filtered to the requested seven-calendar-day window. The latest batch represented is 1 January. Candidate pool: 71 arXiv records from q-bio.BM, q-bio.GN, q-bio.MN, q-bio.SC, q-bio.CB, q-bio.TO, q-bio.QM, cs.BI, and physics.med-ph, plus surfaced cross-list records. A broad category API query was checked through its first 200 results, which already extended before the requested start date; a separate latest-updated query identified revised preprints in-window. The pool is capped and not exhaustive.

Ranking: external attention evidence was too sparse for a popularity ranking, so entries are titled and ordered as notable recent papers by biological relevance and specificity of reported evidence. For the eight selected submissions in the supplied pool, signal scores and component cross-list values are reported per paper. Hugging Face collection failed (HTTP 400), so its values are unavailable, not zero. Hacker News collection succeeded (66 items in the pool), but none of those selected records had candidate-level points/comments recorded. Semantic Scholar collection succeeded; selected pool records had zero current citations and influential citations. The three updated preprints added from the latest-updated API pass were not in the scored pool, so no score is assigned to them. A zero total score means no positive recorded pool signal, not that a paper is unimportant; citations are current totals, not gains during the week.

Continuity: the supplied daily rollup covers reports dated 29 December–1 January. Of the selected scored-pool papers, MethylGraph appeared on 30 December at rank 1; SALF on 30 December at rank 3; Rifit on 1 January at rank 1; CellExam on 1 January at rank 3; COT-FM on 1 January at rank 4; and the chaperone model on 1 January at rank 6. Each appeared once; none recurred across those editions. Codar-DNA-Bench and SSR-LM were not present, and the three added revisions were outside the rollup. These appearances are continuity evidence, not this window’s ranking metric.

Every selected entry was checked against its arXiv abstract page; the MethylGraph, CellExam, and Codar-DNA-Bench full texts were also inspected for methods, results, and limitations. Primary sources: [MethylGraph](https://arxiv.org/abs/2612.46034), [CellExam](https://arxiv.org/abs/2612.49864), [Codar-DNA-Bench](https://arxiv.org/abs/2612.44391), [superposition](https://arxiv.org/abs/2606.31394), [protein-PLM quantization](https://arxiv.org/abs/2610.00665), [M5](https://arxiv.org/abs/2407.03392), [SSR-LM](https://arxiv.org/abs/2612.50359), [Rifit](https://arxiv.org/abs/2612.49822), [COT-FM](https://arxiv.org/abs/2612.49772), [SALF](https://arxiv.org/abs/2612.45780), [chaperone delivery](https://arxiv.org/abs/2612.49320). Signal source: `/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2026-12-31.signals.json`. Revision discovery used the configured-category arXiv API; continuity source: `/home/yizhuan/.research/bio/weekly/arxiv-trending-bio-weekly-2027-01-02.rollup.json`. arXiv’s biomedical corpus is not representative of all biology or clinical research; this is not a clinical review or medical advice.
