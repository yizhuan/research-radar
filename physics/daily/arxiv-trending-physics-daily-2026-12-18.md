# Physics on arXiv — 18 December 2026 announcement batch

Eight notable recent papers span particle theory, magnetized turbulence, condensed-matter experiments, and quantum many-body physics. The strongest shared pattern is the use of structured computational models—ranging from AI-assisted cataloguing to finite-box MHD simulations—to connect large theory spaces or complex dynamics to testable physics. Spoken agenda: first the attention signal, then turbulence and symmetry, then experimental and phenomenological results, ending with open questions. arXiv provides no official trending chart; this ordering is inferred from sparse attention signals and cross-listing, with limited citation evidence for recent papers, so it is a notable-papers list rather than a measured popularity ranking.

## Top papers (ranked)

### 1. [BSM Atlas: Forces and Matter Beyond the Standard Model](https://arxiv.org/abs/2612.27739)
- **Abstract:** The authors present a machine-assisted catalogue of 11,688 beyond-Standard-Model field-content theories, extracted from hep-ph literature, and show how it can organize prior work and support future comparative calculations.
- **Authors:** Davi Bastos Costa, James Evans, Chenhao Tan
- **arXiv:** `2612.27739v1` (published 2026-12-17 01:36:40 UTC; categories: `hep-ph`, `cs.AI`)
- **Evidence for ranking:** Highest signal-file score (2.676): Hugging Face featured listing with 1 upvote and 1 comment (weighted component 2.079), 1 GitHub star (code-stars component 0.347), and 1 cross-list (component 0.25). These are modest but the only recorded non-cross-list attention in the selected pool.
- **Claimed result:** The authors report 11,688 distinct theories across 258 gauge algebras, built from AI-assisted extraction of 146,066 hep-ph papers, and provide examples of anomaly equations and renormalizable-operator counts.
- **Evidence type:** Computational; AI-assisted text/equation/table extraction, validation and catalogue construction from arXiv literature.
- **Caveat:** The atlas groups theories by gauge algebra and matter content, not by interactions or parameter choices; the authors describe a finer Lagrangian-level classification as future work, and the catalogue depends on extraction and normalization choices.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics; Computational & data methods

### 2. [Inverse Kinetic-Energy Cascade in Periodic, Velocity-driven Weak Magnetohydrodynamic Turbulence](https://arxiv.org/abs/2612.27571)
- **Abstract:** Fourier-driven simulations show that weak three-dimensional MHD turbulence can transfer perpendicular kinetic energy into the largest-scale global k-parallel-zero mode when finite-box effects and direct forcing of that component coincide.
- **Authors:** Jungyeon Cho, A. Lazarian
- **arXiv:** `2612.27571v1` (published 2026-12-16 21:53:50 UTC; categories: `astro-ph.HE`, `astro-ph.GA`, `astro-ph.SR`, `physics.flu-dyn`, `physics.plasm-ph`, `physics.space-ph`)
- **Evidence for ranking:** Signal-file score 1.0, entirely from 5 cross-lists across astrophysics, fluid, plasma and space physics; no Hugging Face or Hacker News attention was recorded for this candidate. Its high cross-field reach and accepted-for-ApJ status support inclusion, not a claim of readership.
- **Claimed result:** The authors find inverse transfer when the box-to-cascade-length ratio is small and the global k-parallel-zero velocity is directly driven; sampled transition intervals overlap around a few tenths, but do not establish a universal threshold.
- **Evidence type:** Computational; Fourier-driven numerical simulations of weak three-dimensional MHD turbulence with comparisons across forcing scales and a reference run omitting the global k-parallel-zero forcing.
- **Caveat:** The result is tied to periodic, Fourier-driven setups; the authors explicitly say their sampling does not determine a universal critical ratio, and the transfer disappears in the comparable run without direct forcing of the long-coherence mode.
- **Announcement type:** new submission
- **Themes:** Plasma & fluid physics; Astrophysics; Computational & data methods

### 3. [Velocity Condensation in Periodic Sub-Alfvénic Turbulence](https://arxiv.org/abs/2612.27583)
- **Abstract:** A theoretical model explains how a periodic domain interrupts the weak MHD cascade, feeds quasi-two-dimensional motions into an inverse transfer, and limits the resulting large-scale velocity condensate through magnetic-field geometry and shear.
- **Authors:** A. Lazarian, Jungyeon Cho
- **arXiv:** `2612.27583v1` (published 2026-12-16 22:00:40 UTC; categories: `astro-ph.HE`, `astro-ph.GA`, `physics.flu-dyn`, `physics.plasm-ph`, `physics.space-ph`)
- **Evidence for ranking:** Signal-file score 1.0, from 4 cross-lists across astrophysics, fluid, plasma and space physics. It is also explicitly paired in the abstract with the companion simulation paper ranked above and is accepted for ApJ; no independent social-attention signal was recorded.
- **Claimed result:** The authors derive a self-arrest mechanism for the condensate and argue that the kinetic excess and associated magnetic-to-kinetic scaling in periodic sub-Alfvénic simulations can be a finite-box effect, not evidence by itself for changing astrophysical magnetic-field estimates.
- **Evidence type:** Theoretical; analytical physical model tested against companion numerical simulations and a public-data Fourier-space calculation.
- **Caveat:** Its astrophysical implications remain model-dependent: the central interpretation concerns periodic numerical domains, and the paper cautions against directly transferring the finite-box scaling into observational magnetic-field estimators.
- **Announcement type:** new submission
- **Themes:** Plasma & fluid physics; Astrophysics; Computational & data methods

### 4. [Continuous non-invertible symmetries in the Potts model](https://arxiv.org/abs/2612.29417)
- **Abstract:** The authors construct continuous families of non-invertible symmetries in the 1+1D Q-state Potts model for Q at least 4, including away from criticality and with disorder, and use them to identify Hilbert-space fragmentation for Q at least 5.
- **Authors:** Arkya Chatterjee, Nathanan Tantivasadakarn
- **arXiv:** `2612.29417v1` (published 2026-12-17 18:57:02 UTC; categories: `cond-mat.str-el`, `cond-mat.stat-mech`, `hep-th`, `math.QA`, `quant-ph`)
- **Evidence for ranking:** Signal-file score 1.0 from 4 cross-lists linking condensed matter, high-energy theory and quantum physics. No Hugging Face or Hacker News engagement was recorded; cross-subfield reach is the placement signal.
- **Claimed result:** The authors show that quantum-permutation-group symmetries explain excited-state degeneracies beyond invertible S_Q symmetry and imply Hilbert-space fragmentation for Q at least 5.
- **Evidence type:** Theoretical; symmetry construction and analysis of the Potts Hamiltonian.
- **Caveat:** The claims are theoretical and apply to the stated Potts-model regimes; the abstract does not report an experimental realization or quantitative test in a material.
- **Announcement type:** new submission
- **Themes:** Condensed matter & materials; Quantum information

### 5. [Evidence of picosecond crystallization in gold](https://arxiv.org/abs/2612.27433)
- **Abstract:** Combining free-electron-laser pumping, ultrafast electron diffraction and molecular-dynamics simulations, the authors report picosecond recovery of face-centered-cubic order from liquid nuclei in gold films, associated with a coherent sub-THz lattice-breathing mode.
- **Authors:** Emiliano Principi, Othmane Benhayoun, Carlo Spezzani, Mauro Trovo, Gabor Kurdi, et al.
- **arXiv:** `2612.27433v1` (published 2026-12-16 19:16:29 UTC; categories: `cond-mat.mtrl-sci`, `cond-mat.soft`, `physics.chem-ph`, `physics.optics`)
- **Evidence for ranking:** Signal-file score 0.75 from 3 cross-lists spanning materials, soft matter, chemical physics and optics; no external discussion or citation signal was recorded. It is a concrete experimental result with complementary simulation, not evidence of broad readership.
- **Claimed result:** The authors interpret a rise in the gold Bragg peak around 10–14 ps, alongside attenuation of the liquid-scattering peak, as evidence of picosecond recrystallization; simulations associate it with stress relaxation and an acoustic mode.
- **Evidence type:** Experimental and computational; single-shot ultrafast electron diffraction at FERMI/TIMEX with an EUV free-electron-laser pump, supported by large-scale molecular dynamics.
- **Caveat:** The electron probe samples a spatial mixture of melted, solid-liquid coexistence and relatively unperturbed regions; the simulations use an interatomic potential independent of electronic temperature, a limitation the authors discuss.
- **Announcement type:** new submission
- **Themes:** Condensed matter & materials; Instrumentation & detectors

### 6. [Constraints on dark photons from continuous wave superradiance searches](https://arxiv.org/abs/2612.27354)
- **Abstract:** A semi-analytical population model maps existing LIGO–Virgo–KAGRA continuous-wave upper limits to constraints on ultralight vector bosons, including cloud self-gravity and kinetic mixing, but finds the inference depends on Galactic black-hole demographics.
- **Authors:** Masha Baryakhtar, Ella Henry, Cristina Mondino
- **arXiv:** `2612.27354v1` (published 2026-12-16 19:00:02 UTC; categories: `hep-ph`, `astro-ph.GA`, `astro-ph.HE`, `gr-qc`)
- **Evidence for ranking:** Signal-file score 0.75 from 3 cross-lists across particle phenomenology, astrophysics and gravitation. No Hugging Face or Hacker News attention was recorded; the result's existing-data connection and public analysis pipeline add scientific relevance, not measured popularity.
- **Claimed result:** Under the paper's stated Galactic black-hole population assumptions, the authors derive exclusions near a decade of vector-boson masses around 10^-13 eV for kinetic mixing below 10^-8, with a wider range for some masses.
- **Evidence type:** Theoretical and computational phenomenology; semi-analytical signal/population modelling interpreted against existing all-sky LVK continuous-wave strain upper limits.
- **Caveat:** The limits depend on poorly known Galactic black-hole mass and natal-spin distributions; the authors note that the expected signal count is most sensitive to the spin distribution, so these are model-conditioned constraints, not a detection.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics; Astrophysics; Cosmology & gravitation

### 7. [Imaging spin-glass formation one flip at a time](https://arxiv.org/abs/2612.29433)
- **Abstract:** Nondestructive time-resolved imaging of a 15-spin cavity-mediated glass shows an ultrametric hierarchy forming after the glass transition and then evolving through sparse single-spin flips across hundreds of driven, dissipative replicas.
- **Authors:** David Atri Schuller, Giulia Z. Socolof, Deven P. Bowman, Rin Kuroda, Surya Ganguli, et al.
- **arXiv:** `2612.29433v1` (published 2026-12-17 18:59:13 UTC; categories: `quant-ph`, `cond-mat.dis-nn`, `cond-mat.quant-gas`, `cond-mat.stat-mech`)
- **Evidence for ranking:** Signal-file score 0.75 from 3 cross-lists spanning quantum physics and condensed-matter subfields. No external attention or citation signal was recorded; its direct time-resolved measurement is a concrete scientific signal, not a popularity proxy.
- **Claimed result:** The authors observe the occupied spin configurations branching into an ultrametric hierarchy; weakly constrained spins branch while the predicted rigid backbone does not.
- **Evidence type:** Experimental; nondestructive imaging of 15 cavity-mediated spins every 25 microseconds over hundreds of replicas and a roughly 10-ms lifetime.
- **Caveat:** The observed system is small and driven-dissipative, so extrapolation to equilibrium bulk spin glasses and macroscopic memory dynamics remains open.
- **Announcement type:** new submission
- **Themes:** Condensed matter & materials; Quantum information

### 8. [From local bubble nucleation to global conversion: real-time false-vacuum decay in three spatial dimensions](https://arxiv.org/abs/2612.28300)
- **Abstract:** Three-dimensional lattice simulations compare local bubble-crossing and global-conversion times in thermal false-vacuum decay, finding that similar rates can coexist with distinct growth delays and different damping dependence.
- **Authors:** Haiyang Wang, Ligong Bian
- **arXiv:** `2612.28300v1` (published 2026-12-17 09:58:58 UTC; categories: `hep-lat`, `astro-ph.CO`, `hep-ph`, `hep-th`)
- **Evidence for ranking:** Signal-file score 0.75 from 3 cross-lists across lattice theory, cosmology, phenomenology and high-energy theory. No social-attention or citation signal was recorded; the inclusion reflects cross-field reach and its explicit comparison of simulation schemes.
- **Claimed result:** The authors report that in Langevin runs the cluster-crossing and global-conversion rates remain close across their temperature scan, while Hamiltonian crossing rates rise more steeply and reach roughly twice the Langevin rate at the highest sampled temperature.
- **Evidence type:** Computational; three-dimensional Langevin and Hamiltonian lattice dynamics, with a matched one-loop calculation for comparison.
- **Caveat:** The matched one-loop result captures the qualitative temperature trend but substantially underestimates the Langevin rate at the reference renormalization scale; the findings are simulation-based rather than observations of cosmological vacuum decay.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics; Computational & data methods; Cosmology & gravitation

## Trending Research Themes

- **Finite-domain MHD and inverse transfer:** Cho & Lazarian's simulation and companion model (2612.27571, 2612.27583) connect box-to-cascade scale, directly driven long-coherence velocity modes, local-field geometry and self-arrest. These are a paired numerical/theoretical account, not independent confirmation; both warn that periodic-box behavior should not be read uncritically as astrophysical evidence.
- **Time-resolved many-body structure:** Gold diffraction (2612.27433) and spin-glass imaging (2612.29433) use ultrafast or repeated nondestructive measurements to follow structural organization dynamically rather than infer it from static snapshots. They are separate experiments in distinct systems, not corroborations of one result.
- **Theory spaces made computationally navigable:** BSM Atlas (2612.27739) applies AI-assisted extraction and standardization to a large hep-ph corpus; this is a data infrastructure contribution, not a new particle detection. False-vacuum dynamics (2612.28300) likewise shows how simulation choices can materially affect inferred rates.
- **Bridging fundamental parameters to existing observations:** The dark-photon analysis (2612.27354) translates LVK continuous-wave limits into conditional particle-physics constraints, while stressing population-model dependence. It is a reinterpretation of existing searches, not a new gravitational-wave detection.
- **Symmetry as a cross-field organizing principle:** The Potts-model result (2612.29417) links condensed-matter statistical mechanics, quantum physics and high-energy theory through non-invertible symmetries; its cross-listing is an archive-level link, not experimental validation.

## Open Problems and Research Directions

- **Open problem (authors' stated uncertainty):** The MHD simulations do not resolve a universal transition ratio, and their inverse transfer requires a particular long-parallel-coherence component in the forcing (2612.27571). **Direction (synthesis):** test the transition across larger resolution and box-size scans, alternative forcing, and local-field definitions before using the scaling in astrophysical inference.
- **Open problem (authors' model dependency):** The velocity-condensate interpretation depends on finite periodic geometry, while the measured astrophysical relevance remains uncertain (2612.27583). **Direction (synthesis):** compare controlled periodic and open/real-space driven simulations and quantify their impact on magnetic-field estimators.
- **Open problem (authors' stated systematic):** The dark-photon exclusions depend most strongly on the poorly constrained natal-spin distribution of Galactic black holes (2612.27354). **Direction (synthesis):** re-run the public pipeline against updated black-hole population constraints and report sensitivity across alternative spin priors.
- **Open problem (authors' stated measurement/model limits):** Gold's phase-mixture probe and temperature-independent interatomic potential limit direct separation of local crystallization dynamics and simulation fidelity (2612.27433). **Direction (synthesis):** improve spatial/temporal resolution and test temperature-dependent potentials against diffraction observables; the authors specifically note thinner foils as a route to faster breathing and improved timing.
- **Open problem (scope):** The spin-glass result tracks only 15 spins in a driven-dissipative platform, leaving equilibrium and larger-system behavior untested (2612.29433). **Direction (synthesis):** extend the monitored system size and compare driving protocols to test whether the observed branching and rigid-backbone separation persist.

## Takeaway

The most distinctive scientific content in this batch is not a single purported discovery but a blend of direct time-resolved measurements, carefully bounded simulation results, and tools for organizing theory or translating existing data into constraints. The attention evidence is thin—only one selected candidate carries non-cross-list engagement—and several results are explicitly conditional on finite-box, probe-mixture, or population assumptions.

## Method and sources

- **Window:** daily announcement batch covering first submissions/revisions from 2026-12-16 19:00:00 UTC through 2026-12-17 19:00:00 UTC; announced 2026-12-18 01:00:00 UTC. As the current date is 2026-12-19 and no newer batch was supplied, this is the prior available batch.
- **Snapshot:** signal file generated 2026-12-19 03:23:39 UTC. The output is point-in-time and uses the batch date, not the snapshot date, in its filename.
- **Coverage:** the prepared candidate pool reports 577 arXiv records for `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`; the collector reports arXiv, Hugging Face, Hacker News and arXiv lookup as available. All eight selected arXiv abstract pages were checked for version, timestamp, authors, categories and abstract. Full-text arXiv HTML was also inspected for the BSM Atlas, both MHD papers, gold crystallization and dark-photon analysis.
- **Inference:** candidate ordering uses the supplied deterministic scores and their components as primary attention evidence, then cross-field relevance, concrete scientific content and recency as tie-breakers. Because the pool contains only one candidate with non-cross-list engagement, the ranking is presented as notable recent papers, not a popularity leaderboard. A zero score or missing engagement is not evidence of low scientific importance.
- **Unavailable source:** Semantic Scholar citation and influential-citation signals were unavailable for this snapshot (the supplied collector recorded an HTTP 429); no citation momentum is claimed. Its source status is disclosed here, not used to imply absence of attention.
- **Sources:** arXiv primary abstract pages linked in each heading; signal file `/home/yizhuan/.research/physics/daily/arxiv-trending-physics-daily-2026-12-18.signals.json`; Hugging Face listing for 2612.27739: https://huggingface.co/papers/2612.27739; source collector coverage and weights as recorded in that signal file.
