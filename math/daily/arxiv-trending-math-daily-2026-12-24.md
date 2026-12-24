# Today's arXiv mathematics: 24 December 2026 — 10 notable papers

This batch's strongest common thread is sharp structure: explicit extremal bounds and algorithms, rigidity or counterexamples, and mathematical-physics observables. Spoken agenda: entanglement and large deviations first, then games and combinatorics, and finally rigidity, PDE, and reconstruction. These are notable recent papers rather than a measured popularity chart: arXiv publishes no official trending ranking, this ordering is inferred from sparse signals, and citation evidence is limited for such new work.

## Top papers (ranked)

### 1. [Symmetry-protected multipartite entanglement detects SPTs](https://arxiv.org/abs/2612.37801)
- **Abstract:** The authors define symmetry-protected multipartite entanglement signals and show that, for 1+1-dimensional finite-group SPTs represented by injective matrix product states, tripartite signals recover infrared TQFT partition functions and finitely many determine the phase.
- **Authors:** Michele Del Zotto, Abhijit Gadde, Pavel Putrov, Rajath Radhakrishnan
- **arXiv:** `2612.37801v1` (published 2026-12-22T19:00:57Z; categories: `hep-th`, `cond-mat.str-el`, `math-ph`, `math.QA`, `quant-ph`)
- **Evidence for ranking:** Signals JSON score 1.00, from 4 cross-lists (cross-list score component 1.00); this is the highest recorded deterministic signal for the selected papers.
- **Claimed result:** The authors prove that, for injective MPS ground states of 1+1D finite-group SPTs, the tripartite symmetry-inserted replica signal reproduces the infrared invertible-TQFT partition function on surfaces with flat group bundles; finitely many such signals fix the phase.
- **Assumptions and setting:** One spatial dimension, finite symmetry group, injective MPS ground states; the paper conjectures the analogous statement in higher dimensions.
- **Caveat:** The higher-dimensional extension is conjectural, not proved by the stated 1+1D result.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Mathematical physics; Geometry & topology

### 2. [Regret Lower Bounds for Best-of-Both-Worlds Bandits under Self-Bounding Constraints](https://arxiv.org/abs/2612.38682)
- **Abstract:** For self-bounding bandits, the authors derive minimax regret lower bounds for adaptive losses, contextual bandits, and partial monitoring, including a logarithmic factor in an intermediate corruption regime.
- **Authors:** Masahiro Kato, Kei Nakagawa
- **arXiv:** `2612.38682v1` (published 2026-12-23T09:21:41Z; categories: `cs.LG`, `cs.AI`, `econ.EM`, `math.ST`, `stat.ML`)
- **Evidence for ranking:** Signals JSON score 1.00, from 4 cross-lists (cross-list score component 1.00); tied for the highest recorded deterministic signal among selected papers.
- **Claimed result:** The authors prove a minimax lower bound of order √(CS log(TΔ/C)) for adaptive losses in an intermediate range of C, matching the leading refined Tsallis-INF upper-bound term up to constants; they also give contextual and partial-monitoring bounds.
- **Assumptions and setting:** K arms and T rounds under a (Δ,C,T) self-bounding constraint; adaptive losses may depend on past actions, while oblivious losses have a different C-dependent rate.
- **Caveat:** The logarithmic lower bound is stated for an intermediate corruption range; the abstract gives a different √(CS) dependence for oblivious losses at fixed K and Δ.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Probability & statistics; Machine learning theory

### 3. [The Booby Trap Game on Trees and Beyond](https://arxiv.org/abs/2612.38048)
- **Abstract:** In a one-trap network game, the authors show that a best single connected partition is optimal on trees and give sharp approximation guarantees for general networks.
- **Authors:** Salim Rostami
- **arXiv:** `2612.38048v1` (published 2026-12-22T23:21:43Z; categories: `cs.DM`, `cs.GT`, `math.CO`, `math.OC`)
- **Evidence for ranking:** Signals JSON score 0.75, from 3 cross-lists (cross-list score component 0.75); among the highest-scoring candidates, with a concrete conjecture resolution.
- **Claimed result:** The author resolves Lidbetter and Lin's tree conjecture by constructing an optimal centroid partition and matching defense for any finite nonnegative reward measure; for general networks, the sharp single-partition guarantee is at least 8/(10−√2), improving to 26/27 when a centroid exists.
- **Assumptions and setting:** A network with one hidden trap; the exact tree result permits arbitrary finite nonnegative reward measures, and the general sharp guarantees are for the stated one-trap game.
- **Caveat:** Exact threshold recognition remains NP-hard even though the paper gives linear-time strategies certifying the approximation guarantees for length rewards.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Optimization & control

### 4. [Macroscopic fluctuation theory of local time in lattice gases: universal relations and a new case of exact integrability](https://arxiv.org/abs/2612.38616)
- **Abstract:** The authors derive universal virial and time-reversal relations for annealed local-time large deviations in one-dimensional diffusive lattice gases and compute the KMP model's long-time rate function by inverse scattering.
- **Authors:** Baruch Meerson, Naftali R. Smith
- **arXiv:** `2612.38616v1` (published 2026-12-23T08:54:58Z; categories: `cond-mat.stat-mech`, `math-ph`, `math.PR`, `nlin.SI`)
- **Evidence for ranking:** Signals JSON score 0.75, from 3 cross-lists (cross-list score component 0.75); the candidate spans probability, mathematical physics, and integrable systems.
- **Claimed result:** The authors show the virial and optimal-history time-reversal relations hold for arbitrary diffusivity D(ρ) and mobility σ(ρ), and derive an exact KMP local-time large-deviation function using inverse scattering.
- **Assumptions and setting:** Long-time, one-dimensional diffusive lattice gases in the annealed local-time problem; the KMP calculation assumes a mirror-symmetric optimal path.
- **Caveat:** Mirror symmetry is an assumption in the exact KMP calculation; asymmetric-seed numerics support it but do not establish it as a theorem.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Probability & statistics; Mathematical physics

### 5. [Rigidity of quasilocal mass with negative cosmological constant](https://arxiv.org/abs/2612.38214)
- **Abstract:** The paper characterizes when a previously defined quasilocal mass vanishes and when its defining matrix is singular in spacetimes with negative cosmological constant.
- **Authors:** Virinchi Rallabhandi
- **arXiv:** `2612.38214v1` (published 2026-12-23T03:00:36Z; categories: `gr-qc`, `hep-th`, `math-ph`, `math.DG`)
- **Evidence for ranking:** Signals JSON score 0.75, from 3 cross-lists (cross-list score component 0.75), including differential geometry and mathematical physics.
- **Claimed result:** The author proves that zero quasilocal mass is equivalent to the domain of dependence of any fill-in being maximally symmetric, and that singularity of a key defining matrix is equivalent to the domain being a Siklos wave.
- **Assumptions and setting:** Generic spacelike two-surfaces in spacetimes with negative cosmological constant, within the previously established quasilocal-mass framework; the definition includes a mild condition on the mean-curvature vector.
- **Caveat:** The rigidity statements are specific to this quasilocal-mass definition and its geometric admissibility conditions, not a characterization of all notions of mass.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Geometry & topology; Mathematical physics

### 6. [An adaptive entropy-weighted sequential quadratic Hamiltonian optimization framework for nonlinear viscoelastic photoacoustic tomography](https://arxiv.org/abs/2612.38652)
- **Abstract:** The authors propose an entropy-weighted sequential quadratic Hamiltonian method for reconstructing initial pressure in nonlinear viscoelastic photoacoustic tomography and prove stationarity and descent properties under specified weight-update conditions.
- **Authors:** Madhu Gupta, Anwesa Dey, Prapti Tala, M. Farooq Wahab, Souvik Roy
- **arXiv:** `2612.38652v1` (published 2026-12-23T09:11:54Z; categories: `math.NA`, `cs.MS`, `math.AP`, `math.OC`)
- **Evidence for ranking:** Signals JSON score 0.75, from 3 cross-lists (cross-list score component 0.75), spanning numerical analysis, PDE, and optimization.
- **Claimed result:** The authors establish uniform regularizer bounds, sufficient decrease, and stationarity for fixed or summably varying weights; periodic updates receive a blockwise energy balance and residual bound under additional drift and inner-residual conditions.
- **Assumptions and setting:** Initial-pressure reconstruction for a Westervelt-type nonlinear viscoelastic wave equation with exponential relaxation attenuation; periodic-weight guarantees require relative entropy-drift control and controlled inner residuals.
- **Caveat:** Numerical performance is demonstrated in the weakly nonlinear regime; the reported guarantees depend on the stated weight-profile and residual conditions.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Numerical analysis & computation; Optimization & control; Analysis & PDE

### 7. [A deterministic polynomial time algorithm for generic rigidity in 3 dimensions](https://arxiv.org/abs/2612.38174)
- **Abstract:** The authors give a deterministic polynomial-time algorithm for deciding generic rigidity in three dimensions, resolving a problem dating to Maxwell.
- **Authors:** Josse van Dobben de Bruyn, Mykhaylo Tyomkyn
- **arXiv:** `2612.38174v1` (published 2026-12-23T02:17:42Z; categories: `math.CO`, `cs.CC`, `math.RA`)
- **Evidence for ranking:** Signals JSON score 0.50, from 2 cross-lists (cross-list score component 0.50); placed after the higher-scoring candidates and notable for its explicit algorithmic resolution claim.
- **Claimed result:** The authors claim a deterministic polynomial-time decision algorithm for generic rigidity in dimension three.
- **Assumptions and setting:** Generic rigidity of three-dimensional frameworks; the abstract identifies the decision problem but does not state a running-time exponent.
- **Caveat:** The abstract-level result does not provide the polynomial's degree or implementation details; those require scrutiny of the full algorithm.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Geometry & topology

### 8. [Strictly convex counterexamples to the Schiffer and Berenstein conjectures in every dimension](https://arxiv.org/abs/2612.38035)
- **Abstract:** For every dimension n≥2, the authors construct non-ball strictly convex analytic domains that furnish Neumann and Dirichlet eigenfunction counterexamples to the Schiffer, Pompeiu, and Berenstein conjectures.
- **Authors:** Matthew J. Colbrook, George Stepaniants
- **arXiv:** `2612.38035v1` (published 2026-12-22T23:12:52Z; categories: `math.AP`, `math-ph`, `math.SP`)
- **Evidence for ranking:** Signals JSON score 0.50, from 2 cross-lists (cross-list score component 0.50); the claimed counterexamples connect PDE, mathematical physics, and spectral theory.
- **Claimed result:** The authors disprove the named conjectures in every n≥2 by constructing bounded, strictly convex, real-analytic non-ball domains with the specified Neumann or Dirichlet eigenfunction behavior.
- **Assumptions and setting:** Each dimension n≥2 has constructed domains; one has a nonconstant Neumann eigenfunction constant on the boundary, and another a sign-changing Dirichlet eigenfunction with constant normal derivative.
- **Caveat:** These are constructed counterexamples to the specified conjectures; the abstract does not classify all domains with these spectral properties.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Analysis & PDE

### 9. [Improving de Caen's Bound for Turán Systems via Poisson Insertion](https://arxiv.org/abs/2612.38780)
- **Abstract:** The author improves de Caen's asymptotic lower-bound constant for Turán systems at every fixed uniformity r≥3 and gives a stronger explicit bound for triples.
- **Authors:** Jae Oh Woo
- **arXiv:** `2612.38780v1` (published 2026-12-23T10:25:32Z; categories: `math.CO`, `cs.DM`, `math.PR`)
- **Evidence for ranking:** Signals JSON score 0.50, from 2 cross-lists (cross-list score component 0.50); the abstract also reports a Lean 4 formal verification and a computational certificate.
- **Claimed result:** The author proves t*(r)≥1/[r(1−εᵣ)] for every fixed r≥3, and t*(3)≥12500/35907>0.34812; the paper says its finite bounds, including the triple certificate, are formally verified in Lean 4.
- **Assumptions and setting:** Asymptotic Turán-system regime with fixed uniformity r, a→∞, and n/a→∞; the stronger numerical constant is for r=3.
- **Caveat:** The general improvement is an asymptotic leading-constant bound and εᵣ is very small for larger r; it is not a matching asymptotic characterization.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Probability & statistics

### 10. [On the maximum number of balls in finite metric spaces](https://arxiv.org/abs/2612.38716)
- **Abstract:** The authors determine the maximum number of distinct balls in every n-point metric space for n≥4 and show the same extremal counts for finite semimetric and ordinal spaces.
- **Authors:** Evgeniy Petrov, Igor Potapov
- **arXiv:** `2612.38716v1` (published 2026-12-23T09:43:10Z; categories: `math.CO`, `math.GN`, `math.MG`)
- **Evidence for ranking:** Signals JSON score 0.50, from 2 cross-lists (cross-list score component 0.50), with a concrete exact extremal classification.
- **Claimed result:** The authors prove bₙ=n²−n for even n and bₙ=n²−n−1 for odd n, for n≥4, settling the cited extremal conjecture; they also give an asymptotically optimal construction algorithm for even n.
- **Assumptions and setting:** The count concerns distinct balls in finite n-point metric spaces; the same extremal values are claimed for finite semimetric and ordinal spaces.
- **Caveat:** The abstract gives the extremal values and an asymptotically optimal construction algorithm for even n, but not a full classification of all extremal spaces.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Geometry & topology

## Trending Research Themes

- **Sharp discrete bounds and exact optimization:** The one-trap network game gives sharp partition guarantees (Rostami), Poisson insertion improves a hypergraph extremal constant (Woo), and the maximum number of metric balls is determined exactly (Petrov and Potapov). These are parallel results about quantitative structure, not one shared proof technique.
- **Rigidity, flexibility, and obstruction:** The 3D generic-rigidity paper claims a polynomial-time decision algorithm; Colbrook and Stepaniants construct spectral counterexamples; Rallabhandi's quasilocal-mass theorem identifies geometric rigidity cases. Together they show distinct ways rigidity enters combinatorial geometry, PDE, and mathematical physics; they do not establish a field-wide methodological shift.
- **Physics-to-mathematics observables:** Del Zotto et al. connect symmetry-twisted entanglement signals to SPT partition functions, while Meerson and Smith use macroscopic fluctuation theory and inverse scattering for a lattice-gas local-time law. Both are math-physics crossovers, but their tools and objects differ.
- **Isolated applied-mathematics signal:** Gupta et al. combine discrete adjoints, Hamiltonian optimization, and adaptive entropy regularization for nonlinear tomography. This is a notable cross-list, not evidence by itself of a broader trend.

## Open Problems and Research Directions

- **Author-stated open direction:** Del Zotto et al. conjecture that their relation between symmetry-protected multipartite signals and SPT response extends to higher dimensions. A concrete test is to construct admissible replica signals for selected higher-dimensional finite-group examples and compare them with known flat-bundle partition functions.
- **Author-stated hypothesis to settle:** Meerson and Smith's exact KMP calculation assumes a mirror-symmetric optimal path; their asymmetric-seed computations support the assumption. A follow-up is to prove symmetry or uniqueness of the optimizer, or to search for parameter regimes with asymmetric minimizers.
- **Boundary regimes (synthesis):** Kato and Nakagawa distinguish intermediate-corruption adaptive losses from oblivious losses. Sharpening bounds near the ends of the corruption range and identifying when the two environment models have the same minimax order would test how far the logarithmic factor persists.
- **Scope extension (synthesis):** Rostami treats one hidden trap and obtains sharp single-partition guarantees. It would be informative to determine whether analogous guarantees survive with multiple traps or under additional network restrictions, without assuming that the one-trap constants carry over.
- **Robustness test (synthesis):** Gupta et al.'s periodic-weight stationarity result requires relative entropy-drift control and controlled inner residuals. Testing whether weaker conditions still yield residual bounds, especially outside the weakly nonlinear numerical regime, would clarify the practical range of the method.

## Takeaway

The selected batch has several substantial author-claimed results: a 1+1D SPT invariant, sharper game and extremal bounds, and advances in rigidity and spectral counterexamples. The evidence for attention is thin: ranking order follows cross-listing signals and mathematical specificity, not measured readership; the claims remain preprints and deserve specialist review.

## Method and sources

- **Window:** daily arXiv announcement batch for 2026-12-24; submissions from 2026-12-22 19:00:00 UTC through 2026-12-23 19:00:00 UTC; announced 2026-12-24 01:00:00 UTC. Snapshot checked at 2026-12-24T03:14:13Z; the signal file was generated at 2026-12-24T03:12:07Z.
- **Coverage:** arXiv Mathematics archive (`math.*`) recent listing. The deterministic signal document reports 284 arXiv records and a candidate pool size of 284, with 150 candidate records serialized; selected papers were restricted to candidates cross-listed in math or primarily in math categories and were verified against their arXiv abstract pages. The top three were additionally inspected in the arXiv HTML paper's introduction.
- **Ranking:** the signal pool has `with_attention: 0`; the selected candidates' recorded scores are entirely cross-list components (4, 3, or 2 cross-lists, weighted 0.25 each). Scores are disclosed per paper and used as the main ordering evidence; the substantive results break ties. A zero or absent attention value is not evidence of low importance. Hugging Face and Hacker News collection sources reported success but supplied no positive attention values for these candidates; Semantic Scholar citation data was unavailable in the collection. Citation counts are therefore not used.
- **Sources:** signals file `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-24.signals.json`; primary arXiv abstract pages linked on each title; arXiv HTML full texts for the first three papers. The arXiv daily list is the date-window source; no official arXiv trending chart exists.
