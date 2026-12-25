# arXiv Mathematics — 25 December 2026

The 25 December announcement batch contains 267 new `math.*`-listed papers; this report selects 10 notable papers. One striking thread is sharper quantitative control—average-case SOS convergence, geometric equidistribution, and permanent bounds—alongside new structural frameworks and a formally verified combinatorial proof. Spoken agenda: start with average-case polynomial optimization, move through geometry and topology, then close on exact combinatorial results. Global caveat: arXiv publishes no official trending chart; this is an inferred ordering, not a readership ranking, and citation evidence is especially limited for papers this recent.

## Top papers (ranked)

### 1. [Positive polynomials on the sphere: average-case degree bounds for sum-of-squares representations](https://arxiv.org/abs/2612.39852)
- **Abstract:** For positive homogeneous polynomials on a sphere drawn from a fixed-dimensional centered non-degenerate Gaussian model, the authors derive polynomial upper and lower bounds on the expected error of the SOS hierarchy, interpolating between known worst-case and generic behavior.
- **Authors:** Lorenzo Baldi, Khazhgali Kozhasov, Lucas Slot
- **arXiv:** `2612.39852v1` (published 2026-12-23T19:13:58Z; categories: `stat.ML` (primary), `cs.LG`, `math.AG`, `math.OC`, `math.PR`)
- **Evidence for ranking:** Highest collector score among selected entries, 1.00, entirely from four cross-lists (`score_components.cross_lists=1.00`); the result also bridges random real algebraic geometry and polynomial optimization. No external-attention signal was recorded for the candidate.
- **Claimed result:** The authors prove expected SOS-hierarchy error is at most `O(k^-α)` for every `α<14/3`, and at least `Ω(k^-284)`, so average-case convergence is polynomial but not superpolynomial (arXiv abstract and introduction/main theorem).
- **Assumptions and setting:** Fixed dimension and degree; positive homogeneous forms on the sphere with a centered, non-degenerate Gaussian distribution. The stated main theorem assumes `n≥4` and `d≥2`.
- **Caveat:** The upper/lower exponents leave a wide quantitative gap; the paper says its estimates are deliberately suboptimal, and the result is distribution-dependent.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Algebra & number theory; Optimization & control

### 2. [Critical exponents and equidistribution of geodesic submanifolds in infinite volume](https://arxiv.org/abs/2612.40056)
- **Abstract:** For convex cocompact hyperbolic manifolds, the author proves equidistribution of measures on sequences of maximal closed totally geodesic submanifolds and convergence of their critical exponents to the typical Hausdorff dimension of the limit-set slices, under dimension-dependent hypotheses.
- **Authors:** Hee Oh
- **arXiv:** `2612.40056v1` (published 2026-12-23T22:51:38Z; categories: `math.DS` (primary), `math.DG`, `math.GT`, `math.SP`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists; the paper also connects hyperbolic dynamics, geometry, and spectral estimates. It is placed ahead of equally cross-listed work for its explicit equidistribution and critical-exponent conclusions. No external-attention signal was recorded.
- **Claimed result:** The author establishes an infinite-volume analogue of measure equidistribution for distinct maximal closed geodesic submanifolds; in dimension three, the critical exponents converge to `δ−1` when `δ>3/2+θ` (arXiv abstract and introduction/main theorems).
- **Assumptions and setting:** Convex cocompact infinite-volume hyperbolic manifolds with nonempty convex-core interior and totally geodesic boundary; for dimensions 2 and 3, additional lower bounds on the limit-set dimension involving a `GL₂` Ramanujan exponent are required.
- **Caveat:** The low-dimensional result is conditional on those spectral/dimension bounds; the introduction explicitly leaves open whether the expected limit holds for certain smaller-`δ` three-dimensional examples.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Geometry & topology

### 3. [Higher rank triangle parts in bow varieties](https://arxiv.org/abs/2612.40060)
- **Abstract:** The author adds higher-rank triangle pieces to bow varieties and applies them to nonabelian symmetries, symplectic leaves of based-map spaces, equivariant slices, and type-D examples identified with Coulomb branches of certain sigma-quiver gauge theories.
- **Authors:** Hiraku Nakajima
- **arXiv:** `2612.40060v1` (published 2026-12-23T23:00:49Z; categories: `math.AG` (primary), `hep-th`, `math.QA`, `math.RT`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists; the abstract gives several concrete links between algebraic geometry, representation theory, and mathematical physics. No external-attention signal was recorded.
- **Claimed result:** The author constructs higher-rank triangle building blocks and uses them to describe symplectic leaves of specified based-map spaces, generalize Hanany–Witten transitions equivariantly, realize slices to classical nilpotent orbits, and identify certain type-D bow varieties with Coulomb branches (arXiv abstract and introduction).
- **Assumptions and setting:** Holomorphic symplectic bow varieties built from the new triangle parts; the type-A based-map application concerns maps from `P¹` to partial flag varieties, and the orthosymplectic applications use the stated involution/fixed-point settings.
- **Caveat:** The author notes that this paper's definition of type-D bow varieties differs from earlier definitions and that isomorphism with those earlier examples is not clear.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Algebra & number theory; Geometry & topology; Mathematical physics

### 4. [Seiberg-Witten simple type and the geography of spin four-manifolds](https://arxiv.org/abs/2612.40427)
- **Abstract:** For a specified family of closed smooth spin four-manifolds, the authors obtain a nonzero Seiberg–Witten invariant that improves a lower bound on the hyperbolic summand and proves a restricted case of the 11/8 conjecture.
- **Authors:** Tianyue Liu, Yingdi Qin
- **arXiv:** `2612.40427v1` (published 2026-12-24T06:44:22Z; categories: `math.GT` (primary), `math.AT`, `math.DG`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists; the abstract claims a strengthened four-manifold bound and a finite-signature case of a major conjecture. It ranks highly among the tied-score entries for the specificity of those consequences. No external-attention signal was recorded.
- **Claimed result:** The authors prove the spin-induced `Spin^c` Seiberg–Witten invariant is nonzero when `k≡4 (mod 8)` and `l=2k+3`; combined with a simple-type theorem this yields `l≥2k+4` and the 11/8 conjecture for `|σ(X)|≤64` (arXiv abstract).
- **Assumptions and setting:** `X` is closed, connected, smooth and spin, with `b₁(X)=0` and intersection form `2k(−E₈)⊕lH`; the bound is stated for `k≡4 (mod 8)`.
- **Caveat:** The claimed 11/8 result covers only the stated signature range and hypotheses, not the full conjecture.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Geometry & topology

### 5. [Random-order entropy bounds for permanents and two conjectures of Gurvits and Samorodnitsky](https://arxiv.org/abs/2612.40351)
- **Abstract:** The author shows that a random-order entropy factor yields a permanent bound dominating two conjectured row-factor bounds, determines equality cases, and sharpens the factor when matrix entries are bounded.
- **Authors:** The Nguyen
- **arXiv:** `2612.40351v1` (published 2026-12-24T05:26:49Z; categories: `math.CO` (primary), `cs.IT`, `math.PR`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists; the abstract reports proofs of two named conjectured bounds and sharp constants in a restricted regime. No external-attention signal was recorded.
- **Claimed result:** The author proves a permanent inequality for every row-stochastic matrix that implies bounds conjectured for doubly stochastic matrices, gives equality cases, and obtains a sharp improved constant when each entry is at most `1/k` (arXiv abstract).
- **Assumptions and setting:** Nonnegative row-stochastic matrices; the strengthened constant requires the additional entrywise upper bound `1/k`.
- **Caveat:** The main inequality is stated for row-stochastic matrices, while the cited conjectures were originally posed for doubly stochastic matrices; the entrywise improvement applies only under its extra cap.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Combinatorics & discrete mathematics

### 6. [A proof of the density Hales-Jewett theorem](https://arxiv.org/abs/2612.40705)
- **Abstract:** The authors give a self-contained proof of the density Hales–Jewett theorem by induction on alphabet size, packing subspaces within sections of insensitive sets and double-counting substitutions.
- **Authors:** Jan Hubička, Matěj Konečný, Stevo Todorčević
- **arXiv:** `2612.40705v1` (published 2026-12-24T10:04:15Z; categories: `math.CO` (primary), `cs.DM`, `math.LO`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists; its comment links a Lean 4 formalization, adding a checkable proof-artifact signal to a major combinatorial theorem. No external-attention signal was recorded.
- **Claimed result:** The authors provide the stated self-contained inductive proof; the arXiv comment says the proof is fully formalized in Lean 4 and links the formalization repository.
- **Assumptions and setting:** The finite-alphabet density Hales–Jewett theorem; the abstract describes induction on alphabet size and the section/subspace counting argument.
- **Caveat:** The abstract gives no quantitative improvement to the theorem, and I did not independently build or inspect the linked Lean development.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Combinatorics & discrete mathematics; Logic & foundations

### 7. [Uniform bounds for Wigner integrals over planar convex sets](https://arxiv.org/abs/2612.40076)
- **Abstract:** The author proves a uniform two-sided operator-norm bound for Weyl quantization of indicators of convex subsets of the phase plane, resolving the weak Flandrin-type bound in this setting.
- **Authors:** S. Ivan Trapasso
- **arXiv:** `2612.40076v1` (published 2026-12-23T23:23:14Z; categories: `math.CA` (primary), `math-ph`, `math.FA`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists; the paper states a uniform operator bound tied to a named conjectural question. No external-attention signal was recorded.
- **Claimed result:** The author proves that the Weyl quantization of the indicator of any convex subset of `R²` has `L²(R)` operator norm bounded by an absolute constant, in a stronger two-sided form than the weak formulation (arXiv abstract).
- **Assumptions and setting:** Convex sets in the two-dimensional phase plane and the Weyl quantization of their indicator functions.
- **Caveat:** The result is specifically planar; the abstract does not claim the same bound in higher-dimensional phase space.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Analysis & PDE; Mathematical physics

### 8. [Transport by Rough Ornstein-Uhlenbeck Flows: Well-Posedness and Turbulent Properties](https://arxiv.org/abs/2612.40727)
- **Abstract:** For transport equations driven by rough Gaussian velocity fields with Ornstein–Uhlenbeck Fourier modes, the authors establish pathwise well-posedness under explicit decorrelation conditions and derive anomalous regularization, dissipation, and particle-separation properties.
- **Authors:** Eliseo Luongo, Umberto Pappalettera
- **arXiv:** `2612.40727v1` (published 2026-12-24T10:23:13Z; categories: `math.AP` (primary), `math-ph`, `math.PR`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists; the abstract connects stochastic PDE well-posedness with anomalous turbulent behavior. No external-attention signal was recorded.
- **Claimed result:** Under explicit Fourier-mode decorrelation assumptions, the authors prove strong existence and pathwise uniqueness for adapted weak solutions, anomalous Sobolev regularization, anomalous dissipation, and almost-sure path-by-path non-uniqueness (arXiv abstract).
- **Assumptions and setting:** Transport on the torus with stationary, spatially homogeneous, incompressible Gaussian velocities whose Fourier modes evolve as Ornstein–Uhlenbeck processes; spatial regularity may be Hölder or distribution-valued.
- **Caveat:** The conclusions depend on the stated decorrelation-rate conditions and this particular Gaussian velocity model.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Analysis & PDE; Probability & statistics

### 9. [Besov regularity of sub-Riemannian geodesics](https://arxiv.org/abs/2612.40026)
- **Abstract:** The authors associate an abnormality degree to each sub-Riemannian geodesic and derive Besov regularity from it, including a sharp threshold for Hölder derivatives and regularity bounds for manifolds of step at most five.
- **Authors:** Enrico Le Donne, Lev Lokutsievskiy
- **arXiv:** `2612.40026v1` (published 2026-12-23T21:57:47Z; categories: `math.DG` (primary), `math.MG`, `math.OC`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists; the abstract supplies a sharp regularity threshold and a quantitative geometric consequence. No external-attention signal was recorded.
- **Claimed result:** The authors prove Besov regularity controlled by abnormality degree, show that the threshold for Hölder derivatives is sharp, and deduce every geodesic on a step-at-most-five sub-Riemannian manifold is `C^{1,1/8}` (arXiv abstract).
- **Assumptions and setting:** Geodesics of sub-Riemannian manifolds, with regularity depending on the paper's integer-valued abnormality degree; the uniform corollary assumes step at most five.
- **Caveat:** The stated Hölder conclusion is not uniform for arbitrary step or abnormality degree; the paper instead gives a degree-dependent Besov exponent.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Geometry & topology; Analysis & PDE

### 10. [A Tropical Linear Approximation Framework and the Tropical Inversion Problem](https://arxiv.org/abs/2612.40768)
- **Abstract:** The authors formulate tropical approximation problems through a tropical inversion problem, establish exact-solvability conditions and NP-hardness, and give approximate algorithms with numerical illustrations and applications.
- **Authors:** Ioannis Kordonis, Petros Maragos
- **arXiv:** `2612.40768v1` (published 2026-12-24T11:02:11Z; categories: `math.OC` (primary), `cs.LG`, `math.AG`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists; its mathematical-optimization contribution links tropical algebraic structure with dynamic programming and piecewise-linear fitting. No external-attention signal was recorded.
- **Claimed result:** The authors reduce Bellman equations, tropical matrix factorization, and convex piecewise-linear fitting to the Tropical Inversion Problem, prove that exact inversion is NP-hard, and develop approximate inversion algorithms (arXiv abstract).
- **Assumptions and setting:** Data are represented by tropical mappings, viewed as vectors of tropical polynomials; the paper presents applications including noisy shortest-path observations and recommendation systems.
- **Caveat:** The abstract reports approximate algorithms and numerical examples but does not state a general approximation guarantee; exact inversion remains NP-hard.
- **Announcement type:** new submission, 2026-12-25 batch
- **Themes:** Optimization & control; Algebra & number theory

## Trending Research Themes

- **Average-case analysis beyond worst-case guarantees:** The SOS paper (2612.39852) develops expected convergence rates between known generic and worst-case regimes; the critical-exponent paper (2612.40056) likewise identifies when a typical geometric limit is attained, but by spectral and dynamical arguments rather than a shared method.
- **Geometry organized by limiting or moduli structures:** The infinite-volume equidistribution results (2612.40056), new symplectic building blocks and moduli applications (2612.40060), and abnormal-geodesic regularity bounds (2612.40026) each connect geometry to a different structure—measure limits, algebraic moduli, and control-theoretic abnormality.
- **Sharp bounds and proof structure in discrete mathematics:** The permanent inequalities (2612.40351) sharpen entropy bounds and settle two stated conjectures; the density Hales–Jewett paper (2612.40705) emphasizes a self-contained argument backed by a Lean formalization. These are separate techniques, not evidence of a single archive-wide shift.
- **Analysis at the interface with mathematical physics and probability:** Uniform phase-space operator bounds (2612.40076) sit alongside stochastic transport and anomalous dissipation results (2612.40727), two isolated but mathematically explicit cross-listed contributions.

## Open Problems and Research Directions

- **Open problem (authors, 2612.40056):** For certain convex cocompact three-manifolds with smaller limit-set dimension, the paper says it is unknown whether distinct closed geodesic-plane critical exponents converge to `δ−1`, or even have the corresponding lower limit. **Research direction (synthesis):** Test which spectral or geometric hypotheses can replace the present `δ>3/2+θ` threshold, and compare against cusped examples where the limit can fail.
- **Open limitation (authors, 2612.39852):** The SOS paper deliberately gives suboptimal average-case exponents, with an upper exponent below `14/3` and a lower rate as slow as `k^-284`. **Research direction (synthesis):** Narrow this gap and test how the rates change under other coefficient distributions or when dimension and degree vary, rather than remain fixed.
- **Open question (author, 2612.40060):** The introduction says a better conceptual understanding is desirable for the mismatch between the types of Yangians appearing in Higgs-branch representations and quantized Coulomb-branch algebras. **Research direction (synthesis):** Compare the new type-D bow-variety constructions with earlier definitions and examine whether a common geometric description explains that type mismatch.

## Takeaway

This batch includes several concrete claims with meaningful hypotheses: improved expected SOS rates, conditional equidistribution theorems, restricted progress on the 11/8 conjecture, and sharper permanent inequalities. The evidence supports a list of mathematically notable new submissions, not a popularity chart; external-attention and citation signals were too sparse to measure genuine readership momentum.

## Method and sources

- **Window:** Daily arXiv batch covering submissions from 2026-12-23 19:00:00 UTC through 2026-12-24 19:00:00 UTC; announced 2026-12-25 at 01:00 UTC. This is the 25 December batch, not a prior batch.
- **Snapshot:** 2026-12-25T03:11:53Z. The collector file was generated at 2026-12-25T03:11:43Z.
- **Coverage:** arXiv Mathematics archive (`math.*`) core; the collector reports 267 in-window arXiv records and a 150-paper candidate pool. Cross-listed neighboring categories are retained in each paper's category list.
- **Inference:** Started from `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-25.signals.json`. Its selected candidates scored 1.00, 0.75, or 0.50 solely from 4, 3, or 2 cross-lists, respectively. The collector reported zero candidates with external-attention signals; zero is not evidence of unimportance. The ordering uses these cross-listing values first, then the specificity and scope of each abstract claim as a tie-breaker. It is therefore labelled “notable recent papers,” not measured popularity.
- **Source availability:** arXiv collection was successful. Hugging Face and Hacker News source collections were available, but the candidate pool had no corresponding attention signals. Semantic Scholar citation and influential-citation data were unavailable in the collector run. Code-star signals were not present in the collected record. Each selected arXiv abstract page was checked for title, version, date, and abstract; arXiv API metadata was also checked. For the first three entries, the paper source was inspected for introduction and main-results statements; proofs were not independently verified.
- **Sources:** [arXiv Mathematics recent list](https://arxiv.org/list/math/recent); the dated collector file above; the linked arXiv abstract pages for each selected paper; arXiv API metadata. Snapshot timestamp: 2026-12-25T03:11:53Z.
