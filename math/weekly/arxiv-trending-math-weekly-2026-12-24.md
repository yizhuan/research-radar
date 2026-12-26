# arXiv mathematics, announcement batch 2026-12-25: 10 notable papers on certified structure and quantitative bounds

The week’s strongest candidate set links rigorous computation and quantitative theory: certified stability in celestial mechanics, average-case polynomial optimization, and new structural bridges across algebra, PDEs, probability, and geometry. Spoken agenda: first the orbit and algebra results, then probabilistic and analytic bounds, and finally what the daily editions had already surfaced. This is an inferred ordering, not an official arXiv trending chart; the newest papers have little citation history and the available attention evidence is sparse.

## Top papers (ranked)

### 1. [Linear and KAM stability of spatial three-body orbits, and their continuation to unequal masses](https://arxiv.org/abs/2612.37210)
- **Abstract:** The authors present a computer-assisted framework that certifies spatial periodic orbits of the Newtonian three-body problem and their linear and KAM stability, including selected continuation to unequal masses.
- **Authors:** Yixiong Chen, Yixian Chen, Kangkai Liang, Alan Yuille
- **arXiv:** `2612.37210v1` (published 2026-12-22T16:06:36Z; categories: `math.DS`, `astro-ph.EP`, `astro-ph.IM`, `astro-ph.SR`, `math-ph`, `nlin.CD`)
- **Evidence for ranking:** Collector score 1.00; five cross-list categories, the broadest mathematical/neighboring-category spread among the selected candidates. The score component is cross-listing only; no external-attention component is recorded.
- **Claimed result:** The authors report 154 inequivalent KAM-stable spatial periodic orbits at equal masses, including five choreographies, and rigorously identify 75 linearly unstable entries among 185 previously catalogued candidates; 48 certified orbits are continued into explicit unequal-mass domains. The introduction and main-result statements were checked in the paper.
- **Assumptions and setting:** Newtonian spatial three-body dynamics; the main catalogue is for equal masses, while mass robustness is established only for a specified subset and explicit parameter regions.
- **Caveat:** The result certifies a catalogue, not an exhaustive classification of all periodic orbits; unequal-mass persistence is shown for 48 of the 154, not all of them.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Mathematical physics

### 2. [Positive polynomials on the sphere: average-case degree bounds for sum-of-squares representations](https://arxiv.org/abs/2612.39852)
- **Abstract:** For homogeneous forms drawn from centered non-degenerate Gaussian models, the authors analyze average-case convergence of the sum-of-squares hierarchy on the sphere and bound its expected error above and below by polynomial rates.
- **Authors:** Lorenzo Baldi, Khazhgali Kozhasov, Lucas Slot
- **arXiv:** `2612.39852v1` (published 2026-12-23T19:13:58Z; categories: `stat.ML`, `cs.LG`, `math.AG`, `math.OC`, `math.PR`)
- **Evidence for ranking:** Collector score 1.00 with four cross-list categories; cross-listing is the only recorded score component. This paper was also featured in the 2026-12-25 daily edition at rank 1 (one appearance in the rollup).
- **Claimed result:** For fixed dimension and degree (the paper’s main theorem takes dimension parameter n ≥ 4 and form half-degree d ≥ 2), the authors give an expected SOS-hierarchy error upper rate O(k^-α) for every α < 14/3 and a polynomial lower bound Ω(k^-284), under any centered non-degenerate Gaussian distribution on the form space. The introduction and main theorem were checked in the paper.
- **Assumptions and setting:** The bounds concern homogeneous polynomials strictly positive on a sphere, with a fixed-dimensional Gaussian model; constants may depend on the dimension, degree, and distribution. The authors also discuss smoothed analysis.
- **Caveat:** These average-case asymptotics do not replace worst-case guarantees or establish the same rates for arbitrary polynomial distributions; the lower exponent is much weaker than the upper exponent.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Optimization & control; Algebra & number theory

### 3. [Cluster-like Commutative Counterparts for τ-Tilting Finite Algebras](https://arxiv.org/abs/2612.31857)
- **Abstract:** Using deformation theory, the authors construct a commutative-algebra counterpart for a τ-tilting finite algebra, recovering the universal-coefficient cluster algebra in Dynkin cases and extending several cluster-like properties.
- **Authors:** Nathan Ilten, Alfredo Nájera Chávez, Hipolito Treffinger
- **arXiv:** `2612.31857v1` (published 2026-12-19T02:41:46Z; categories: `math.RT`, `math.AC`, `math.AG`, `math.CO`, `math.RA`)
- **Evidence for ranking:** Collector score 1.00, with four cross-list categories and no other recorded score component. The daily rollup featured it on 2026-12-22 at rank 1 (one appearance).
- **Claimed result:** The authors define a universal compatible algebra with a basis indexed by τ-rigid pairs, prove a Laurent phenomenon, and recover the cluster algebra with universal coefficients for Dynkin quivers; for locally representation-directed algebras they establish a canonical toric specialization. The introduction and stated theorems were checked in the paper.
- **Assumptions and setting:** The construction starts for finite-dimensional τ-tilting finite algebras over an algebraically closed characteristic-zero field; stronger domain and toric conclusions require additional hypotheses, including local representation-directedness.
- **Caveat:** The authors explicitly do not know whether the constructed algebra is an integral domain in general; their domain result is conditional, so the broadest extension beyond cluster cases remains incomplete.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Algebra & number theory; Combinatorics & discrete mathematics

### 4. [Error analysis of PINNs for HJB equations via forward-backward splitting](https://arxiv.org/abs/2612.37292)
- **Abstract:** The authors combine physics-informed neural networks with forward-backward splitting for stochastic-control HJB equations and derive consistency and error bounds that account for approximation, optimization, and sampling-related terms.
- **Authors:** Samuele Cipriani, Philipp Schmocker
- **arXiv:** `2612.37292v1` (published 2026-12-22T15:30:11Z; categories: `math.OC`, `cs.LG`, `math.AP`, `math.NA`, `stat.ML`)
- **Evidence for ranking:** Collector score 1.00 with four cross-list categories; cross-listing is the only recorded score component.
- **Claimed result:** The abstract reports weighted-Sobolev consistency, quantitative rates under spectral Barron regularity, L² stability estimates for the PDE residual, terminal mismatch, and Hamiltonian minimization error, plus a total error bound for SGD with inexact minimization.
- **Assumptions and setting:** The quantitative statements require suitable ellipticity and regularity; rates additionally assume spectral Barron regularity. Viscosity-solution results use suitable recovery sequences.
- **Caveat:** The guarantees are conditional on these analytic and algorithmic assumptions, and the reported numerical illustrations cover three stochastic-control problems rather than a general empirical benchmark.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Optimization & control; Analysis & PDE; Machine learning theory

### 5. [Conformal bootstrap for Conformal Loop Ensembles](https://arxiv.org/abs/2612.41188)
- **Abstract:** The authors derive conformal-bootstrap formulas for a large class of CLE four-point functions by decomposing loop configurations by homotopy class and connecting them to Virasoro conformal blocks.
- **Authors:** Gefei Cai, Shengzhi Jin, Xin Sun, Baojun Wu, Zijie Zhuang
- **arXiv:** `2612.41188v1` (published 2026-12-24T16:06:21Z; categories: `math.PR`, `cond-mat.stat-mech`, `hep-th`, `math-ph`)
- **Evidence for ranking:** Collector score 0.75 with three cross-list categories; cross-listing is the only recorded score component. The introduction and main-results section were checked in the paper.
- **Claimed result:** For nested CLE on the sphere, the authors establish bootstrap formulas for a large class of four-point observables and recover CLE realizations of Virasoro minimal models and c ≤ 1 Liouville theory; the paper’s stated treatment is for simple-loop κ ∈ (8/3, 4) and diagonal operators.
- **Assumptions and setting:** Nested CLE on the Riemann sphere, κ ∈ (8/3, 4), with diagonal operators in the technical setup.
- **Caveat:** The authors call this a preliminary version and explicitly leave non-simple CLE, non-diagonal operators, higher-genus surfaces, and a discrete-bootstrap recovery to extensions or companion work.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Probability & statistics; Mathematical physics

### 6. [Critical exponents and equidistribution of geodesic submanifolds in infinite volume](https://arxiv.org/abs/2612.40056)
- **Abstract:** For convex cocompact hyperbolic manifolds with totally geodesic boundary, the authors prove convergence of critical exponents and equidistribution for sequences of properly immersed totally geodesic submanifolds under explicit dimension-dependent hypotheses.
- **Authors:** Hee Oh
- **arXiv:** `2612.40056v1` (published 2026-12-23T22:51:38Z; categories: `math.DS`, `math.DG`, `math.GT`, `math.SP`)
- **Evidence for ranking:** Collector score 0.75 and three cross-list categories; cross-listing is the only recorded score component. The 2026-12-25 daily edition featured it at rank 2 (one appearance).
- **Claimed result:** In the three-dimensional surface case, if the limit-set dimension δ > 3/2 + θ, the authors show the critical exponents of distinct closed geodesic-surface orbits converge to δ−1 and establish equidistribution; they also prove a broader result for maximal properly immersed totally geodesic submanifolds, with explicit low-dimensional restrictions.
- **Assumptions and setting:** Oriented convex cocompact hyperbolic manifolds with nonempty-interior convex core and totally geodesic boundary; the main 3D statement assumes δ > 3/2 + θ, where θ is an exponent toward Ramanujan for GL₂ (7/64 is available; conjecturally θ = 0).
- **Caveat:** The low-dimensional conclusions depend on the stated spectral/Ramanujan exponent threshold; the no-extra-threshold statement is only claimed for dimensions at least four.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Geometry & topology

### 7. [Zero-freeness and Approximate Counting for Potts Antiferromagnets on Sparse Erdős-Rényi Random Graphs under Condensation](https://arxiv.org/abs/2612.39532)
- **Abstract:** The authors use a zero-free region for the partition function to obtain high-probability deterministic approximate-counting schemes for antiferromagnetic Potts models on sparse random graphs below the condensation threshold.
- **Authors:** Zhidan Li, Shuai Shao, Ke Shi, Kuan Yang
- **arXiv:** `2612.39532v1` (published 2026-12-23T17:14:17Z; categories: `math.PR`, `cs.DM`, `cs.DS`, `math-ph`)
- **Evidence for ranking:** Collector score 0.75 with three cross-list categories; cross-listing is the only recorded score component.
- **Claimed result:** For fixed parameters and average degree below the condensation threshold, the authors give an FPTAS with high probability; for proper q-colorings they report q ≥ (1+η)d/(2 log d) for sufficiently large fixed d, improving a cited prior bound by a logarithmic factor.
- **Assumptions and setting:** The random graph is G(n,d/n); q is an integer and w a rational edge weight in [0,1], with q ≥ 3 when w = 0. The theorem is for fixed d below the model’s condensation threshold and holds with high probability.
- **Caveat:** This is not a guarantee for every graph instance or for parameters beyond the condensation threshold; the stated approximation scheme is tied to the random-graph regime and fixed-parameter conditions.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Probability & statistics; Combinatorics & discrete mathematics

### 8. [Regularity results for some anisotropic isoperimetric problems with double density](https://arxiv.org/abs/2612.41126)
- **Abstract:** The authors prove regularity for weighted anisotropic isoperimetric minimizers under Hölder continuity of the perimeter density and mere continuity of the volume density, with an optimal regularity exponent when both densities are Hölder continuous.
- **Authors:** Bohdan Bulanyi, Eleonora Cinti, Enzo Maria Merlino
- **arXiv:** `2612.41126v1` (published 2026-12-24T15:29:01Z; categories: `math.AP`, `math.DG`, `math.FA`, `math.MG`)
- **Evidence for ranking:** Collector score 0.75 with three cross-list categories; cross-listing is the only recorded score component.
- **Claimed result:** The authors establish a regularity result under α-Hölder spatial dependence of the perimeter density and continuity of the volume density; if the latter is also Hölder, they obtain C^{1,α/(2−α)} regularity, extending an isotropic result to the anisotropic setting.
- **Assumptions and setting:** Weighted anisotropic isoperimetric problems with the stated density regularity; the optimal exponent requires Hölder continuity of both densities.
- **Caveat:** The optimal regularity conclusion does not follow from mere continuity of the volume density; that weaker assumption supports the paper’s more general, but less specific, regularity statement.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Analysis & PDE; Geometry & topology

### 9. [On the first eigenvalue of a sphere invariant under a compact or symmetric group](https://arxiv.org/abs/2612.39568)
- **Abstract:** The authors bound the first positive invariant eigenvalue on a sphere for non-transitive compact orthogonal-group actions and sharpen the estimate for certain symmetric-group actions.
- **Authors:** Ricardo A. E. Mendes, Bach Tran
- **arXiv:** `2612.39568v1` (published 2026-12-23T17:29:15Z; categories: `math.DG`, `math.CO`, `math.RT`, `math.SP`)
- **Evidence for ranking:** Collector score 0.75 with three cross-list categories; cross-listing is the only recorded score component.
- **Claimed result:** For compact G ≤ O(n) acting non-transitively on S^{n−1}, n ≥ 3, the authors give an upper bound Dn² with D independent of G and n; for finite symmetric groups on d ≥ 10 letters they improve it to 4(n+2), proving a special case of Bannai’s spherical-design conjecture.
- **Assumptions and setting:** The general bound assumes a non-transitive compact subgroup of O(n), n ≥ 3; the sharper estimate is restricted to finite symmetric groups with d ≥ 10.
- **Caveat:** The Bannai-related improvement is a special case only; the general O(n) estimate remains quadratic in dimension.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Geometry & topology; Combinatorics & discrete mathematics

### 10. [Nodal sets of Laplace eigenfunctions: sharp exponents in polynomial upper bounds for the Hausdorff measure](https://arxiv.org/abs/2612.37358)
- **Abstract:** For real Laplace eigenfunctions on closed manifolds, the authors determine the order of the infimum exponent in polynomial upper bounds for nodal measure and construct high-dimensional examples matching that order.
- **Authors:** Lingda Xu, Shing-Tung Yau, Cheng Zhang
- **arXiv:** `2612.37358v1` (published 2026-12-22T16:01:14Z; categories: `math.DG`, `math.AP`, `math.CA`, `math.SP`)
- **Evidence for ranking:** Collector score 0.75 with three cross-list categories; cross-listing is the only recorded score component.
- **Claimed result:** For real eigenfunctions on smooth closed connected d-manifolds, the authors show the infimum admissible polynomial exponent is of order (d/log d)^{2/3}; they extend an upper bound to Lipschitz metrics and specified potentials and construct a matching lower-bound sequence on one smooth metric in sufficiently large dimensions.
- **Assumptions and setting:** The main setting is smooth, closed, and connected; the extension allows Lipschitz metrics and potentials in K_d ∩ L^{d/2}. The matching lower example is for each sufficiently large d along a sequence of eigenfunctions.
- **Caveat:** The matching lower bound is an existence example on a constructed metric, not a lower bound asserted for every manifold or every eigenfunction.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Analysis & PDE; Geometry & topology

## Trending Research Themes

- Rigorous certification is turning numerical discovery into stronger structural statements in distinct settings: validated shooting and KAM tests for three-body orbits (2612.37210), and complex zero-freeness supporting approximate counting on random graphs (2612.39532). These are separate techniques, not a single shared method.
- Several papers sharpen quantitative behavior under explicit hypotheses: average-case SOS convergence (2612.39852), HJB/PINN error decomposition (2612.37292), anisotropic minimizer regularity (2612.41126), invariant spherical eigenvalue bounds (2612.39568), and nodal-set exponents (2612.37358). Their common pattern is theorem statements with assumptions made central, not evidence of one field-wide methodological turn.
- Two cross-area bridges stand out: CLE four-point functions are expressed through conformal blocks and loop homotopy classes (2612.41188), while the universal compatible algebra recovers cluster structures in Dynkin cases and links τ-tilting data to commutative algebra (2612.31857). Hyperbolic equidistribution (2612.40056) is another explicit bridge between geometric dynamics, spectral inputs, and probability measures.

## Open Problems and Research Directions

- **Author-stated extensions:** The CLE paper identifies non-simple CLE, non-diagonal operators, and higher-genus surfaces as extensions beyond its κ ∈ (8/3,4), diagonal-operator treatment (2612.41188). A concrete follow-up is to test which parts of the homotopy-class decomposition and bootstrap formula persist in those regimes.
- **Author-stated limitation:** The universal compatible algebra need not be known to be a domain for general τ-tilting finite algebras; the paper proves domain results under additional conditions (2612.31857). One direction is to characterize weaker hypotheses that still ensure reducedness or integrality, comparing examples outside the locally representation-directed class.
- **Evidence-tied follow-up:** Only 48 of the 154 certified equal-mass orbits receive explicit unequal-mass continuation domains (2612.37210). Extending the validated continuation to the remaining catalogue and mapping bifurcation boundaries would test how broadly the reported stable families persist.
- **Author-stated boundary:** The Potts FPTAS applies below the condensation threshold (2612.39532). Studying what changes at or above that threshold—whether through different approximation guarantees or explicit hardness regimes—would probe the stated boundary rather than assume the current result extends across it.
- **Synthesis:** The SOS bounds are for fixed dimension and degree under Gaussian or smoothed models (2612.39852). Testing how constants and exponents behave as dimension or degree also grows would clarify whether the average-case advantage survives beyond the paper’s fixed-parameter asymptotic setting.

## Takeaway

The strongest mathematical signal is the density of concrete, assumption-sensitive results: certified orbit stability, polynomial-time counting within a random-graph regime, and new average-case or regularity bounds. The evidence supports a useful “notable recent papers” digest, not a measured popularity ranking; attention data and proof review remain limited.

## Method and sources

- **Window:** weekly arXiv announcement window 2026-12-17 19:00:00 UTC through 2026-12-24 19:00:00 UTC; the covered announcement batch was released 2026-12-25 01:00 UTC (batch date 2026-12-25). Snapshot: 2026-12-26 02:17:33 UTC. All selected papers are v1 submissions within the window.
- **Coverage:** Mathematics archive, categories `math.*`, with neighboring categories retained only for papers cross-listed in mathematics. The pre-collected signal file reports 3,173 archive records and a 150-paper candidate set; selected abstract pages were checked directly on arXiv. This is not a claim that the selected papers comprehensively represent mathematics.
- **Inference:** arXiv publishes no official trending chart. The selected candidate scores (1.00 or 0.75) are driven solely by cross-listing breadth (four/five or three additional listed categories, respectively); none has a recorded citation, HN, or Hugging Face score component. Ranking therefore uses cross-list breadth and the concreteness of the reported mathematical result, with recency only as a tie-breaker, and is presented as notable recent work rather than measured popularity. A zero score in the collector would mean no external signal was found, not that a paper is unimportant.
- **Unavailable or limited signals:** The signal collector reported Hugging Face data unavailable and Semantic Scholar citation data unavailable, so no citation totals or citation momentum are used. Hacker News collection completed, but it did not contribute a score component for the selected entries. Limited citation evidence is especially expected for papers this recent.
- **Daily-edition continuity:** The supplied rollup covers daily reports dated 2026-12-21 through 2026-12-25. It featured 2612.31857 on Dec 22 at rank 1, 2612.39852 on Dec 25 at rank 1, and 2612.40056 on Dec 25 at rank 2; each appeared once. The rollup contains 49 entries and no repeated entry, so no selected paper demonstrably kept recurring across daily editions. No prior-week comparison is made.
- **Sources:** [arXiv Mathematics archive](https://arxiv.org/list/math/recent); the ten linked arXiv abstract pages above; signal file `/home/yizhuan/.research/math/weekly/arxiv-trending-math-weekly-2026-12-24.signals.json`; continuity rollup `/home/yizhuan/.research/math/weekly/arxiv-trending-math-weekly-2026-12-26.rollup.json`; top-three paper introductions/main-results pages on arXiv HTML for 2612.37210, 2612.39852, and 2612.31857.
