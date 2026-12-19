# arXiv biology & biomedicine — 18 December 2026 announcement batch

This batch contributes 10 notable recent papers, led by computational molecular design and biological measurement/benchmarking. The agenda: antibody and complex biomolecule design, then methods for interpreting cellular images, drug-target predictions, microbiome networks, and biomedical data. This is a relevance-ranked list, not a popularity chart: arXiv has no official trending chart, the supplied candidate pool found no independent attention for any candidate, and arXiv omits much of the biomedical preprint literature.

## Top papers (ranked)

Notable recent papers, ranked by relevance to molecular biology, biochemistry, genomics, and medicine because measured attention was sparse; rank is not a popularity claim.

### 1. [Latent-X3: Antibody Design for Frontier Therapeutic Challenges](https://arxiv.org/abs/2612.28900)
- **Abstract:** The authors report that Latent-X3 designed antibodies with GPCR and ion-channel functions, selective recognition of a KRAS G12V peptide–MHC target, bispecific engagement, and structural matches to designed complexes.
- **Authors:** Latent Labs Team, Daniella Pretorius, Simon Mathis, Rebecca Bartke-Croughan, Amir Motmaen, Bridget Li, Rokas Elijošius, James Vuckovic, Jonathan Crabbé, Henry Kenlay, Prasanth Kumar, Akshay Subramanian, Alex Bridgland, David Li, Mária Vlachynská, Oliver Turnbull, Ward Haddadin, Sean Thompson, Jake Vikoren, Alexander W. R. Nelson, Aishaini Puvanendran, Amedra Basgaran, Paul F. Jaeger, Simon A. A. Kohl
- **arXiv:** `2612.28900v1` (published 2026-12-17 15:17:04 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Candidate-pool score 0.00 (0 cross-lists; no Hugging Face or Hacker News attention match); ranked for direct relevance to therapeutic antibody design. Semantic Scholar citation signals were unavailable for the pool.
- **Claimed contribution:** The authors report biochemical, structural, and cell-based tests including GPCR agonism/antagonism, ion-channel inhibition, and peptide-loaded-cell T-cell killing; these are preclinical results, not clinical evidence.
- **Caveat:** The authors state efficacy and safety in living systems are unestablished; the pMHC experiments used peptide-loaded cells, and in-vivo activity, pharmacokinetics, broader cross-reactivity, toxicity, and immunogenicity remain unresolved.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine

### 2. [Scalable and universal biomolecular inverse folding with ComplexMPNN](https://arxiv.org/abs/2612.27676)
- **Abstract:** ComplexMPNN is presented as a joint protein, RNA, and DNA inverse-folding model that uses complex structure and chemical context, with benchmark gains and targeted experimental tests.
- **Authors:** Yijie Zhang, Pengcheng Li, Yanyi Wang, Lingdong Shen, Tongyue Xu, Wenjie Yan, Qi Liu, Dongxu Zhang, Jue Wang, Tang Liu, Shaohua Ma, Asher Qin, Odin Zhang, Conghui He, Hongmei Wang, Jinren Ni, Mathieu Blanchette, Cheng Tan
- **arXiv:** `2612.27676v1` (published 2026-12-17 00:18:21 UTC; categories: `q-bio.BM`)
- **Evidence for ranking:** Candidate-pool score 0.00 (0 cross-lists; no Hugging Face or Hacker News attention match); ranked for direct protein/nucleic-acid design relevance. Semantic Scholar citation signals were unavailable for the pool.
- **Claimed contribution:** The authors report improved sequence recovery/refolding on computational benchmarks; experiments found pigmentation in 5 of 20 tested rhodopsin designs and DNA binding for 2 of 4 tested zinc-finger designs.
- **Caveat:** The experimental demonstrations are limited to selected rhodopsin and zinc-finger systems; the authors call for quantitative activity, affinity, and specificity measurements, and do not demonstrate designed protein–RNA or protein–DNA recognition pairs as applications.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Biochemistry & proteins; DNA & genomics; RNA & transcriptomics

### 3. [MisLocus: A single-cell imaging benchmark for protein mislocalization](https://arxiv.org/abs/2612.29218)
- **Abstract:** MisLocus benchmarks image representations for detecting variant-associated protein mislocalization using about 3.3 million single-cell images from 250 reference proteins and 1,291 variants.
- **Authors:** Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan, Anne E. Carpenter, Shantanu Singh, Runxi Shen
- **arXiv:** `2612.29218v1` (published 2026-12-17 17:33:38 UTC; categories: `cs.CV`, `cs.AI`, `cs.LG`, `q-bio.QM`, `q-bio.SC`)
- **Evidence for ranking:** Candidate-pool score 1.00 (4 cross-lists; no Hugging Face or Hacker News attention match); strongest cross-list breadth in this pool. Ranked for the direct link between genetic variation, protein localization, and single-cell imaging.
- **Claimed contribution:** The authors compare 19 representations across detection, clinical-label agreement, and localization tasks; fine-tuned SubCell leads in embedding-space retrieval, while supervised classifiers perform similarly across representations.
- **Caveat:** The benchmark uses one cell line (U2OS), microscope setup, and overexpression assay; its annotations are imperfect proxies for biological ground truth, and cross-assay generalization remains to be tested.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Omics & single-cell methods; Molecular & cell biology; Bioinformatics & sequence analysis

### 4. [Mechanism or Memorisation? Stress-Testing Relational Generalisation in Drug-Target Interaction Prediction](https://arxiv.org/abs/2612.28193)
- **Abstract:** This study tests whether drug-target interaction models generalize to relationships unsupported by analogous training examples, using a 1,584,215-positive-interaction BindingDB-derived set.
- **Authors:** Favour O. Igwezeke, Mary A. Adewunmi
- **arXiv:** `2612.28193v1` (published 2026-12-17 08:43:36 UTC; categories: `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Candidate-pool score 0.25 (1 cross-list; no Hugging Face or Hacker News attention match); arXiv comments report acceptance at a NeurIPS 2026 workshop on failure modes of AI in biology. Ranked for drug-discovery relevance and methodological scrutiny.
- **Claimed contribution:** Across three model families, the authors find higher matched average precision for high- versus low-relational-support pairs, with a small but structured high-confidence error tail.
- **Caveat:** This is an in-silico reanalysis of a database-derived holdout, not prospective wet-lab validation; the authors frame relational support as a way to identify predictions needing validation, not as proof of interaction.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Bioinformatics & sequence analysis; Biomedical & translational medicine; Quantitative methods

### 5. [Supervised Calibration of Microbiome Network Scores with Partial Experimental Measurements](https://arxiv.org/abs/2612.27901)
- **Abstract:** LENS combines existing microbial-network scores with a limited set of labeled organism interactions to improve interaction ranking in several real microbiome systems.
- **Authors:** Daniel Agyapong
- **arXiv:** `2612.27901v1` (published 2026-12-17 04:50:05 UTC; categories: `q-bio.QM`)
- **Evidence for ranking:** Candidate-pool score 0.00 (0 cross-lists; no Hugging Face or Hacker News attention match); ranked for direct microbiome-network relevance. Semantic Scholar citation signals were unavailable for the pool.
- **Claimed contribution:** In stratified five-fold evaluation, the authors report higher mean AUPRC and AUROC than an unsupervised consensus comparator with only 10 measured interaction labels in each of three tested systems.
- **Caveat:** Performance is evaluated on selected systems and labels; sparse interaction measurements and their representativeness constrain how far the reported ranking gains can be generalized.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Omics & single-cell methods; Bioinformatics & sequence analysis; Quantitative methods

### 6. [Detecting microplate batch effects during closed-loop experiments in AI self-driving laboratories](https://arxiv.org/abs/2612.29045)
- **Abstract:** A simulator calibrated to published wet-lab data tests 37 diagnostics for batch effects and preprocessing trade-offs across 27,000 simulated autonomous-lab campaigns.
- **Authors:** Maia S. Kapur, Bram Stone, Angela Cintolesi, Timothy Boe
- **arXiv:** `2612.29045v1` (published 2026-12-17 16:14:58 UTC; categories: `q-bio.QM`, `cs.AI`)
- **Evidence for ranking:** Candidate-pool score 0.25 (1 cross-list; no Hugging Face or Hacker News attention match); ranked for relevance to experimental reproducibility and automated biological experimentation.
- **Claimed contribution:** The authors report that preprocessing can impair discovery performance as much as batch effects, and that diagnostic behavior depends on the learner and on whether raw or processed data are monitored.
- **Caveat:** The 27,000 campaigns are simulated; live wet-lab validation of the diagnostics and their trigger thresholds is still needed.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Quantitative methods; Molecular & cell biology

### 7. [Calibrated Bounds for Virtual Population Predictions in Model-Informed Drug Development](https://arxiv.org/abs/2612.27632)
- **Abstract:** The authors derive calibrated bounds for predictions across reweighted virtual populations and test them on pharmacology and quantitative systems pharmacology models.
- **Authors:** Lin Wang, Nan Miles Xi
- **arXiv:** `2612.27632v1` (published 2026-12-16 23:11:51 UTC; categories: `stat.ME`, `q-bio.QM`, `stat.AP`)
- **Evidence for ranking:** Candidate-pool score 0.50 (2 cross-lists; no Hugging Face or Hacker News attention match); ranked for biomedical model calibration and translational relevance.
- **Claimed contribution:** In an alirocumab model, calibrated bounds covered 11 of 12 held-out outcomes across six trials and all 7 outcomes across four trials unused in model development; a dermatitis example shows weak constraint on an untested combination response.
- **Caveat:** These are model-based predictions rather than trial evidence for the untested regimen; the authors show that some outputs remain weakly identified by calibration targets.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 8. [Optimising isotropic and polarisation Fourier ptychography microscopy through open-source simulation and physics-informed deep learning](https://arxiv.org/abs/2612.28415)
- **Abstract:** The authors present open-source isotropic and polarization-sensitive Fourier ptychography reconstructions, experimentally testing retardance measurement and hemozoin detection in infected red blood cells.
- **Authors:** Fraser Eadie, Lewis D. Walker, Dylan Fowler, Matthew P. Gibbins, Carsten Schulte, Gail McConnell, Giuseppe Di Caprio, Akhil Kallepalli
- **arXiv:** `2612.28415v1` (published 2026-12-17 11:11:28 UTC; categories: `physics.optics`, `physics.bio-ph`, `physics.comp-ph`, `q-bio.QM`)
- **Evidence for ranking:** Candidate-pool score 0.75 (3 cross-lists; no Hugging Face or Hacker News attention match); ranked for direct biomedical imaging-method relevance.
- **Claimed contribution:** The paper reports experimentally validated software combining calibration, vectorial reconstruction, and an untrained physics-informed network; its demonstrations include gelatin fibres and hemozoin in P. falciparum-infected red cells.
- **Caveat:** The abstract reports specimen-level demonstrations, not clinical diagnostic validation or clinical performance estimates.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine; Quantitative methods

### 9. [More molecules, less information?](https://arxiv.org/abs/2612.28643)
- **Abstract:** A simple model suggests that increasing molecular input abundance can slightly reduce information transmission when a biochemical or genetic network is already matched to its natural input distribution.
- **Authors:** William Bialek, Thomas Gregor
- **arXiv:** `2612.28643v1` (published 2026-12-17 13:22:15 UTC; categories: `q-bio.MN`, `physics.bio-ph`)
- **Evidence for ranking:** Candidate-pool score 0.25 (1 cross-list; no Hugging Face or Hacker News attention match); ranked for a directly biochemical question about information flow in molecular networks.
- **Claimed contribution:** The authors derive the counterintuitive effect in a simple model and estimate it to be small but potentially observable.
- **Caveat:** This is a theoretical model result; it does not establish that cells exhibit the effect in an experimental system.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 10. [Comparing approaches to screening for cognitive impairment during sleep studies in the George B. Moody PhysioNet Challenge 2026](https://arxiv.org/abs/2612.29308)
- **Abstract:** An analysis of 41 challenge submissions compares modeling strategies for predicting later cognitive impairment from clinical polysomnography evaluated at a held-out institution.
- **Authors:** Xavier A Velez, Audrey Weigle, Qichen Li, Zuzana Koscova, Haoqi Sun, Shenghan Wen, Umakanth Katwa, Robert Thomas, Dennis Hwang, Lynn M Trotti, Emmanuel Mignot, Reza Sameni, Samaneh Nasiri, M Brandon Westover, Yashar Kiarashi, Matthew A Reyna, Gari D Clifford
- **arXiv:** `2612.29308v1` (published 2026-12-17 18:15:51 UTC; categories: `q-bio.QM`, `cs.LG`, `eess.SP`)
- **Evidence for ranking:** Candidate-pool score 0.50 (2 cross-lists; no Hugging Face or Hacker News attention match); ranked for biomedical method relevance. The reported held-out-institution evaluation is a study-design signal, not evidence of clinical utility.
- **Claimed contribution:** The authors report that classical machine learning combined with custom neural networks had the highest mean age-conditioned AUROC (0.70) among the compared strategy groups; the best submissions remained below 0.75.
- **Caveat:** Challenge-model comparisons do not establish prospective screening benefit; the best score below 0.75 and single-night PSG setting limit claims of reliable screening.
- **Announcement type:** new submission, 2026-12-18 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

## Trending Research Themes

- **Computational design across biomolecules:** Latent-X3 reports preclinical functional antibody design, while ComplexMPNN combines protein, RNA, and DNA sequence design conditioned on molecular-complex context. Both have experimental tests, but only for selected systems; neither paper establishes clinical readiness or broad design generality.
- **Benchmarks and evaluation beyond headline accuracy:** MisLocus compares representation behavior across single-cell imaging tasks; the drug-target study shows warm-start performance can conceal weak relational support; the sleep-challenge analysis links model choices to held-out-institution performance. These are distinct evaluation settings, not independent validation of one another.
- **Measurement and model reliability in biological workflows:** The self-driving-lab simulator studies batch-effect monitoring and preprocessing; LENS adds sparse experimental labels to microbiome network inference; calibrated virtual populations make uncertainty from reweighting explicit. The evidence ranges from simulation and statistical modeling to retrospective/benchmark evaluation.
- **Biomedical imaging methods:** Fourier ptychography reports specimen-level experimental demonstrations, whereas MisLocus focuses on microscopy-derived cellular phenotypes. The commonality is measurement methodology, not a shared clinical endpoint.

## Open Problems and Research Directions

- **Translation of designed antibodies (Latent-X3):** The authors state that in-vivo efficacy, safety, pharmacokinetics, endogenous-antigen recognition, and immunogenicity remain unresolved. Follow-up work could test endogenous target presentation and dose-response in appropriate cell systems, then proceed through staged in-vivo pharmacology and safety studies; these are research directions, not evidence of therapeutic benefit.
- **Generalizing cell-imaging phenotypes (MisLocus):** The authors identify the single-cell-line, microscope, and overexpression scope and imperfect labels. A concrete next step is blinded replication across independent cell lines, instruments, and endogenous-expression assays, with orthogonal localization measurements and variant sets withheld by gene and laboratory.
- **Measuring designed complex function (ComplexMPNN):** The paper reports pigmentation and DNA-binding screens but calls for quantitative activity, affinity, and specificity measurements. Follow-up could measure dose-response and off-target DNA recognition for zinc fingers, and test designed protein–RNA or protein–DNA pairs against matched negative controls.
- **Validating computational interaction and network predictions (DTI relational-support study; LENS):** Both papers rely on database-derived or limited-label evaluation. Prospective interaction assays on pairs selected from low-support regions, plus independently curated microbiome interaction labels across additional communities, would test whether ranking improvements transfer to experiments.
- **Moving closed-loop controls from simulation to wet labs (microplate batch-effect study):** Run preregistered multi-plate campaigns with known positive/negative controls to estimate false alarms, missed batch shifts, and discovery regret for the proposed diagnostics and preprocessing policies.

## Takeaway

The batch is notable for pushing computational design and evaluation closer to molecular evidence, while also exposing the gap between benchmark or in-vitro success and generalizable biological or clinical performance. Attention signals were absent, so this is a relevance-ranked snapshot, not a measured popularity ranking.

## Method and sources

- **Window:** daily candidate window 2026-12-16 19:00:00–2026-12-17 19:00:00 UTC; announcement batch 2026-12-18 01:00:00 UTC. Snapshot: 2026-12-19 03:15:38 UTC. This uses the most recent available prior announcement batch for the 2026-12-19 snapshot.
- **Candidate pool:** supplied file `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-18.signals.json` (16 arXiv candidates). Configured category query: `q-bio.BM OR q-bio.GN OR q-bio.MN OR q-bio.SC OR q-bio.CB OR q-bio.TO OR q-bio.QM OR cs.BI OR physics.med-ph`; cross-listed papers retained where directly relevant.
- **Ranking:** the pool reports 0 candidates with external attention. Hugging Face and Hacker News collection sources returned `ok` (143 and 29 source records respectively) but no attention match among these candidates. Semantic Scholar returned an HTTP 400 error, so citation and influential-citation signals were unavailable. Candidate scores therefore reflect cross-list breadth only (weight 0.25 per cross-list), not popularity; the list is ordered by relevance. A zero score is not evidence of low importance.
- **Verification:** selected titles, authors, abstracts, versions, announcement dates, and categories were checked against each linked arXiv abstract page; the top three full texts were also inspected for methods/results and author-stated limitations. Claims above are attributed to the preprints.
- **Coverage caveat:** arXiv is not a representative biomedical index; much clinical and experimental biology preprint work appears on bioRxiv or medRxiv. This is not a systematic review or clinical guidance.
- **Primary sources:** each paper's canonical arXiv abstract page is linked above. Signal-source telemetry and the pool-level evidence are in the supplied JSON file.
