# arXiv Physics — 10 December 2026 announcement batch

## Headline

Daily batch: 10 December 2026; 7 notable recent papers selected from the physics archives, spanning gravitational-wave instrumentation, JWST time-domain astrophysics, statistical mechanics, detector reconstruction, molecular simulation, quantum materials, and gravity. The main pattern is precise instrumentation and computational modelling linking physical theory to testable systems. Spoken agenda: two-cavity optics and young Orion worlds first, then self-avoiding walks, detector and molecular methods, quantum materials, and black-hole microstates. This is an inferred ordering, not an official arXiv trending chart; recent papers have limited citation evidence and the attention signals are sparse.

## Top papers (ranked)

### 1. [Complex-reflectivity measurement, mode mismatch, and back-reflection in serial optical cavities for gravitational-wave detectors](https://arxiv.org/abs/2612.13890)
- **Abstract:** The study examines how serial filter cavities affect frequency-dependent squeezing, using direct complex-reflectivity measurement rather than inferring the response from individual power scans.
- **Authors:** Jacques Ding, Liu Tao, Yuhang Zhao, Isander Ahrend, Michael Hartman, et al.
- **arXiv:** `2612.13890v1` (published 2026-12-08T19:17:34Z; categories: `physics.ins-det`, cross-lists: `astro-ph.IM, gr-qc, physics.optics, quant-ph`)
- **Evidence for ranking:** The signal pool reports `cross_lists=4` and `score=1.00` (entirely the 0.25-per-cross-list component); cross-lists: `astro-ph.IM, gr-qc, physics.optics, quant-ph`.
- **Claimed result:** The authors report direct two-tone heterodyne measurements on tabletop cavities; mode mismatch explains the non-factorizing response, while a spurious cavity from back-reflection causes asymmetric resonances.
- **Evidence type:** experimental; two tabletop Fabry–Perot cavities, two-tone heterodyne measurements, independent power scans, and FINESSE simulations.
- **Caveat:** A tabletop demonstration does not by itself establish performance in an operating gravitational-wave interferometer; the measurement depends on local-oscillator and probe mode matching, and some model overlap coefficients cannot be uniquely inferred from the reflectivity data alone.
- **Announcement type:** new submission, 2026-12-10 announcement batch
- **Themes:** Instrumentation & detectors, Quantum information

### 2. [Storms are Brewing in Orion: JWST Reveals Substellar Variability, Flares, Dippers, and Transiting Exomoon Candidates](https://arxiv.org/abs/2612.13877)
- **Abstract:** The authors present the first population-scale JWST/NIRCam time-domain survey of young substellar worlds in the Orion Nebula Cluster, covering several hundred sources over 36 hours.
- **Authors:** Mary Anne Limbach, Andrew Vanderburg, Matthew De Furio, Brooke Kotten, Melinda Soares-Furtado, et al.
- **arXiv:** `2612.13877v1` (published 2026-12-08T19:09:14Z; categories: `astro-ph.EP`, cross-lists: `astro-ph.GA, astro-ph.HE, astro-ph.IM, astro-ph.SR`)
- **Evidence for ranking:** The signal pool reports `cross_lists=4` and `score=1.00` (entirely the 0.25-per-cross-list component); cross-lists: `astro-ph.GA, astro-ph.HE, astro-ph.IM, astro-ph.SR`. The survey catalogue and unsaturated-source light curves are also released through the linked Zenodo record.
- **Claimed result:** The survey reveals roughly 25 substellar dipper candidates and about 10 flaring sources, while identifying transit-like events—including a candidate multi-moon system around STORM 58, not a confirmed exomoon detection.
- **Evidence type:** observational; 36 hours of JWST/NIRCam monitoring at 1.6 and 2.5 μm in the Orion Nebula Cluster, with the authors’ light-curve extraction and classification pipeline.
- **Caveat:** The transit and multi-moon interpretations remain candidates requiring confirmation; the monitoring baseline is 36 hours, masses depend on evolutionary models, and reduction of saturated sources is ongoing.
- **Announcement type:** new submission, 2026-12-10 announcement batch
- **Themes:** Astrophysics, Instrumentation & detectors

### 3. [Three-dimensional self-avoiding walks, restriction and conformal field theory](https://arxiv.org/abs/2612.14802)
- **Abstract:** The paper translates the restriction property of self-avoiding walks into field theory and uses it to constrain boundary operator product expansions.
- **Authors:** Denis Bernard
- **arXiv:** `2612.14802v1` (published 2026-12-09T11:21:46Z; categories: `cond-mat.stat-mech`, cross-lists: `hep-th, math-ph, math.PR`)
- **Evidence for ranking:** The signal pool reports `cross_lists=3` and `score=0.75` (entirely the 0.25-per-cross-list component); cross-lists: `hep-th, math-ph, math.PR`.
- **Claimed result:** The author conjectures a |sin(θ/2)|³ angular law for a walk visiting a small central ball; cubic-lattice simulations yield an exponent 3.00 ± 0.01 and support the off-centre conformal extension.
- **Evidence type:** theoretical and computational; field-theory/OPE analysis and Monte Carlo simulations of self-avoiding walks on the cubic lattice.
- **Caveat:** The single-power form at general angles is an assumption in three dimensions, not derived from a known symmetry argument; simulations support rather than prove the conjectures and are subject to finite-size effects.
- **Announcement type:** new submission, 2026-12-10 announcement batch
- **Themes:** Biophysics & soft matter, Condensed matter & materials, Computational & data methods

### 4. [Symmetry structure and geometry-agnostic supervised reconstruction of straw-tracker hit positions](https://arxiv.org/abs/2612.14440)
- **Abstract:** The authors analyze how timing and left-right symmetries constrain machine-learning reconstruction of straw-tracker hit positions, then test a geometry-agnostic approach on simulated Mu2e events.
- **Authors:** M. Faraz Samavat, Dalton G. Myers, Cole E. Kampa, Kenneth J. Heller
- **arXiv:** `2612.14440v1` (published 2026-12-09T06:38:16Z; categories: `physics.ins-det`, cross-lists: `cs.LG, hep-ex, physics.data-an`)
- **Evidence for ranking:** The signal pool reports `cross_lists=3` and `score=0.75` (entirely the 0.25-per-cross-list component); cross-lists: `cs.LG, hep-ex, physics.data-an`.
- **Claimed result:** On simulated conversion-electron tracks, removing start-time redundancy narrows the drift-direction core width by 9.7 ± 3.5%, while the event-context model puts 73.4 ± 2.0% of weighted hits on the correct drift side.
- **Evidence type:** computational; supervised reconstruction tested on simulated conversion-electron tracks in the Mu2e straw tracker across twelve trainings.
- **Caveat:** The reported performance is based on simulated tracks, not detector data; irreducible left-right ambiguity in a single straw means the result depends on using information from other event hits and a probabilistic loss.
- **Announcement type:** new submission, 2026-12-10 announcement batch
- **Themes:** Instrumentation & detectors, Computational & data methods

### 5. [Training on sampled conformations brings learned Poisson-Boltzmann solvation to molecular dynamics](https://arxiv.org/abs/2612.14467)
- **Abstract:** DynaPB is a learned correction to generalized Born solvation trained on Poisson–Boltzmann-labelled protein conformations, designed for molecular-dynamics forces and energy differences.
- **Authors:** Yongxian Wu, Junhao Liu
- **arXiv:** `2612.14467v1` (published 2026-12-09T07:08:10Z; categories: `q-bio.BM`, cross-lists: `cs.LG, physics.chem-ph, physics.comp-ph`)
- **Evidence for ranking:** The signal pool reports `cross_lists=3` and `score=0.75` (entirely the 0.25-per-cross-list component); cross-lists: `cs.LG, physics.chem-ph, physics.comp-ph`.
- **Claimed result:** Across 14 unseen peptides and proteins, the authors report closer conformational energy differences and forces than 11 generalized Born variants, energy conservation in short simulations, and a median 417× faster evaluation than serial PB on one CPU core.
- **Evidence type:** computational; molecular-dynamics benchmarks against numerical Poisson–Boltzmann solutions on 14 held-out peptide/protein systems, with GPU inference.
- **Caveat:** Validation covers 14 test systems and short simulations; the speed comparison is hardware- and implementation-dependent, and the reference standard is the numerical PB solution rather than experimental biomolecular measurements.
- **Announcement type:** new submission, 2026-12-10 announcement batch
- **Themes:** Biophysics & soft matter, Computational & data methods

### 6. [Excitonic Supersolidity Driven by Quantum Geometry](https://arxiv.org/abs/2612.14005)
- **Abstract:** The paper proposes that nontrivial band quantum geometry in electron–hole bilayers can support excitonic supersolidity and identifies candidate material platforms.
- **Authors:** Wangqian Miao, Mu-Yang Chen, Ambuj Jain, Binghai Yan, Chao-Xing Liu
- **arXiv:** `2612.14005v1` (published 2026-12-08T21:35:32Z; categories: `cond-mat.mes-hall`, cross-lists: `cond-mat.quant-gas, cond-mat.str-el, cond-mat.supr-con`)
- **Evidence for ranking:** The signal pool reports `cross_lists=3` and `score=0.75` (entirely the 0.25-per-cross-list component); cross-lists: `cond-mat.quant-gas, cond-mat.str-el, cond-mat.supr-con`.
- **Claimed result:** Their theoretical phase comparison finds Γ- and K-momentum supersolids with crystalline order and excitonic coherence, and proposes dual-gated rhombohedral graphene/TMD bilayers and charge-transfer heterostructures for tests.
- **Evidence type:** theoretical; analysis of exciton vacancies and competing phases in electron–hole bilayers with nontrivial band quantum geometry.
- **Caveat:** This is a theoretical proposal rather than an observed phase; realization depends on the model’s parameter regime and on experimental control of the proposed bilayer platforms.
- **Announcement type:** new submission, 2026-12-10 announcement batch
- **Themes:** Condensed matter & materials, Quantum information

### 7. [Nonlinear dynamics of black-hole microstates](https://arxiv.org/abs/2612.13853)
- **Abstract:** The study tests the nonlinear dynamical viability of black-hole microstate geometries through five-dimensional supergravity evolutions and constructs axion-dressed topological-star solutions.
- **Authors:** Alexandru Dima, Marco Melis, Paolo Pani
- **arXiv:** `2612.13853v1` (published 2026-12-08T19:01:03Z; categories: `gr-qc`, cross-lists: `astro-ph.HE, hep-ph, hep-th`)
- **Evidence for ranking:** The signal pool reports `cross_lists=3` and `score=0.75` (entirely the 0.25-per-cross-list component); cross-lists: `astro-ph.HE, hep-ph, hep-th`.
- **Claimed result:** The authors report that all known non-supersymmetric solitons sharing black-hole charges studied here are unstable, while certain axion-dressed topological stars are radially stable; predicted scalar bursts could generate a breathing-mode gravitational-wave signal.
- **Evidence type:** theoretical and computational; nonlinear numerical-relativity evolutions of five-dimensional solitons in supergravity, new solutions, and an analytic turning-point stability criterion.
- **Caveat:** The conclusions are specific to the studied five-dimensional supergravity solution families and assumptions; the gravitational-wave signature is a prediction, not an observed signal, and astrophysical formation remains open.
- **Announcement type:** new submission, 2026-12-10 announcement batch
- **Themes:** Cosmology & gravitation, Astrophysics, Computational & data methods

## Trending Research Themes

- **Precision instrumentation and reconstruction:** Two independent instrumentation papers address different constraints: direct complex-reflectivity diagnostics for serial filter cavities relevant to gravitational-wave squeezing (2612.13890), and symmetry-aware, geometry-agnostic reconstruction for simulated Mu2e straw-tracker hits (2612.14440). These are complementary developments, not mutual experimental confirmation.
- **Young substellar time-domain astronomy:** JWST/NIRCam monitoring of the Orion Nebula Cluster identifies variability, flares, dipper candidates, and candidate transits in planetary-mass objects (2612.13877). The accompanying catalogue/light curves make the survey reusable, but candidate occultations remain unconfirmed.
- **Statistical mechanics meets field theory:** A restriction property of self-avoiding walks is translated into boundary OPE predictions and tested by cubic-lattice Monte Carlo (2612.14802), linking polymer statistics, conformal ideas, and numerical tests.
- **Learned computational physics:** DynaPB targets forces and conformational energy differences rather than only single-structure energies in biomolecular simulation (2612.14467); the Mu2e reconstruction paper similarly uses symmetry and event context to constrain ML outputs (2612.14440). These are separate applications, not shared datasets.
- **Quantum geometry and gravity theory:** Quantum geometry motivates a proposed electronic excitonic supersolid (2612.14005), while nonlinear supergravity evolutions test whether black-hole microstate geometries are dynamically viable (2612.13853). Both are theory-led; neither reports an experimental detection.

## Open Problems and Research Directions

- **Author-stated — multi-cavity diagnostics:** The optical measurement depends on local-oscillator/probe mode matching, and its overlap coefficients are not all uniquely identifiable from reflectivity data alone (2612.13890). A useful next step, as a synthesis, is to test the diagnostic in an operational squeezed-light chain and compare against independent mode-matching measurements.
- **Author-stated — confirm young-companion candidates:** The Orion survey’s transit-like signals, including the proposed STORM 58 multi-moon system, require confirmation; the authors also report that saturated-source reduction is ongoing (2612.13877). Longer-baseline, repeated monitoring and follow-up analysis of the released light curves could test recurrence and rule out alternative variability.
- **Author-stated — 3D conformal structure:** The single-power angular law is assumed rather than derived in three dimensions, and the paper lists boundary theory/bootstrap questions (2612.14802). The authors suggest bootstrap constraints using regularity and probability positivity; larger lattice systems (R ≥ 128) and direct tests of the predicted boundary exponent are further checks.
- **Synthesis — transfer from simulated to physical systems:** The tracker result is demonstrated on simulated conversion-electron tracks (2612.14440), and DynaPB is benchmarked on 14 held-out systems and short trajectories (2612.14467). Testing across detector data-taking conditions and broader biomolecular systems/longer trajectories would probe whether the reported gains persist beyond the present evaluation regimes.
- **Author-stated / synthesis — realize theory proposals:** Excitonic supersolidity remains a proposed phase with candidate bilayers (2612.14005), while the predicted breathing-mode gravitational-wave signature of unstable microstates is unobserved and depends on supergravity models (2612.13853). Experiments should search for the proposed order and collective-mode signatures; gravitational-wave analyses can assess the predicted scalar-burst waveform without treating it as an expected detection.

## Takeaway

This batch’s strongest cross-archive signals are experimentally grounded instrumentation and a high-precision JWST survey, alongside computational methods aimed at realistic physical constraints. Several striking claims—especially candidate exomoons, an electronic supersolid, and microstate gravitational-wave signatures—remain preliminary, model-dependent, or unconfirmed.

## Method and sources

- **Window:** daily announcement batch covering 2026-12-08 19:00:00 UTC through 2026-12-09 19:00:00 UTC; announced 2026-12-10 at 01:00 UTC. Snapshot: 2026-12-10 03:12:52 UTC (signals generated); report prepared at approximately 03:13 UTC.
- **Scope:** arXiv Physics group: `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`. The collector returned 237 candidate records for the window. Selected papers’ arXiv abstract pages were verified; full arXiv HTML was also inspected for the first three.
- **Inferred ranking:** arXiv provides no official trending chart. The signal file reports zero candidates with external-attention signals (`with_attention: 0`); for selected papers, the available positive ranking component is cross-listing, weighted at 0.25 per cross-list. Thus the top two have `cross_lists=4`, score 1.00; the remaining five have `cross_lists=3`, score 0.75. Within equal scores, the ordering is an editorial tie-break based on concrete reported evidence and cross-field relevance, not a readership estimate. A zero score or absent engagement is not evidence of low scientific importance.
- **Sources:** signal file `/home/yizhuan/.research/physics/daily/arxiv-trending-physics-daily-2026-12-10.signals.json`; primary arXiv abstracts and HTML pages linked above. arXiv, Hugging Face, Hacker News, and arXiv lookup collection completed in the signal file. Semantic Scholar citation data were unavailable for this run; citation totals and momentum therefore do not contribute. No official arXiv readership/download statistic was used.
