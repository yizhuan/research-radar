# arXiv Physics daily — 11 December 2026

## Headline

For the 11 December 2026 arXiv physics announcement batch, this report ranks eight notable new papers across quantum information, condensed matter, computational physics, and cosmology. The common thread is the use of mathematical and computational structure to sharpen predictions—from quantum-code limits and noisy many-body dynamics to turbulence emulation and dark-matter-scale lensing. Today’s short agenda: exact theory for quantum systems, better physical emulators, and what small-scale astronomical data can constrain. This is an inferred ranking, not an official arXiv trending chart; attention signals were sparse and citation evidence was unavailable, so treat the order as a weak proxy rather than a popularity measure.

## Top papers (ranked)

### 1. [Spectral Bias in Diffusion Models for 2-D Turbulence: A Signal-to-Noise Analysis of High-Wavenumber Reconstruction](https://arxiv.org/abs/2612.16505)
- **Abstract:** The authors explain diffusion-model spectral bias in 2-D Navier–Stokes turbulence through a time- and wavenumber-resolved signal-to-noise crossover, testing predictions across 28 DDPMs and proposing a scheduler construction.
- **Authors:** Leonard Lupin-Jimenez, Tao Sato-Perry, Anish Sambamurthy, Ashesh Chattopadhyay
- **arXiv:** `2612.16505v1` (published 2026-12-10 10:30:48 UTC; categories: `physics.comp-ph`, `cs.LG`, `physics.flu-dyn`, `physics.geo-ph`, `stat.ML`)
- **Evidence for ranking:** Collector score 1.00, with 4 cross-listings; this was the highest score tier. The candidate carried no Hugging Face upvotes or Hacker News points/comments.
- **Claimed result:** The authors report that the crossover wavenumber tracks their analytical prediction within a few modes across a sweep of 28 DDPMs, and that reverse diffusion recovers spectral bands in the predicted order.
- **Evidence type:** Theoretical and computational; 2-D Navier–Stokes setup tested with 28 DDPMs across seven forcings and four power-law scheduler exponents.
- **Caveat:** Spectral accuracy does not guarantee accurate fourth-order statistics; the abstract also reports that within a single schedule reconstruction error depends only weakly on step count.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Computational & data methods; Plasma & fluid physics

### 2. [When quasiparticles are not enough: Emergent integrability and exact entanglement dynamics in noisy fermions](https://arxiv.org/abs/2612.16447)
- **Abstract:** The paper derives exact entanglement dynamics for periodically modulated noisy free fermions, relating diffusive-limit dynamics to Gaudin models and checking the entropy expansion against numerical simulations.
- **Authors:** Vincenzo Alba
- **arXiv:** `2612.16447v1` (published 2026-12-10 09:44:17 UTC; categories: `cond-mat.stat-mech`, `cond-mat.quant-gas`, `cond-mat.str-el`, `hep-th`, `quant-ph`)
- **Evidence for ranking:** Collector score 1.00, with 4 cross-listings, in the highest score tier. The candidate carried no Hugging Face upvotes or Hacker News points/comments.
- **Claimed result:** The author derives a large-time entropy expansion from correlator clusters and identifies an integrable rational spin-1 Gaudin description for period 2; the corresponding rational su(ν) description for general ν is conjectured and checked for ν=3,4.
- **Evidence type:** Theoretical and computational; exact analysis of the ν-QSSEP model, with numerical checks.
- **Caveat:** The general-ν Gaudin correspondence is conjectural beyond the explicitly checked ν=3,4 cases, and the result concerns a specified noisy free-fermion model.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Condensed matter & materials; Quantum information; Computational & data methods

### 3. [Structure theorem and angle bound for transversal gates of quantum codes](https://arxiv.org/abs/2612.16341)
- **Abstract:** For finite-dimensional quantum codes, the authors characterize logical actions of transversal diagonal gates through integer lattices, strengthen an Eastin–Knill condition, and prove a tight rotation-angle lower bound.
- **Authors:** Koki Ehara, Junichi Haruna
- **arXiv:** `2612.16341v1` (published 2026-12-10 08:32:40 UTC; categories: `quant-ph`, `cond-mat.str-el`, `hep-lat`, `hep-th`, `math-ph`)
- **Evidence for ranking:** Collector score 1.00, with 4 cross-listings, in the highest score tier. The candidate carried no Hugging Face upvotes or Hacker News points/comments.
- **Claimed result:** The authors prove that logical actions of transversal diagonal gates form the Pontryagin dual of a code-projector-defined lattice quotient, and give a tight lower bound on total rotation angle in terms of logical phase difference and diagonal distance.
- **Evidence type:** Theoretical; mathematical results for arbitrary finite-dimensional quantum codes.
- **Caveat:** The result is a structural theorem and bound; the abstract does not report implementation benchmarks or performance on a particular code family.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Quantum information

### 4. [The MOND research program: A white paper on status and prospects](https://arxiv.org/abs/2612.15663)
- **Abstract:** This white paper reviews empirical tests, theoretical models, simulations, successes, challenges, and prospects of MOND across scales from the Solar System to cosmology.
- **Authors:** Federico Lelli, Luc Blanchet, Françoise Combes, W. J. G. de Blok, Harry Desmond, et al.
- **arXiv:** `2612.15663v1` (published 2026-12-09 19:00:05 UTC; categories: `astro-ph.IM`, `astro-ph.CO`, `astro-ph.GA`, `gr-qc`, `hep-ph`, `hep-th`)
- **Evidence for ranking:** Collector score 1.00, with 5 cross-listings (highest breadth in the top score tier). The candidate carried no Hugging Face upvotes or Hacker News points/comments.
- **Claimed result:** The authors synthesize the MOND research program, including its low-acceleration scale and reported galaxy-scale regularities, and review the status of relativistic theories and numerical simulations; this is a review, not a new measurement.
- **Evidence type:** Review/white paper; synthesis of observational, theoretical, and simulation literature.
- **Caveat:** Conclusions depend on the models and evidence reviewed; the paper's breadth does not by itself resolve the competing explanations of mass discrepancies.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Astrophysics; Cosmology & gravitation

### 5. [What can a reservoir compute? Revealing computational structure from quantum dynamics](https://arxiv.org/abs/2612.16542)
- **Abstract:** The authors present an exact framework for graded information-processing capacities of state-affine reservoirs, deriving them from Lyapunov equations rather than long sampled trajectories and applying it to dissipative quantum reservoirs.
- **Authors:** Maxime Jeanfavre, Danijela Marković, Géraldine Haack
- **arXiv:** `2612.16542v1` (published 2026-12-10 11:05:36 UTC; categories: `quant-ph`, `cond-mat.dis-nn`, `cs.ET`, `cs.LG`)
- **Evidence for ranking:** Collector score 0.75, from 3 cross-listings, just below the top score tier. The candidate carried no Hugging Face upvotes or Hacker News points/comments.
- **Claimed result:** The authors show that capacities and graded profiles for state-affine systems with independent inputs can be obtained at all input orders and delays from covariance matrices satisfying Lyapunov equations, then use the framework to expose regimes and limits in dissipative quantum reservoirs.
- **Evidence type:** Theoretical and computational; exact covariance/Lyapunov framework applied to dissipative quantum reservoirs.
- **Caveat:** The exact result is scoped to state-affine systems driven by independent inputs; the abstract does not establish equivalent closed-form capacity evaluation for arbitrary physical reservoirs.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Quantum information; Computational & data methods

### 6. [Explaining dense perturbers in strong lensing with a small-scale-enhanced primordial power spectrum](https://arxiv.org/abs/2612.16183)
- **Abstract:** Using blue-tilted simulations and existing bounds, the authors argue that a small-scale-enhanced primordial spectrum can reproduce the high inferred concentrations of perturbers in two strong-lensing systems and restrict a parameter band.
- **Authors:** Jianhao Wu, Tsang Keung Chan, Samuel Lange, Haina Huang
- **arXiv:** `2612.16183v1` (published 2026-12-10 06:06:34 UTC; categories: `astro-ph.CO`, `astro-ph.GA`, `gr-qc`, `hep-ph`)
- **Evidence for ranking:** Collector score 0.75, from 3 cross-listings. The candidate carried no Hugging Face upvotes or Hacker News points/comments.
- **Claimed result:** The authors report that their blue-tilted primordial-power-spectrum simulations reproduce the concentrations inferred for J0946+1006 and B1938+666 within 1σ, and combine lensing lower bounds with Milky Way dwarf and Lyman-α upper limits to delimit a parameter band.
- **Evidence type:** Theoretical and computational; semi-analytic concentration–mass modeling, simulations, and constraints from two strong lenses plus dwarf-galaxy and Lyman-α limits.
- **Caveat:** The fit is model-dependent and based on two lens systems; the abstract does not establish the proposed spectrum as a unique explanation.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Cosmology & gravitation; Astrophysics

### 7. [Localized states in degenerate single- and many-body subspaces via constrained $\ell_1$ minimization](https://arxiv.org/abs/2612.16108)
- **Abstract:** The authors formulate localized-state discovery in degenerate subspaces as constrained $\ell_1$ minimization and demonstrate it for flat bands, an interacting Bose–Hubbard model, and a fractional quantum Hall-like manifold.
- **Authors:** Matheus de Sousa, Wei Ku
- **arXiv:** `2612.16108v1` (published 2026-12-10 04:43:03 UTC; categories: `cond-mat.str-el`, `cond-mat.mes-hall`, `cond-mat.quant-gas`, `physics.comp-ph`)
- **Evidence for ranking:** Collector score 0.75, from 3 cross-listings. The candidate carried no Hugging Face upvotes or Hacker News points/comments.
- **Claimed result:** The authors show that iteratively reweighted least squares recovers compact localized states and many-body configuration classes in the tested models, and returns Gaussian coherent states where compact states do not exist.
- **Evidence type:** Computational; IRLS, with exact diagonalization for the interacting sawtooth Bose–Hubbard example.
- **Caveat:** Demonstrations cover selected model systems; the abstract does not establish scaling or robustness for large generic interacting systems.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Condensed matter & materials; Computational & data methods

### 8. [QCD on Rotating Lattice with Wilson-Dirac Fermions](https://arxiv.org/abs/2612.16078)
- **Abstract:** Lattice simulations with two dynamical Wilson–Dirac flavors and imaginary angular velocity examine rotation-dependent QCD phase behavior, condensates, and angular-momentum observables.
- **Authors:** Ji-Chong Yang, Xu-Guang Huang
- **arXiv:** `2612.16078v1` (published 2026-12-10 04:08:54 UTC; categories: `hep-lat`, `hep-ph`, `hep-th`, `nucl-th`)
- **Evidence for ranking:** Collector score 0.75, from 3 cross-listings. The candidate carried no Hugging Face upvotes or Hacker News points/comments.
- **Claimed result:** The authors report that inferred real rotation strengthens confinement and chiral symmetry breaking, with condensate and Polyakov-loop changes tracking local linear velocity, and map phase boundaries using the simulated imaginary angular velocity.
- **Evidence type:** Computational; lattice QCD with $N_f=2$ dynamical Wilson–Dirac fermions, Dirichlet boundary conditions, and imaginary angular velocity.
- **Caveat:** The study uses imaginary angular velocity to infer real-rotation behavior, and its results are tied to the stated lattice action and boundary condition.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Particle, nuclear & high-energy physics; Computational & data methods

## Trending Research Themes

- **Exact structure in quantum systems:** the noisy-fermion work finds emergent integrability in an entanglement problem (paper 2), while the transversal-gate theorem gives algebraic limits on logical operations (paper 3) and the reservoir framework derives computational capacity from dynamics (paper 5). These are distinct theoretical results, not one shared experiment.
- **Numerical methods made more physically interpretable:** the turbulence paper connects diffusion schedules to spectral error (paper 1), the localized-state paper turns degeneracy into a sparse optimization problem (paper 7), and the lattice-QCD study maps rotation-dependent phases (paper 8). They use different models and methods; their commonality is computational access to physical structure, not a common dataset.
- **Small-scale gravity and cosmology:** the strong-lensing analysis links two dense perturbers to a blue-tilted primordial spectrum (paper 6), while the MOND white paper surveys alternative low-acceleration explanations across scales (paper 4). These are competing research programs and the review is not an independent confirmation of the lensing result.

## Open Problems and Research Directions

- **Author-stated limitation — turbulent statistics:** spectral agreement need not extend to scale-local kurtosis, and scheduler step-count effects are weak within a schedule (paper 1). A follow-up could test schedule design against higher-order statistics and held-out flow regimes, not just spectra.
- **Author-stated limitation — integrability scope:** the general-$ν$ Gaudin description is conjectured and checked only for $ν=3,4$ (paper 2). Extending exact or numerical checks to larger periods and other noise/initial-state structures would test its range.
- **Synthesis — cosmological degeneracy:** two lenses are consistent with the proposed blue-tilted spectrum within the reported model, but do not uniquely identify it (paper 6); the MOND review describes another broad explanatory program (paper 4). Joint analyses of larger lens samples with dwarf-galaxy and Lyman-α constraints could help separate model assumptions.
- **Synthesis — generality of quantum-reservoir capacities:** the Lyapunov framework assumes state-affine dynamics and independent inputs (paper 5). Comparing its graded-capacity predictions with measured reservoir trajectories under correlated inputs and restricted observables would clarify where the exact framework remains useful.

## Takeaway

The strongest common signal in this batch is methodological: mathematical structure is being used to make quantum dynamics, learned fluid surrogates, and numerical many-body calculations more interpretable. The inferred order is weak because the candidate pool showed no external attention activity and current citation counts could not be retrieved; the results should be read as a curated set of cross-listed, technically concrete papers, not as a measured popularity chart.

## Method and sources

- **Window:** daily arXiv announcement batch, 2026-12-09 19:00:00 UTC through 2026-12-10 19:00:00 UTC; announced 2026-12-11 01:00:00 UTC. This is today's batch, not a prior batch. Snapshot/verification time: 2026-12-11 03:14:47 UTC.
- **Scope:** arXiv physics group and major physics archives: `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`. The signal collector reports 321 arXiv items in scope and supplies a 150-entry candidate list; its archive and lookup source statuses were `ok`.
- **Inference:** the signal file reports 0 candidates with external attention. All eight selected entries had no recorded Hugging Face upvotes or Hacker News points/comments; their collector scores came from cross-list breadth (score 1.00 with 4–5 cross-listings; score 0.75 with 3). These cross-lists are a relevance/breadth signal, not readership. They were used as the available ranking evidence, with concrete physical result and category breadth breaking ties. A zero score or absent attention record does not imply low scientific value.
- **Unavailable evidence:** Semantic Scholar returned an HTTP 429 in the supplied signal collection, so citation counts, influential-citation counts, and citation momentum could not be assessed. No external citation totals are represented as period gains.
- **Verification:** all eight canonical arXiv abstract pages returned successfully and their titles/abstract metadata were checked against arXiv records. Full-text PDF inspection of the top three was attempted but could not be completed because no PDF text-extraction utility or installed Python PDF reader was available; claimed results and caveats above therefore rely on the verified abstracts.
- **Sources:** supplied signals file `/home/yizhuan/.research/physics/daily/arxiv-trending-physics-daily-2026-12-11.signals.json`; arXiv abstract pages linked in each title; arXiv API records for metadata and complete abstracts.
