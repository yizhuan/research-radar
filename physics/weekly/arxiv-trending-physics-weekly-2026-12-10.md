# Physics weekly | 3–10 December 2026

Eight notable recent papers, led by a standout Hacker News discussion of a quantum-cryptography resource analysis; the broader set spans physics-aware AI computation, quantum matter, and an axion search. Spoken agenda: start with quantum attack timing, then move through molecular simulation and an actual underground measurement before closing on turbulence, entanglement, codes, gravity, and superfluidity. This is an inferred ordering, not an official arXiv trending chart; citation evidence is limited for this new weekly window and Semantic Scholar data were unavailable.

## Top papers (ranked)

### 1. [Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies](https://arxiv.org/abs/2612.13694)
- **Abstract:** The authors distribute Shor's discrete-log computation across primed quantum computers to reduce the post-key work for secp256k1 to one windowed group operation, estimating attacks in about 21 seconds on a fast-clock architecture.
- **Authors:** Tanuj Khattar, Adam Zalcman, Martin Ekerå, Ryan Babbush, Craig Gidney
- **arXiv:** `2612.13694v1` (published 2026-12-08T18:59:23Z; categories: `quant-ph`)
- **Evidence for ranking:** Clear leader in the supplied attention pool: one Hacker News story received 177 points and 196 comments; collector score 13.056 (components: HN points 7.773, comments 5.283). This is discussion activity, not a readership measure.
- **Claimed result:** The authors' resource analysis estimates that 13 initially quantum-networked or 37 classically networked machines could reduce post-key latency to about 21 seconds for secp256k1, increasing modeled Bitcoin on-spend attack success from about 61% to 96% and extending the scenario to Ethereum.
- **Evidence type:** Theoretical; quantum-circuit, classical post-processing, and network resource analysis with empirical simulation of the classical post-processing success probability.
- **Caveat:** This is a resource estimate, not a demonstrated attack; it depends on fast-clock fault-tolerant hardware, logical gate and reaction-time assumptions, and the assumed ability to prime and reuse quantum states.
- **Announcement type:** new submission; individual announcement-batch date not stated on the abstract page.
- **Themes:** Quantum information

### 2. [AI agents write the fastest GPU molecular dynamics engine](https://arxiv.org/abs/2612.15283)
- **Abstract:** The authors report that parallel AI coding agents produced an open GPU molecular-dynamics engine that passes a physics-focused verifier and outpaces selected OpenMM comparisons on solvated-protein tests.
- **Authors:** Gianni De Fabritiis, Stefan Doerr
- **arXiv:** `2612.15283v1` (published 2026-12-09T16:48:21Z; categories: `physics.comp-ph`, `cs.AI`)
- **Evidence for ranking:** Second-highest collector score, 1.898: one Hacker News story had 2 points and 0 comments (points component 1.648), with one cross-list (component 0.25). The external-attention signal is modest; it ranks here because it is the next-highest score in this candidate set, not because two points imply broad popularity.
- **Claimed result:** On the tested solvated proteins at constant volume, the authors report 3.8–4.4× the speed of OpenMM on the same GPU and 1.22–1.32× that of OpenMM with cuPotential; relative binding free energies on CDK2 and p38 benchmarks reportedly agree with experiment as well as AToM-OpenMM while running 6.5–6.8× faster.
- **Evidence type:** Computational; GPU benchmarks, force/energy and dynamics checks, and relative-binding-free-energy comparisons on the CDK2 and p38 systems.
- **Caveat:** Results cover the tested systems and hardware, not molecular dynamics generally. The paper also describes two faster agent-generated versions that passed an initially inadequate verifier, underscoring dependence on test coverage.
- **Announcement type:** new submission; individual announcement-batch date not stated on the abstract page.
- **Themes:** Computational & data methods; Biophysics & soft matter

### 3. [First Ultra-low Background Search for $^{23}$Na Axions from Carbon-Burning Stars with SALE under Gran Sasso](https://arxiv.org/abs/2612.07392)
- **Abstract:** SALE searched for the 440.2-keV de-excitation line from resonant capture of Galactic carbon-burning-star axions in sodium and found no signal, setting a limit on the proton–neutron coupling combination.
- **Authors:** Carlo Broggini, Giuseppe Di Carlo, Luca Di Luzio, Matthias Laubenstein, Claudio Toni
- **arXiv:** `2612.07392v1` (published 2026-12-04T12:41:50Z; categories: `hep-ex`, `astro-ph.HE`, `astro-ph.IM`, `astro-ph.SR`, `hep-ph`, `nucl-ex`)
- **Evidence for ranking:** Collector score 1.0, based on five cross-lists across physics archives; the 2026-12-07 daily edition also placed it at rank 1 (one appearance). No external HN attention was recorded for this candidate.
- **Claimed result:** In 55.53 live days with a 2-kg NaCl target and a germanium spectrometer at Gran Sasso, the authors found no 440.2-keV line, set a 90% Bayesian upper limit of 6.30 signal events, and derived a coupling exclusion conditional on the adopted Galactic axion-flux calculation.
- **Evidence type:** Experimental; underground SALE data using a passive NaCl capture target and germanium spectroscopy, interpreted with a joint spectral likelihood.
- **Caveat:** The coupling interval depends on the Galactic stellar-flux and opacity model; the reported interpretation neglects terrestrial attenuation, which may matter near the upper-coupling edge.
- **Announcement type:** new submission; individual announcement-batch date not stated on the abstract page.
- **Themes:** Particle, nuclear & high-energy physics; Astrophysics; Instrumentation & detectors

### 4. [Spectral Bias in Diffusion Models for 2-D Turbulence: A Signal-to-Noise Analysis of High-Wavenumber Reconstruction](https://arxiv.org/abs/2612.16505)
- **Abstract:** The authors derive a wavenumber- and diffusion-step-dependent signal-to-noise account of spectral bias in diffusion models for two-dimensional turbulence and test its predictions across 28 models.
- **Authors:** Leonard Lupin-Jimenez, Tao Sato-Perry, Anish Sambamurthy, Ashesh Chattopadhyay
- **arXiv:** `2612.16505v1` (published 2026-12-10T10:30:48Z; categories: `physics.comp-ph`, `cs.LG`, `physics.flu-dyn`, `physics.geo-ph`, `stat.ML`)
- **Evidence for ranking:** Collector score 1.0 with four cross-lists; the 2026-12-11 daily edition ranked it 1 (one appearance). The supplied signals record no HN story for it.
- **Claimed result:** The authors report that measured crossover wavenumbers track their analytic prediction within a few wavenumbers across 28 DDPMs, and that the reverse process recovers spectral bands in the predicted order; they also give a scheduler construction for a target spectral budget.
- **Evidence type:** Theoretical and computational; analytical SNR model tested on 28 DDPMs spanning seven forcings and four power-law scheduler exponents.
- **Caveat:** The study is specific to 2-D Navier–Stokes turbulence and its tested model/scheduler sweep; the authors find that spectral accuracy does not necessarily carry over to fourth-order statistics.
- **Announcement type:** new submission; individual announcement-batch date not stated on the abstract page.
- **Themes:** Plasma & fluid physics; Computational & data methods

### 5. [When quasiparticles are not enough: Emergent integrability and exact entanglement dynamics in noisy fermions](https://arxiv.org/abs/2612.16447)
- **Abstract:** For a noisy free-fermion hopping model, the authors derive exact entanglement dynamics governed in a diffusive limit by integrable Gaudin models, with numerical checks of the resulting entropy expansion.
- **Authors:** Vincenzo Alba
- **arXiv:** `2612.16447v1` (published 2026-12-10T09:44:17Z; categories: `cond-mat.stat-mech`, `cond-mat.quant-gas`, `cond-mat.str-el`, `hep-th`, `quant-ph`)
- **Evidence for ranking:** Collector score 1.0 with four cross-lists; the 2026-12-11 daily edition ranked it 2 (one appearance). No HN story was recorded.
- **Claimed result:** The author obtains an exact large-time expansion for entanglement entropy in the model, relating correlator clusters to diffusing quasiparticles and a rational spin-1 Gaudin model for period two; the general-$ν$ Gaudin description is conjectured and checked for $ν=3,4$.
- **Evidence type:** Theoretical and computational; exact solution of the noise-averaged model with numerical-simulation checks.
- **Caveat:** The general-$ν$ integrability statement is conjectural beyond the verified $ν=3,4$ cases, and the results concern the specified noisy free-fermion model rather than generic interacting matter.
- **Announcement type:** new submission; individual announcement-batch date not stated on the abstract page.
- **Themes:** Condensed matter & materials; Quantum information

### 6. [Structure theorem and angle bound for transversal gates of quantum codes](https://arxiv.org/abs/2612.16341)
- **Abstract:** The authors characterize logical actions of transversal diagonal gates through integer lattices and prove a tight lower bound on their total rotation angle.
- **Authors:** Koki Ehara, Junichi Haruna
- **arXiv:** `2612.16341v1` (published 2026-12-10T08:32:40Z; categories: `quant-ph`, `cond-mat.str-el`, `hep-lat`, `hep-th`, `math-ph`)
- **Evidence for ranking:** Collector score 1.0 with four cross-lists; the 2026-12-11 daily edition ranked it 3 (one appearance). No HN story was recorded.
- **Claimed result:** The authors show that transversal diagonal logical actions form the Pontryagin dual of a quotient of code-determined integer lattices, give a condition for their finiteness that strengthens Eastin–Knill, and establish a tight angle bound.
- **Evidence type:** Theoretical; finite-dimensional quantum-code algebra and lattice characterization.
- **Caveat:** The theorem concerns transversal diagonal gates; it does not by itself characterize arbitrary logical gate sets or provide an experimental demonstration.
- **Announcement type:** new submission; individual announcement-batch date not stated on the abstract page.
- **Themes:** Quantum information

### 7. [The MOND research program: A white paper on status and prospects](https://arxiv.org/abs/2612.15663)
- **Abstract:** This white paper reviews empirical tests, theoretical models, simulations, successes, and outstanding challenges of Modified Newtonian Dynamics across astrophysical scales.
- **Authors:** Federico Lelli, Luc Blanchet, Françoise Combes, W. J. G. de Blok, Harry Desmond, et al.
- **arXiv:** `2612.15663v1` (published 2026-12-09T19:00:05Z; categories: `astro-ph.IM`, `astro-ph.CO`, `astro-ph.GA`, `gr-qc`, `hep-ph`, `hep-th`)
- **Evidence for ranking:** Collector score 1.0 with five cross-lists; the 2026-12-11 daily edition ranked it 4 (one appearance). No HN story was recorded. This is cross-archive reach and continuity, not evidence that its scientific claims were independently confirmed.
- **Claimed result:** The authors synthesize MOND's galaxy-scale empirical relations, its challenges on other scales, relativistic extensions, and prospects for N-body and hydrodynamical simulations; it is a review rather than a new measurement.
- **Evidence type:** Review; synthesis of empirical tests and theoretical/simulation work from Solar-System and stellar scales through galaxies, clusters, and cosmology.
- **Caveat:** It is a field-position white paper, not a new observational test; conclusions depend on which MOND variants and comparison datasets are considered.
- **Announcement type:** new submission; individual announcement-batch date not stated on the abstract page.
- **Themes:** Cosmology & gravitation; Astrophysics

### 8. [Observation of lattice superfluidity in the 3D attractive fermionic Hubbard model](https://arxiv.org/abs/2612.13419)
- **Abstract:** Using the temperature dependence of doublon fraction and determinantal quantum Monte Carlo, the authors present evidence for a superfluid phase in a three-dimensional attractive Fermi-Hubbard system across interaction strengths and doping regimes.
- **Authors:** De-Zhi Zhu, Yan-Song Zhu, Yu-Feng Song, Yu-Xuan Wang, Hao-Nan Sun, et al.
- **arXiv:** `2612.13419v1` (published 2026-12-08T15:58:26Z; categories: `cond-mat.quant-gas`, `cond-mat.str-el`, `cond-mat.supr-con`, `quant-ph`)
- **Evidence for ranking:** Collector score 0.75, from three cross-lists; no HN story or appearance in the supplied daily rollup. The score is a modest archive-spread signal, not proof of low importance.
- **Claimed result:** The authors report a V-shaped temperature-dependent doublon-fraction feature above the transition and subsequent low-temperature evolution consistent with entering a lattice superfluid phase, corroborated by determinantal quantum Monte Carlo.
- **Evidence type:** Experimental and computational; ultracold-atom measurements of doublon fraction with determinantal quantum Monte Carlo calculations.
- **Caveat:** The phase identification is inferred from the measured doublon-fraction trends together with the calculation; the abstract does not report a direct phase-coherence measurement.
- **Announcement type:** new submission; individual announcement-batch date not stated on the abstract page.
- **Themes:** Condensed matter & materials; Atomic, molecular & optical physics

## Trending Research Themes

- **Quantum algorithms, codes, and dynamics:** The unusually strong single-paper discussion concerns a proposed distributed Shor attack on elliptic-curve cryptography (2612.13694); separate theory papers characterize transversal logical gates (2612.16341) and exact entanglement evolution in noisy fermions (2612.16447). These are related through quantum computation/information, not evidence of a common experiment.
- **Physics-aware computation:** An agent-written GPU molecular-dynamics engine (2612.15283) and a diffusion-model analysis for turbulent-flow spectra (2612.16505) both make physical validation central. The MD work uses energy/force and dynamics checks; the turbulence paper tests reconstruction across forcings and schedulers. This is a small but concrete computational-method strand, not a broad popularity wave.
- **Astrophysical constraints and alternative-gravity synthesis:** SALE's direct axion-line search (2612.07392) and the MOND white paper (2612.15663) connect particle physics and astrophysical modeling, but differ in evidence type: a null experimental search versus a review of a research program. They should not be read as mutually confirming results.
- **Strongly correlated quantum matter:** Exact noisy-fermion entanglement dynamics (2612.16447) and the 3-D attractive-Hubbard superfluid experiment (2612.13419) address distinct routes to collective quantum behavior—integrability in a model and ultracold-atom measurements. The latter is an isolated selected experimental signal in this shortlist.

## Open Problems and Research Directions

- **Quantum attack assumptions — open problem in the paper's resource model:** Physical error rates, networked logical operations, primed-state lifetime, and full end-to-end latency need realistic architectural validation. **Direction (synthesis):** evaluate the attack with hardware-specific error-correction, network, and reaction-time costs rather than idealized logical-resource assumptions. (2612.13694)
- **Axion interpretation — author-stated model dependence:** The coupling exclusion uses a Galactic stellar-flux/opacity calculation and omits Earth attenuation; the paper notes terrestrial absorption can matter near the upper boundary. **Direction (synthesis):** re-evaluate the limit with propagation and flux uncertainties marginalized, and compare calibrated 440.2-keV searches using independent salt/NaI datasets. (2612.07392)
- **Turbulence surrogates — author-reported limitation:** Spectral fidelity does not guarantee accurate fourth-order statistics. **Direction (synthesis):** test scheduler allocation against both spectra and scale-local higher-order statistics over additional forcings and turbulence regimes. (2612.16505)
- **Quantum matter — scope boundary across the selected theory and experiment:** The noisy-fermion Gaudin conjecture is checked only for $ν=3,4$, while the Hubbard result infers superfluidity from doublon trends with QMC support. **Direction (synthesis):** extend the integrability checks to larger $ν$ and test the Hubbard phase with an independent phase-sensitive observable and lower-temperature access. (2612.16447; 2612.13419)

## Notable shifts

The daily editions already featured five of the eight selected papers: SALE (2612.07392) on 2026-12-07 at daily rank 1; the turbulence paper (2612.16505) on 2026-12-11 at rank 1; noisy fermions (2612.16447) on 2026-12-11 at rank 2; transversal gates (2612.16341) on 2026-12-11 at rank 3; and the MOND white paper (2612.15663) on 2026-12-11 at rank 4. Each appeared once in the supplied rollup; none of these selected entries recurred across multiple daily editions. The remaining three selected entries were not listed in that rollup. This continuity signal is reported separately and did not determine the weekly ordering.

## Takeaway

The only clear external-attention outlier is the quantum-cryptography resource paper; the remaining shortlist is selected mainly through cross-list reach, concrete results, and daily-edition continuity rather than strong independent popularity data. The scientific mix is useful—ranging from a null axion search to quantum-matter theory and experiment—but recent-preprint results remain provisional, with several conclusions conditional on hardware, model, or diagnostic assumptions.

## Method and sources

- **Window:** Weekly submissions from 2026-12-03 19:00:00 UTC through 2026-12-10 19:00:00 UTC. The supplied signal file records the announcement at 2026-12-11 01:00:00 UTC (announcement date 2026-12-11). Snapshot time: 2026-12-12 02:22:16 UTC.
- **Corpus:** The signal file covers the configured physics group—`physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`. It reports arXiv collection status OK (2,780 records) and 150 candidates; its notes warn that the pool is capped and is not exhaustive for very large categories, so this is not comprehensive coverage.
- **Ranking:** Started from the supplied candidate scores and raw signals; the collector describes scores as log1p-damped weighted sums (HN points weight 1.5, comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5, cross-lists 0.25). Ranked strongest external discussion first, then used cross-list breadth, concrete result type, and the supplied daily rollup as continuity/tie-breaking evidence. Daily appearances were not treated as independent confirmations. A zero score or missing signal is not evidence of unimportance.
- **Source availability:** Hacker News collection was available. Hugging Face and Semantic Scholar signals were unavailable in the supplied run; accordingly, this report makes no citation-momentum or influential-citation claims. Recent citation counts would in any case be weak evidence of within-week popularity.
- **Verification and sources:** The nine selected-entry candidates were checked against their arXiv abstract pages before finalizing eight entries; all eight retained pages show v1 and new submissions within the stated window. The first three papers were also checked against arXiv HTML full text for methods/results/context where available. Primary sources: [2612.13694](https://arxiv.org/abs/2612.13694), [2612.15283](https://arxiv.org/abs/2612.15283), [2612.07392](https://arxiv.org/abs/2612.07392), [2612.16505](https://arxiv.org/abs/2612.16505), [2612.16447](https://arxiv.org/abs/2612.16447), [2612.16341](https://arxiv.org/abs/2612.16341), [2612.15663](https://arxiv.org/abs/2612.15663), [2612.13419](https://arxiv.org/abs/2612.13419). Attention sources: [Hacker News discussion of 2612.13694](https://news.ycombinator.com/item?id=50821821), [Hacker News discussion of 2612.15283](https://news.ycombinator.com/item?id=50838520). Continuity source: supplied rollup `arxiv-trending-physics-weekly-2026-12-12.rollup.json`.
