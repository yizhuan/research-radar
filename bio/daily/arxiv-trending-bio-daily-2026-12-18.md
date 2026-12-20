# arXiv biology & biomedicine — 18 December 2026 announcement batch

Nine notable recent papers, led by experimental antibody and biomolecular design, with a second thread on evaluation and reliability in computational biology. The agenda is molecular design, then benchmarks and methods for cellular imaging, microbiome networks, drug-target prediction, and biological measurement. arXiv has no official trending chart: this relevance-ranked selection is inferred from a candidate pool with sparse attention evidence, and arXiv does not represent the full biomedical preprint literature.

## Notable recent papers (ranked)

### 1. [Latent-X3: Antibody Design for Frontier Therapeutic Challenges](https://arxiv.org/abs/2612.28900)
- **Abstract:** The authors report zero-shot-designed antibodies with GPCR and ion-channel activity, selective recognition of a KRAS G12V peptide–MHC target, and binding in bispecific formats, supported by biochemical, structural, and cell-based assays.
- **Authors:** Latent Labs Team, Daniella Pretorius, Simon Mathis, Rebecca Bartke-Croughan, Amir Motmaen, Bridget Li, Rokas Elijošius, James Vuckovic, Jonathan Crabbé, Henry Kenlay, Prasanth Kumar, Akshay Subramanian, Alex Bridgland, David Li, Mária Vlachynská, Oliver Turnbull, Ward Haddadin, Sean Thompson, Jake Vikoren, Alexander W. R. Nelson, Aishaini Puvanendran, Amedra Basgaran, Paul F. Jaeger, Simon A. A. Kohl
- **arXiv:** `2612.28900v1` (published 2026-12-17 15:17:04 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Candidate signal score 0.00, with no score components and no external attention match; ranked for direct molecular relevance and the breadth of reported functional experiments. A zero score is not evidence of low importance.
- **Claimed contribution:** The authors report functional designs against membrane targets and a KRAS G12V pMHC target, including mutant-selective T-cell killing in peptide-loaded cells; the full paper also reports three structures and a target-level hit on its 24-antigen benchmark (arXiv abstract and full text).
- **Caveat:** These are preclinical biochemical and cellular results, not evidence of safety or efficacy in people. The authors note that endogenous-antigen tumor recognition, in-vivo activity, pharmacokinetics, broader cross-reactivity, toxicity, and immunogenicity remain to be assessed.
- **Announcement type:** new submission, announcement batch 2026-12-18
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine; Molecular & cell biology

### 2. [Scalable and universal biomolecular inverse folding with ComplexMPNN](https://arxiv.org/abs/2612.27676)
- **Abstract:** ComplexMPNN jointly designs protein, RNA, and DNA sequences in structural complexes, with benchmark gains and experimental tests of rhodopsin expression and zinc-finger DNA binding.
- **Authors:** Yijie Zhang, Pengcheng Li, Yanyi Wang, Lingdong Shen, Tongyue Xu, Wenjie Yan, Qi Liu, Dongxu Zhang, Jue Wang, Tang Liu, Shaohua Ma, Asher Qin, Odin Zhang, Conghui He, Hongmei Wang, Jinren Ni, Mathieu Blanchette, Cheng Tan
- **arXiv:** `2612.27676v1` (published 2026-12-17 00:18:21 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Candidate signal score 0.00, with no score components and no external attention match; ranked for combined protein/nucleic-acid design and experimental tests. Zero score does not imply unimportance.
- **Claimed contribution:** The authors report a unified model with benchmark comparisons; experiments found pigmentation in redesigned rhodopsins and DNA binding for two of four tested zinc-finger designs (arXiv abstract and full text).
- **Caveat:** These selected assays establish expression and detectable binding, not quantitative affinity, specificity, or broad design success. The authors note that the method does not explicitly enforce Watson–Crick complementarity when designing both DNA strands.
- **Announcement type:** new submission, announcement batch 2026-12-18
- **Themes:** Biochemistry & proteins; DNA & genomics; RNA & transcriptomics

### 3. [MisLocus: A single-cell imaging benchmark for protein mislocalization](https://arxiv.org/abs/2612.29218)
- **Abstract:** MisLocus provides a replicate-aware benchmark of about 3.3 million single-cell images spanning 250 reference proteins and 1,291 variants to test image representations for variant-associated protein mislocalization.
- **Authors:** Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan, Anne E. Carpenter, Shantanu Singh, Runxi Shen
- **arXiv:** `2612.29218v1` (published 2026-12-17 17:33:38 UTC; categories: `cs.CV`, `cs.AI`, `cs.LG`, `q-bio.QM`, `q-bio.SC`)
- **Evidence for ranking:** Candidate signal score 1.00, entirely from cross-list breadth (4 cross-lists; component 1.00); no external attention match. Cross-listing signals topical breadth, not readership.
- **Claimed contribution:** The authors compare 19 representations and report that fine-tuned SubCell performed best for direct embedding-space retrieval across the studied localization tasks, while supervised per-variant classifiers were more similar across representations (arXiv abstract and full text).
- **Caveat:** The benchmark uses U2OS cells, one microscope configuration, and an overexpression assay; the authors describe clinical and visual labels as imperfect proxies and call for cross-cell-line, cross-instrument, and cross-assay testing. It is not a clinical variant-classification test.
- **Announcement type:** new submission, announcement batch 2026-12-18
- **Themes:** Omics & single-cell methods; Molecular & cell biology; Bioinformatics & sequence analysis

### 4. [Mechanism or Memorisation? Stress-Testing Relational Generalisation in Drug-Target Interaction Prediction](https://arxiv.org/abs/2612.28193)
- **Abstract:** This study proposes training-relative relational-support measures and finds that DTI model ranking performance varies systematically with how well training data support held-out drug–target relationships.
- **Authors:** Favour O. Igwezeke, Mary A. Adewunmi
- **arXiv:** `2612.28193v1` (published 2026-12-17 08:43:36 UTC; categories: `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Candidate signal score 0.25, from one cross-list (component 0.25); no external attention match. The arXiv page notes acceptance at a NeurIPS 2026 workshop.
- **Claimed contribution:** Using 1,584,215 positive BindingDB-derived interactions and an 80,094-pair warm/warm holdout, the authors report higher matched average precision for positives with high versus low relational support across three model families (arXiv abstract).
- **Caveat:** This is a retrospective benchmark analysis, not prospective experimental confirmation of predicted interactions. Conclusions depend on the dataset, split design, and similarity-based support definitions.
- **Announcement type:** new submission, announcement batch 2026-12-18
- **Themes:** Bioinformatics & sequence analysis; Quantitative methods; Biomedical & translational medicine

### 5. [Supervised Calibration of Microbiome Network Scores with Partial Experimental Measurements](https://arxiv.org/abs/2612.27901)
- **Abstract:** LENS combines existing microbial-network scores with a limited set of labeled organism interactions and, in three tested systems, improves interaction ranking over an unsupervised comparator.
- **Authors:** Daniel Agyapong
- **arXiv:** `2612.27901v1` (published 2026-12-17 04:50:05 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Candidate signal score 0.00, with no score components and no external attention match; included for direct microbiome-network relevance. Zero score does not indicate low merit.
- **Claimed contribution:** In stratified five-fold cross-validation, the authors report higher mean AUPRC and AUROC than OneNet with only 10 measured interaction labels in each of the butyrate assembly, Carlström, and Schäfer systems (arXiv abstract).
- **Caveat:** Results concern selected systems and labels; the quantity and representativeness of sparse interaction measurements constrain generalization to other communities.
- **Announcement type:** new submission, announcement batch 2026-12-18
- **Themes:** Molecular & cell biology; Bioinformatics & sequence analysis; Quantitative methods

### 6. [Calibrated Bounds for Virtual Population Predictions in Model-Informed Drug Development](https://arxiv.org/abs/2612.27632)
- **Abstract:** The authors construct calibrated bounds for predictions across reweighted mechanistic-model populations and illustrate them using held-out trial outcomes and a quantitative systems pharmacology model.
- **Authors:** Lin Wang, Nan Miles Xi
- **arXiv:** `2612.27632v1` (published 2026-12-16 23:11:51 UTC; categories: `stat.ME`, `q-bio.QM`, `stat.AP`)
- **Evidence for ranking:** Candidate signal score 0.50, from two cross-lists (component 0.50); no external attention match. Cross-list breadth is not a popularity measure.
- **Claimed contribution:** The authors report calibrated bounds containing 11 of 12 held-out alirocumab-model outcomes from six trials and all seven outcomes from four trials not used by that model; their atopic-dermatitis illustration gives a 0–43.8% response range under a stated population-weight cap (arXiv abstract).
- **Caveat:** These are model-based case studies with calibration and exchangeability assumptions, not dosing guidance or patient-level treatment predictions. The atopic-dermatitis weight cap is not calibrated in the example.
- **Announcement type:** new submission, announcement batch 2026-12-18
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 7. [Detecting microplate batch effects during closed-loop experiments in AI self-driving laboratories](https://arxiv.org/abs/2612.29045)
- **Abstract:** A closed-loop simulator calibrated to published wet-lab data compares 37 batch-effect diagnostics across 27,000 simulated campaigns and finds that preprocessing can itself impair discovery performance.
- **Authors:** Maia S. Kapur, Bram Stone, Angela Cintolesi, Timothy Boe
- **arXiv:** `2612.29045v1` (published 2026-12-17 16:14:58 UTC; categories: `q-bio.QM`, `cs.AI`)
- **Evidence for ranking:** Candidate signal score 0.25, from one cross-list (component 0.25); no external attention match. Included for relevance to experimental reproducibility and automated biological experimentation.
- **Claimed contribution:** The authors report in simulation that per-plate centering removed batch effects but reduced ART's discoveries by 19% even at zero batch effect, and that diagnostic behavior depended on raw versus processed inputs (arXiv abstract).
- **Caveat:** The 27,000 campaigns are simulated, not prospective runs of a live laboratory; the diagnostics and correction choices need validation in real experimental pipelines.
- **Announcement type:** new submission, announcement batch 2026-12-18
- **Themes:** Quantitative methods; Molecular & cell biology

### 8. [More molecules, less information?](https://arxiv.org/abs/2612.28643)
- **Abstract:** A simple theoretical model suggests that adding input molecules can slightly reduce information transmission in a biochemical network already matched to its natural input distribution.
- **Authors:** William Bialek, Thomas Gregor
- **arXiv:** `2612.28643v1` (published 2026-12-17 13:22:15 UTC; categories: `q-bio.MN`, `physics.bio-ph`)
- **Evidence for ranking:** Candidate signal score 0.25, from one cross-list (component 0.25); no external attention match. Included for its directly biochemical question about information flow.
- **Claimed contribution:** The authors derive a counterintuitive prediction for a simple model of biochemical/genetic information flow and state that the effect may be small but observable (arXiv abstract).
- **Caveat:** This is a theoretical result in a simple model; no experimental test is reported in the abstract, and the effect's biological generality is unresolved.
- **Announcement type:** new submission, announcement batch 2026-12-18
- **Themes:** Molecular & cell biology; Quantitative methods

### 9. [Optimising isotropic and polarisation Fourier ptychography microscopy through open-source simulation and physics-informed deep learning](https://arxiv.org/abs/2612.28415)
- **Abstract:** The authors present experimentally tested open-source Fourier ptychography methods and report imaging gelatin-fibre anisotropy and hemozoin in malaria-infected red blood cells.
- **Authors:** Fraser Eadie, Lewis D. Walker, Dylan Fowler, Matthew P. Gibbins, Carsten Schulte, Gail McConnell, Giuseppe Di Caprio, Akhil Kallepalli
- **arXiv:** `2612.28415v1` (published 2026-12-17 11:11:28 UTC; categories: `physics.optics`, `physics.bio-ph`, `physics.comp-ph`, `q-bio.QM`)
- **Evidence for ranking:** Candidate signal score 0.75, from three cross-lists (component 0.75); no external attention match. Cross-list breadth is not reader attention.
- **Claimed contribution:** The authors report software validated on measured specimens, including retardance/slow-axis measurements on gelatin fibres and anisotropy-based detection of hemozoin in infected red cells (arXiv abstract).
- **Caveat:** These are optical-method demonstrations, not a clinical malaria diagnostic evaluation; no patient cohort or diagnostic-accuracy study is reported in the abstract.
- **Announcement type:** new submission, announcement batch 2026-12-18
- **Themes:** Medical physics & imaging; Molecular & cell biology; Quantitative methods

## Trending Research Themes

- **Structure-guided biomolecular design with experimental follow-up:** Latent-X3 reports functional antibody and bispecific-format assays; ComplexMPNN combines protein and nucleic-acid inverse folding with expression and binding tests. Both are early-stage molecular design studies, not therapeutic validation.
- **Evaluation design and confound control:** MisLocus separates variant-associated signals from technical variation; the DTI paper measures relational familiarity in held-out pairs; LENS tests sparse experimental labels in microbial-network inference; calibrated virtual populations bound uncertainty across model reweighting; and the self-driving-lab study examines diagnostic/preprocessing choices in simulation. This shared methodological emphasis is not a single biological finding.
- **Biological measurement methods:** Fourier ptychography reports experimental imaging examples, while MisLocus supplies a large replicate-aware microscopy benchmark. These are distinct platforms and do not independently validate each other.
- **Molecular information and data efficiency:** “More molecules, less information?” gives a theoretical account of input matching in biochemical networks; the abstract reports no experimental validation.

## Open Problems and Research Directions

- **Bridge molecular design to physiological settings:** Latent-X3's authors identify endogenous-antigen presentation, in-vivo activity, pharmacokinetics, cross-reactivity, toxicity, and immunogenicity as unresolved. Follow-up research could test recognition in tumor cells with endogenous KRAS G12V presentation, matched wild-type controls, broader off-target panels, and appropriately staged in-vivo pharmacology and safety studies.
- **Quantify design success and partner specificity:** ComplexMPNN reports rhodopsin pigmentation and DNA binding for two zinc-finger designs, while calling for quantitative activity, affinity, and specificity measures. Prospective assays across more targets, blinded negative controls, and explicit strand-complementarity constraints would clarify design boundaries.
- **Test robustness beyond one imaging setup:** MisLocus authors flag the single U2OS cell line, microscope, and overexpression assay. A multi-site benchmark could hold out cell lines, instruments, and assays, with orthogonal localization measurements and harmonized replication.
- **Check transfer beyond constructed evaluation settings:** The DTI, LENS, virtual-population, and self-driving-lab papers use database-derived, limited-label, model-based, or simulated settings. Prospective wet-lab DTI validation, additional held-out trials for calibrated bounds, and live closed-loop laboratory campaigns could establish how these methods behave outside their reported settings.

## Takeaway

The most biologically direct work in this batch pairs computational molecular design with biochemical or cell-based testing; other papers focus on benchmarks, uncertainty, and measurement reliability rather than new biological mechanisms. The reported experiments are promising research evidence, not proof of clinical readiness. Attention data are too sparse to support measured-popularity claims.

## Method and sources

- **Window:** latest available daily announcement batch; eligible submissions/updates from 2026-12-16 19:00:00 UTC through 2026-12-17 19:00:00 UTC. Announcement: 2026-12-18 01:00:00 UTC (batch date 2026-12-18). This uses the prior available batch rather than a 2026-12-20 batch.
- **Snapshot:** 2026-12-20 03:11:27 UTC.
- **Candidate corpus:** categories `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`, retaining relevant cross-listed papers. The category query was `(cat:q-bio.BM OR cat:q-bio.GN OR cat:q-bio.MN OR cat:q-bio.SC OR cat:q-bio.CB OR cat:q-bio.TO OR cat:q-bio.QM OR cat:cs.BI OR cat:physics.med-ph) AND submittedDate:[202612161900 TO 202612171900]`; the corresponding `lastUpdatedDate` window query returned the same 16 records. Each query returned 16 results, so the full API window pool was traversed without further pagination; this matches the supplied 16-candidate signal pool.
- **Ranking:** titled “Notable recent papers” because the signal file found no external attention matches (`with_attention: 0`). Ranked by relevance to molecular biology/biomedicine and the evidence reported, not by popularity. Scores and cross-list components are reported per paper. Zero means no tracked external attention was found, not lack of merit.
- **Signals:** `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-18.signals.json`. Hugging Face (143 source records) and Hacker News (38 source records) were available, but no candidate had an attention match. Semantic Scholar was unavailable (HTTP 429), so citation and influential-citation counts are not assessed. No readership or download claims are inferred.
- **Verification:** selected paper titles, authors, version, timestamps, categories, and abstracts were checked on their arXiv abstract pages; full HTML was read for the top three. Claims are attributed to the preprints. This report does not cover bioRxiv, medRxiv, or the full medical literature and is not clinical guidance.
- **Primary sources:** each linked arXiv abstract page; top-three full texts: `https://arxiv.org/html/2612.28900`, `https://arxiv.org/html/2612.27676`, and `https://arxiv.org/html/2612.29218`.
