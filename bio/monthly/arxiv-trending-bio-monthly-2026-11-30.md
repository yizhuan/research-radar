# arXiv Trending Biology and Biomedicine — November 2026 monthly window

Nine papers rank highest among the in-scope candidates, with protein engineering and model evaluation prominent, alongside DNA-design benchmarking, antiviral discovery, and medical-physics methods. This report covers papers first submitted or materially revised from 2026-10-28 19:00 UTC through 2026-11-27 19:00 UTC; the relevant announcement batch was 2026-11-30. Spoken agenda: what attracted measurable attention, what the studies actually tested, and what validation remains. arXiv has no official trending chart; this is an inferred ranking from an incomplete biomedical index, not representative of bioRxiv, medRxiv, or the medical literature as a whole.

## Top papers (ranked)

### 1. [ProTEUS: A mutation-resolved world model for closed-loop protein evolution](https://arxiv.org/abs/2611.13348)
- **Abstract:** ProTEUS combines mutation-effect prediction with iterative experimental feedback, and reports improved activity in two enzyme-engineering campaigns.
- **Authors:** Yikun Zhang, Minghao Guo, Guangxue Xu, Peter Yichen Chen, Wojciech Matusik, Wengong Jin, Jingjing Chai, Kaiyi Jiang
- **arXiv:** `2611.13348v1` (published 2026-11-09 23:19:33 UTC; categories: `q-bio.BM`, `cs.AI`)
- **Evidence for ranking:** Collector score 10.104 (components: HF upvotes 8.500, code stars 1.354, cross-lists 0.250); Hugging Face showed 16 upvotes and 4 comments, the linked code signal had 14 stars, and the paper was cross-listed once. Semantic Scholar recorded 0 citations and 0 influential citations. [Hugging Face paper record](https://huggingface.co/papers/2611.13348).
- **Claimed contribution:** The authors report that their physics-constrained all-atom predictor runs more than 10 times faster than AlphaFold 3, and that feedback-guided campaigns on aldehyde dehydrogenase and levansucrase yielded variants with over 10-fold wild-type activity.
- **Caveat:** The experimental demonstrations cover two enzymes; they do not establish general performance across protein families or clinical utility.
- **Announcement type:** new submission, 2026-11-11 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

### 2. [Calpha: Toward Native Biomolecular Intelligence in a General-Purpose Language Model](https://arxiv.org/abs/2611.20986)
- **Abstract:** Calpha routes a language model's residue representations into a structure head for single-chain protein folding, while evaluating trade-offs against a separate folding baseline.
- **Authors:** Yong Liu, Zhanpeng Shi, Peicong Lin, Zhenyi Zhong, Yizhou Dang, Wendi Wu, Haoling Li, Shuangjia Zheng
- **arXiv:** `2611.20986v1` (published 2026-11-16 12:17:37 UTC; categories: `q-bio.QM`, `cs.AI`)
- **Evidence for ranking:** Collector score 9.851 (HF upvotes 7.917, code stars 1.684, cross-lists 0.250); Hugging Face showed 13 upvotes and 3 comments, linked code had 28 stars, one cross-list; Semantic Scholar recorded 0 citations and 0 influential citations. [Hugging Face paper record](https://huggingface.co/papers/2611.20986).
- **Claimed contribution:** The authors report mean TM-scores of 0.808 on FoldBench-334, 0.635 on CASP16 domains, and 0.900 on a CAMEO-style set; they also report that protein training reduced accuracy on a 350-item MMLU-Pro subset from 77.4% to 70.3%.
- **Caveat:** The baseline differs in trainable weights, training duration, and crop length; the paper describes this as an initial single-chain step, not integrated complex prediction or experimental validation.
- **Announcement type:** new submission, 2026-11-17 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis; Quantitative methods

### 3. [From Tool State to Scientific Action: Auditing Decision Provenance in Biomedical Research Agents](https://arxiv.org/abs/2611.01527)
- **Abstract:** BioAgent-DF tests whether corrupted computational tool values can change biomedical agents' evidence trails and assay-allocation decisions even when final verdicts appear unchanged.
- **Authors:** Xingyu Yi, Xinya Zhang, Yunshen Zhou, Haoyu Bao
- **arXiv:** `2611.01527v1` (published 2026-11-01 03:58:26 UTC; categories: `cs.AI`, `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 7.694 (HF upvotes 7.194, cross-lists 0.500); Hugging Face showed 10 upvotes and 6 comments, two cross-lists; Semantic Scholar recorded 0 citations and 0 influential citations. Accepted at the NeurIPS 2026 AgenticLS Workshop. [Hugging Face paper record](https://huggingface.co/papers/2611.01527).
- **Claimed contribution:** Across eight SciFact batches, the authors report repeated read/citation changes across seven model-capture/claim combinations covering two claims. In an hERG assay-allocation experiment, restoring execution state recovered 39 changed decisions, while replacing the prediction file recovered none; no incorrect action was committed.
- **Caveat:** These are controlled agent and tool-state experiments, not a deployment study; the hERG result did not involve a wrongly committed action, and the SciFact evidence-path analysis covered only two claims.
- **Announcement type:** new submission, 2026-11-02 batch
- **Themes:** Biomedical & translational medicine; Quantitative methods

### 4. [Emergent Biological Capabilities in a Foundation Model for Molecular Interactions](https://arxiv.org/abs/2611.14504)
- **Abstract:** Bonbon learns from paired protein-ligand sequences and is evaluated on interaction-related predictions and a prospective wet-lab validation across disease targets.
- **Authors:** Adi Mashiach
- **arXiv:** `2611.14504v1` (published 2026-11-10 18:53:01 UTC; categories: `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Collector score 7.444 (HF upvotes 7.194, cross-lists 0.250); Hugging Face showed 10 upvotes and 4 comments, one cross-list; Semantic Scholar recorded 0 citations and 0 influential citations. Accepted at NeurIPS 2026 (Main Track, Oral). [Hugging Face paper record](https://huggingface.co/papers/2611.14504).
- **Claimed contribution:** The author reports zero-shot mechanism, binding-site, and covalent/non-covalent classification, and a 61.5% dose-response hit rate in prospective tests spanning nine disease targets and seven protein families.
- **Caveat:** These findings are author-reported model evaluations and wet-lab results; the abstract does not give the hit-rate denominator, and independent replication is not established.
- **Announcement type:** new submission, 2026-11-11 batch
- **Themes:** Biochemistry & proteins; Bioinformatics & sequence analysis

### 5. [Discovery of new antiviral agents through artificial intelligence: in vitro and in vivo results](https://arxiv.org/abs/2611.22230)
- **Abstract:** A reinforcement-learning molecule-design pipeline generated influenza neuraminidase inhibitors, with two compounds tested in cell assays and mice.
- **Authors:** Roza Izmailyan, Mher Matevosyan, Hamlet Khachatryan, Anastasiya Shavina, Smbat Gevorgyan, Artur Ghazaryan, Irina Tirosyan, Yeva Gabrielyan, Marusya Ayvazyan, Boris Martirosyan, Vardan Harutyunyan, Hovakim Zakaryan
- **arXiv:** `2611.22230v1` (published 2026-11-17 05:22:24 UTC; categories: `q-bio.BM`, `cs.LG`)
- **Evidence for ranking:** Collector score 6.766 (citation component 6.516, cross-lists 0.250); Semantic Scholar recorded 25 citations and 0 influential citations, with one cross-list. The signal set had no Hugging Face record for this candidate. The arXiv page identifies this as an accepted manuscript published in *Antiviral Research* 222 (2024), 105818; 25 is a current citation total, not citations gained this month.
- **Claimed contribution:** The authors report that two of nine compounds selected for in-vitro testing inhibited influenza A/B neuraminidases, including H275Y variants; cell assays and mouse experiments are also reported.
- **Caveat:** This is preclinical evidence from a study already published in 2024 and newly posted to arXiv in this window; it is not new 2026 experimental work and includes no human clinical results.
- **Announcement type:** new submission, 2026-11-18 batch
- **Themes:** Biochemistry & proteins; Biomedical & translational medicine

### 6. [BEND 2.0: Benchmarking the Capabilities Needed to Design DNA](https://arxiv.org/abs/2611.03806)
- **Abstract:** BEND 2.0 benchmarks genomic models on predicting DNA mutation effects and using predictions to design sequences across multiple experimental datasets.
- **Authors:** Andreas Bjerregaard, Rachael DeVries, Dionysia Danai Brilli, Panagiotis Antoniadis, Yan Li, Anders Krogh, Wouter Boomsma, Ole Winther, Frederikke Isa Marin
- **arXiv:** `2611.03806v1` (published 2026-11-02 19:00:07 UTC; categories: `q-bio.GN`, `cs.LG`, `q-bio.QM`)
- **Evidence for ranking:** Collector score 6.301 (HF upvotes 4.828, code stars 0.973, cross-lists 0.500); Hugging Face showed 4 upvotes and 2 comments, linked code had 6 stars, and two cross-lists. Semantic Scholar recorded 0 citations and 0 influential citations. [Hugging Face paper record](https://huggingface.co/papers/2611.03806).
- **Claimed contribution:** Across eight tasks using five experimental datasets, the authors report that linear readouts can match or exceed native model outputs and transfer across assays and genes; they also identify gaps in context-specific and multi-cell design objectives.
- **Caveat:** This is a benchmark of models against existing experimental datasets; good average-effect prediction did not guarantee accurate mutation-interaction or context-specific predictions.
- **Announcement type:** new submission, 2026-11-04 batch
- **Themes:** DNA & genomics; Bioinformatics & sequence analysis

### 7. [A novel model-based equation for size dependent mean recovery coefficients for spheres and other shapes](https://arxiv.org/abs/2611.15375)
- **Abstract:** A model-based equation estimates size- and shape-dependent mean recovery coefficients for nuclear-medicine imaging, compared with simulations and published phantom measurements.
- **Authors:** Robin de Nijs
- **arXiv:** `2611.15375v1` (published 2026-11-11 11:55:29 UTC; categories: `physics.med-ph`)
- **Evidence for ranking:** Collector score 5.889 (citation component 5.889). Semantic Scholar recorded 18 citations and 0 influential citations, with no cross-lists or social/code attention recorded. The arXiv page lists a 2023 journal reference, *Physica Medica* 116 (2023), 103174; the citation total predates this arXiv posting and is not a monthly gain.
- **Claimed contribution:** The author derives an equation for arbitrary object shapes, validates it with numerical simulations, and compares it with SPECT kidney-phantom and six-sphere PET phantom measurements; the abstract reports accuracy down to a recovery coefficient of 10%.
- **Caveat:** This is a model/phantom comparison in a previously published 2023 paper, not a prospective patient study or evidence of performance across all scanners and clinical settings.
- **Announcement type:** new submission, 2026-11-12 batch
- **Themes:** Medical physics & imaging; Quantitative methods

### 8. [Weight-space programming for auditing clinical decision networks](https://arxiv.org/abs/2611.05341)
- **Abstract:** The study tests whether a language model can audit and repair small radiotherapy decision networks with deliberately planted rule failures.
- **Authors:** Humza Nusrat, Omar Nusrat
- **arXiv:** `2611.05341v1` (published 2026-11-03 18:41:15 UTC; categories: `physics.med-ph`, `cs.AI`)
- **Evidence for ranking:** Collector score 5.241 (citation component 4.241, influential-citation component 1.000, cross-lists 0.250); Semantic Scholar recorded 6 citations and 2 influential citations, with one cross-list. No Hugging Face, Hacker News, or code-star signals were recorded for this paper.
- **Claimed contribution:** On 18 small networks (433–4,801 parameters) trained to encode four radiotherapy rules, the authors report that Claude Opus 5.5 identified 16 flawed networks and repaired those 16; the paper also reports two false alarms among five healthy networks.
- **Caveat:** The flaws were planted in small synthetic networks; the authors explicitly state that this approach cannot certify a network as correct and does not establish reliability in deployed clinical systems.
- **Announcement type:** new submission, 2026-11-04 batch
- **Themes:** Medical physics & imaging; Biomedical & translational medicine

### 9. [Static Recovery Is Not Dynamic Stability: Dynamics-Aware Benchmarking of Protein Motif Scaffolding](https://arxiv.org/abs/2611.07723)
- **Abstract:** BILBY-PRO and BILBY-MD assess protein motif-scaffold generation by target coverage, uniqueness, and molecular-dynamics-supported fidelity rather than static refolding alone.
- **Authors:** Emile de Bruyn, Moritz Schäffler, Jannik Schneider, Sebastian R. Schmidt, Chanwoong Hwang, Aleena Siji, Utkarsh Upadhyay, Stefan Bauer, Alexander Schug, Stefan Kesselheim, Artur Yakimovich, Alina Bazarova
- **arXiv:** `2611.07723v1` (published 2026-11-05 09:38:23 UTC; categories: `cs.LG`, `q-bio.BM`)
- **Evidence for ranking:** Collector score 4.442 (HF upvotes 3.296, code stars 0.896, cross-lists 0.250); Hugging Face showed 2 upvotes and 5 comments, linked code had 5 stars, and one cross-list. Semantic Scholar recorded 0 citations and 0 influential citations. Accepted at NeurIPS 2026 (Evaluations & Datasets Track). [Hugging Face paper record](https://huggingface.co/papers/2611.07723).
- **Claimed contribution:** The authors introduce a 220-case benchmark drawn from 174 PROSITE motif-pattern entries; among 55 statically solved model-problem pairs tested with molecular dynamics, 31 met their MD-supported criterion and 8 passed all checks.
- **Caveat:** The MD-supported subset is conditional on static solutions, and simulation-based evaluation does not by itself show experimental functional activity of generated scaffolds.
- **Announcement type:** new submission, 2026-11-06 batch
- **Themes:** Biochemistry & proteins; Quantitative methods

## Trending Research Themes

Within this selected set, protein design is being evaluated beyond a single static structural score. ProTEUS connects mutation-effect prediction to two enzyme-engineering feedback campaigns; Bonbon reports interaction prediction and prospective wet-lab testing; Calpha examines whether an LLM representation can drive structure output; and BILBY-PRO/BILBY-MD tests scaffold coverage and dynamics after static recovery. These are distinct tasks and are not independent replications of one another. A second thread is stronger task-level evaluation: BEND 2.0 probes whether genomic models can guide DNA design, while BioAgent-DF and the radiotherapy-network study examine evidence provenance or model auditing rather than just final predictive scores. The two medical-physics method papers span image recovery coefficients and rule-based decision networks; neither is clinical outcome evidence. The small selected corpus supports these as recurring approaches, not a field-wide shift.

## Open Problems and Research Directions

- **Test generalization under prospective, blinded conditions.** ProTEUS and Bonbon report experimental validation, but broader follow-up could compare model-guided and baseline-designed variants across held-out protein families, multiple assay batches, and prespecified failure criteria. Report all attempted candidates as well as successes.
- **Measure design utility in harder biological contexts.** BEND 2.0 finds weaker performance on context-specific effects and multi-cell objectives. Follow-up could use held-out genes and assays, measure interaction effects explicitly, and prospectively test whether model-guided selection improves outcomes in independent experiments.
- **Validate dynamic scaffold predictions experimentally.** BILBY-MD shows that static recovery and its MD-supported criteria diverge. A useful next step is to test a blinded set of generated scaffolds with structural or biophysical measurements and functional assays, comparing those measurements with the benchmark's dynamic criteria.
- **Expand biomedical-agent and decision-model audits.** BioAgent-DF and the radiotherapy-network study use controlled faults and small evaluation settings. Future work could test diverse agent architectures, larger and independently sourced models, realistic tool faults, and prospective human-reviewed workflows, with evidence provenance and unsafe-action rates measured separately from verdict accuracy. These proposals are research directions, not clinical advice.

## Takeaway

The month's clearest attention signals cluster around protein engineering and model evaluation, while DNA-design benchmarks and translational or medical-physics methods broaden the picture. Several papers include experiments or phantom tests, but most claims remain bounded by selected targets, controlled settings, or simulation. Attention and citation totals are signals of visibility, not evidence that findings are correct or clinically useful.

## Method and sources

**Window:** Monthly; first submissions or qualifying revisions from 2026-10-28 19:00:00 UTC through 2026-11-27 19:00:00 UTC. The signal file identifies the announcement batch as 2026-11-30 01:00:00 UTC (announcement date 2026-11-30). Snapshot: 2026-11-30 03:20:13 UTC (signal collection generated at 03:16:08 UTC). This report is dated 2026-11-30, the window end date.

**Candidate corpus:** The supplied signal collection traversed 416 candidates across `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, and `physics.med-ph`, including cross-listed papers. The selected set was checked against each paper's primary arXiv abstract page. The top-ranked out-of-focus candidate about small robots on laboratory substrates was excluded because its biomedical/molecular relevance was tangential.

**Ranking:** The supplied score and component values are reported as collected, not recomputed. Recorded weights were HF upvotes 3.0, Hacker News points 1.5, Hacker News comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. In-scope entries are ordered by collector score, with relevance used to resolve ties. HF upvotes/comments, code stars, cross-list counts, and Semantic Scholar counts are cited entry-by-entry. Citation counts are current totals, not gains during this window; the antiviral and nuclear-medicine papers have 2024 and 2023 journal references, respectively. A zero score or zero external-attention signal is not evidence of lack of importance.

**Source status:** The collection reports `ok` for arXiv (416), Hugging Face (875), Hacker News (271), arXiv lookup (1,117), and Semantic Scholar (399); no signal source was marked unavailable. No Hacker News attention record was present for the selected candidates. Semantic Scholar counts were 0 for five selected papers and nonzero for four, as detailed above; zero-count papers were not removed on that basis. HF paper records are linked where present. All selected arXiv abstract pages were verified. arXiv HTML full text was unavailable for ProTEUS and Calpha, so their detailed claims here are limited to the abstract; the BioAgent-DF HTML was reviewed. This is not a systematic review, and arXiv biomedical coverage is incomplete.

**Daily-edition continuity:** The supplied rollup covers 21 daily reports dated 2026-11-02 through 2026-11-27 and 166 distinct entries; 36 entries appeared twice. Five of the nine papers selected here appeared once in those daily editions: ProTEUS (2026-11-11, best rank 2), Calpha (2026-11-17, rank 7), Bonbon (2026-11-11, rank 1), the antiviral paper (2026-11-18, rank 2), and the protein motif-scaffolding benchmark (2026-11-06, rank 2). None of these nine recurred in the daily rollup; the other four were not listed there. The most recurrent papers overall included BioEmu2, CellCanon, MutAtlas, and OriDynamics, each appearing twice and reaching daily rank 1. This rollup is continuity evidence only; it did not determine monthly rank.

**Primary sources:** [arXiv:2611.13348](https://arxiv.org/abs/2611.13348); [arXiv:2611.20986](https://arxiv.org/abs/2611.20986); [arXiv:2611.01527](https://arxiv.org/abs/2611.01527); [arXiv:2611.14504](https://arxiv.org/abs/2611.14504); [arXiv:2611.22230](https://arxiv.org/abs/2611.22230); [arXiv:2611.03806](https://arxiv.org/abs/2611.03806); [arXiv:2611.15375](https://arxiv.org/abs/2611.15375); [arXiv:2611.05341](https://arxiv.org/abs/2611.05341); [arXiv:2611.07723](https://arxiv.org/abs/2611.07723).
