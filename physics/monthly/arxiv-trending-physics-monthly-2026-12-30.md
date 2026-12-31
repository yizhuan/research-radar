# Monthly arXiv physics: December 2026

## Headline

Monthly window: 2026-11-30 19:00 UTC through 2026-12-30 19:00 UTC; the latest included announcement batch was published 2026-12-31 01:00 UTC. Nine papers are ranked. The clearest pattern is AI and data-driven methods moving into physical simulation, detector reconstruction, and astronomical surveys, alongside quantum-computing proposals and lattice-QCD calculations. We’ll look at the strongest attention signals, what the papers actually establish, and where validation is still missing. arXiv publishes no official trending chart: this ordering is inferred from limited attention signals, with especially sparse citation evidence for recent papers.

## Top papers (ranked)

### 1. [Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies](https://arxiv.org/abs/2612.13694)
- **Abstract:** The authors show how primed quantum computers, connected classically or quantumly, could parallelize Shor’s discrete-log algorithm and reduce the post-key work to one windowed group operation per machine.
- **Authors:** Tanuj Khattar, Adam Zalcman, Martin Ekerå, Ryan Babbush, Craig Gidney
- **arXiv:** `2612.13694v1` (published 2026-12-08T18:59:23Z; categories: `quant-ph`)
- **Evidence for ranking:** Collector score 13.094, the highest in the supplied pool; Hacker News recorded 181 points and 197 comments on one story (score components 7.806 and 5.288). This is a strong discussion signal, not evidence that the attack is experimentally available.
- **Claimed result:** The authors estimate that, for secp256k1 on a fast-clock superconducting architecture, 13 quantumly networked or 37 classically networked machines could reduce key-recovery time to about 21 seconds; these are resource estimates, not a hardware demonstration.
- **Evidence type:** Theoretical and computational resource analysis; Shor-algorithm circuit/resource estimates for secp256k1.
- **Caveat:** The estimate depends on fast-clock, fault-tolerant machines, substantial priming resources, and networking assumptions not demonstrated in the paper; it does not establish a near-term cryptocurrency attack.
- **Announcement type:** new submission
- **Themes:** Quantum information

### 2. [Crashtral: A Foundation Model for Full-Vehicle Crash Simulation](https://arxiv.org/abs/2612.04257)
- **Abstract:** Crashtral is a multi-scale model trained on full-vehicle finite-element crash simulations that transfers across vehicle designs and reduces simulation data needed for fine-tuning.
- **Authors:** Benjamin Holzschuh, Cristiana Diaconu, Yann Dreze, Louis Serrano, Maria Marchenko, et al.
- **arXiv:** `2612.04257v2` (submitted 2026-12-02T18:02:05Z; revised 2026-12-23T17:34:37Z; categories: `cs.LG`, `physics.comp-ph`)
- **Evidence for ranking:** Collector score 11.316; Hugging Face Papers recorded 19 upvotes, Hacker News 3 points, and the paper is cross-listed into one physics category (score components 8.987, 2.079, and 0.25). The Hugging Face listing identifies Mistral as the organization.
- **Claimed result:** The authors report pretraining on 40,000 of 55,000 simulations and, on a mesh ten times finer than pretraining, about 3% relative error after fine-tuning with 18 times fewer simulations than training from scratch.
- **Evidence type:** Computational; finite-element simulation dataset spanning vehicle designs, materials, thicknesses, connectors, and mesh resolutions.
- **Caveat:** Results are surrogate predictions against simulation targets, not physical crash-test validation; the paper focuses on frontal crash simulation and domain transfer remains dependent on the training corpus and simulation fidelity.
- **Announcement type:** revision, revised 2026-12-23
- **Themes:** Computational & data methods

### 3. [RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories](https://arxiv.org/abs/2612.34082)
- **Abstract:** RealQ-Bench evaluates AI agents on 20 quantum-laboratory workflows, ranging from circuit compilation to measurement inference and calibration, using explicit resource constraints and verifiers.
- **Authors:** Xuanhe Zhou, Tianjie Hu, Xusheng Xu, Xiaoxiao Hu, Yukai Wu, et al.
- **arXiv:** `2612.34082v1` (published 2026-12-21T05:55:52Z; categories: `cs.AI`, `quant-ph`)
- **Evidence for ranking:** Collector score 8.374; Hugging Face Papers recorded 14 upvotes and the paper is cross-listed once into physics (components 8.124 and 0.25).
- **Claimed result:** Across 14 model-harness configurations and 308 scored runs, the mean overall score is 0.3109; the best overall configuration scores 0.5869, while the best mean over three inference tasks is only 0.2393.
- **Evidence type:** Computational benchmark built from seven simulated and 13 hardware-oriented workflows, including archived processor records and a transmon digital twin.
- **Caveat:** The authors note that archived records do not test response to live experimental drift, the digital twin reflects a particular transmon model, and instrument-control evaluation rests on one workflow and remains provisional.
- **Announcement type:** new submission
- **Themes:** Quantum information; Computational & data methods

### 4. [AstroWM: Recursive World Modeling for Astronomical Transient Forecasting](https://arxiv.org/abs/2612.24370)
- **Abstract:** AstroWM uses a recursive, time- and observing-configuration-aware memory model to forecast astronomical transients, and is evaluated on four Zwicky Transient Facility benchmark tasks.
- **Authors:** Jingyi Liu, Ge-Peng Ji, Yulian Wu, Chong-Chong He, Salman Khan, et al.
- **arXiv:** `2612.24370v1` (published 2026-12-14T18:59:32Z; categories: `astro-ph.IM`, `cs.AI`)
- **Evidence for ranking:** Collector score 7.993; Hugging Face Papers recorded 10 upvotes, the collector recorded two GitHub stars, and the work is cross-listed once into another category (components 7.194, 0.549, and 0.25).
- **Claimed result:** The authors report better performance than 21 baselines across four ZTF tasks and more stable latent-state evolution at longer forecast intervals.
- **Evidence type:** Computational forecast evaluated against Zwicky Transient Facility data.
- **Caveat:** This is benchmark forecasting, not a reported new transient discovery; the abstract does not establish prospective performance on live alerts or transfer to other surveys.
- **Announcement type:** new submission
- **Themes:** Astrophysics; Computational & data methods

### 5. [BambooSR: Super-Resolving Dark Matter Detection with Physics-Aware Implicit Neural Representation](https://arxiv.org/abs/2612.31909)
- **Abstract:** BambooSR reconstructs a continuous S2-light field from sparse PandaX-4T photomultiplier readings to improve event-position reconstruction, especially near the detector wall and inactive sensors.
- **Authors:** Xiaoyan Fan, Lin Gu, Youhui Yun, Chencheng Han, Xun Chen, et al.
- **arXiv:** `2612.31909v1` (published 2026-12-19T03:47:06Z; categories: `physics.ins-det`, `cs.AI`)
- **Evidence for ranking:** Collector score 7.707; Hugging Face Papers recorded 9 upvotes, the collector recorded two GitHub stars, and there is one cross-list (components 6.908, 0.549, and 0.25).
- **Claimed result:** On 5,583 real PandaX-4T Run 2 wall events, the authors report a 39.6% improvement in calibrated position-reconstruction resolution; training/evaluation also uses 112,890 paired readouts from photon-level simulation.
- **Evidence type:** Computational detector-reconstruction method, trained on photon-level simulations and evaluated on real PandaX-4T events.
- **Caveat:** This is a reconstruction result, not a dark-matter detection or demonstrated sensitivity gain; the simulation-derived training and the reported real-event sample bound what can be inferred.
- **Announcement type:** new submission
- **Themes:** Instrumentation & detectors; Computational & data methods

### 6. [Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806)
- **Abstract:** OLM infers governing equations from descriptions, sparse data, or examples, then combines a learned fast prediction with a classical solver correction across 30 PDE families.
- **Authors:** Juan Diego Toscano, Qile Jiang, George Em Karniadakis
- **arXiv:** `2612.22806v1` (published 2026-12-14T17:57:26Z; categories: `cs.LG`, `cs.AI`, `math.NA`, `physics.comp-ph`)
- **Evidence for ranking:** Collector score 6.557; Hugging Face Papers recorded 3 upvotes, Hacker News 2 points, and the paper has three cross-lists (components 4.159, 1.648, and 0.75).
- **Claimed result:** The authors report solver-corrected errors as low as 10^-11, identification of time-varying equations, recovery of unobserved coupled fields, and reconstruction of flows including a cylinder wake and cerebrospinal-fluid motion in a mouse.
- **Evidence type:** Computational method evaluated on PDE problems and experimental-flow reconstruction cases.
- **Caveat:** Solver precision is obtained after equation identification and classical correction; the abstract’s broad claims cover 30 equation families and do not by themselves establish reliability outside those tested settings.
- **Announcement type:** new submission
- **Themes:** Computational & data methods

### 7. [Astreon: Sensor-Agnostic Self-Supervised Learning for Multi-Band Astronomical Imaging](https://arxiv.org/abs/2612.45362)
- **Abstract:** Astreon learns wavelength-conditioned representations across variable filter sets and evaluates Rubin- and Roman-pretrained models on cross-survey galaxy tasks.
- **Authors:** Arnesh Batra, Karthik Gaur, Paras Balani, Ashutosh Ojha, Mywish Anand, et al.
- **arXiv:** `2612.45362v1` (published 2026-12-28T18:50:51Z; categories: `astro-ph.IM`)
- **Evidence for ranking:** Collector score 4.828, entirely from four Hugging Face Papers upvotes; the listed page was featured on 2026-12-30. No cross-list contribution was recorded.
- **Claimed result:** On Galaxy10, the authors report r-band-only linear-classifier accuracies of 74.1% for Astreon-Rubin and 74.6% for Astreon-Roman, compared with 61.4% for AION-1 Base.
- **Evidence type:** Computational representation learning using Rubin and Roman observations, with downstream evaluation on survey data.
- **Caveat:** The cited comparison is one downstream benchmark/configuration; the abstract does not establish uniform improvement across tasks, bands, or instruments.
- **Announcement type:** new submission
- **Themes:** Astrophysics; Computational & data methods

### 8. [BSM Atlas: Forces and Matter Beyond the Standard Model](https://arxiv.org/abs/2612.27739)
- **Abstract:** The BSM Atlas catalogs field content and related literature for beyond-Standard-Model theories, using AI-assisted extraction from hep-ph papers and providing a common format for further calculations.
- **Authors:** Davi Bastos Costa, James Evans, Chenhao Tan
- **arXiv:** `2612.27739v1` (published 2026-12-17T01:36:40Z; categories: `hep-ph`, `cs.AI`)
- **Evidence for ranking:** Collector score 2.676 from one Hugging Face upvote, one recorded GitHub star, and one cross-list (components 2.079, 0.347, and 0.25). The December 18 daily edition also placed it at rank 1; this continuity signal is separate from the monthly score.
- **Claimed result:** The authors report a catalog of 11,688 theories across 258 gauge algebras, extracted from 146,066 hep-ph papers, with 31,307 linked papers.
- **Evidence type:** Computational literature-mining dataset and theory catalog.
- **Caveat:** The catalog’s coverage and labels depend on automated extraction and classification; the scale of the corpus is not itself a validation of every entry or inferred literature statistic.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics; Computational & data methods

### 9. [Second moments of the nucleon helicity PDF from lattice QCD in the continuum limit](https://arxiv.org/abs/2612.48279)
- **Abstract:** A four-ensemble lattice-QCD calculation at approximately physical quark masses and pion mass gives continuum-extrapolated second moments of nucleon helicity parton distributions.
- **Authors:** C. Alexandrou, S. Bacchio, P. Jana, G. Koutsou, Y. Li, G. Spanoudes
- **arXiv:** `2612.48279v1` (published 2026-12-30T11:38:17Z; categories: `hep-lat`, `hep-ex`, `hep-ph`, `nucl-ex`, `nucl-th`)
- **Evidence for ranking:** Collector score 1.000 comes only from four cross-lists; no Hugging Face or Hacker News attention was recorded. The December 31 daily edition listed it at rank 1, a continuity signal rather than independent monthly attention.
- **Claimed result:** The authors report isovector and isoscalar moments of 0.1874(80)(60) and 0.1187(73)(50), respectively, in the MS-bar scheme at 2 GeV; strange and charm moments are consistent with zero.
- **Evidence type:** Computational lattice-QCD calculation using four twisted-mass ensembles and a continuum extrapolation at physical pion mass.
- **Caveat:** The quoted statistical and systematic errors are 0.0080/0.0060 and 0.0073/0.0050; continuum extrapolation and lattice-systematic control remain central to interpreting the agreement with phenomenological extractions.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics; Computational & data methods

## Trending Research Themes

- **AI as a physics-computation layer:** Crashtral learns from full-vehicle simulations, OLM identifies and solves PDEs, and BambooSR uses detector physics priors to reconstruct sparse light patterns. These are distinct tasks and datasets, not independent confirmations of one general-purpose model; each still needs domain-specific validation.
- **Astronomical data pipelines are becoming model-aware:** AstroWM forecasts ZTF transients while Astreon builds variable-band representations for Rubin and Roman survey data. Together they point to temporal forecasting and cross-instrument representation learning as two practical computational directions, not to new astronomical detections.
- **Quantum capability is being evaluated at both algorithmic and laboratory levels:** the elliptic-curve paper estimates multi-machine Shor execution, while RealQ-Bench measures agent performance across compilation, inference, and calibration workflows. One is a resource projection and the other a benchmark; neither demonstrates autonomous fault-tolerant quantum operation.
- **Large computational catalogs and first-principles calculations remain complementary:** BSM Atlas organizes possible theory space from literature, whereas the lattice-QCD helicity moments calculate a specific observable with controlled ensembles and uncertainties. Their shared computational character should not obscure the difference between catalog completeness and a numerical physics result.

## Open Problems and Research Directions

- **Open problem (author-stated):** RealQ-Bench’s archived records cannot establish how agents react to live hardware drift, and its digital twin reflects a specific transmon model. **Research direction (synthesis):** evaluate fixed objectives and resource budgets prospectively on live devices while varying drift and hardware setting (RealQ-Bench, 2612.34082).
- **Open problem (evidence limitation):** Crashtral’s reported gains are against simulation targets, while physical crash testing remains the external reference for crashworthiness. **Research direction (synthesis):** compare predictions with held-out physical tests and unseen geometries/material configurations before treating the model as an industrial substitute (Crashtral, 2612.04257).
- **Open problem (evidence limitation):** BambooSR learns from photon-level simulations and reports reconstruction improvement on a finite set of PandaX-4T wall events; this does not yet show improved dark-matter sensitivity. **Research direction (synthesis):** test calibration and downstream event-selection effects across independent runs and detector regions (BambooSR, 2612.31909).
- **Open problem (author-model dependency):** the cryptocurrency attack timing assumes fast-clock superconducting hardware and large primed fleets. **Research direction (synthesis):** quantify end-to-end fault-tolerant, networking, and priming overheads under realistic hardware constraints, rather than extrapolating the single-operation estimate directly to deployable attacks (2612.13694).
- **Open problem (author-reported uncertainty):** the lattice-QCD moments carry separate statistical and systematic errors and rely on continuum extrapolation from four lattice spacings. **Research direction (synthesis):** add finer-spacing and independent-action calculations to test the extrapolation and systematic budget (2612.48279).

## Notable shifts

The supplied daily rollup spans 20 editions dated December 2–31 and contains 159 distinct entries; every entry appeared once, so it identifies no recurring paper across editions. Two papers in this monthly ranking were already covered: BSM Atlas appeared December 18 at daily rank 1, and the lattice-QCD helicity-moment paper appeared December 31 at daily rank 1. Neither recurred in another daily edition. The rollup is continuity evidence only; monthly ordering above follows the monthly signal scores and scientific evidence.

## Takeaway

The month’s strongest measurable attention clustered around ambitious quantum-resource estimates and AI methods attached to concrete physics workflows, while the most directly quantitative physical result here is the lattice-QCD continuum calculation. Popularity signals are uneven and citation evidence was unavailable, so the ordering should be read as an inferred snapshot of attention—not a measure of correctness, importance, or consensus.

## Method and sources

- **Window and snapshot:** 2026-11-30T19:00:00Z to 2026-12-30T19:00:00Z; latest announcement batch 2026-12-31T01:00:00Z; report snapshot 2026-12-31T03:27:52Z. This is a monthly window, not a prior-batch daily report.
- **Scope:** physics.*, astro-ph.*, cond-mat.*, gr-qc, hep-ex, hep-lat, hep-ph, hep-th, nucl-ex, nucl-th, and quant-ph. The supplied collector signal file reports 5,015 pool entries, 21 with external attention, and an arXiv listing truncated at 5,000 because the window contained more. The collector checked the configured category corpus, but the truncation means complete category-by-category enumeration cannot be claimed.
- **Ranking:** Started with the supplied deterministic candidate pool and its scores. Collector component weights are HF upvotes 3.0, HN points 1.5, HN comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. Scores and observed signal values are given per paper. Cross-list-only score is not evidence of low scientific value. Semantic Scholar was unavailable in the supplied collection (HTTP 429), so citation totals and influential-citation evidence are absent rather than zero. No official arXiv trending chart exists.
- **Primary verification:** Each selected title, version, submission/revision date, category list, authors, and abstract was checked against the arXiv abstract/API record. The top three papers’ PDFs were also inspected for methods/results and caveats. The configured `web_extract` backend was search-only and could not extract pages; arXiv’s own abstract HTML/API and PDFs were used instead.
- **Attention sources:** Supplied monthly signal file `/home/yizhuan/.research/physics/monthly/arxiv-trending-physics-monthly-2026-12-30.signals.json`; Hugging Face Papers and Hacker News links are listed with the relevant signals above.
- **Continuity source:** `/home/yizhuan/.research/physics/monthly/arxiv-trending-physics-monthly-2026-12-31.rollup.json`; daily appearance counts and ranks are reported above, not folded into the monthly scores.
