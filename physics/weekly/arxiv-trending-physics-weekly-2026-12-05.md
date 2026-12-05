Physics | weekly arXiv window ending 2026-12-03 — 8 ranked papers

The week's strongest attention signals cluster around computational physics tools and data-enabled scientific inference: crash simulation, cosmological forecasting, chemistry/biomolecular models, and a nearby black-hole system. Spoken agenda: first the highest-attention computational papers, then the observational and formal-physics outliers. This is an inferred ordering, not an official arXiv trending chart; recent papers have little citation history, and citation evidence is limited in this snapshot.

## Top papers (ranked)

### 1. [Crashtral: A Foundation Model for Full-Vehicle Crash Simulation](https://arxiv.org/abs/2612.04257)
- **Abstract:** Introduces Crashtral, a geodesic-patch multi-scale transformer trained on 55,000 finite-element crash simulations to generalize across vehicle designs and accelerate frontal-crash prediction.
- **Authors:** Benjamin Holzschuh, Cristiana Diaconu, Yann Dreze, Louis Serrano, Maria Marchenko, et al.
- **arXiv:** `2612.04257v1` (published 2026-12-02T18:02:05Z; categories: `cs.LG`, cross-list: `physics.comp-ph`)
- **Evidence for ranking:** Collector score 8.921 (components: HF upvotes 6.592, HN points 2.079, cross-list 0.25); the underlying observed signals were Hugging Face 8 upvotes/1 comment and Hacker News 3 points/0 comments. Also featured by Mistral's project announcement. [HF](https://huggingface.co/papers/2612.04257) · [HN](https://news.ycombinator.com/item?id=50746001) · [Mistral](https://mistral.ai/news/mistral-crash-dynamics/)
- **Claimed result:** The authors report that, on meshes ten times finer than pretraining, fine-tuning reaches 3% relative error using 18 times fewer simulations than training from scratch.
- **Evidence type:** Computational; 55,000 finite-element simulations, including 40,000 for pretraining.
- **Caveat:** The reported transfer result is simulation-based; it does not by itself establish accuracy on physical crash tests.
- **Announcement type:** New submission; first submitted 2026-12-02.
- **Themes:** Computational & data methods

### 2. [cosmicjellyfish: Fisher-matrix and Monte Carlo forecasts for cosmological surveys in Python and JAX](https://arxiv.org/abs/2611.38546)
- **Abstract:** Presents a Python/JAX package that generates Fisher-matrix or nested-sampling forecasts for several cosmological survey observables using interchangeable theory solvers and derivative methods.
- **Authors:** Santiago Casas, Sefa Pamuk, V. M. Sabarish, Ziad Sakr, Domenico Sapone, et al.
- **arXiv:** `2611.38546v1` (published 2026-11-28T05:43:20Z; categories: `astro-ph.CO`, cross-list: `astro-ph.IM`)
- **Evidence for ranking:** Collector score 4.900 (HF upvotes component 3.296, code-stars component 1.354, cross-list component 0.25); observed signals were Hugging Face 2 upvotes/1 comment, 14 GitHub stars, and one cross-list. [HF paper page](https://huggingface.co/papers/2611.38546) · [source code](https://github.com/santiagacasas/cosmicjellyfish)
- **Claimed result:** The authors report cross-validation between finite differences and JAX automatic differentiation, comparison with reference MontePython Euclid likelihoods, and a public CAMB/CLASS dashboard covering 25 validation cases.
- **Evidence type:** Computational; forecast package validated against MontePython Euclid likelihoods and 25 CAMB/CLASS cases.
- **Caveat:** Forecast constraints remain conditional on survey specifications, theory choices, and likelihood assumptions; they are not measurements of cosmological parameters.
- **Announcement type:** New submission; first submitted 2026-11-28.
- **Themes:** Cosmology & gravitation; Computational & data methods

### 3. [RxnPFN: Towards Universal Training-free Prediction of Reaction Properties from Enantioselectivity to Yield](https://arxiv.org/abs/2611.38505)
- **Abstract:** Uses a frozen tabular network and measured reaction precedents to predict enantioselectivity and other reaction outcomes without retraining its weights.
- **Authors:** Jiaqing Xie, Yuxin Wang, Xiaopeng He, Ben Gao, Zihao Ye, et al.
- **arXiv:** `2611.38505v1` (published 2026-11-28T04:24:44Z; categories: `cs.LG`, cross-list: `physics.chem-ph`)
- **Evidence for ranking:** Collector score 4.409 (HF upvotes component 4.159, cross-list component 0.25); observed HF signal was 3 upvotes/2 comments. An independent AI Weekly item also discussed its reported hydrogenation result. [HF](https://huggingface.co/papers/2611.38505) · [AI Weekly](https://aiweekly.co/alerts/rxnpfn-picks-correct-enantiomer-in-969-of-hydrogenations)
- **Claimed result:** On 15,226 published asymmetric reactions, the authors report pooled test R²=0.856 and 96.9% correct assignment of the favored enantiomer on the hydrogenation test when product stereochemistry is supplied.
- **Evidence type:** Computational; benchmark analysis of 15,226 published reactions with grouped and held-out reaction-family tests.
- **Caveat:** Accuracy drops when ligand families, substrate scaffolds, or publications are withheld; the method's performance depends on proximity to reaction precedents.
- **Announcement type:** New submission; first submitted 2026-11-28.
- **Themes:** Chemical physics; Computational & data methods

### 4. [PENNe: Enabling Quantum-Mechanical Accuracy at Biomolecular Scale](https://arxiv.org/abs/2612.04288)
- **Abstract:** Introduces a physics-enhanced neural interatomic potential trained on quantum-mechanical data to approximate biomolecular energies and forces at much lower computational cost.
- **Authors:** Sebastian Dick, Peter Skopp, Alexander G. Donchev, Michael Bergdorf, Abhijit Raman, et al.
- **arXiv:** `2612.04288v1` (published 2026-12-02T18:26:12Z; categories: `physics.chem-ph`, cross-list: `cs.LG`)
- **Evidence for ranking:** Collector score 2.938 (HN points component 2.688, cross-list component 0.25); observed HN signal was 5 points/0 comments, with one cross-list. [HN](https://news.ycombinator.com/item?id=50747489)
- **Claimed result:** The authors report scaling to roughly 100,000 atoms on one GPU, competitive interaction-energy benchmarks, and an unbiased molecular-dynamics folding of miniprotein CLN025 to its experimentally determined structure.
- **Evidence type:** Computational; QM/QM-derived training data, interaction-energy and liquid-property benchmarks, and a molecular-dynamics folding demonstration.
- **Caveat:** The CLN025 folding result is a single-protein demonstration and does not establish general accuracy for diverse protein-folding or drug-binding problems.
- **Announcement type:** New submission; first submitted 2026-12-02.
- **Themes:** Biophysics & soft matter; Computational & data methods

### 5. [A magnetic white dwarf merger product orbiting the nearest known black hole](https://arxiv.org/abs/2612.05617)
- **Abstract:** Reports Gaia BH27, a white-dwarf/black-hole binary whose long orbit is constrained using 26 years of astrometry and independent timing of the white dwarf's 21.7-minute rotational modulation.
- **Authors:** Kareem El-Badry
- **arXiv:** `2612.05617v1` (published 2026-12-03T12:53:44Z; categories: `astro-ph.SR`, cross-list: `astro-ph.GA`)
- **Evidence for ranking:** Collector score 2.329 (HN points component 2.079, cross-list component 0.25); observed HN signal was 3 points/0 comments, with one cross-list. It also appeared once in the Dec. 4 daily edition at rank 10. [HN](https://news.ycombinator.com/item?id=50767361)
- **Claimed result:** The author infers a black-hole mass of 8.9±0.3 solar masses and distance of about 129 pc; rotational timing yields an independent orbital-size estimate agreeing with astrometry within a few percent.
- **Evidence type:** Observational; Gaia and ground-based astrometry over 26 years, plus Gaia and Zwicky Transient Facility light curves.
- **Caveat:** The white dwarf's merger-like properties and the outer binary's history are not fully reconciled; the proposed former-triple scenario remains an interpretation.
- **Announcement type:** New submission; first submitted 2026-12-03.
- **Themes:** Astrophysics

### 6. [Comment on "An algebraic quantization of gravity from the null cone"](https://arxiv.org/abs/2611.40520)
- **Abstract:** Challenges whether a proposed gravitational-clock cutoff establishes continuum states below the cutoff or a finite-dimensional Hilbert space for a causal diamond.
- **Authors:** Christopher J. Mogni
- **arXiv:** `2611.40520v1` (published 2026-11-30T06:01:54Z; categories: `hep-th`)
- **Evidence for ranking:** Collector score 1.648, entirely from the HN-points component; observed HN signal was 2 points/0 comments. This is a single modest attention signal rather than corroborated broad engagement. [HN](https://news.ycombinator.com/item?id=50716448)
- **Claimed result:** The author argues that finite-dimensionality and the required convergence in the cited gluing argument are not established, while leaving open whether the coupled quantum theory meets a necessary shear-commutator condition.
- **Evidence type:** Theoretical; spectral and short-distance analysis of proposed gravitational-clock operators.
- **Caveat:** The conclusions depend on the clock definitions, regulator, and assumptions stated in the comment; this is a critique of a proposal, not a settled result about quantum gravity.
- **Announcement type:** New submission; first submitted 2026-11-30.
- **Themes:** Cosmology & gravitation

### 7. [Thermal phases distinguished by information composition](https://arxiv.org/abs/2612.05798)
- **Abstract:** Studies how thermal phases of a three-dimensional four-state link model can retain the same amount of nonlocal information but differ in how that information composes across space.
- **Authors:** Weiguang Cao, Zhi-Feng Zhang, Haruki Watanabe
- **arXiv:** `2612.05798v1` (published 2026-12-03T14:27:43Z; categories: `quant-ph`, cross-lists: `cond-mat.other`, `cond-mat.stat-mech`, `cond-mat.str-el`, `hep-th`)
- **Evidence for ranking:** Collector score 1.000, from four cross-lists (component total 1.000); no HF or HN engagement was recorded for this candidate. Cross-field placement, not a zero score interpreted as unimportance, is the available momentum signal.
- **Claimed result:** The authors derive bounds supporting at least four thermal phases and show that regional winding measurements distinguish cyclic-gauge and two-binary-gauge phases even under sufficiently weak local perturbations.
- **Evidence type:** Theoretical; analytical bounds and finite-size calculations for a specified lattice model.
- **Caveat:** The low-temperature translation-order evidence is finite-size, and the results are established for a particular model and perturbation regime.
- **Announcement type:** New submission; first submitted 2026-12-03.
- **Themes:** Quantum information; Condensed matter & materials

### 8. [Gaia Data Release 4: The astrophysical parameters](https://arxiv.org/abs/2612.04802)
- **Abstract:** Describes the Gaia DR4 Apsis astrophysical-parameter products, their 23 tables, and example uses across stellar, Galactic, Solar-System, and extragalactic studies.
- **Authors:** O. L. Creevey, R. Andrae, N. Baudeau, I. Bellas-Velidis, I. Delchambre, et al.
- **arXiv:** `2612.04802v1` (published 2026-12-03T01:31:01Z; categories: `astro-ph.GA`, cross-lists: `astro-ph.EP`, `astro-ph.HE`, `astro-ph.IM`, `astro-ph.SR`)
- **Evidence for ranking:** Collector score 1.000, from four cross-lists (component total 1.000), plus the arXiv comment that the catalog description is accepted for the A&A Gaia DR4 special issue. No HF or HN engagement was recorded for this candidate; the ranking signal is breadth and release relevance, not a popularity claim.
- **Claimed result:** The authors describe products based on 66 months of data, including classifications for two billion sources, millions of redshifts and chemical abundances, and stellar, emission-line, and interstellar-medium products.
- **Evidence type:** Observational data release and catalog-method description; Gaia DR4 processed through the Apsis system.
- **Caveat:** The paper documents catalog products and their characterization; derived astrophysical parameters remain dependent on Apsis models and calibration choices.
- **Announcement type:** New submission; first submitted 2026-12-03.
- **Themes:** Astrophysics; Computational & data methods

## Trending Research Themes

- **Learning-based surrogates and reusable computational tools:** Crashtral learns across vehicle geometries from finite-element simulations; cosmicjellyfish makes cosmological forecasts reproducible across solvers and derivative schemes; RxnPFN reuses reaction precedents without retraining; PENNe seeks QM-like force and energy accuracy at biomolecular scale. These are four distinct computational workflows, not a shared validation result.
- **Astrophysical inference from data products and long baselines:** Gaia DR4's Apsis catalog release and Gaia BH27 both depend on Gaia data, but BH27 additionally uses decades of ground-based astrometry and ZTF/Gaia timing. The shared facility is not independent confirmation of the binary result.
- **Information as a structural diagnostic in formal physics:** Thermal phases uses winding-region information to distinguish gauge phases; the gravity comment examines whether spectral and gluing arguments establish a finite state space. This is a small, cross-listed formal-physics signal, not evidence of a unified new subfield.

## Open Problems and Research Directions

- **Crash simulation transfer (author claim plus synthesis):** Crashtral reports transfer to a finer simulated mesh but does not establish physical crash-test accuracy. A useful follow-up is blinded comparison against instrumented physical crashes and held-out vehicle platforms, with mesh and material uncertainties reported.
- **Forecast robustness (synthesis):** cosmicjellyfish validates implementations against a reference likelihood and 25 CAMB/CLASS cases; forecast outputs still depend on survey and model assumptions. Further checks could stress-test non-Gaussian likelihoods, nuisance parameters, and solver differences across the full supported observable set.
- **Reaction precedent gaps (author-stated):** RxnPFN accuracy declines for withheld ligand families, scaffolds, and publications. Prospective studies could pre-register unseen catalyst/scaffold splits and evaluate how many newly measured reactions are needed to adapt predictions.
- **Biomolecular generalization (synthesis):** PENNe demonstrates CLN025 folding and several property benchmarks, but breadth across proteins and binding complexes remains open. Replication on diverse held-out protein folds and experimentally constrained binding systems would test transfer beyond the demonstrations reported.
- **Gaia BH27 formation history (author-stated):** The white dwarf's merger signatures sit alongside an outer orbit compatible with other evolutionary channels, and the authors defer detailed evolutionary modeling. Additional spectroscopy and long-baseline astrometry, paired with triple-evolution modeling, could distinguish the proposed histories.
- **Finite-size and operator assumptions (author-stated):** Thermal phases reports finite-size evidence for translation order; the gravity comment leaves the coupled quantum shear-commutator condition unresolved. Scaling calculations for larger lattices and explicit control of regulator removal / operator domains would test these separate claims.

## Notable shifts

The daily-edition rollup covers Nov. 29–Dec. 5 and contains 36 distinct entries; none recurred (all appearance counts are one). Among this report's eight ranked papers, RxnPFN was already featured on Dec. 1 at daily rank 1, and Gaia BH27 on Dec. 4 at daily rank 10; each appeared once. The other six ranked entries do not appear in the supplied daily rollup. The weekly ordering above uses the weekly candidate signals, not daily rank.

## Takeaway

The strongest attention evidence this week favored scalable computational surrogates and open scientific tooling, while Gaia BH27 provided the clearest new observational result in this set. The rankings remain an inferred snapshot: social attention is sparse for most candidates, and the most ambitious claims still need tests beyond the simulations, benchmark sets, or model regimes reported in these preprints.

## Method and sources

- **Window:** 2026-11-26 19:00 UTC through 2026-12-03 19:00 UTC; the collector records the announcement at 2026-12-04 01:00 UTC. Snapshot: 2026-12-05 13:44 UTC. This is a weekly report, not a daily report using a prior batch.
- **Archive coverage:** The supplied collector checked `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`: 2,966 arXiv records, with a 150-paper candidate pool and 8 candidates with external-attention signals. The report selected 8 entries from that pool and verified each version, date, categories, and abstract against its arXiv abstract page.
- **Inference:** The supplied scores are the collector's transparent weighted sum: HF upvotes ×3, HN points ×1.5, HN comments ×1, citations ×2, influential citations ×1, code stars ×0.5, and cross-lists ×0.25. Paper-specific observed counts and component values are given above; this score is an attention proxy, not an official arXiv ranking. Cross-list-only entries were retained as notable cross-field signals, not called popular.
- **Unavailable source:** Semantic Scholar citation and influential-citation data were unavailable during collection because the service rate-limited the request. Citation momentum was therefore not used; unavailable data are not treated as zero.
- **Primary sources:** [arXiv abstract pages](https://arxiv.org/abs/2612.04257), [signals JSON](~/.research/physics/weekly/arxiv-trending-physics-weekly-2026-12-03.signals.json), and [daily rollup JSON](~/.research/physics/weekly/arxiv-trending-physics-weekly-2026-12-05.rollup.json). Attention sources are linked per entry. PDF text extraction was not practical in this environment, so detailed paper claims here are based on the verified arXiv abstracts and available source metadata.
- **Selection note:** All ranked entries are new submissions within the weekly window; the first-submission UTC timestamp is shown per paper. No version update in this window was ranked as a new paper.
