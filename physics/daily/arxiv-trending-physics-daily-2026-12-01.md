# arXiv Physics — 1 December 2026: 12 notable papers

## Headline

Today’s batch contains 12 notable papers across chemical physics, gauge theory, biological inference, superconductivity, particle phenomenology, cosmology, and observational infrastructure. A shared pattern is using mathematical or computational tools to turn difficult physics questions into sharper inference or experimental strategies; this digest covers those methods, the possible signals, and their limits. This is an inferred ranking, not an arXiv trending chart: only one candidate had direct external-attention data, and citation evidence is limited because Semantic Scholar data were unavailable.

## Top papers (ranked)

### 1. [RxnPFN: Towards Universal Training-free Prediction of Reaction Properties from Enantioselectivity to Yield](https://arxiv.org/abs/2611.38505)
- **Abstract:** RxnPFN uses a frozen pretrained tabular network to predict asymmetric-reaction outcomes from reaction structure and measured context, reporting strong held-out performance across 15,226 published reactions.
- **Authors:** Jiaqing Xie, Yuxin Wang, Xiaopeng He, Ben Gao, Zihao Ye et al.
- **arXiv:** `2611.38505v1` (published 2026-11-28T04:24:44Z; categories: `cs.LG, physics.chem-ph`)
- **Evidence for ranking:** Collector score 3.546 (HF component 3.296; cross-list component 0.25); Hugging Face Papers showed 2 upvotes and 1 comment and featured it on 2026-12-01. This is the pool’s only direct external-attention signal; the rest of its placement is not evidence of broad popularity.
- **Claimed result:** The authors report pooled test R²=0.856 and 96.9% correct favored-enantiomer assignment in hydrogenations; adding four reactions from a withheld study reduced that study’s prediction error by two thirds.
- **Evidence type:** computational; benchmarked against 15,226 published asymmetric reactions, with withheld-study adaptation tests.
- **Caveat:** The authors report accuracy declines when entire ligand families, scaffolds, or publications are withheld, so transfer depends on proximity to training precedents.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Computational & data methods

### 2. [Area law for three-dimensional U(1) lattice gauge theory with the Wilson action at every coupling](https://arxiv.org/abs/2611.38488)
- **Abstract:** A mathematical proof establishes an area law for rectangular Wilson loops in three-dimensional U(1) lattice gauge theory with the Wilson action at every coupling.
- **Authors:** Tejasvi Singh Tomar
- **arXiv:** `2611.38488v1` (published 2026-11-28T03:52:22Z; categories: `math-ph, cond-mat.stat-mech, hep-lat, hep-th, math.PR`)
- **Evidence for ranking:** Collector score 1.0, entirely from 4 cross-list categories (cond-mat.stat-mech, hep-lat, hep-th, math.PR); no direct social-attention component was recorded. The accompanying Lean formalization and Zenodo supplementary proof scripts are concrete corroborating artifacts.
- **Claimed result:** The author proves confinement of static charges at every coupling, with a uniform finite-box area law and an explicit weak-coupling lower bound on string tension; corollaries cover specified subgroups of U(n) and related models.
- **Evidence type:** theoretical; rigorous multiscale and Peierls estimates, with the main theorem and selected corollaries formalized in Lean 4.
- **Caveat:** The theorem concerns the stated three-dimensional lattice models and action; it is a mathematical result, not an experimental observation or a continuum phenomenology measurement.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Particle, nuclear & high-energy physics

### 3. [Pachinko: Inferring founder-level outcomes of biological interventions from aggregate counts](https://arxiv.org/abs/2611.39213)
- **Abstract:** Pachinko derives calibrated-reference identities for recovering founder-level outcome distributions from aggregate biological counts, then studies their behavior in synthetic experiments.
- **Authors:** Shuoshuo Wang
- **arXiv:** `2611.39213v1` (published 2026-11-29T01:27:19Z; categories: `physics.bio-ph, math.PR, q-bio.PE, q-bio.QM, stat.ME`)
- **Evidence for ranking:** Collector score 1.0 from 4 cross-list categories; no direct HF or HN attention was recorded for this candidate. Its placement reflects unusually broad cross-listing and a specific inference method, not readership.
- **Claimed result:** The author gives two recovery identities—one under conditional-Poisson seeding and one allowing arbitrary seeding—and evaluates finite-sample behavior across 5,800 synthetic two-arm experiments.
- **Evidence type:** theoretical and computational; mathematical identification results plus synthetic experiments.
- **Caveat:** Identification requires independence between founders and a shared outcome distribution that does not change with exposure; the reported evaluation is synthetic, not a validation on biological intervention data.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Biophysics & soft matter, Computational & data methods

### 4. [Representations of Sklyanin-type algebras, the elliptic modular triple and the one-body quantum Ruijsenaars-van Diejen model](https://arxiv.org/abs/2611.39174)
- **Abstract:** The authors construct elliptic-difference-operator representations of Sklyanin-type algebras and an elliptic modular triple that yields three commuting one-body Ruijsenaars–van Diejen Hamiltonians.
- **Authors:** A. Mostovskii, A. Zotov
- **arXiv:** `2611.39174v1` (published 2026-11-29T00:14:29Z; categories: `math.QA, hep-th, math-ph, math.RT, nlin.SI`)
- **Evidence for ranking:** Collector score 1.0 from 4 cross-list categories (hep-th, math-ph, math.RT, nlin.SI); no direct external-attention score was recorded. The cross-subfield spread and explicit commuting-Hamiltonian construction support its placement among notable theory papers.
- **Claimed result:** The paper derives quadratic relations and deformed representations, then extends the known pair of commuting Ruijsenaars–van Diejen Hamiltonians to a triple with modularly transformed parameters.
- **Evidence type:** theoretical; algebraic construction of integrable quantum Hamiltonians.
- **Caveat:** The abstract establishes algebraic and integrability results; it does not report an experimental realization or numerical test of a physical system.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Particle, nuclear & high-energy physics

### 5. [Vortex Core-to-Soliton Conversion in a Mesoscopic Superconducting Grain](https://arxiv.org/abs/2611.39153)
- **Abstract:** A two-dimensional Ginzburg–Landau model predicts that weakening a resistive interface can move a vortex core in a superconducting grain to the boundary, where it converts continuously into an interfacial phase soliton.
- **Authors:** A. A. Golubov, M. Yu. Kupriyanov, M. M. Khapaev, A. S. Mel'nikov, V. S. Stolyarov
- **arXiv:** `2611.39153v1` (published 2026-11-28T23:19:46Z; categories: `cond-mat.supr-con, cond-mat.mes-hall, cond-mat.str-el, quant-ph`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories spanning superconductivity, mesoscopic transport, strong correlations, and quantum physics; no direct HF/HN signal was recorded. The predicted conversion connects vortex topology with Josephson-vortex behavior.
- **Claimed result:** The authors derive a near-transparent-interface stability threshold r₀*≈0.85 and, for small grains, a transition scale Γtr≈4/(3r₀); finite-field circular-cell calculations also find a tricritical change and hysteresis in larger grains.
- **Evidence type:** theoretical; two-dimensional Ginzburg–Landau theory with interface conditions derived from Usadel theory.
- **Caveat:** The analysis is near Tc and uses an idealized circular grain/interface; finite-field behavior is modeled with a circular-cell boundary condition.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Condensed matter & materials

### 6. [Feasibility study of extracting orbital angular momentum from elastic dijet and dihadron production at the EIC](https://arxiv.org/abs/2611.38527)
- **Abstract:** An EIC feasibility study uses polarized elastic dijet and dihadron pseudodata to test whether small-x quark and gluon orbital angular momentum distributions can be extracted from proton spin asymmetries.
- **Authors:** Brandon Manley, Daniel Adamiak, Nicholas Baldonado, G. Zardo Becker, Benjamin Kegerreis et al.
- **arXiv:** `2611.38527v1` (published 2026-11-28T05:04:25Z; categories: `hep-ph, hep-ex, nucl-ex, nucl-th`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories (hep-ph, hep-ex, nucl-ex, nucl-th overall); no direct external-attention score was recorded. The proposed EIC observable connects detector-level azimuthal correlations to proton spin structure.
- **Claimed result:** Fits combining projected EIC double-spin asymmetries with existing and projected DIS, SIDIS, and polarized-pp inputs indicate that EIC measurements could directly constrain small-x quark and gluon orbital angular momentum and reduce small-x helicity-PDF uncertainties.
- **Evidence type:** computational / forecast-proposal; small-x helicity formalism, generated EIC pseudodata, and global fits to existing plus projected data.
- **Caveat:** These are feasibility projections based on pseudodata and analysis assumptions, not measurements; the forecast depends on the assumed EIC data and fit framework.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Particle, nuclear & high-energy physics, Instrumentation & detectors

### 7. [Physics-Informed Neural Networks with Adaptive Kernel Correction for Solving Ill-Posed Fredholm Equations](https://arxiv.org/abs/2611.38198)
- **Abstract:** A pair of jointly trained physics-informed networks solves an ill-posed Fredholm inverse problem by reconstructing an energy spectrum while adaptively correcting uncertainty in the measurement kernel.
- **Authors:** Vasily Yu. Kozhevnikov, Victor F. Tarasenko, Andrey V. Kozyrev, Evgenii Kh. Baksht, Vladislav S. Igumnov
- **arXiv:** `2611.38198v1` (published 2026-11-27T19:19:12Z; categories: `physics.plasm-ph, physics.comp-ph, physics.data-an, physics.ins-det`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories across plasma physics, computation, data analysis, and instrumentation; no direct HF/HN attention was recorded. Its placement is supported by a concrete diagnostic application, not popularity.
- **Claimed result:** The authors report peak recovery on synthetic spectra with 10% random noise and substantial data sparsification, and apply the method to vacuum-diode attenuation data to infer multi-peak spectra including anomalous high-energy electrons.
- **Evidence type:** computational and experimental-data analysis; synthetic validation plus attenuation data from a nanosecond vacuum diode.
- **Caveat:** The inverse problem remains dependent on the empirical kernel and the reported experimental application is one diagnostic dataset; the abstract gives no uncertainty interval for the inferred spectral features.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Computational & data methods, Instrumentation & detectors, Plasma & fluid physics

### 8. [Data-taking strategy for dark-photon dark matter searches with FLASH and BabyIAXO](https://arxiv.org/abs/2611.38175)
- **Abstract:** A proposed sidereal-phase sampling and cavity-orientation strategy uses Earth’s rotation to recover dark-photon sensitivity in the planned FLASH and BabyIAXO axion experiments.
- **Authors:** Víctor Fonoll, Maurizio Giannotti, Giacomo Landini, Giuseppe Lucente, Federico Mescia et al.
- **arXiv:** `2611.38175v1` (published 2026-11-27T19:01:03Z; categories: `hep-ph, astro-ph.HE, hep-ex, physics.ins-det`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories (hep-ph, astro-ph.HE, hep-ex, physics.ins-det overall); no direct external-attention component was recorded. The paper supplies a specific, low-hardware-cost experimental strategy.
- **Claimed result:** The authors project that sampling each frequency at three or more evenly spaced sidereal phases, and orienting the cavity at 54.7° from Earth’s rotation axis where possible, improves kinetic-mixing sensitivity by about 10× for FLASH and 4× for BabyIAXO without hardware changes.
- **Evidence type:** forecast/proposal; sensitivity projections and data-taking/analysis strategy for planned resonant-cavity searches.
- **Caveat:** The gains are projected rather than measured and depend on the assumed polarization and implementation of the proposed sidereal sampling and orientation.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Particle, nuclear & high-energy physics, Instrumentation & detectors

### 9. [Fifteen years of the variable infrared sky with the WISE Transients Project (WTP): Processing architecture and public data release](https://arxiv.org/abs/2611.38160)
- **Abstract:** The WISE Transients Project reprocesses the mission’s time-resolved infrared observations with image subtraction to build a transient-alert catalog and long-baseline forced-photometry resource.
- **Authors:** Kishalay De, Robert Simcoe, Aaron M. Meisner, Megan Masterson, Lynne Hillenbrand et al.
- **arXiv:** `2611.38160v1` (published 2026-11-27T19:00:05Z; categories: `astro-ph.IM, astro-ph.GA, astro-ph.HE, astro-ph.SR`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories spanning infrared instrumentation, galaxies, high-energy sources, and stellar astrophysics; no direct social-attention score was recorded. The catalog-scale data product and injection/recovery characterization support its research utility.
- **Claimed result:** The authors report about 50 million alerts and 4.6 billion forced-photometry measurements, with injection/recovery tests giving 50% completeness at W1≈19.6 and W2≈18.8 AB mag and sub-0.05-arcsecond astrometry for brighter sources.
- **Evidence type:** observational survey-data processing and public data release; WISE/unWISE data with source-injection and recovery simulations.
- **Caveat:** Detection efficiency falls in crowded regions; the reported completeness limits and astrometric performance are characterized through simulations and vary with source brightness and density.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Astrophysics, Computational & data methods, Instrumentation & detectors

### 10. [Gravitational-Wave Fingerprints of White Dwarfs Ignited by Primordial Black Holes](https://arxiv.org/abs/2611.38144)
- **Abstract:** Hydrodynamical simulations predict distinct gravitational-wave signatures if an asteroid-mass primordial black hole ignites a white dwarf off-center and triggers a Type Ia supernova.
- **Authors:** Loris Del Grosso, Alexander Kusenko, Shing-Chi Leung, Surjeet Rajendran
- **arXiv:** `2611.38144v1` (published 2026-11-27T19:00:01Z; categories: `gr-qc, astro-ph.CO, astro-ph.HE, hep-ph`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-list categories across gravity, cosmology, high-energy astrophysics, and phenomenology; no direct HF/HN attention was recorded. The paper specifies a discriminating signal and instrument reach rather than claiming a detection.
- **Claimed result:** The authors predict an off-center-ignition GW memory about ten times stronger than for a central single-degenerate explosion, potentially detectable by DECIGO to roughly 280 kpc; they find the stochastic background undetectable even under an all-PBH-triggered Type Ia scenario.
- **Evidence type:** computational; hydrodynamical simulations and forecasted gravitational-wave signatures.
- **Caveat:** The signal is a model-dependent forecast for a specific ignition channel, not an observed event; the dark-matter implication is explicitly conditional on observing such an event and identifying the channel.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Cosmology & gravitation, Astrophysics

### 11. [Theorem for spin-1 photonic pairs and non-Abelian holonomy in Maxwell Hamiltonians](https://arxiv.org/abs/2611.38346)
- **Abstract:** A symmetry argument for Maxwell Hamiltonians establishes protected same-frequency, same-momentum pairs of spin-1 photons and predicts non-Abelian geometric phases under adiabatic evolution.
- **Authors:** Todd Van Mechelen, Wenbo Sun, Zubin Jacob
- **arXiv:** `2611.38346v1` (published 2026-11-27T22:59:59Z; categories: `physics.optics, cond-mat.mes-hall, quant-ph`)
- **Evidence for ranking:** Collector score 0.5 from 2 cross-list categories (cond-mat.mes-hall and quant-ph); no direct external-attention signal was recorded. The symmetry result links photonics with non-Abelian geometric control.
- **Claimed result:** The authors prove a photonic Kramers-type theorem from parity-time anti-commutativity and propose magnetoelectric media to give photon pairs an effective mass while preserving the degeneracy needed for non-Abelian holonomy.
- **Evidence type:** theoretical; symmetry analysis of Maxwell Hamiltonians and proposed magnetoelectric media.
- **Caveat:** The result is a theorem and proposed route to control; the abstract does not report an experimental realization of the symmetry-protected pairs or holonomy.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Quantum information

### 12. [Towards Control of High-Frequency Instabilities in Sequential-in-Time Neural PDE Solvers](https://arxiv.org/abs/2611.39241)
- **Abstract:** UVNG modifies a sequential-in-time natural-gradient neural PDE solver to suppress ultraviolet instabilities by penalizing changes in the mean squared spatial derivative.
- **Authors:** Mikhail Kuvakin, Luis Lehner, Di Luo, Huan Yang
- **arXiv:** `2611.39241v1` (published 2026-11-29T02:14:25Z; categories: `physics.comp-ph, cs.LG, gr-qc`)
- **Evidence for ranking:** Collector score 0.5 from 2 cross-list categories (cs.LG and gr-qc); no direct HF/HN attention was recorded. The paper addresses a specific numerical failure mode relevant to sequential PDE evolution.
- **Claimed result:** For anti-diffusion and Burgers shock-formation tests, the authors report that UVNG suppresses high-frequency artifacts and approximately halves relative error compared with a physics-informed neural network baseline.
- **Evidence type:** computational; modal analysis and numerical tests on anti-diffusion and Burgers equations.
- **Caveat:** The demonstrated comparisons are on two model problems; the method’s usefulness for ill-posed effective-field-theory or general-relativistic evolutions remains to be established.
- **Announcement type:** new submission, 2026-12-01
- **Themes:** Computational & data methods

## Trending Research Themes

- **Learning and inference for indirect or sparse measurements.** RxnPFN turns reaction records into context-sensitive outcome predictions, the Fredholm/PINN paper reconstructs spectra from attenuation data, and Pachinko studies recovery of founder outcomes from aggregate counts. These share an inference challenge, not a common dataset; the first two report empirical/benchmark tests while Pachinko’s evaluation is synthetic.
- **From theory to testable signals.** The EIC study forecasts orbital-angular-momentum constraints from double-spin asymmetries, the dark-photon paper proposes sidereal sampling to improve cavity sensitivity, and the white-dwarf/PBH study predicts a distinctive GW-memory signature. All are proposals or forecasts, not detections; they target different facilities and physical systems.
- **New tools for large-scale observation and measurement.** WTP processes WISE’s long-baseline infrared archive into alerts and forced photometry, while the PINN method targets indirect particle-beam spectroscopy. Among these selected works, WTP and the PINN paper are the clearest data-pipeline examples. Their instrumentation and analysis constraints are specific to their respective datasets.
- **Structural and symmetry-based theory.** The U(1) Wilson-action proof, Sklyanin/Ruijsenaars construction, vortex-to-soliton model, and spin-1 photonic theorem each use formal structure to constrain possible behavior, but concern distinct gauge, integrable, superconducting, and optical systems; they do not constitute independent confirmation of a shared result.

## Open Problems and Research Directions

- **Author-stated — reaction-model transfer:** RxnPFN reports declining accuracy when whole ligand families, scaffolds, or publications are withheld. A useful follow-up is to prospectively test uncertainty and calibration on campaigns deliberately chosen to be distant from its training precedents, then add measurements incrementally.
- **Author-stated — founder-level assumptions:** Pachinko requires founder independence and an exposure-invariant outcome distribution. Compare its aggregate-count estimates with experiments that also retain founder-level labels, and quantify bias when these assumptions are relaxed.
- **Author-stated — survey completeness:** WTP reports reduced detection efficiency in crowded regions. Injection/recovery tests stratified by crowding, brightness, and source type could better map catalog selection effects before comparing rates across environments.
- **Synthesis — forecast validation:** The EIC, FLASH/BabyIAXO, and PBH-triggered-supernova papers depend on projected data or simulations rather than detections. Follow-up work could stress-test their forecasts across detector response, background, model, and astrophysical parameter variations, then compare with commissioning or observed data when available.
- **Synthesis — inverse-kernel robustness:** The PINN spectrum reconstruction explicitly corrects empirical-kernel uncertainty but its abstract gives no uncertainty interval for inferred features. Validate on independent diode data with measured kernel perturbations and report uncertainty coverage for peak positions and amplitudes.

## Takeaway

Today’s most attention-backed candidate is RxnPFN, but the collector found only two Hugging Face upvotes and otherwise the ordering mostly reflects cross-listing and research-significance signals. The strongest physical through-lines are rigorous theory paired with concrete routes to measurement, plus data methods that expose the assumptions and selection effects behind inference; none of the proposals or forecasts should be read as an experimental discovery.

## Method and sources

- **Window:** daily arXiv announcement batch covering first submissions from 2026-11-27 19:00 UTC through 2026-11-30 19:00 UTC; announced 2026-12-01 at 01:00 UTC. This uses today’s batch, not a prior batch. Snapshot: 2026-12-01 03:13:29 UTC.
- **Archive scope:** physics group and major physics archives: `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`. The pre-collected signal file reports 252 arXiv records in the window; its candidate list contains 150 deduplicated papers. Selected entries were deduplicated by arXiv ID and their primary abstract pages were checked. Twelve records are new submissions.
- **Inferred ordering:** collector score and components were used as primary attention evidence, with checkable results, cross-list breadth, artifacts, and practical relevance used to order ties. The sole candidate with direct external attention is RxnPFN (2 Hugging Face upvotes, 1 comment); the remaining selected scores are driven by cross-listing. Zero scores or missing attention signals do not imply low scientific importance. No official arXiv trending chart exists.
- **Signal availability:** arXiv, Hugging Face, Hacker News, and arXiv metadata lookup sources were marked available in the collector file. Semantic Scholar returned an error for this collection, so citation counts and influential-citation signals could not be used; this is not treated as zero citations. No independent expert-coverage signal was used.
- **Primary sources:** arXiv abstract pages linked above; arXiv API metadata; pre-collected signals at `/home/yizhuan/.research/physics/daily/arxiv-trending-physics-daily-2026-12-01.signals.json`; Hugging Face Papers page for [RxnPFN](https://huggingface.co/papers/2611.38505); Zenodo Lean 4 and supplementary proof artifacts linked in the arXiv comment for the U(1) theorem.
- **Full-text limitation:** the top three arXiv PDFs downloaded, but this environment has no local PDF text extractor; PDF-section inspection was therefore not practical. Their summaries and paper-specific caveats above are based on verified arXiv abstracts and page metadata.
