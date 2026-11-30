# Physics on arXiv — monthly notable papers (announcement batch 2026-11-27)

**Headline.** The rolling monthly window contains 15 ranked papers, led by unusually high Hacker News discussion around a theoretical gravity construction and a modeled LEO radiation-belt scenario, followed by work on turbulence, scientific-AI evaluation, and experimental optics. Spoken agenda: gravity and orbital risk first; then datasets and AI-assisted analysis; finally instruments, particle results, and unresolved tests. This is an inferred ranking: arXiv supplies no official trending chart, and citation evidence for recent papers is limited.

**Window and snapshot.** 2026-10-28T19:00:00Z through 2026-11-27T19:00:00Z (30-day rolling interval). The latest included arXiv submission batch was dated 2026-11-27 and was announced at 2026-11-30T01:00:00Z. Attention snapshot: 2026-11-30T03:26:26Z.

## Top papers (ranked)

### 1. [An algebraic quantization of gravity from the null cone](https://arxiv.org/abs/2611.34924)
- **Abstract:** The author develops a background-independent quantization of four-dimensional vacuum general relativity from intersecting null cones and a finite-subregion observable algebra.
- **Authors:** Venkatesa Chandrasekaran
- **arXiv:** `2611.34924v1` (published 2026-11-25T18:58:55Z; categories: `hep-th`, cross-lists: `gr-qc`, `math-ph`)
- **Evidence for ranking:** Collector score 13.728; Hacker News story 50651863 had 268 points and 125 comments; 2 cross-lists.
- **Claimed result:** The author reports an absolutely convergent Lorentzian path-integral construction, a finite graviton-pair amplitude, black-hole entropy corrections, and recovery of the one-loop semiclassical Einstein equations.
- **Evidence type:** theoretical; canonical reduction and quantization of null-cone boundary data, with analytic consistency checks.
- **Caveat:** This is a formal construction for vacuum general relativity, not an empirical test; its finite-amplitude and entropy results depend on the stated boundary, state, and causal-diamond setup.
- **Announcement type:** new submission
- **Themes:** Cosmology & gravitation
### 2. [Effects of a Nuclear Detonation in Low Earth Orbit](https://arxiv.org/abs/2611.09827)
- **Abstract:** The authors model radiation-belt formation, satellite failure, collisions, and drag after an illustrative nuclear detonation in low Earth orbit.
- **Authors:** Zachary Petersen, Hong Qin, Sarah Thiele, Sébastien Philippe
- **arXiv:** `2611.09827v1` (published 2026-11-06T18:14:20Z; categories: `physics.soc-ph`, cross-lists: `astro-ph.EP`, `astro-ph.IM`)
- **Evidence for ranking:** Collector score 12.084; Hacker News story 50537120 had 109 points and 92 comments; 2 cross-lists. Independent coverage also appeared at Phys.org.
- **Claimed result:** For a 1-Mt South Atlantic scenario, the authors estimate about 98% of 13,300 modeled payloads disabled in a week in their central case and roughly 20 expected collisions over two years; these are scenario-model outputs, not observed outcomes.
- **Evidence type:** computational; coupled radiation-belt and orbital-population modeling using a January 2026 satellite catalogue and debris data.
- **Caveat:** Outcomes vary with electron-source duration, radiation tolerance, detonation location, collision-area assumptions, solar forcing, and the ten-year horizon; sub-10-cm debris and individual collision trajectories are not modeled.
- **Announcement type:** new submission
- **Themes:** Astrophysics, Instrumentation & detectors
### 3. [TurtLES: A Large-Scale Benchmark for Turbulent 3D Neural PDE Surrogates](https://arxiv.org/abs/2611.09567)
- **Abstract:** The authors release TurtLES, a 14-TB collection of simulated three-dimensional turbulent cylinder wakes, and benchmark neural operators on long autoregressive rollouts.
- **Authors:** Jarno Platenburg, Armand Kassaï Koupaï, Paola Cinnella, Patrick Gallinari
- **arXiv:** `2611.09567v1` (published 2026-11-06T15:07:53Z; categories: `physics.flu-dyn`, cross-lists: `cs.LG`)
- **Evidence for ranking:** Collector score 5.883; Hugging Face page https://huggingface.co/papers/2611.09567 recorded 4 upvotes and 3 comments; repository had 4 stars; 1 cross-list.
- **Claimed result:** Across 400 implicit-LES trajectories, the authors find long-horizon drift, small-scale spectral errors, and substantial inference cost; CALM-PDE is the most stable of four tested baselines.
- **Evidence type:** computational; high-fidelity implicit large-eddy simulations and neural-operator benchmarks on 400 trajectories of 400 time steps.
- **Caveat:** The corpus covers one transitional cylinder-wake regime; implicit LES is not DNS or experimental ground truth, and time subsampling and finite run lengths limit high-frequency and converged-statistics analyses.
- **Announcement type:** new submission
- **Themes:** Plasma & fluid physics, Computational & data methods
### 4. [Do Multimodal Models Decide Consistently on Equivalent Optical Spectra?](https://arxiv.org/abs/2611.00428)
- **Abstract:** The authors test whether multimodal models make consistent, appropriately abstaining decisions when the same measured optical spectra are represented in different ways.
- **Authors:** Ziyuan Wang, Genliang Zhu, Xiaobo Chen
- **arXiv:** `2611.00428v1` (published 2026-10-30T22:21:38Z; categories: `cs.LG`, cross-lists: `cs.CL`, `physics.optics`)
- **Evidence for ranking:** Collector score 5.675; Hugging Face page https://huggingface.co/papers/2611.00428 recorded 4 upvotes and 4 comments; repository had 1 star; 2 cross-lists.
- **Claimed result:** On silicon-metasurface and gold-nanoparticle spectra, changing representation shifted a model’s accuracy by as much as 41 percentage points; fine-tuning improved abstention but exposed a truncation shortcut that answerable truncation examples could mitigate.
- **Evidence type:** computational; controlled evaluation of model decisions on measured MOCLIP and gold-nanoparticle spectra with data-derived labels.
- **Caveat:** The results concern a bounded set of spectra, model configurations, and prompt/representation formats; generalization to other instruments, materials, and scientific tasks remains untested.
- **Announcement type:** new submission
- **Themes:** Atomic, molecular & optical physics, Computational & data methods
### 5. [HEP-Ex-Bench: Evaluating Agentic Performance in High Energy Physics Experiment Data Analyses with Sealed Worlds](https://arxiv.org/abs/2611.28194)
- **Abstract:** The authors propose a sealed-world benchmark that scores agent-produced high-energy-physics analyses against hidden datasets with injected signals and varied detector settings.
- **Authors:** Andrzej Novák, Yiyang Zhao, Dolores Garcia, Eric A. Moreno, Jeffrey Krupa, et al.
- **arXiv:** `2611.28194v1` (published 2026-11-20T15:11:36Z; categories: `physics.data-an`, cross-lists: `cs.AI`, `cs.LG`, `hep-ex`, `hep-ph`)
- **Evidence for ranking:** Collector score 4.845; Hugging Face page https://huggingface.co/papers/2611.28194 recorded 2 upvotes and 3 comments; repository had 2 stars; 4 cross-lists.
- **Claimed result:** Across four CMS-open-data tasks, the authors report the best tested agent at 60% of expert-reference score on average, with the next two systems at 38% and 31%.
- **Evidence type:** computational; four benchmark tasks built from CMS open data and evaluated on generated private test worlds with signal injection and detector-uncertainty variations.
- **Caveat:** The performance figures are benchmark- and model-version-specific, and four tasks cannot establish broad scientific reliability or replace expert review.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics, Computational & data methods
### 6. [In Situ Training of Optical Neural Networks by Coding Agents](https://arxiv.org/abs/2611.23875)
- **Abstract:** The authors introduce a coding-agent workflow that trains an optical neural network directly from camera measurements without a calibrated per-device digital model.
- **Authors:** Ilker Oguz, Colin Christian, Christophe Moser, Demetri Psaltis, Gordon Wetzstein
- **arXiv:** `2611.23875v1` (published 2026-11-18T05:29:13Z; categories: `physics.optics`, cross-lists: `cs.AI`, `cs.LG`)
- **Evidence for ranking:** Collector score 4.659; Hugging Face page https://huggingface.co/papers/2611.23875 recorded 3 upvotes and 2 comments; repository had 0 stars; 2 cross-lists.
- **Claimed result:** In the demonstrated classification and image-encoding tasks, the authors report performance above gradient-free search and approaching calibrated-model backpropagation at lower cost.
- **Evidence type:** experimental; in-situ training of optical hardware using measured probe images, compared with gradient-free and calibrated-model methods.
- **Caveat:** The claims are demonstrated on the reported optical setup and tasks; performance across device variation, scale, and model families remains to be established.
- **Announcement type:** new submission
- **Themes:** Atomic, molecular & optical physics, Computational & data methods
### 7. [A Reinforcement Learning Method to Navigate SMEFT Operator Space](https://arxiv.org/abs/2611.21439)
- **Abstract:** The author formulates exploration of Standard Model Effective Field Theory operator combinations as a reinforcement-learning search over many correlated observables.
- **Authors:** Jacky Kumar
- **arXiv:** `2611.21439v1` (published 2026-11-16T17:28:12Z; categories: `cs.LG`, cross-lists: `cs.AI`, `hep-ex`, `hep-ph`)
- **Evidence for ranking:** Collector score 4.595; Hugging Face page https://huggingface.co/papers/2611.21439 recorded 2 upvotes and 2 comments; repository had 2 stars; 3 cross-lists.
- **Claimed result:** In a 132-observable phenomenology setup, the learned policy constructs diverse multi-operator hypotheses that improve the global fit relative to the reported random-search baselines.
- **Evidence type:** computational; actor-critic reinforcement learning evaluated in a phenomenological environment spanning 132 observables.
- **Caveat:** Improved fits within this selected observable set do not establish new physics; conclusions depend on the likelihood, operator assumptions, and treatment of correlated measurements.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics, Computational & data methods
### 8. [automodel: A Skill for Agentic Model Discovery](https://arxiv.org/abs/2611.24347)
- **Abstract:** The authors present a portable coding-agent recipe for model discovery and demonstrate it through case studies including astrophysics.
- **Authors:** Marco Virgolin, Harry Desmond, Ester Bergantin, Giorgio Morales, John W. Sheppard, et al.
- **arXiv:** `2611.24347v1` (published 2026-11-18T12:43:45Z; categories: `cs.AI`, cross-lists: `astro-ph.CO`, `astro-ph.GA`, `cs.NE`)
- **Evidence for ranking:** Collector score 3.522; Hacker News story 50559940 had 3 points and 1 comment; 3 cross-lists.
- **Claimed result:** Across five application areas, including astrophysics, the authors report that commercial coding agents can identify models they judge scientifically relevant; the abstract does not present a new observational detection.
- **Evidence type:** computational; agent-assisted model-discovery case studies in astrophysics and four other application areas.
- **Caveat:** The evidence consists of selected case studies; independent validation, comparison with domain-specific discovery pipelines, and the robustness of the reported models require further assessment.
- **Announcement type:** new submission
- **Themes:** Astrophysics, Computational & data methods
### 9. [Evidence for the decay $B^0 \to μ^+ μ^-$ and improved measurements of the decay $B^0_s \to μ^+ μ^-$](https://arxiv.org/abs/2611.00230)
- **Abstract:** The LHCb collaboration reports single-experiment evidence for B0→μ+μ− and updated precision measurements of the B0s→μ+μ− branching fraction and effective lifetime.
- **Authors:**  LHCb collaboration, R. Aaij, M. Abdelfatah, A. S. W. Abdelmotteleb, C. Abellan Beteta, et al.
- **arXiv:** `2611.00230v2` (published 2026-10-30T18:11:34Z; revised 2026-11-13T11:50:42Z; categories: `hep-ex`)
- **Evidence for ranking:** Collector score 2.688; Hacker News story 50433975 had 5 points and 0 comments.
- **Claimed result:** Using 18 fb−1 of 13.6-TeV Run 3 data combined with Run 1 and Run 2 results, LHCb reports the first single-experiment evidence for B0→μ+μ−; all measurements are consistent with Standard Model expectations.
- **Evidence type:** experimental; proton-proton collision data collected by the LHCb Upgrade I detector during 2024–2025.
- **Caveat:** The B0 result is described as evidence from one experiment, not an observation or discovery; the reported measurements remain compatible with the Standard Model.
- **Announcement type:** revision (v2; updated 2026-11-13T11:50:42Z)
- **Themes:** Particle, nuclear & high-energy physics, Instrumentation & detectors
### 10. [Constraining Planet Nine with Pulsar Timing: Orbit Determination Method from the Acceleration, Jerk, and Snap of the Solar System Barycenter](https://arxiv.org/abs/2611.28471)
- **Abstract:** The authors develop a pulsar-timing method to infer a distant solar-system body’s orbit from the acceleration, jerk, and snap of the solar-system barycenter.
- **Authors:** Jackson D. Taylor, Emmanuel Fonseca, Joseph Glaser
- **arXiv:** `2611.28471v1` (published 2026-11-21T01:44:03Z; categories: `astro-ph.EP`, cross-lists: `astro-ph.HE`, `astro-ph.IM`)
- **Evidence for ranking:** Collector score 2.148; Hacker News story 50632561 had 2 points and 0 comments; 2 cross-lists.
- **Claimed result:** They show that cubic and quartic pulse-arrival-time variations are needed to uniquely constrain an otherwise unidentified body’s orbit, and validate the method by recovering literature-consistent masses for Uranus and Neptune.
- **Evidence type:** theoretical; orbit-determination method using pulsar spin-frequency and binary-orbit period derivatives, with Solar System test cases.
- **Caveat:** This is a proposed constraint method, not a Planet Nine detection; it requires long timing baselines and improved noise characterization, and lower-order derivatives leave degeneracies.
- **Announcement type:** new submission
- **Themes:** Astrophysics, Instrumentation & detectors
### 11. [Lunar laser ranging analyses of NGLR-1 data with PEP and prospects for MPAc: towards one millimeter range precision](https://arxiv.org/abs/2611.23393)
- **Abstract:** The authors analyze early lunar laser-ranging measurements from the NGLR-1 single-corner-cube retroreflector and assess prospects for millimeter-scale ranging.
- **Authors:** G. Bargiacchi, J. Chandler, N. Burzillà, R. Campagnola, L. Porcelli, et al.
- **arXiv:** `2611.23393v1` (published 2026-11-17T19:00:27Z; categories: `astro-ph.IM`, cross-lists: `astro-ph.CO`, `astro-ph.EP`)
- **Evidence for ranking:** Collector score 2.148; Hacker News story 50562376 had 2 points and 0 comments; 2 cross-lists.
- **Claimed result:** Using the Planetary Ephemeris Program on observations from APOL, Wettzell, and Grasse, they report improved time-of-flight precision over legacy arrays and motivate future millimeter-level measurements.
- **Evidence type:** observational; NGLR-1 lunar laser-ranging measurements analyzed with the Planetary Ephemeris Program.
- **Caveat:** This is an early analysis of one new reflector; millimeter precision is a prospective goal, and the expected performance of the future MPAc reflector is not yet an observation.
- **Announcement type:** new submission
- **Themes:** Cosmology & gravitation, Instrumentation & detectors
### 12. [Three Dimensional Structure of Jovian Polar Cyclones Revealed by Juno Microwave Radiometer](https://arxiv.org/abs/2611.21841)
- **Abstract:** The authors use Juno microwave observations to retrieve the thermal and ammonia structure beneath Jupiter’s northern circumpolar cyclones.
- **Authors:** Jiheng Hu, Yuan Lian, Cheng Li, Sushil K. Atreya, Leigh N. Fletcher, et al.
- **arXiv:** `2611.21841v1` (published 2026-11-16T19:58:59Z; categories: `astro-ph.EP`)
- **Evidence for ranking:** Collector score 2.079; Hacker News story 50549938 had 3 points and 0 comments.
- **Claimed result:** They infer stronger and deeper anomalies for five of eight cyclones and little microwave contrast for the central cyclone, suggesting the central vortex may differ dynamically from the surrounding cyclone lattice.
- **Evidence type:** observational; Juno Microwave Radiometer observations from May 2023 to May 2024 interpreted through retrieval modeling.
- **Caveat:** The vertical composition and temperature are retrieved rather than directly sampled; ammonia depletion and warm-core interpretations are degenerate, and the evidence comes from one instrument and observing interval.
- **Announcement type:** new submission
- **Themes:** Astrophysics, Plasma & fluid physics
### 13. [Generation of neutron Bessel beams](https://arxiv.org/abs/2611.24655)
- **Abstract:** The authors experimentally create neutron Bessel beams by imprinting conical and azimuthal phase gradients on neutron wavefronts.
- **Authors:** Owen Lailey, Dusan Sarenac, Nir Emelianenko, Charles W. Clark, David G. Cory, et al.
- **arXiv:** `2611.24655v1` (published 2026-11-18T15:56:56Z; categories: `physics.optics`, cross-lists: `physics.app-ph`)
- **Evidence for ranking:** Collector score 1.898; Hacker News story 50567118 had 2 points and 0 comments; 1 cross-list.
- **Claimed result:** They demonstrate zeroth-, third-, and sixth-order beams with control of orbital angular momentum and radial structure, and propose—but do not demonstrate—a neutron Bessel-grating interferometer.
- **Evidence type:** experimental; structured neutron wavefronts generated with a nanoscale conical phase gradient.
- **Caveat:** The interferometer and its predicted Gouy-phase control are proposals; applications to neutron scattering, decay, and orbital-angular-momentum characterization remain future work.
- **Announcement type:** new submission
- **Themes:** Atomic, molecular & optical physics, Instrumentation & detectors
### 14. [Where hurricanes get their spin: angular momentum versus kinetic energy](https://arxiv.org/abs/2611.24476)
- **Abstract:** The authors examine whether mesoscale rotational turbulence supplies tropical cyclones’ absolute angular momentum, using reconnaissance storm properties and ERA5 winds.
- **Authors:** Boris Galperin, Jun A. Zhang
- **arXiv:** `2611.24476v1` (published 2026-11-18T14:13:42Z; categories: `physics.flu-dyn`, cross-lists: `physics.ao-ph`)
- **Evidence for ranking:** Collector score 1.898; Hacker News story 50565174 had 2 points and 0 comments; 1 cross-list.
- **Claimed result:** They report a Coriolis-branch rotational spectrum over 12°–24°N and a decline in rotational content toward the equator, interpreting the pattern as consistent with a turbulence-sourced spin mechanism.
- **Evidence type:** observational; analysis of reconnaissance intensity categories and ERA5 western-Pacific wind fields.
- **Caveat:** The proposed angular-momentum source is an interpretation of observational spectra, not a demonstrated causal mechanism; the measured spectral coefficient is about one third of the theoretical value.
- **Announcement type:** new submission
- **Themes:** Plasma & fluid physics
### 15. [First Implementation and Characterization of a Fiber Amplifier in a Gravitational Wave Detector](https://arxiv.org/abs/2611.24465)
- **Abstract:** The authors report the first integration of a high-power fiber amplifier into Virgo’s gravitational-wave detector laser-injection system.
- **Authors:** Margherita Turconi, Marina Trad Nery, Rémi Soulard, Matthieu Gosselin, Piernicola Spinicelli, et al.
- **arXiv:** `2611.24465v1` (published 2026-11-18T14:05:33Z; categories: `physics.optics`)
- **Evidence for ranking:** Collector score 1.648; Hacker News story 50565171 had 2 points and 0 comments.
- **Claimed result:** The Virgo installation delivered a 130-W beam meeting the reported frequency-, power-, and pointing-noise requirements and operated for more than 17,000 hours.
- **Evidence type:** experimental; long-duration characterization and commissioning of a single-frequency fiber amplifier in Virgo.
- **Caveat:** The result demonstrates source operation and stabilization in Virgo’s injection system; it does not by itself establish improved detector sensitivity or performance in a future detector configuration.
- **Announcement type:** new submission
- **Themes:** Instrumentation & detectors, Cosmology & gravitation

## Trending Research Themes

- **AI and machine-learning tools are being tested against physical constraints rather than headline accuracy alone.** TurtLES (3) exposes temporal instability and spectral loss in turbulent-flow surrogates; the optical-spectrum audit (4) measures representation sensitivity and abstention shortcuts; HEP-Ex-Bench (5) evaluates workflows on sealed CMS-derived test worlds; and the SMEFT search (7) explores correlated operator combinations. These are distinct benchmarks and use cases, not independent confirmations of one result.
- **Agentic and machine-learning methods are being tied to concrete physical-modeling tasks.** The model-discovery recipe (8) reports case studies including astrophysics; the optical-network system (6) trains hardware from camera feedback; and HEP-Ex-Bench (5) tests analyses on sealed CMS-derived worlds. These are distinct demonstrations and benchmarks, not evidence of general autonomous scientific reliability.
- **New precision and structured-wave instrumentation spans widely separated regimes.** The papers report LHCb Run 3 rare-decay evidence (9), NGLR-1 lunar ranging (11), Juno microwave retrievals of Jupiter (12), neutron Bessel beams (13), and long-duration Virgo fiber-amplifier operation (15). These are separate facilities and measurements; their common instrumentation theme is not mutual confirmation.
- **Gravity and orbital dynamics connect formal theory to prospective measurement.** The null-cone quantization (1) is theoretical; pulsar timing for Planet Nine (10) is a proposed constraint method, not a detection; and lunar ranging (11) targets future tests of gravity. The modeled LEO detonation consequences (2) and Jupiter’s cyclone retrievals (12) add applied orbital and planetary-physics perspectives.

## Open Problems and Research Directions

- **Open problem — author-stated (2):** Electron release and trapping duration, spacecraft-specific shielding/tolerance, and collision cross-sections control important parts of the LEO scenario; the authors also exclude debris below 10 cm and limit collision evolution to a decade. **Research direction — synthesis:** track debris ions and satellite-specific shielding and tolerances, then extend population integrations with smaller fragments and longer-term orbital evolution.
- **Open problem — author-stated (3):** TurtLES covers transitional cylinder wakes only; implicit-LES trajectories are an approximation rather than DNS/experimental truth, and subsampling limits high-frequency content and converged statistics. **Research direction — synthesis:** extend the benchmark across geometries and Reynolds regimes, compare selected cases to DNS or measurements, and release longer trajectories for statistical diagnostics.
- **Open problem — synthesis from the formal scope of (1):** the null-cone construction is presented for vacuum general relativity and its checks are analytic, not empirical. **Research direction — synthesis:** test gluing and observable-algebra consistency in broader spacetime/matter settings and compare independent semiclassical observables beyond the reported one-loop checks.
- **Open problem — author-stated (10):** lower-order pulsar timing derivatives leave Planet Nine orbit degeneracies; the authors call for longer baselines and improved noise modeling. **Research direction — synthesis:** apply the jerk/snap framework to updated pulsar timing records and quantify how timing noise, binary parameters, and sky coverage affect allowed orbits.
- **Open problem — scope limitations and synthesis (4–8):** the results concern specific spectra and model configurations, four CMS tasks, demonstrated optical hardware, and selected case studies. **Research direction — synthesis:** test held-out instruments/materials and blinded physical cases, compare agent-discovered models with domain-specific baselines, and report uncertainty across model and device variants.

### Notable shifts

The daily roll-up covers 20 editions from 2026-11-02 to 2026-11-27. None of these 15 monthly attention-ranked papers appears in that roll-up; daily coverage therefore supplies continuity context, not a substitute ranking signal. The roll-up did feature other monthly-pool entries, including *Discovering formally verified quantum programs with AI* (2611.09822; Nov 9, rank 1) and *Parton Physics in the Schwinger Model from Matrix Product States* (2611.31749; Nov 25, rank 1), each once. Eleven daily entries recurred twice:

- `2611.27581` — Disentangling Lengthscales in Disordered Fracture (daily editions 2026-11-22, 2026-11-23; appeared 2 times; best daily rank 1).
- `2611.08152` — Non-Unitary Quantum Butterfly Effect: Theory and Experiment (daily editions 2026-11-05, 2026-11-06; appeared 2 times; best daily rank 1).
- `2611.18122` — Quantum phase estimation on a Rydberg quantum simulator (daily editions 2026-11-13, 2026-11-16; appeared 2 times; best daily rank 1).
- `2611.27584` — Bayesian Quantum Thermometry of Ultracold Gases with Non-Equilibrium Single-Atom Probes (daily editions 2026-11-22, 2026-11-23; appeared 2 times; best daily rank 2).
- `2611.08473` — Correlations and fluctuations of flow with event shape engineering in Pb-Pb and Xe-Xe collisions at the LHC (daily editions 2026-11-05, 2026-11-06; appeared 2 times; best daily rank 2).
- `2611.07426` — First broadband search for fixed-polarization dark photon dark matter with GigaBREAD (daily editions 2026-11-05, 2026-11-06; appeared 2 times; best daily rank 3).
- `2611.27955` — Molecular structure breaks universality in screening behavior of electrolyte solutions (daily editions 2026-11-22, 2026-11-23; appeared 2 times; best daily rank 3).
- `2611.23150` — oMEGACat-JWST I.: Project description and photometric data release (daily editions 2026-11-17, 2026-11-18; appeared 2 times; best daily rank 3).
- `2611.08488` — Provable circuit-level thresholds for non-abelian topological phases (daily editions 2026-11-05, 2026-11-06; appeared 2 times; best daily rank 4).
- `2611.23060` — Atomic-scale Imaging of Time Reversal Breaking Supercurrents in $\mathrm{Bi_2Sr_2CaCu_2O_8}$ (daily editions 2026-11-17, 2026-11-18; appeared 2 times; best daily rank 5).
- `2611.08481` — Joint analysis of the Macquart relation and the dispersion measure power spectrum: cross-covariance and redshift self-calibration (daily editions 2026-11-05, 2026-11-06; appeared 2 times; best daily rank 8).

### Takeaway

This month’s strongest measured attention in the supplied candidate pool concentrated on two high-discussion papers, while the wider set connects agentic analysis and machine learning to concrete tasks in turbulence, optics, and collider physics. The reported results range from formal theory and simulations to measurements; none should be read beyond its stated model, dataset, or experimental evidence.

### Method and sources

The window follows the supplied monthly signals file: 2026-10-28T19:00:00Z–2026-11-27T19:00:00Z, with the 2026-11-27 batch announced on 2026-11-30 at 01:00 UTC. Snapshot time is 2026-11-30T03:26:26Z. The candidate pool contains 5,009 records, including the 5,000 newest arXiv listings and attention-discussion additions; the arXiv listing is marked truncated because the window contained more than 5,000 papers. The configured categories were physics.*, astro-ph.*, cond-mat.*, gr-qc, hep-ex, hep-lat, hep-ph, hep-th, nucl-ex, nucl-th, and quant-ph. Candidate ranking starts from the supplied score and score components; weights are HF upvotes 3.0, HN points 1.5, HN comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. We preferred the strongest scored candidates that are materially within the physics corpus; the 15 entries are ordered by their supplied score. HN/Hugging Face attention values are current snapshot counts, not gains during the month. Zero attention is not evidence of low scientific importance.

All 15 selected IDs were checked against their arXiv abstract pages and the arXiv API for title, version, dates, author order, abstract, primary and cross-list categories, and available comments/journal/DOI metadata. PDF/HTML full text was inspected for the three leading papers where practical. The web_extract backend was unavailable for page extraction in this environment, so primary-page checks used direct arXiv page/API retrieval instead. Semantic Scholar citation data were unavailable for this run; no citation counts are used. Independent coverage was found for the LEO modeling paper at Phys.org. The continuity source is the supplied daily roll-up, with appearances, dates, and best daily ranks retained as reported.

Sources: [monthly signals](file:///home/yizhuan/.research/physics/monthly/arxiv-trending-physics-monthly-2026-11-27.signals.json), [daily roll-up](file:///home/yizhuan/.research/physics/monthly/arxiv-trending-physics-monthly-2026-11-30.rollup.json), [arXiv abstracts](https://arxiv.org/abs/2611.34924) and the linked abstract pages in each entry, [Hacker News story 50651863](https://news.ycombinator.com/item?id=50651863), [Phys.org coverage](https://phys.org/news/2026-11-nuclear-blast-cripple-satellite-earth.html).
