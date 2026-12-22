# arXiv physics — 2026-12-22 announcement batch

Five notable papers from the latest daily batch, with a conspicuous mix of astrophysical inference, numerical plasma physics, and X-ray spectroscopy. Spoken agenda: first the methods and simulations, then dark-matter and neutrino constraints, and finally a beyond-GR binary model. Caveat: arXiv publishes no official trending chart; this is an inferred ordering based on cross-listing because no candidate had matched Hugging Face or Hacker News attention, while citation data were unavailable.

## Top papers (ranked)

### 1. [Spectroscopy from resonant soft X-ray scattering with a Kramers-Kronig consistent transition basis](https://arxiv.org/abs/2612.32376)
- **Abstract:** The authors fit Kramers–Kronig-consistent Gaussian–Dawson transition bases directly to resonant soft X-ray scattering data, recovering optical constants and resolving chemical transitions in buried films without requiring separate NEXAFS standards.
- **Authors:** Harlan Heilman, Kas Andrle, Qi Zhang, Brian A. Collins, Thomas J. Ferron
- **arXiv:** `2612.32376v1` (published 2026-12-19 16:30:59 UTC; categories: `cond-mat.mtrl-sci`, `cond-mat.soft`, `physics.chem-ph`, `physics.data-an`, `physics.optics`)
- **Evidence for ranking:** Collector score 1.00, entirely from its four cross-list categories (weighted cross-list component 1.00); among the tied top-score papers, selected for a concrete experimental spectroscopy method spanning materials, optics, and chemical physics.
- **Claimed result:** The authors report that transmission fits recover consistent optical constants from either NEXAFS-seeded or random starting peaks, while reflection data resolve transitions through uncured and cured spin-on-glass films; they argue this enables structure-resolved NEXAFS of otherwise inaccessible environments.
- **Evidence type:** experimental; integrated-intensity transmission RSoXS measurements of PS-b-PMMA films and reflectivity measurements of spin-on-glass underlayers.
- **Caveat:** The authors note that transition widths and the absorption-edge energy are weakly constrained, especially where measured energies are sparse; spectra between measured energies remain underdetermined.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** Condensed matter & materials; Instrumentation & detectors; Computational & data methods

### 2. [The Effect of Numerical Discretization on Dissipation Scales in Ideal Magnetohydrodynamic Turbulence Simulations](https://arxiv.org/abs/2612.31861)
- **Abstract:** The authors introduce the high-order WENO code Spartha and compare it with AthenaPK in forced ideal-MHD turbulence simulations, finding that higher-order reconstruction moves numerical dissipation to smaller scales and sharpens its spectral onset.
- **Authors:** Carolyn Wendeln, Andrew Christlieb, Brian W. O'Shea, Philipp Grete
- **arXiv:** `2612.31861v1` (published 2026-12-19 02:47:44 UTC; categories: `astro-ph.GA`, `astro-ph.HE`, `astro-ph.SR`, `physics.flu-dyn`, `physics.plasm-ph`)
- **Evidence for ranking:** Collector score 1.00, entirely from four cross-list categories (weighted cross-list component 1.00); selected among the tied top-score papers for the direct, measurable comparison of numerical formulations in a shared physical problem.
- **Claimed result:** The authors find that higher-order reconstruction extends energy spectra to higher wavenumbers and produces a sharper dissipation profile, using energy spectra, shell-to-shell transfers, and scale-wise budgets.
- **Evidence type:** computational; Spartha and AthenaPK simulations of forced, nearly isothermal subsonic and nearly incompressible MHD turbulence, with standard hydrodynamic/MHD code tests.
- **Caveat:** The result concerns idealized, forced, nearly isothermal regimes and numerical rather than physical dissipation; the paper does not establish that the same scale shifts hold across all plasma regimes or resolutions.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** Plasma & fluid physics; Astrophysics; Computational & data methods

### 3. [Observationally Inferred Velocity-Dependent J-Factors of the Milky Way Halo for Dark Matter Indirect Detection](https://arxiv.org/abs/2612.31732)
- **Abstract:** The author combines Milky Way mass models, halo substructure, and velocity-dependent annihilation to calculate revised dark-matter J-factors and reinterpret published Fermi-LAT limits.
- **Authors:** Sutirtha Mukherjee
- **arXiv:** `2612.31732v1` (published 2026-12-18 22:57:04 UTC; categories: `astro-ph.HE`, `astro-ph.CO`, `astro-ph.GA`, `hep-ex`, `hep-ph`)
- **Evidence for ranking:** Collector score 1.00, entirely from four cross-list categories (weighted cross-list component 1.00); selected among the tied top-score papers for its explicit bridge between Galactic dynamics and particle-physics annihilation models.
- **Claimed result:** Applying three Milky Way halo models to published Fermi-LAT line-flux limits changes the stated 102-GeV s-wave limit in the 41° region from 7.09×10⁻²⁸ to 2.65×10⁻²⁸ cm³ s⁻¹; the author also reports an approximately 10% change in the p-wave limit from orbital anisotropy.
- **Evidence type:** computational; mass models fitted to rotation-curve data, Eddington-inversion velocity distributions, subhalo modeling, and published Fermi-LAT and LUX-ZEPLIN results.
- **Caveat:** The author identifies the poorly constrained inner Milky Way dark-matter density profile as a major uncertainty near the Galactic center; calculations also depend on the adopted mass models and halo assumptions. These are reinterpretations, not a dark-matter detection.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** Astrophysics; Particle, nuclear & high-energy physics; Cosmology & gravitation

### 4. [Interpreting the Diffuse Supernova Neutrino Background Signal: Flux and Spectral Hardness](https://arxiv.org/abs/2612.32422)
- **Abstract:** Across 10,800 combinations of stellar-population, core-collapse, and neutrino-emission inputs, the authors examine how the diffuse supernova neutrino background flux and spectral hardness relate to the recent Super-Kamiokande indication.
- **Authors:** Andrew Caruso, Shunsaku Horiuchi, Tomoya Kinugawa, Volodymyr Takhistov
- **arXiv:** `2612.32422v1` (published 2026-12-19 17:21:44 UTC; categories: `astro-ph.HE`, `astro-ph.SR`, `hep-ex`, `hep-ph`)
- **Evidence for ranking:** Collector score 0.75, entirely from three cross-list categories (weighted cross-list component 0.75); selected among the tied papers for a broad parameter study with a direct comparison to a reported neutrino-background indication.
- **Claimed result:** The authors' fiducial 13.3–35 MeV electron-antineutrino flux is 3.8 cm⁻² s⁻¹, close to the SK best-fit indication; they find that flux and spectral-hardness measurements could distinguish a higher core-collapse rate from more high-energy emission by black-hole-forming collapses.
- **Evidence type:** computational; 10,800 model combinations spanning binary stellar population synthesis, core-collapse outcomes, and neutrino-emission prescriptions, compared with the SK indication.
- **Caveat:** The inferred flux depends on uncertain astrophysical and neutrino-model inputs; the SK result is an indication used as a benchmark, not a confirmed DSNB detection established by this modeling paper.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** Astrophysics; Particle, nuclear & high-energy physics; Computational & data methods

### 5. [Asymmetric binary modelling beyond vacuum GR: the interplay between scalar cloud and scalar charge](https://arxiv.org/abs/2612.31478)
- **Abstract:** The authors develop a relativistic perturbative treatment of asymmetric binaries containing a scalar-charged secondary and a scalar cloud around the primary, and calculate their effects on gravitational-wave flux and phase.
- **Authors:** Andrea Maselli, Jack Purllant, Thomas P. Sotiriou
- **arXiv:** `2612.31478v1` (published 2026-12-18 19:00:01 UTC; categories: `gr-qc`, `astro-ph.HE`, `hep-ph`, `hep-th`)
- **Evidence for ranking:** Collector score 0.75, entirely from three cross-list categories (weighted cross-list component 0.75); selected among the tied papers for a specific connection between modified-gravity charges, bosonic clouds, and gravitational-wave inference.
- **Claimed result:** The authors report that, at small couplings, conservative corrections from the cloud's backreaction can dominate gravitational-wave dephasing, while the cloud structure suppresses the dissipative flux; they also assess measurability and mutual systematic biases.
- **Evidence type:** theoretical; fully relativistic perturbative modeling of single-field and two-field scenarios for asymmetric binaries.
- **Caveat:** These are model-based predictions, not observed gravitational-wave signals; their applicability and measurability depend on the assumed scalar fields, cloud structure, couplings, and perturbative regime.
- **Announcement type:** new submission, 2026-12-22 batch
- **Themes:** Cosmology & gravitation; Astrophysics; Particle, nuclear & high-energy physics

## Trending Research Themes

- **Astrophysical modeling feeding particle-physics inference:** The J-factor study maps Milky Way mass models and substructure onto Fermi-LAT annihilation limits, while the DSNB study maps uncertain stellar-collapse and neutrino inputs onto the Super-Kamiokande flux indication. These use different observables and are not independent confirmations of one another (Mukherjee; Caruso et al.).
- **Numerical and inverse-method control of what can be inferred:** The MHD comparison shows how discretization sets the simulated dissipation range; the RSoXS work similarly uses a constrained spectral basis to infer optical response from scattering measurements. This is a methodological parallel across distinct systems, not a shared instrument or dataset (Wendeln et al.; Heilman et al.).
- **Compact-object environments beyond vacuum GR:** The asymmetric-binary paper treats scalar charge and a surrounding scalar cloud together, connecting strong-field dynamics to possible gravitational-wave phase signatures (Maselli et al.). This is an isolated signal in this five-paper sample, not a recurring corpus-wide theme.

## Open Problems and Research Directions

- **Author-stated — spectral ambiguity:** RSoXS measurements constrain optical constants at sampled energies, but the authors state that many spectra can remain admissible between sparse measurement points and that some transition parameters are weakly constrained (Heilman et al.). **Research direction (synthesis):** acquire denser energy sampling and test whether additional geometries or independent spectroscopy reduce ambiguity in the fitted transition basis.
- **Author-stated — numerical dissipation:** The MHD paper highlights that the numerical method changes where the cascade is truncated and that unresolved scales complicate subgrid modeling (Wendeln et al.). **Research direction (synthesis):** run resolution and reconstruction-order studies across additional Mach/Alfvénic regimes, then compare inferred transfer budgets against simulations with explicit physical viscosity and resistivity.
- **Author-stated — inner-halo uncertainty:** The dark-matter J-factor result remains especially uncertain close to the Galactic center because the inner density profile is poorly constrained (Mukherjee). **Research direction (synthesis):** combine improved central kinematic constraints with alternative baryonic and halo-shape models, then propagate those alternatives through velocity-dependent and substructure-boosted J-factors.
- **Author-stated — separating DSNB causes:** The authors identify flux and spectral hardness as useful for distinguishing a higher core-collapse rate from an enhanced high-energy contribution from black-hole-forming collapses (Caruso et al.). **Research direction (synthesis):** forecast joint flux–hardness sensitivity for future neutrino measurements while varying the population and emission assumptions together.
- **Author-stated — coupled binary systematics:** The scalar-cloud and scalar-charge effects can bias one another's inferred gravitational-wave dephasing, and cloud backreaction may dominate at weak coupling (Maselli et al.). **Research direction (synthesis):** extend waveform calculations beyond the reported perturbative cases and test parameter degeneracies with realistic detector noise and source populations.

## Takeaway

The strongest cross-listing signals in this batch point to methods that control inference: extracting buried chemical structure from scattering, resolving numerical dissipation in MHD, and propagating uncertain Galactic or stellar models into particle-physics constraints. These are preprint claims; the apparent breadth is more secure than any claim of measured popularity, and the most consequential results remain conditional on sampling, numerical, or astrophysical-model assumptions.

## Method and sources

- **Window:** daily arXiv announcement batch dated 2026-12-22; submission window 2026-12-18 19:00:00 UTC through 2026-12-21 19:00:00 UTC; announced 2026-12-22 01:00:00 UTC. This is the latest batch, not a prior-batch substitute. Snapshot: 2026-12-22 03:18:56 UTC.
- **Coverage:** the configured physics archives were queried together through the arXiv API (`physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, `quant-ph`); the query returned 243 records for the window. The supplied signal file's candidates array contains 150 unique IDs; the other 93 records are single-category papers and do not exceed the selected cross-list-based signals. Each selected paper's canonical arXiv abstract page was checked; the top three were also checked against the available arXiv HTML full text.
- **Inference:** the signal file reports 0 candidates with external attention. The five papers are ordered first by the collector's disclosed score and cross-list component (scores 1.00 or 0.75); cross-listing is only a weak breadth signal, not a readership measure. Scores are not citation gains. No selected paper had a nonzero HF-upvote, Hacker News, or citation component in the supplied signals. A zero score or absent attention match is not evidence of scientific unimportance.
- **Sources:** [signal file](file:///home/yizhuan/.research/physics/daily/arxiv-trending-physics-daily-2026-12-22.signals.json); arXiv API announcement-window query; [RSoXS](https://arxiv.org/abs/2612.32376), [MHD turbulence](https://arxiv.org/abs/2612.31861), [Milky Way J-factors](https://arxiv.org/abs/2612.31732), [DSNB](https://arxiv.org/abs/2612.32422), and [asymmetric binaries](https://arxiv.org/abs/2612.31478). Hugging Face and Hacker News collection succeeded but returned no matched attention for these candidates; Semantic Scholar citation retrieval was unavailable, so citation totals are omitted.
