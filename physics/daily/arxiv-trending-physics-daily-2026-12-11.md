# Notable recent physics papers — arXiv announcement 2026-12-11

## Headline
Nine notable papers from the latest supplied physics announcement batch (window: 2026-12-09 19:00 UTC–2026-12-10 19:00 UTC). The strongest recurring pattern is computational and mathematical tools being used to extract physics from complex systems; the agenda is turbulence and diffusion, noisy-fermion entanglement, quantum-code gates, then astrophysical and dark-matter constraints. This is an inferred ordering, not an official arXiv trending chart: the collector found no Hugging Face or Hacker News attention for this pool, and Semantic Scholar citation signals were unavailable, so popularity is not established and citation evidence is especially limited for such recent papers.

## Top papers (ranked)

### 1. [Spectral Bias in Diffusion Models for 2-D Turbulence: A Signal-to-Noise Analysis of High-Wavenumber Reconstruction](https://arxiv.org/abs/2612.16505)
- **Abstract:** The authors explain high-wavenumber errors in diffusion models for 2-D turbulence through a scale-dependent signal-to-noise crossover, testing the account across 28 models and proposing a scheduler tailored to a target spectrum.
- **Authors:** Leonard Lupin-Jimenez, Tao Sato-Perry, Anish Sambamurthy, Ashesh Chattopadhyay
- **arXiv:** `2612.16505v1` (published 2026-12-10T10:30:48Z; categories: `physics.comp-ph`, `cs.LG`, `physics.flu-dyn`, `physics.geo-ph`, `stat.ML`)
- **Evidence for ranking:** Collector score 1.00, entirely from 4 cross-lists (score component 1.00); tied in the highest score tier. Its physics/ML/fluid-dynamics span and tested mechanism place it first among that tie, not evidence of readership. No HF upvotes or HN points/comments were found; citation signals were unavailable.
- **Claimed result:** The authors report that the predicted crossover tracks experiments within a few wavenumbers across 28 DDPMs, and that bands are reconstructed in the predicted reverse order; they also find fourth-order statistics need not be accurate (arXiv abstract and full text).
- **Evidence type:** Theoretical and computational; 2-D Navier–Stokes data and a 28-DDPM sweep over seven forcings and four scheduler exponents.
- **Caveat:** The authors do not separate scheduler budget effects from the network’s intrinsic frequency bias or training-time from sampling-time budgets. Their analysis assumes piecewise power-law spectra and Gaussian noise, and tests unconditioned 2-D generation rather than 3-D or conditional super-resolution/rollout.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Computational & data methods; Plasma & fluid physics

### 2. [When quasiparticles are not enough: Emergent integrability and exact entanglement dynamics in noisy fermions](https://arxiv.org/abs/2612.16447)
- **Abstract:** For a periodic-noise free-fermion model, the author derives an exactly solvable spin description of noise-averaged entanglement dynamics and an expansion that adds correlated clusters beyond the diffusing-pair picture.
- **Authors:** Vincenzo Alba
- **arXiv:** `2612.16447v1` (published 2026-12-10T09:44:17Z; categories: `cond-mat.stat-mech`, `cond-mat.quant-gas`, `cond-mat.str-el`, `hep-th`, `quant-ph`)
- **Evidence for ranking:** Collector score 1.00 from 4 cross-lists (score component 1.00), placing it in the highest score tier. Its condensed-matter, high-energy-theory and quantum-physics cross-list breadth and exact solvability are tie-break considerations, not popularity measures. No HF/HN attention was found; citations were unavailable.
- **Claimed result:** The author derives a rational Gaudin model in the diffusive limit and verifies the large-time entropy expansion against numerical simulations; the proposed general-ν integrability is conjectured and checked for ν=3,4 (arXiv abstract and full text).
- **Evidence type:** Theoretical; stochastic free-fermion model, Bethe-ansatz analysis and numerical checks of the entropy expansion.
- **Caveat:** The general-ν Gaudin structure is conjectural beyond ν=3,4, and the ν→∞ QSSEP limit is not proved integrable. The paper identifies the derivation of connected clusters and extension to other initial states as open work.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Condensed matter & materials; Quantum information

### 3. [Structure theorem and angle bound for transversal gates of quantum codes](https://arxiv.org/abs/2612.16341)
- **Abstract:** The authors characterize logical actions of transversal diagonal gates for finite-dimensional quantum codes using integer-lattice quotients, give a detectability criterion for finiteness, and bound the total rotation angle of nontrivial gates.
- **Authors:** Koki Ehara, Junichi Haruna
- **arXiv:** `2612.16341v1` (published 2026-12-10T08:32:40Z; categories: `quant-ph`, `cond-mat.str-el`, `hep-lat`, `hep-th`, `math-ph`)
- **Evidence for ranking:** Collector score 1.00 from 4 cross-lists (score component 1.00), in the highest score tier. The cross-field span and a general structural theorem break the tie; they do not indicate external readership. No HF/HN attention was found; citation signals were unavailable.
- **Claimed result:** The authors identify the logical-action group as the Pontryagin dual of a code-defined quotient of integer lattices, prove a necessary-and-sufficient finiteness criterion, and derive a tight angle lower bound (arXiv abstract and full text).
- **Evidence type:** Theoretical; mathematical analysis of arbitrary finite-dimensional subspace codes, with code examples.
- **Caveat:** This is a structural theorem, not an experimental demonstration of a fault-tolerant implementation. The authors leave computation of the charge group for known code families and extensions to multi-qudit diagonal circuits and infinite-dimensional local spaces for future work.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Quantum information

### 4. [The MOND research program: A white paper on status and prospects](https://arxiv.org/abs/2612.15663)
- **Abstract:** This white paper reviews the empirical tests, theoretical models, simulations, successes and challenges of MOND across scales from the Solar System to cosmology; it is a synthesis, not a new measurement.
- **Authors:** Federico Lelli, Luc Blanchet, Françoise Combes, W. J. G. de Blok, Harry Desmond, et al.
- **arXiv:** `2612.15663v1` (published 2026-12-09T19:00:05Z; categories: `astro-ph.IM`, `astro-ph.CO`, `astro-ph.GA`, `gr-qc`, `hep-ph`, `hep-th`)
- **Evidence for ranking:** Collector score 1.00 with 5 cross-lists (score component 1.00), among the highest-tier candidates and the broadest cross-list count in this selected set. Its review status and cross-scale scope make it a notable synthesis, not a signal of readership. No HF/HN attention was found; citations were unavailable.
- **Claimed result:** The authors survey MOND’s low-acceleration framework, reported galaxy-scale regularities, challenges across astrophysical scales, relativistic theories and simulation prospects; no new result is claimed (arXiv abstract).
- **Evidence type:** Review; 346-page white paper covering empirical tests, theory and N-body/hydrodynamical simulations.
- **Caveat:** A review of a contested research program does not itself establish MOND as the correct explanation of mass discrepancies; the abstract describes multiple possible underlying mechanisms and unresolved challenges.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Astrophysics; Cosmology & gravitation

### 5. [Priming black hole perturbations for the strong field](https://arxiv.org/abs/2612.17318)
- **Abstract:** The authors use finite-field arithmetic and rational reconstruction to extend a Kerr-orbit post-Newtonian waveform expansion into strong-field regimes where the conventional series encounters a convergence-limiting branch point.
- **Authors:** Julio Parra-Martinez, Zihan Zhou
- **arXiv:** `2612.17318v1` (published 2026-12-10T18:57:23Z; categories: `gr-qc`, `astro-ph.HE`, `hep-ph`, `hep-th`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-lists (score component 0.75), tied in the next score tier. Strong-field waveform relevance and quantitative comparison with Teukolsky calculations are tie-break reasons; no independent attention signal was found. HF/HN attention was absent and citations unavailable.
- **Claimed result:** The authors report agreement with numerical Teukolsky waveforms to numerical precision through the Schwarzschild light ring and to 11 digits through the ISCO for spin 0.9 (arXiv abstract).
- **Evidence type:** Theoretical and computational; 500th post-Newtonian expansion, finite-field arithmetic, rational reconstruction and numerical Teukolsky comparison.
- **Caveat:** The calculation is for a test mass on an equatorial circular Kerr orbit, not an observed inspiral; the authors present it as a route toward, rather than a completed prediction for, realistic extreme-mass-ratio inspirals.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Cosmology & gravitation; Astrophysics; Computational & data methods

### 6. [Data-driven Ionization-only Background Modeling and Mitigation in XENONnT](https://arxiv.org/abs/2612.17304)
- **Abstract:** The XENONnT collaboration introduces a machine-learning model for backgrounds in ionization-only liquid-xenon searches and reports stronger electron-scattering light-dark-matter upper limits than an analysis without the new selections and background model.
- **Authors:** E. Aprile, J. Aalbers, K. Abe, M. Abu Rmilah, M. Adrover, et al.
- **arXiv:** `2612.17304v1` (published 2026-12-10T18:54:20Z; categories: `hep-ex`, `astro-ph.IM`, `physics.data-an`, `physics.ins-det`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-lists (score component 0.75), tied in the next score tier. The direct detector analysis, published-result reference in the abstract and multi-signal background approach support its placement within the tie. No HF/HN attention was found; citations were unavailable.
- **Claimed result:** The collaboration reports 90% CL upper limits for electron scattering via a light mediator from 0.04–10 GeV/c², improving by more than an order of magnitude over its comparison analysis (arXiv abstract).
- **Evidence type:** Experimental; XENONnT S2-only data analyzed with conditional normalizing flows, neural networks and gradient-boosted trees.
- **Caveat:** This is a limit, not a dark-matter detection. It is conditional on the detector-background model, analysis selections and light-mediator scattering assumptions.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Particle, nuclear & high-energy physics; Instrumentation & detectors; Computational & data methods

### 7. [New interactions of high-energy cosmic neutrinos: From the Hubble scale to Earth](https://arxiv.org/abs/2612.17079)
- **Abstract:** The authors model three new-interaction effects during high-energy neutrinos’ journey from extragalactic space through the Milky Way and Earth, then compare the resulting flavor and spectrum predictions with IceCube measurements.
- **Authors:** Mauricio Bustamante, Maria Petropavlova, Sudipta Das, Sanjib Kumar Agarwalla
- **arXiv:** `2612.17079v1` (published 2026-12-10T16:51:34Z; categories: `hep-ph`, `astro-ph.HE`, `hep-ex`, `hep-th`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-lists (score component 0.75), tied in the next score tier. Full-path transport and a linked repository of digitized results support its relative placement; these are not popularity signals. No HF/HN attention was found; citations were unavailable.
- **Claimed result:** For the tested mediator models, the authors find limits up to ten orders of magnitude weaker than earlier limits that omitted the full transport, and forecast possible future-telescope improvements by factors of 2–70 (arXiv abstract).
- **Evidence type:** Computational; model-dependent neutrino transport and comparison with IceCube flavor-composition and spectrum measurements.
- **Caveat:** The limits and projections depend on the mediator and interaction models considered; the abstract emphasizes that full transport materially weakens prior bounds, not that a new interaction has been observed.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Particle, nuclear & high-energy physics; Astrophysics; Computational & data methods

### 8. [Explaining dense perturbers in strong lensing with a small-scale-enhanced primordial power spectrum](https://arxiv.org/abs/2612.16183)
- **Abstract:** Using simulations and a semi-analytic concentration model, the authors find that a blue-tilted primordial power spectrum can reproduce the high inferred concentrations of perturbers in two strong-lensing systems and constrain the model with other astrophysical bounds.
- **Authors:** Jianhao Wu, Tsang Keung Chan, Samuel Lange, Haina Huang
- **arXiv:** `2612.16183v1` (published 2026-12-10T06:06:34Z; categories: `astro-ph.CO`, `astro-ph.GA`, `gr-qc`, `hep-ph`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-lists (score component 0.75), tied in the next score tier. Its use of two observed lens systems plus simulated/model comparison gives it cross-field relevance; no independent attention signal was found. HF/HN attention was absent and citations unavailable.
- **Claimed result:** The authors report that their blue-tilted-spectrum simulations reproduce both systems’ concentrations within 1σ and combine lensing lower bounds with Milky Way-dwarf and Lyman-α upper bounds to restrict parameter space (arXiv abstract).
- **Evidence type:** Observationally constrained computational/theoretical study; two strong-lensing systems, blue-tilted simulations, a semi-analytic concentration–mass model and external astrophysical bounds.
- **Caveat:** The result depends on the assumed primordial-spectrum shape and concentration–mass modeling, and the reported lensing fit uses two systems; it is not independent confirmation of a new component of dark matter.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Cosmology & gravitation; Astrophysics

### 9. [Nanocavity-enabled anti-Stokes initialisation of trions in quantum dots](https://arxiv.org/abs/2612.17341)
- **Abstract:** Experiments on CdSe/CdS quantum dots in plasmonic nanocavities show anti-Stokes emission for pump photons up to 400 meV below the exciton, with observations supporting a surface-state-assisted trion-like emission pathway.
- **Authors:** Lille Børresen, Zhenyao Jiang, Rowena Davies, Shijie Zhu, Ishaan Lohia, et al.
- **arXiv:** `2612.17341v1` (published 2026-12-10T18:59:51Z; categories: `cond-mat.mes-hall`, `cond-mat.mtrl-sci`, `physics.optics`, `quant-ph`)
- **Evidence for ranking:** Collector score 0.75 from 3 cross-lists (score component 0.75), tied in the next score tier. The unusual measured spectral shift and optics/materials/quantum-physics cross-listing support its placement; no independent attention signal was found. HF/HN attention was absent and citations unavailable.
- **Claimed result:** The authors report a narrow excitation resonance, linear power dependence, faster prompt decay and correlated optical signatures that support their proposed charge-priming cycle (arXiv abstract).
- **Evidence type:** Experimental; photoluminescence and ligand-Raman measurements on CdSe/CdS core/shell quantum dots embedded in plasmonic nanocavities.
- **Caveat:** The trion-like surface-state pathway is supported by signatures and proposed by the authors, not uniquely established; the non-equilibrium interfacial energy-transfer mechanism remains an interpretation.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Condensed matter & materials; Atomic, molecular & optical physics; Quantum information

## Trending Research Themes

- **Physics-guided computation:** A shared methodological thread is extracting better physical behavior from computational models. The turbulence study relates DDPM spectral error to a crossover in signal-to-noise and tests schedulers; XENONnT uses learned background models in a real rare-event search; the cosmic-neutrino paper combines transport across several environments. These are distinct applications, not independent validation of one technique.
- **Quantum dynamics and fault tolerance:** The noisy-fermion paper maps averaged dynamics to integrable spin models and finds multipartite entanglement beyond quasiparticle pairs; the quantum-code paper gives algebraic conditions on transversal logical gates. Both are theoretical, but address separate issues—dynamics and error-corrected operations.
- **Strong-field and small-scale cosmology:** The Kerr waveform calculation extends perturbative predictions into strong gravity; the lensing study tests a small-scale-enhanced primordial spectrum against two dense perturbers; the MOND white paper reviews tests from galaxies through cosmology. These are different frameworks and evidence types, not convergent confirmation of one gravitational model.
- **Light–matter interfaces:** The quantum-dot work uses plasmonic confinement to access sub-gap anti-Stokes emission. Its proposed charged-state pathway is a candidate mechanism, not a demonstrated device capability.

## Open Problems and Research Directions

- **Author-stated — disentangle sources of turbulence-model error:** The authors say their experiments do not separate scheduler-induced reconstruction budgets from intrinsic network frequency bias, nor training-time from sampling-time budgets. A useful next test is a controlled factorial comparison that varies each budget independently, then tests their spectrum-matched scheduler on conditional super-resolution or temporal rollout; the paper also identifies 3-D and non-Gaussian extensions as open (2612.16505).
- **Author-stated — close the integrability and cluster-expansion gaps:** The noisy-fermion paper leaves a proof of the su(ν) Gaudin structure for general ν, calculation of connected clusters from Bethe ansatz, and proof for the ν→∞ QSSEP limit. Extending the analysis to other initial states and full counting statistics would test how robust the entanglement picture is (2612.16447).
- **Author-stated — connect code structure to code families:** The quantum-code authors propose computing the charge group for known code families and extending the framework to multi-qudit diagonal gates and infinite-dimensional local spaces. Applying the lattice criterion across explicit code families could determine which abstract gate constraints are operationally useful (2612.16341).
- **Evidence-tied synthesis — test astrophysical model dependence with independent regimes:** The lensing fit uses two systems and a blue-tilted-spectrum/concentration model, while the MOND paper surveys scale-dependent tests and the neutrino paper shows that transport assumptions can substantially change bounds. Additional lens systems and measurements at complementary scales, analyzed under explicitly compared models, would help determine which inferences are robust; this is a proposed direction, not a result reported by those papers (2612.16183, 2612.15663, 2612.17079).

## Takeaway

The best-supported cross-paper pattern is methodological: carefully structured computation and theory are being used to expose where simpler approximations fail, from high-wavenumber turbulence and noisy entanglement to detector backgrounds and neutrino transport. The collection provides little evidence of social or citation momentum, so it should be read as a cross-list- and result-informed sample of notable new work—not as a measured popularity chart or a comprehensive account of physics.

## Method and sources

- **Window:** 2026-12-09 19:00:00 UTC through 2026-12-10 19:00:00 UTC; announcement batch 2026-12-11 01:00:00 UTC. The report uses this prior batch because the supplied daily signal file is for 2026-12-11; it is not a same-day 2026-12-13 batch. Snapshot checked 2026-12-13 03:15 UTC.
- **Archive scope:** The supplied collector covered `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`. Its arXiv source returned 518 records and a 150-candidate pool; all nine selected abstract pages were checked directly on arXiv, including version, submission timestamp, authors, abstract and categories. The three highest-ranked full texts were read in arXiv HTML.
- **Ranking:** The collector’s file reports 0 candidates with social/citation attention (`with_attention: 0`). The selected records score 1.00 from 4–5 cross-lists or 0.75 from 3 cross-lists; the cited scores are the collector’s supplied score and component, driven entirely by cross-listing. Ties are ordered using cross-field relevance and concrete result type, not asserted popularity. Zero means no attention signal was found, not that a work is unimportant. No Semantic Scholar citation counts or influential-citation metrics are reported because that source was unavailable in the signal collection. The collector reports Hugging Face, Hacker News and arXiv lookup as available; no independent expert coverage is used here.
- **Sources:** Candidate and score data: `/home/yizhuan/.research/physics/daily/arxiv-trending-physics-daily-2026-12-11.signals.json`. Primary abstract pages: the nine canonical arXiv links above. Full text for the leading three: `https://arxiv.org/html/2612.16505`, `https://arxiv.org/html/2612.16447`, `https://arxiv.org/html/2612.16341`. Semantic Scholar was unavailable to the collector; no attention is inferred from that absence.
