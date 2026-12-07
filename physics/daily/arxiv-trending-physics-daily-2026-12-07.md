# arXiv physics roundup — 2026-12-07 announcement batch

Eight notable papers from the latest physics-group batch, spanning low-background particle searches, high-resolution astrophysics, gravitational-wave detector design, and computational/theoretical physics. Brief agenda: a new sodium-axion constraint, an XRISM view of a young stellar system, then methods that stress-test models and extend quantum simulations. arXiv publishes no official trending chart; this is an inferred ordering from the supplied signals, with no external-attention records for the selected papers and limited citation evidence for very recent work. Read it as notable recent research, not as a popularity chart.

Window: 2026-12-03 19:00 UTC to 2026-12-04 19:00 UTC. Announcement batch: 2026-12-07 01:00 UTC (latest batch; not a prior-batch fallback). Snapshot: 2026-12-07 03:14:29 UTC, the signal file's generation time.

## Top papers (ranked)

### 1. [First Ultra-low Background Search for $^{23}$Na Axions from Carbon-Burning Stars with SALE under Gran Sasso](https://arxiv.org/abs/2612.07392)
- **Abstract:** SALE searched for the 440.2-keV line from Galactic carbon-burning-star axions with a 2-kg NaCl target and germanium spectrometer, finding no line and setting a coupling limit from 55.53 live days.
- **Authors:** Carlo Broggini, Giuseppe Di Carlo, Luca Di Luzio, Matthias Laubenstein, Claudio Toni
- **arXiv:** `2612.07392v1` (published 2026-12-04T12:41:50Z; categories: `hep-ex`, `astro-ph.HE`, `astro-ph.IM`, `astro-ph.SR`, `hep-ph`, `nucl-ex`)
- **Evidence for ranking:** Collector score 1.00 (cross-list component 1.00); five cross-list categories. The candidate carried no Hugging Face or Hacker News attention values.
- **Claimed result:** The authors report no 440.2-keV signal, a 90% Bayesian upper limit of 6.30 signal events, and—assuming the predicted Galactic axion flux and neglecting Earth attenuation—exclude the stated coupling interval in the strong-coupling Turner window.
- **Evidence type:** Experimental; 55.53 live days with SALE at Gran Sasso, a passive 2-kg NaCl capture target and a separate germanium photon spectrometer.
- **Caveat:** The coupling exclusion depends on the assumed Galactic flux and neglects attenuation in Earth; the experiment observes no candidate line.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Particle, nuclear & high-energy physics; Astrophysics; Instrumentation & detectors

### 2. [Ionization Signature of Circumstellar Material around the Class I Protostar Elias 29 Probed by XRISM/Resolve Fe K$\alpha$ Spectroscopy](https://arxiv.org/abs/2612.07190)
- **Abstract:** A 106-ks XRISM/Resolve observation of Elias 29 resolves neutral and possibly redshifted Fe K$\alpha$ components, while the authors' disk/envelope model does not explain the inferred low-ionization iron with X-rays and Galactic cosmic rays alone.
- **Authors:** Shun Inoue, Teruaki Enoto, Yoko Oya, Shinsuke Takasao, Hiroyuki Uchida, et al.
- **arXiv:** `2612.07190v1` (published 2026-12-04T09:59:58Z; categories: `astro-ph.SR`, `astro-ph.EP`, `astro-ph.GA`, `astro-ph.HE`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-list categories. The arXiv page says accepted for publication in The Astrophysical Journal, a checkable publication-status signal.
- **Claimed result:** The authors report equivalent widths of 32 (+29/-23) eV for an unshifted component and 26 (+26/-19) eV for a possible component shifted by -6 (+2/-2) eV (90% intervals), and discuss additional ionization or jet motion as explanations.
- **Evidence type:** Observational; 106-ks XRISM/Resolve high-resolution X-ray spectroscopy, interpreted with Cloudy photoionization calculations.
- **Caveat:** The redshifted component is tentative and its origin is ambiguous; conclusions about the ionization balance depend on the adopted disk/envelope model, including its treatment of X-ray scattering and stellar energetic particles.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Astrophysics; Instrumentation & detectors

### 3. [Optimizing Passive Optical Recycling For Gravitational-Wave Spectroscopy](https://arxiv.org/abs/2612.07301)
- **Abstract:** The paper optimizes passive two-output optical recycling circuits for inferring short gravitational-wave signals, reporting improved frequency/decay-time precision in a historical Livingston model while identifying sensitivity to waveform bias.
- **Authors:** Kashif Ammar Yasir
- **arXiv:** `2612.07301v1` (published 2026-12-04T11:14:47Z; categories: `quant-ph`, `astro-ph.IM`, `gr-qc`, `physics.optics`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-list categories link quantum optics, instrumentation and gravitational-wave physics.
- **Claimed result:** In the authors' historical Livingston model, a seven-resonator, 528.8-m design retains 93% of an inspiral-volume proxy and improves local shape precision by a factor of 4.25 for a specified 3-kHz waveform; a 48-m, three-resonator design gives a factor of 1.24.
- **Evidence type:** Computational; circuit optimization and Gaussian-noise recovery in a historical interferometer model, including 256 sampled static-linewidth perturbations per design.
- **Caveat:** The result is model- and waveform-specific, and the paper's missing-mode test shows increased sensitivity to waveform bias; it is a design study, not a demonstrated detector upgrade.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Cosmology & gravitation; Quantum information; Instrumentation & detectors

### 4. [Charge and spin inconsistencies limit size extrapolation in machine-learned potentials](https://arxiv.org/abs/2612.07113)
- **Abstract:** Testing nine public machine-learned potentials at the exact dissociation limit, the authors find charge/spin-related size-consistency errors that can grow strongly with fragment count and distort molecular predictions despite good isolated-molecule ionization energies.
- **Authors:** Jianrui Geng, Xiao-Ming Cao
- **arXiv:** `2612.07113v1` (published 2026-12-04T09:06:55Z; categories: `physics.chem-ph`, `cond-mat.mtrl-sci`, `cs.LG`, `physics.comp-ph`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-list categories. The exact-dissociation-limit test and quantified errors make the paper's methodological claim directly checkable.
- **Claimed result:** Across the nine tested potentials, the authors report errors of several eV for pairs and hundreds of eV for 64 fragments relative to each model's own integer-state energies, and connect the failures to charge handling and underestimated energy-slope discontinuities.
- **Evidence type:** Computational; exact-dissociation analysis and tests of nine public interatomic potentials, with applications to forces, relaxation, radical dissociation and solvated phenol ionization.
- **Caveat:** The reported magnitudes concern the tested models and stated reference energies; they should not be generalized to every machine-learned potential without testing its architecture and charge treatment.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Condensed matter & materials; Computational & data methods

### 5. [Near-optimal learning of observable dynamics in digital quantum simulation](https://arxiv.org/abs/2612.06634)
- **Abstract:** The authors introduce a classical surrogate with near-optimal sample-complexity scaling for predicting dynamical landscapes from limited digital-quantum-simulation data and demonstrate it on spin and fermionic examples.
- **Authors:** Yiming Lu, Xinbiao Wang, Yi-Hsin Lin, Antao Xiang, Tao Huang, et al.
- **arXiv:** `2612.06634v1` (published 2026-12-03T23:32:35Z; categories: `quant-ph`, `cs.AI`, `cs.IT`, `cs.LG`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-list categories. The abstract reports both a sample-complexity result and demonstrations on 50-qubit and 64-qubit models.
- **Claimed result:** For a fixed number of tunable Hamiltonian parameters, the proposed surrogate's sample complexity scales polynomially with evolution time and independently of system size; the authors report broader parameter-space predictions and prethermal edge-protection behavior in the example systems.
- **Evidence type:** Computational; a classical learning surrogate for digital quantum simulation, evaluated on a 50-qubit SPT chain and a 64-qubit two-dimensional anisotropic Ising model; the abstract reports experimental results but does not identify the processor in the available metadata.
- **Caveat:** The guarantee is stated for a fixed number of tunable parameters, and the demonstrations cover specified model systems rather than arbitrary Hamiltonians or experiments.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Quantum information; Condensed matter & materials; Computational & data methods

### 6. [Quantum Memory and Classicality during Inflation](https://arxiv.org/abs/2612.06534)
- **Abstract:** Using Gaussian quantum channels, the authors analyze memory, entanglement recovery and stochastic-approximation accuracy in inflationary models, finding regimes where a scalar stochastic description fails a prescribed tolerance after entanglement breaking.
- **Authors:** Kazuki Ikeda, Yaron Oz
- **arXiv:** `2612.06534v1` (published 2026-12-03T21:01:56Z; categories: `hep-th`, `astro-ph.CO`, `gr-qc`, `quant-ph`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-list categories spanning quantum theory, gravitation and cosmology. The arXiv comment reports Lean4 formalizations and code/data.
- **Claimed result:** In finite-turn examples, curvature-reference entanglement can recover after an entanglement-breaking interval, showing non-divisibility of the reduced dynamics; the paper also finds that scalar stochastic approximations do not satisfy the chosen tolerance uniformly in all regimes.
- **Evidence type:** Theoretical; Gaussian-channel analysis of constant-turn de Sitter and finite-turn inflationary models, with numerical simulations and formalized mathematical statements noted by the authors.
- **Caveat:** Conclusions are conditional on the modeled inflationary backgrounds, turn histories and selected Gaussian probes; they are not observational evidence of inflationary quantum memory.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Cosmology & gravitation; Quantum information

### 7. [Elliptic Integrable Models from Fusion Categories](https://arxiv.org/abs/2612.07029)
- **Abstract:** The authors construct elliptic integrable spin chains from fusion-category data, deriving five model families and identifying a fully anisotropic Ashkin–Teller model with the four-state Kashiwara–Miwa model at a specified parameter value.
- **Authors:** Yuan Miao, Yanming Su, Masahito Yamazaki, Xingyang Yu, Yi Zhang
- **arXiv:** `2612.07029v1` (published 2026-12-04T07:58:47Z; categories: `cond-mat.stat-mech`, `cond-mat.str-el`, `hep-th`, `math-ph`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-list categories spanning statistical mechanics, high-energy theory and mathematical physics.
- **Claimed result:** The authors show that fusion-channel projectors represent coupled Temperley–Lieb algebras and use an elliptic Baxterisation to construct five integrable-chain families, including XYZ, Ising zig-zag and fully anisotropic Ashkin–Teller models.
- **Evidence type:** Theoretical; algebraic construction and proofs for fusion-category quantum chains and their integrable lattice models.
- **Caveat:** These are mathematical constructions; the abstract does not report experimental realization or tests of the predicted models in a material system.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Condensed matter & materials; Quantum information

### 8. [Gradient expansion of the kinetic energy functional on the torus](https://arxiv.org/abs/2612.07447)
- **Abstract:** For noninteracting fermions, the authors rigorously derive the known fourth-order gradient expansion of the mixed-state kinetic-energy functional, with an error bound for slowly varying periodic perturbations of constant density.
- **Authors:** Mihály A. Csirik
- **arXiv:** `2612.07447v1` (published 2026-12-04T13:19:08Z; categories: `math-ph`, `cond-mat.stat-mech`, `physics.chem-ph`, `quant-ph`)
- **Evidence for ranking:** Collector score 0.75 (cross-list component 0.75); three cross-list categories. The arXiv comment provides a code repository, an additional reproducibility signal.
- **Claimed result:** The author proves, with an error bound, the Thomas–Fermi, one-ninth von Weizsäcker and Hodges gradient terms through fourth order under the stated periodic slow-variation assumptions.
- **Evidence type:** Theoretical; rigorous mathematical analysis for noninteracting fermions and periodic density perturbations.
- **Caveat:** The theorem is limited to slowly varying periodic perturbations of a constant density in the stated Sobolev class and does not by itself establish accuracy for arbitrary inhomogeneous or interacting systems.
- **Announcement type:** new submission, 2026-12-07 batch
- **Themes:** Condensed matter & materials; Computational & data methods

## Trending Research Themes

- Low-background and line-spectroscopy constraints: SALE's sodium target searches for an axion-induced 440.2-keV line, while XRISM/Resolve measures Fe K$\alpha$ fluorescence around Elias 29. These are different targets and instruments, not independent confirmations of one signal (2612.07392; 2612.07190).
- Model assumptions are part of the result: the axion bound depends on the Galactic flux and Earth attenuation; the Elias 29 interpretation depends on circumstellar radiative transfer; the gravitational-wave design depends on waveform shape and a historical interferometer model; the potential study exposes charge consistency as distinct from small-molecule accuracy (2612.07392; 2612.07190; 2612.07301; 2612.07113).
- Computation and mathematical structure cross several physics areas: learned surrogates target quantum-simulation parameter spaces, while fusion-category algebra and rigorous density-functional expansions supply complementary tools for many-body/statistical and materials physics (2612.06634; 2612.07029; 2612.07447).

## Open Problems and Research Directions

- Author-stated — In the SALE analysis, the flux assumption and neglected terrestrial attenuation delimit the coupling interpretation. Follow-up work could quantify Earth-transport effects and compare the result under alternative Galactic source models (2612.07392).
- Author-stated — Elias 29's possible redshift and low-ionization iron are not uniquely explained by the adopted model; scattering, stellar energetic particles and jet motion remain alternatives. Joint radiative-transfer and kinematic modeling, ideally with additional epochs or diagnostics, could discriminate among them (2612.07190).
- Author-stated — The gravitational-wave circuit study finds waveform-bias sensitivity and specifies loss/calibration targets. A next test is a sideband prototype and injection-recovery across a broader waveform family, beyond the historical Livingston model (2612.07301).
- Synthesis — The potential paper identifies size-consistency errors in nine models, while the quantum-simulation surrogate relies on fixed-parameter assumptions. A useful extension would stress-test both classes across larger system sizes and varied charge, spin and Hamiltonian sectors before extrapolating beyond the demonstrated cases (2612.07113; 2612.06634).
- Synthesis — The inflationary analysis finds that stochastic accuracy can fail after entanglement breaking in some regimes. Mapping the boundary across turn profiles and probe states, then identifying observables that could distinguish quantum-channel memory from scalar stochastic behavior, would test how robust that conclusion is (2612.06534).

## Takeaway

The strongest concrete experimental signals in this batch are a new direct axion constraint and an XRISM/Resolve spectrum whose interpretation remains model-dependent. Alongside them, several papers make useful theory and computation advances, especially by identifying where approximations or learned models fail; none should be read as settled consensus on the basis of this single preprint batch.

## Method and sources

- Window and archive scope: latest announcement batch, first submitted in 2026-12-03 19:00–2026-12-04 19:00 UTC; announced 2026-12-07 01:00 UTC. The collector covered `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`. Its signal file reports arXiv status `ok`, count/pool size 332; 150 scored candidate records are present in the file.
- Ranking basis: start from the supplied candidate scores. Every selected record is scored only on cross-listing (collector component 1.00 for the top entry; 0.75 for the remaining entries). HF/HN sources were available, but the collector reports `with_attention: 0`; zero means no attention signal was found, not lack of scientific importance. Selected arXiv abstract pages were checked directly; title, authors, abstract, publication date and categories were checked against those pages and the supplied arXiv metadata.
- Source availability: Semantic Scholar was unavailable in the signal collection (HTTP 429), so citation and influential-citation metrics were not used. A score-1.00 candidate, `2612.07473`, returned 404 from its purported arXiv abstract URL and was excluded rather than treated as verified. Full-text PDF extraction was not practical in this environment; the paper summaries rely on verified abstracts and arXiv page metadata. Targeted web searches did not provide reliable independent coverage for the selected new papers, so no external-coverage signal was used.
- Snapshot time: 2026-12-07 03:14:29 UTC (signal file generation time).
- Primary sources: [arXiv announcement metadata and signal file](https://arxiv.org); [2612.07392](https://arxiv.org/abs/2612.07392); [2612.07190](https://arxiv.org/abs/2612.07190); [2612.07113](https://arxiv.org/abs/2612.07113); [2612.07301](https://arxiv.org/abs/2612.07301); [2612.06634](https://arxiv.org/abs/2612.06634); [2612.06534](https://arxiv.org/abs/2612.06534); [2612.07029](https://arxiv.org/abs/2612.07029); [2612.07447](https://arxiv.org/abs/2612.07447).
