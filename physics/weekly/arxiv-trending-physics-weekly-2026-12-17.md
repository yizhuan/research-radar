# Physics arXiv Weekly — 2026-12-10 to 2026-12-17

## Headline

For the arXiv physics archives, this weekly window (2026-12-10 19:00 UTC–2026-12-17 19:00 UTC) yields 11 notable papers. A visible pattern is physics becoming more computationally tractable—from learned PDE solvers and complexity theory to quantum-hardware simulations—alongside precise experiments on driven matter. The short agenda: first the strongest observable attention signals, then cross-field results and the unresolved tests they invite. This ordering is inferred: arXiv publishes no official trending chart, and recent papers have limited citation evidence.

## Top papers (ranked)

### 1. [Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806)
- **Abstract:** The authors introduce a model that identifies and solves PDEs from text, sparse measurements, or examples, then uses a classical solver to refine predictions across 30 equation families.
- **Authors:** Juan Diego Toscano, Qile Jiang, George Em Karniadakis
- **arXiv:** `2612.22806v1` (published 2026-12-14 17:57:26 UTC; categories: `cs.LG`, `cs.AI`, `math.NA`, `physics.comp-ph`)
- **Evidence for ranking:** Highest signal score in the candidate pool (2.398; components: HN points 1.648, cross-lists 0.750); one Hacker News story had 2 points and the work has three cross-lists. This is modest discussion, not a broad popularity measure.
- **Claimed result:** The authors report solver-refined errors as low as 10⁻¹¹ and reconstructions of experimental cylinder-wake and mouse-brain cerebrospinal-fluid flows.
- **Evidence type:** Computational; tests span 30 PDE families and include reported reconstructions of experimental flow measurements.
- **Caveat:** The authors say coverage is limited to trained equation families and spectral methods can struggle with shocks or complex turbulence; equation identification from sparse data can remain ambiguous.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Computational & data methods; Plasma & fluid physics; Biophysics & soft matter

### 2. [The Three-Body Problem is Computationally Hard](https://arxiv.org/abs/2612.22767)
- **Abstract:** The paper proves a worst-case computational hardness result for predicting Newtonian three-body motion, including planar collision-free cases with rational inputs.
- **Authors:** Ilan Doron-Arad, Elchanan Mossel
- **arXiv:** `2612.22767v1` (published 2026-12-14 17:40:07 UTC; categories: `cs.CC`, `math-ph`, `physics.class-ph`)
- **Evidence for ranking:** Second-highest signal score (2.148; components: HN points 1.648, cross-lists 0.500); one Hacker News story had 2 points and the paper is cross-listed into two physics/math-physics areas.
- **Claimed result:** The authors prove PSPACE-hardness and show that, in general, efficient algorithms cannot approximate inter-body distances even within an exponentially large factor; the proof was formally verified in Lean.
- **Evidence type:** Theoretical; a computational-complexity reduction for Newtonian point-mass dynamics, with formal verification.
- **Caveat:** This is a worst-case theorem for a defined input model; it does not establish that typical astronomical systems are computationally intractable at useful precision.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Computational & data methods; Astrophysics

### 3. [The Information Content of Network Dynamics across Scales](https://arxiv.org/abs/2612.18667)
- **Abstract:** The authors combine network coarse-graining with information theory and report that coarser descriptions can improve predictability while making network reconstruction harder.
- **Authors:** Cosimo Agostinelli, Bernardo Pereira, Alain Barrat, Giovanni Petri
- **arXiv:** `2612.18667v1` (published 2026-12-11 15:16:32 UTC; categories: `cond-mat.stat-mech`, `cond-mat.dis-nn`, `physics.soc-ph`)
- **Evidence for ranking:** Third-highest signal score (1.540; components: HN points 1.040, cross-lists 0.500); one Hacker News story had 1 point and the paper is cross-listed across statistical mechanics, network science, and social physics.
- **Claimed result:** Using neural-activity data, network-process models, and Gaussian-process analysis, the authors report emergent causal decoupling/downward causation and a predictability–reconstruction trade-off under coarse-graining.
- **Evidence type:** Computational; empirical neural time series plus simulated network processes and analytical Gaussian-process calculations.
- **Caveat:** The authors report that reconstructability depends on scale and observation length; the apparent trade-off weakens with longer time series, so it is not a universal fixed limit.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Biophysics & soft matter; Computational & data methods; Condensed matter & materials

### 4. [Inverse Kinetic-Energy Cascade in Periodic, Velocity-driven Weak Magnetohydrodynamic Turbulence](https://arxiv.org/abs/2612.27571)
- **Abstract:** Fourier-driven simulations show that perpendicular velocity can transfer energy inversely and accumulate at the box scale when finite-box ordering is accompanied by forcing of a long-parallel-coherence mode.
- **Authors:** Jungyeon Cho, A. Lazarian
- **arXiv:** `2612.27571v1` (published 2026-12-16 21:53:50 UTC; categories: `astro-ph.HE`, `astro-ph.GA`, `astro-ph.SR`, `physics.flu-dyn`, `physics.plasm-ph`, `physics.space-ph`)
- **Evidence for ranking:** Signal score 1.000 with a cross-list-only component (1.000); the candidate records five cross-lists. Daily continuity: featured on 2026-12-18 at daily rank 1 (one appearance).
- **Claimed result:** The authors find an inverse transfer in the global k_parallel=0 velocity component and overlapping transition intervals at L_box/L_cas of order a few tenths.
- **Evidence type:** Computational; Fourier-driven numerical simulations of weak three-dimensional MHD turbulence.
- **Caveat:** The paper states that its sampling does not establish a universal critical value and that the transition also depends on forcing; the periodic-box result is not an observational detection.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Plasma & fluid physics; Astrophysics

### 5. [Observing many-body dynamics of a 3+1D lattice gauge theory on a quantum computer](https://arxiv.org/abs/2612.25299)
- **Abstract:** The authors simulate a 3+1D Z₂ lattice gauge theory with dynamical matter on a trapped-ion processor and report different real-time recovery/decay behavior for electric strings and magnetic membranes.
- **Authors:** Umberto Borla, Naïm E. Mackel, Kaidi Xu, Sheng-Hsuan Lin, Kevin Hémery, et al.
- **arXiv:** `2612.25299v1` (published 2026-12-15 19:00:02 UTC; categories: `quant-ph`, `cond-mat.quant-gas`, `cond-mat.str-el`, `hep-lat`, `nucl-th`)
- **Evidence for ranking:** Signal score 1.000 from four cross-lists; the multi-archive placement links quantum information, condensed matter, and lattice/high-energy physics. No external-attention points were recorded for this candidate.
- **Claimed result:** On Quantinuum Helios, the authors encode a 4×4×2 matter lattice in 96 link qubits and report that quenched electric strings partly recover length while magnetic membranes do not; separate quenches show string breaking and membrane puncturing.
- **Evidence type:** Experimental quantum simulation; trapped-ion processor, 512 two-qubit gates in 16 layers per added time step, with a 2+1D control.
- **Caveat:** The result concerns a finite lattice and a Z₂ model on a particular processor; it is not a direct observation of cosmic strings or of a continuum gauge theory.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Quantum information; Particle, nuclear & high-energy physics; Condensed matter & materials

### 6. [Continuous non-invertible symmetries in the Potts model](https://arxiv.org/abs/2612.29417)
- **Abstract:** The authors construct continuous families of non-invertible symmetries in the 1+1D Q-state Potts model and use them to identify excited-state degeneracies and Hilbert-space fragmentation.
- **Authors:** Arkya Chatterjee, Nathanan Tantivasadakarn
- **arXiv:** `2612.29417v1` (published 2026-12-17 18:57:02 UTC; categories: `cond-mat.str-el`, `cond-mat.stat-mech`, `hep-th`, `math.QA`, `quant-ph`)
- **Evidence for ranking:** Signal score 1.000 from four cross-lists, including hep-th and quant-ph; its position among score-1 candidates reflects the cross-subfield footprint, not measured discussion.
- **Claimed result:** The authors show these symmetries commute with the Hamiltonian away from criticality and with disorder, and imply Hilbert-space fragmentation for Q≥5.
- **Evidence type:** Theoretical; symmetry construction using quantum permutation groups and analysis of the 1+1D Potts model.
- **Caveat:** The claims are model-specific (Q≥4 for the symmetry construction and Q≥5 for fragmentation); the abstract reports no experimental realization.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Condensed matter & materials; Quantum information; Particle, nuclear & high-energy physics

### 7. [Machine-learned molecular dynamics on a photonic processor](https://arxiv.org/abs/2612.18783)
- **Abstract:** The authors run machine-learned molecular dynamics on a photonic processor and report that its analog precision preserves selected molecular observables within the CPU model's statistical noise.
- **Authors:** Pascal Friederich
- **arXiv:** `2612.18783v1` (published 2026-12-11 16:26:32 UTC; categories: `physics.comp-ph`, `cond-mat.mtrl-sci`, `cs.ET`, `cs.LG`, `physics.chem-ph`)
- **Evidence for ranking:** Signal score 1.000 from four cross-lists; inclusion is supported by its hardware-and-physical-simulation bridge, not by a recorded social-attention or citation count.
- **Claimed result:** For proton transfer, lithium diffusion, and a ring-closing reaction, the authors report CPU-comparable structures, dynamics, and free energies; speedups of several-fold to over an order of magnitude are projected for future whole-network photonic processors.
- **Evidence type:** Experimental; molecular-dynamics workloads evaluated on a commercially available photonic processor and compared with CPU evaluation.
- **Caveat:** The chain-rule-amplified products remain on the CPU in the reported setup, and the larger speedups are future-throughput projections rather than end-to-end measured gains.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Computational & data methods; Condensed matter & materials; Atomic, molecular & optical physics

### 8. [High-Permeability Magnetic Materials as Transducers of Exotic Fields](https://arxiv.org/abs/2612.23521)
- **Abstract:** A quasistatic linear-response model predicts how high-permeability magnetic shells could convert spin-coupled exotic fields into detectable Maxwell magnetic fields.
- **Authors:** Yiwei Huang, Chunlong Li, Yu Zhang, Fei Xue
- **arXiv:** `2612.23521v1` (published 2026-12-15 01:08:06 UTC; categories: `hep-ph`, `astro-ph.CO`, `hep-ex`, `physics.atom-ph`, `physics.ins-det`)
- **Evidence for ranking:** Signal score 1.000 from four cross-lists across particle phenomenology, cosmology, experiment, atomic physics, and instrumentation. Daily continuity: covered on 2026-12-16 at daily rank 1 (one appearance).
- **Claimed result:** The authors derive a spherical-shell response and high-permeability scaling, including an optimum cavity radius near four interaction ranges under the stated source-distance condition.
- **Evidence type:** Theoretical; quasistatic linear-response calculation for spin-dominated materials and finite-range monopole–dipole coupling.
- **Caveat:** This is a modeled transduction proposal, not a dark-matter or fifth-force measurement; the scaling assumes the stated idealized shell and high-permeability regime.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Instrumentation & detectors; Particle, nuclear & high-energy physics; Atomic, molecular & optical physics

### 9. [Associated production of a vector boson and an identified hadron at NNLO in QCD](https://arxiv.org/abs/2612.26497)
- **Abstract:** The paper develops a phase-space-slicing calculation for Z/W boson production with an identified hadron at next-to-next-to-leading order in QCD.
- **Authors:** Shen Fang, Jun Gao, Ding Yu Shao, Bin Zhou
- **arXiv:** `2612.26497v1` (published 2026-12-16 12:41:55 UTC; categories: `hep-ph`, `hep-ex`, `hep-th`, `nucl-ex`, `nucl-th`)
- **Evidence for ranking:** Signal score 1.000 from four cross-lists spanning high-energy and nuclear theory/experiment; no separate social-attention signal was recorded for this paper.
- **Claimed result:** For Z-tagged charged hadrons at the LHC, the authors report a harder transverse-momentum spectrum and over threefold lower scale dependence at large transverse momentum, providing NNLO inputs for joint parton-distribution and fragmentation-function fits.
- **Evidence type:** Theoretical; perturbative NNLO QCD calculation for proton–proton collisions, with LHC observables as the target application.
- **Caveat:** The result is a perturbative prediction, not a new measurement; the reported scale-dependence reduction does not eliminate perturbative or fragmentation-model dependence.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Particle, nuclear & high-energy physics; Computational & data methods

### 10. [Imaging spin-glass formation one flip at a time](https://arxiv.org/abs/2612.29433)
- **Abstract:** The authors track a cavity-mediated spin glass and report how a hierarchical configuration structure forms and changes through individual spin flips.
- **Authors:** David Atri Schuller, Giulia Z. Socolof, Deven P. Bowman, Rin Kuroda, Surya Ganguli, et al.
- **arXiv:** `2612.29433v1` (published 2026-12-17 18:59:13 UTC; categories: `quant-ph`, `cond-mat.dis-nn`, `cond-mat.quant-gas`, `cond-mat.stat-mech`)
- **Evidence for ranking:** Signal score 0.750 from three cross-lists; this is a broader cross-field signal than most candidates at that score, with no recorded HN or citation attention.
- **Claimed result:** The authors nondestructively image 15 spins every 25 microseconds across hundreds of replicas, finding that a hierarchy appears after the driven glass transition and evolves through sparse single-spin flips.
- **Evidence type:** Experimental; time-resolved imaging of a cavity-mediated spin glass over a roughly ten-millisecond lifetime.
- **Caveat:** The observed system has 15 spins and is driven and dissipative; extrapolation to larger or equilibrium spin glasses remains open.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Quantum information; Condensed matter & materials

### 11. [Evidence of picosecond crystallization in gold](https://arxiv.org/abs/2612.27433)
- **Abstract:** The authors report real-time observation of liquid gold arranging into a face-centered-cubic crystal on a picosecond timescale, supported by molecular-dynamics simulations.
- **Authors:** Emiliano Principi, Othmane Benhayoun, Carlo Spezzani, Mauro Trovo, Gabor Kurdi, et al.
- **arXiv:** `2612.27433v1` (published 2026-12-16 19:16:29 UTC; categories: `cond-mat.mtrl-sci`, `cond-mat.soft`, `physics.chem-ph`, `physics.optics`)
- **Evidence for ranking:** Signal score 0.750 from three cross-lists; the work also appeared in the 2026-12-18 daily edition at rank 3 (one appearance), a continuity signal rather than an added weekly attention score.
- **Claimed result:** Using a free-electron-laser pump and electron probe, the authors report picosecond-scale crystalline ordering; their simulations associate recovery with a sub-THz acoustic mode during structural-stress relaxation.
- **Evidence type:** Experimental plus computational; ultrafast electron diffraction and large-scale molecular-dynamics simulations.
- **Caveat:** The reported system is laser-excited gold under a specific transient condition; the abstract gives no uncertainty estimate or evidence that the timescale generalizes to other metals.
- **Announcement type:** new submission; batch date not separately recorded in the checked sources.
- **Themes:** Condensed matter & materials; Instrumentation & detectors; Computational & data methods

## Trending Research Themes

- **Learned and hybrid computation for physical systems.** The OLM (1) couples equation identification to classical PDE refinement; photonic molecular dynamics (7) tests whether analog hardware errors are tolerable in iterative atomistic workloads; network coarse-graining (3) explores what information is retained across scales. These papers connect machine learning to physical constraints rather than treating prediction as a standalone benchmark.
- **Quantum hardware as a probe of many-body dynamics.** The trapped-ion 3+1D gauge-theory experiment (5) resolves differences between string- and membrane-like excitations, while the cavity spin-glass experiment (10) tracks ultrametric organization through individual flips. These are distinct platforms and systems, not independent confirmation of one result.
- **Multiscale dynamics and collective organization.** Network-scale information (3), weak-MHD inverse transfer (4), and Potts-model symmetries (6) each show how coarse or collective degrees of freedom can alter interpretation—information flow, energy transfer, or degeneracy structure—using different analytical and computational tools.
- **Ultrafast probes and transduction proposals.** The gold crystallization study (11) uses free-electron-laser pump/electron-probe diffraction to observe a fast structural transformation; the high-permeability-shell paper (8) is a theoretical detector concept, not an experimental signal. Both underscore how instrumentation and material response shape what can be measured.
- **Weekly continuity with daily editions.** The daily rollup already featured the MHD inverse-cascade paper (4; Dec 18, rank 1), the exotic-field transducer proposal (8; Dec 16, rank 1), and gold crystallization (11; Dec 18, rank 3). Each appeared once in the rollup. Across all 36 rollup entries, every paper appeared once, so none recurred across the four available daily editions.

## Open Problems and Research Directions

- **Author-stated — OLM coverage and representation (1):** The authors identify the trained-family boundary and spectral difficulty with shocks/turbulence. A useful next test is expanding equation families and comparing alternative local or piecewise bases on out-of-family, shock-containing, and turbulent flows, while measuring equation-identification uncertainty from sparse data.
- **Synthesis — practical relevance of three-body hardness (2):** The theorem is worst-case. Characterizing average-case prediction cost over physically motivated initial-condition distributions would clarify where the formal barrier affects astronomy or mission design; this would not weaken or overturn the stated theorem.
- **Author-stated — network reconstruction under coarse-graining (3):** Reconstruction worsens at coarser scales but improves with longer series. A follow-up could map the joint dependence on observation length, network inference error, and scale on additional measured neural datasets.
- **Author-stated — MHD transition range (4):** The simulations do not establish a universal critical L_box/L_cas. Broader parameter sweeps that vary forcing-mode population, box aspect ratio, and boundary conditions could test which parts of the transition persist beyond the studied periodic Fourier-driven setup.
- **Synthesis — finite-size and hardware effects (5, 10):** The 3+1D gauge simulation and 15-spin glass measurement demonstrate detailed dynamics at finite system sizes. Scaling studies across larger lattices/spin ensembles, with explicit hardware/noise and finite-size error budgets, could test the persistence of the reported asymmetries and hierarchical branching.
- **Author-stated / synthesis — model-to-device validation (8):** The exotic-field transducer analysis is an idealized response calculation. Measurements of real material permeability and loss, followed by calibrated shell experiments across interaction lengths, would test whether the predicted gain survives material imperfections.
- **Synthesis — robustness of ultrafast crystallization (11):** Repeated pump/probe conditions and complementary structural probes could quantify shot-to-shot uncertainty and test whether the proposed sub-THz stress-relaxation mechanism generalizes beyond this gold experiment.

## Takeaway

This window's strongest measured attention signals favored work at the boundary of physics, computation, and mathematical structure, while several highly cross-listed papers added quantum-hardware, turbulent-flow, and ultrafast-material results. The signals are sparse and recent citations were unavailable, so this is a transparent notable-paper ranking, not a claim about readership or scientific consensus.

## Method and sources

- **Window:** weekly; 2026-12-10 19:00:00 UTC through 2026-12-17 19:00:00 UTC. The signal file records the arXiv announcement window as 2026-12-18 01:00:00 UTC, with announcement date 2026-12-18. Snapshot time: 2026-12-19 02:23 UTC.
- **Archive coverage:** the candidate collector covered `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`; its arXiv listing collection reported 3,162 entries. The candidate pool held 150 papers. Every selected abstract page was checked on arXiv, including its version, submission history, abstract, and subject categories. For the top-three full-text check, arXiv HTML sections were available for papers 1 and 3; paper 2's HTML conversion exposed only its abstract, and local PDF text extraction was unavailable, so its caveat is bounded to the theorem's stated worst-case input model and scope.
- **Ranking:** primary evidence is the supplied deterministic signals file. The three highest scores were 2.398, 2.148, and 1.540, each combining a single Hacker News story with cross-listing. Next, score-1.000 papers were ordered using cross-list breadth and concrete physical result as tie-breakers; score-0.750 papers follow. The collector's declared weights were Hugging Face upvotes 3.0, HN points 1.5, HN comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25; scores/components are reported as supplied. Cross-listing measures topical breadth, not popularity. The daily rollup is continuity evidence only and did not change the weekly ranking.
- **Signal availability:** arXiv listings, Hacker News collection, and arXiv lookup completed. The collector recorded Hugging Face and Semantic Scholar as unavailable for this run, so upvotes and citation counts (including influential citations) could not be used. A zero score or missing signal is not evidence of low scientific importance. No citations are presented as period gains.
- **Sources:** supplied signals `/home/yizhuan/.research/physics/weekly/arxiv-trending-physics-weekly-2026-12-17.signals.json`; daily continuity rollup `/home/yizhuan/.research/physics/weekly/arxiv-trending-physics-weekly-2026-12-19.rollup.json`; arXiv abstracts linked in each paper title. HN attention links: [2612.22806 discussion](https://news.ycombinator.com/item?id=50909635), [2612.22767 discussion](https://news.ycombinator.com/item?id=50958477), [2612.18667 discussion](https://news.ycombinator.com/item?id=50892014).
