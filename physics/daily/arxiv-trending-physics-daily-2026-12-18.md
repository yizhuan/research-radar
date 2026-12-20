# Physics on arXiv — 18 December 2026 announcement batch

Eight notable recent papers span particle phenomenology, magnetized turbulence, quantum many-body theory, time-resolved experiments, and astrophysical inference. The most visible recurring pattern is the use of structured methods—symmetry constructions, numerical models, and time-resolved measurements—to expose dynamics that static or simplified analyses can miss. Spoken agenda: start with the only candidate carrying recorded non-cross-list attention, then move through turbulence and quantum matter before experiments and black-hole constraints. arXiv has no official trending chart; this is an inferred ordering, and the attention evidence is sparse with citation metrics unavailable for this snapshot.

## Top papers (ranked)

### 1. [BSM Atlas: Forces and Matter Beyond the Standard Model](https://arxiv.org/abs/2612.27739)
- **Abstract:** The authors introduce an AI-assisted atlas of beyond-Standard-Model gauge and matter contents, extracted from 146,066 hep-ph papers, cataloguing 11,688 theories across 258 gauge algebras.
- **Authors:** Davi Bastos Costa, James Evans, Chenhao Tan
- **arXiv:** `2612.27739v1` (published 2026-12-17 01:36:40 UTC; categories: `hep-ph`, `cs.AI`)
- **Evidence for ranking:** Signal-file score 2.676, the highest in the candidate set: Hugging Face Papers featured it on 18 Dec with 1 upvote and 2 comments; the linked code signal was 1 GitHub star. The score components are 2.079 for HF upvotes, 0.347 for code stars, and 0.250 for one cross-list. These are small engagement counts, not evidence of broad popularity.
- **Claimed result:** The authors report 11,688 distinct force-and-matter inventories from the hep-ph literature and demonstrate derived anomaly equations and renormalizable-operator counts.
- **Evidence type:** Computational; AI-assisted extraction and validation of field inventories from arXiv text, equations, and tables.
- **Caveat:** The atlas classifies field content rather than interactions or parameter choices; the authors describe a finer Lagrangian-level classification as future work, and topic tags rely on keyword matching.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Particle, nuclear & high-energy physics; Computational & data methods

### 2. [Inverse Kinetic-Energy Cascade in Periodic, Velocity-driven Weak Magnetohydrodynamic Turbulence](https://arxiv.org/abs/2612.27571)
- **Abstract:** Fourier-driven simulations show inverse transfer of perpendicular kinetic energy into the largest-scale global k-parallel-zero mode when finite-box ordering coincides with direct forcing of that mode.
- **Authors:** Jungyeon Cho, A. Lazarian
- **arXiv:** `2612.27571v1` (published 2026-12-16 21:53:50 UTC; categories: `astro-ph.HE`, `astro-ph.GA`, `astro-ph.SR`, `physics.flu-dyn`, `physics.plasm-ph`, `physics.space-ph`)
- **Evidence for ranking:** Signal-file score 1.000, entirely from the cross-list component (5 cross-lists; component 1.000). The paper's comment says accepted for ApJ publication. No HF or HN engagement is recorded for this candidate; cross-field reach, not measured readership, places it here.
- **Claimed result:** The authors find a transition interval around a few tenths in the box-to-cascade-length ratio for their sampled sequences, but say the sampling does not establish a universal threshold; removing direct forcing of the global zero-parallel-wavenumber velocity suppresses the inverse transfer.
- **Evidence type:** Computational; pseudospectral simulations of weak three-dimensional MHD turbulence in periodic domains, with multiple forcing scales and a reference run.
- **Caveat:** The transition is conditional on the forcing and finite-box setup. The authors leave the local-field structure, energy leakage, and condensate saturation mechanism unresolved.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Plasma & fluid physics; Astrophysics; Computational & data methods

### 3. [Continuous non-invertible symmetries in the Potts model](https://arxiv.org/abs/2612.29417)
- **Abstract:** The authors construct continuous families of non-invertible symmetries in the 1+1D Q-state Potts model for Q ≥ 4, including away from criticality and with disorder, and use them to show Hilbert-space fragmentation for Q ≥ 5.
- **Authors:** Arkya Chatterjee, Nathanan Tantivasadakarn
- **arXiv:** `2612.29417v1` (published 2026-12-17 18:57:02 UTC; categories: `cond-mat.str-el`, `cond-mat.stat-mech`, `hep-th`, `math.QA`, `quant-ph`)
- **Evidence for ranking:** Signal-file score 1.000, from the capped cross-list component (4 cross-lists). No HF or HN engagement is recorded for this candidate. Its broad condensed-matter, high-energy-theory, and quantum-physics cross-listing and concrete symmetry result support inclusion, not a popularity claim.
- **Claimed result:** Using quantum permutation groups, the authors construct conserved symmetry operators that account for excited-state degeneracies beyond the invertible S_Q symmetry and imply Hilbert-space fragmentation for Q ≥ 5.
- **Evidence type:** Theoretical; algebraic symmetry construction and analysis of Potts-chain Hamiltonians, including a disordered four-state example.
- **Caveat:** This is a theoretical result for specified Potts models; the paper does not report an experimental realization, and the explicit disorder example is for the four-state model.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Condensed matter & materials; Quantum information

### 4. [Imaging spin-glass formation one flip at a time](https://arxiv.org/abs/2612.29433)
- **Abstract:** Nondestructive imaging of a 15-spin cavity-mediated glass tracks an ultrametric hierarchy forming after the glass transition and then evolving through sparse single-spin flips across hundreds of driven, dissipative replicas.
- **Authors:** David Atri Schuller, Giulia Z. Socolof, Deven P. Bowman, Rin Kuroda, Surya Ganguli, et al.
- **arXiv:** `2612.29433v1` (published 2026-12-17 18:59:13 UTC; categories: `quant-ph`, `cond-mat.dis-nn`, `cond-mat.quant-gas`, `cond-mat.stat-mech`)
- **Evidence for ranking:** Signal-file score 0.750 from 3 cross-lists (component 0.750) spanning quantum physics and condensed-matter subfields. No HF or HN engagement is recorded; the direct, time-resolved measurement is a scientific-significance signal, not a popularity measure.
- **Claimed result:** The authors report that weakly constrained spins branch as occupied configurations form an ultrametric hierarchy, while a rigid backbone predicted from measured couplings does not branch after ordering.
- **Evidence type:** Experimental; nondestructive imaging of 15 cavity-mediated spins every 25 microseconds over hundreds of replicas during an approximately 10-millisecond lifetime.
- **Caveat:** The observation is in a small driven-dissipative system, so it does not by itself establish the same dynamics in equilibrium bulk spin glasses.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Condensed matter & materials; Quantum information

### 5. [Evidence of picosecond crystallization in gold](https://arxiv.org/abs/2612.27433)
- **Abstract:** The authors combine free-electron-laser pumping and ultrafast electron diffraction to report picosecond-scale ordering of liquid gold into a face-centered-cubic structure, with molecular-dynamics simulations associating the recovery with relaxation of structural stress.
- **Authors:** Emiliano Principi, Othmane Benhayoun, Carlo Spezzani, Mauro Trovo, Gabor Kurdi, et al.
- **arXiv:** `2612.27433v1` (published 2026-12-16 19:16:29 UTC; categories: `cond-mat.mtrl-sci`, `cond-mat.soft`, `physics.chem-ph`, `physics.optics`)
- **Evidence for ranking:** Signal-file score 0.750 from 3 cross-lists (component 0.750) spanning materials, soft matter, chemical physics, and optics. No HF or HN engagement is recorded; the reported time-resolved observation is the substantive inclusion signal.
- **Claimed result:** The authors report real-time observation of picosecond-scale face-centered-cubic ordering from the liquid phase, enabled by an ultrafast electron-diffraction scheme combining a free-electron-laser pump with an electron probe.
- **Evidence type:** Experimental, supported by computational molecular dynamics; ultrafast electron diffraction and a free-electron-laser pump.
- **Caveat:** The observation concerns gold under the reported ultrafast excitation protocol; the authors' proposed stress-relaxation mechanism is also supported by simulation, not established as universal crystallization behavior.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Condensed matter & materials; Instrumentation & detectors

### 6. [Constraints on dark photons from continuous wave superradiance searches](https://arxiv.org/abs/2612.27354)
- **Abstract:** The authors use a semi-analytical model of vector-boson clouds around Galactic black holes to translate existing continuous-wave upper limits into dark-photon constraints, accounting for cloud self-gravity and kinetic mixing.
- **Authors:** Masha Baryakhtar, Ella Henry, Cristina Mondino
- **arXiv:** `2612.27354v1` (published 2026-12-16 19:00:02 UTC; categories: `hep-ph`, `astro-ph.GA`, `astro-ph.HE`, `gr-qc`)
- **Evidence for ranking:** Signal-file score 0.750 from 3 cross-lists (component 0.750) across particle phenomenology, astrophysics, and gravitation. No HF or HN engagement is recorded; the link to existing LVK searches and a public analysis pipeline add scientific relevance, not measured popularity.
- **Claimed result:** Applying their framework to existing searches, the authors report exclusions spanning nearly a decade of vector-boson masses around 10^-13 eV for kinetic mixing below 10^-8 under stated Galactic black-hole population assumptions.
- **Evidence type:** Observational reanalysis with theoretical/computational modelling; existing LIGO–Virgo–KAGRA continuous-wave strain upper limits and a semi-analytical population model.
- **Caveat:** The constraint depends on uncertain Galactic black-hole demographics, including the assumed mass and spin distributions; it is a model-conditioned limit, not a detection.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Particle, nuclear & high-energy physics; Astrophysics; Cosmology & gravitation

### 7. [From local bubble nucleation to global conversion: real-time false-vacuum decay in three spatial dimensions](https://arxiv.org/abs/2612.28300)
- **Abstract:** Three-dimensional lattice simulations compare bubble-crossing and global-conversion times in thermal false-vacuum decay, finding that comparable rates can coexist with different growth delays and damping dependence.
- **Authors:** Haiyang Wang, Ligong Bian
- **arXiv:** `2612.28300v1` (published 2026-12-17 09:58:58 UTC; categories: `hep-lat`, `astro-ph.CO`, `hep-ph`, `hep-th`)
- **Evidence for ranking:** Signal-file score 0.750 from 3 cross-lists (component 0.750) across lattice theory, cosmology, phenomenology, and high-energy theory. No HF or HN engagement is recorded; inclusion is based on the cross-field connection and concrete comparison of simulation schemes.
- **Claimed result:** The authors find that cluster-crossing and global-conversion rates remain close across their Langevin temperature scan, while Hamiltonian crossing rates increase more steeply and reach about twice the Langevin rate at the highest sampled temperature.
- **Evidence type:** Computational; three-dimensional Langevin and Hamiltonian lattice dynamics, compared with a matched one-loop calculation.
- **Caveat:** The matched one-loop calculation substantially underestimates the Langevin rate at the reference renormalization scale; these are simulation results, not observations of cosmological vacuum decay.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Particle, nuclear & high-energy physics; Cosmology & gravitation; Computational & data methods

### 8. [New highly plausible black holes with luminous companions in Gaia DR4](https://arxiv.org/abs/2612.29369)
- **Abstract:** A search of Gaia DR4 epoch astrometry identifies six high-confidence dormant black-hole candidates with luminous companions, three of whose orbital solutions are independently supported by radial-velocity or pulsation-timing data.
- **Authors:** Tatiana Mouzykantskii, Zofia Kaczmarek, Vasily Belokurov
- **arXiv:** `2612.29369v1` (published 2026-12-17 18:44:26 UTC; categories: `astro-ph.GA`, `astro-ph.HE`, `astro-ph.SR`)
- **Evidence for ranking:** Signal-file score 0.500 from 2 cross-lists (component 0.500). No HF or HN engagement is recorded; the placement reflects cross-field reach plus a concrete catalogue-based search, not demonstrated broad attention.
- **Claimed result:** From 416,257 Gaia DR4 stars passing their selection, the authors identify six candidates with unseen companions above 5.4 solar masses at 99% confidence; three orbits receive independent support from Gaia radial velocities or δ Scuti pulsation timing.
- **Evidence type:** Observational; Gaia DR4 epoch astrometry, with radial-velocity and pulsation-timing checks for three systems and mock-data tests.
- **Caveat:** The authors call these candidates and state that the search is far from exhaustive; their injection tests recover about one third of injected black holes.
- **Announcement type:** new submission, announcement-batch date 2026-12-18
- **Themes:** Astrophysics; Computational & data methods

## Trending Research Themes

- **Many-body structure and symmetry:** The Potts-chain construction (2612.29417) and the cavity spin-glass measurement (2612.29433) address how hidden constraints organize quantum many-body states—one through non-invertible conserved operators, the other through directly imaged configuration dynamics. These are complementary theoretical and experimental lines, not confirmation of the same phenomenon.
- **Simulation-resolved nonequilibrium physics:** The weak-MHD cascade (2612.27571) and false-vacuum simulations (2612.28300) both show that finite-domain setup, driving, and evolution protocol affect the reported dynamics. They use different physical models and numerical schemes; this is a methodological parallel, not a shared result.
- **Time-resolved measurement:** Gold diffraction (2612.27433) and spin-glass imaging (2612.29433) track changes as they unfold rather than infer them only from static endpoints. The experiments concern distinct materials and observables.
- **Black holes as both targets and inference inputs:** The Gaia DR4 search (2612.29369) reports candidate stellar-mass black-hole binaries, while the dark-photon analysis (2612.27354) uses Galactic black-hole demographics to interpret gravitational-wave limits. These are independent studies; the Gaia candidates do not validate the superradiance constraints.
- **Computational mapping of theory space:** BSM Atlas (2612.27739) is an isolated infrastructure signal in this selection: it standardizes published field-content theories rather than reporting a new particle measurement.

## Open Problems and Research Directions

- **Open problem (authors' stated):** The MHD simulations do not determine the local-field structure, the rate of energy leakage from the global mode, or the mechanism fixing condensate saturation; the sampled transition does not establish a universal critical ratio (2612.27571). **Direction (synthesis):** test larger box and resolution ranges, alternative forcing, and local-field diagnostics to separate finite-domain effects from robust turbulence behavior.
- **Open problem (authors' stated/model-dependent):** The dark-photon limits are hindered by uncertainty in the Galactic black-hole population, and Gaia candidate searches remain incomplete (2612.27354, 2612.29369). **Direction (synthesis):** improve mass/spin and binary-population constraints, expand astrometric candidate searches, and rerun the public superradiance pipeline over those population uncertainties.
- **Open problem (authors' stated):** In the false-vacuum study, the matched one-loop calculation captures the qualitative temperature trend but substantially underestimates the Langevin rate (2612.28300). **Direction (synthesis):** test the rate discrepancy with systematic lattice-spacing/volume studies and alternative matching prescriptions before using the result in cosmological modelling.
- **Open problem (scope):** The spin-glass hierarchy is measured in a 15-spin driven-dissipative platform, while the gold crystallization result concerns one material and excitation protocol (2612.29433, 2612.27433). **Direction (synthesis):** extend system size and vary drive/temperature protocols to test which dynamical features persist beyond these specific realizations.
- **Open problem (theoretical scope):** The Potts result gives explicit constructions for particular model families but does not report an experimental realization (2612.29417). **Direction (synthesis):** identify spectroscopic or dynamical signatures of the additional degeneracies and fragmentation in controllable quantum simulators.

## Takeaway

This batch's most concrete contributions combine mathematical structure, simulations, and direct observation: a theory-space atlas, a finite-box MHD cascade, new Potts symmetries, and time-resolved matter dynamics. Several results remain conditional on a model, boundary/drive choice, or incomplete population sample; the attention data are too sparse to support a strong popularity claim.

## Method and sources

- **Window:** daily window 2026-12-16 19:00:00 UTC through 2026-12-17 19:00:00 UTC; announcement issued 2026-12-18 01:00:00 UTC. This is the prior 18 Dec announcement batch represented in the supplied daily signals, rather than a same-day 20 Dec batch.
- **Snapshot:** 2026-12-20 03:19:25 UTC. The supplied signals file was generated at 2026-12-20 03:17:14 UTC.
- **Coverage:** the collector's configured corpus covers `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`; its arXiv source status is `ok` with 577 records. The file has 150 candidate entries and reports one with external attention. All eight selected primary arXiv abstract pages were checked for title, authors, version/date, categories, and abstract; full-text arXiv HTML was inspected for the first three.
- **Inference:** ordering starts from the supplied candidate scores and their components, then uses cross-field relevance and concrete reported results to break ties. The sole candidate with recorded external engagement is the BSM Atlas listing. The other selected scores are based on cross-list components, not readership. A zero score or absent engagement is not evidence of low scientific importance.
- **Unavailable source:** the supplied collector reports Semantic Scholar citation and influential-citation data unavailable for this snapshot (HTTP 429). No citation totals or momentum claims are made. The collector reports Hugging Face and Hacker News source status as available, but the candidate array contains only the one recorded HF engagement signal and no HN engagement values for these selected papers.
- **Sources:** arXiv abstract pages linked in each heading; signal file `/home/yizhuan/.research/physics/daily/arxiv-trending-physics-daily-2026-12-18.signals.json`; Hugging Face Papers record for 2612.27739: https://huggingface.co/papers/2612.27739. The report calls the selection notable recent papers rather than a measured popularity ranking because attention signals are sparse.
