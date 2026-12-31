# arXiv mathematics — December 2026: 11 notable papers

This 11-paper monthly report spans optimization, probability, number theory and geometry, with a clear pairing of sharp quantitative bounds and machine-checkable or solver-assisted arguments. In this episode: adaptive gradient descent, Riemannian model merging, model-selection rates, a much-discussed but incomplete Riemann-hypothesis derivation, and formalized inequalities. This is an inferred ordering, not an official arXiv trending chart; arXiv publishes no trending or readership ranking, and citation evidence is limited for papers this new.

## Top papers (ranked)

### 1. [Adaptive Gradient Descent Breaks the Silver Rate](https://arxiv.org/abs/2612.38130)
- **Abstract:** For smooth convex minimization, the authors construct adaptive gradient steps with last-iterate error O(T^-51/40), improving the best exponent for deterministic schedules fixed in advance, and give a randomized predetermined schedule with the same expected exponent.
- **Authors:** Maxim Divilkovskiy
- **arXiv:** `2612.38130v1` (published 2026-12-23 01:20:59 UTC; categories: `math.OC`)
- **Evidence for ranking:** Highest signal score in the pool, 7.743, consisting of 10 Hugging Face upvotes (weighted component 7.194) and 2 GitHub stars (0.549); the abstract page also links finite checks and a Lean formalization. The 10 upvotes are direct attention evidence, while the code signal is corroboration rather than broad expert discussion.
- **Claimed result:** The abstract and introduction state a uniform last-iterate O(T^-51/40) guarantee for adaptive stepsizes and the same exponent in expectation for a randomly drawn schedule, separating both from deterministic schedules fixed in advance, whose optimal exponent is s=log₂(1+√2)≈1.2716. The paper’s Theorems 1–2 state these bounds.
- **Assumptions and setting:** Unconstrained differentiable convex f with L-Lipschitz gradient, an attained minimizer, initial distance at most R, known horizon T, exact arithmetic, and one first-order oracle evaluation per step; the guarantee is uniform in dimension.
- **Caveat:** The exponent improvement is asymptotic and numerically small (1.275 versus about 1.2716); it is a preprint claim, although the authors report formalized main bounds.
- **Announcement type:** new submission, 2026-12-23
- **Themes:** Optimization & control

### 2. [Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806)
- **Abstract:** The authors introduce a learned operator latent space that maps descriptions, sparse measurements, or examples to PDE solutions, then corrects predictions with a classical solver across 30 equation families.
- **Authors:** Juan Diego Toscano, Qile Jiang, George Em Karniadakis
- **arXiv:** `2612.22806v1` (published 2026-12-14 17:57:26 UTC; categories: `cs.LG`, `cs.AI`, `math.NA`, `physics.comp-ph`)
- **Evidence for ranking:** Signal score 6.557: 3 Hugging Face upvotes (component 4.159), 2 Hacker News points (1.648), and 3 cross-lists (0.750). The two independent attention venues and mathematical/numerical-analysis cross-listing support its high placement.
- **Claimed result:** The abstract and Results section describe a JEPA-trained operator latent space and a predictor-corrector pipeline; authors report solver-corrected errors as low as 10^-11, equation identification under changing dynamics, recovery of unobserved coupled fields, and experimental-flow reconstructions.
- **Assumptions and setting:** The tested model covers 30 PDE families in one to three dimensions and takes written descriptions, sparse observations, or example solutions as inputs; numerical precision comes after identifying and imposing a governing equation with a classical solver.
- **Caveat:** This is a model-and-experiment result, not a theorem for arbitrary PDEs; the reported solver-level accuracy depends on the equation being correctly identified and on the solver correction.
- **Announcement type:** new submission, 2026-12-14
- **Themes:** Numerical analysis & computation; Machine learning theory

### 3. [Fisher-Weighted Riemannian Model Merging for Orthogonal Finetuning](https://arxiv.org/abs/2612.09279)
- **Abstract:** The authors generalize model merging to orthogonal-finetuning weights on the Riemannian manifold SO(n), deriving Fisher-weighted tangent-space merge rules and testing them on 24 fine-tunes.
- **Authors:** Eduardo Terrés-Caballero, Alejandro García-Castellanos
- **arXiv:** `2612.09279v1` (published 2026-12-06 00:53:45 UTC; categories: `cs.LG`, `cs.AI`, `math.DG`)
- **Evidence for ranking:** Signal score 4.345: 2 Hugging Face upvotes (component 3.296), 2 GitHub stars (0.549), and 2 cross-lists (0.500). These are multiple independent corroborating signals, placing it ahead of candidates with fewer observed attention signals.
- **Claimed result:** The abstract and introduction derive curvature-aware tangent-space task-vector merge rules from stationarity conditions, using diagonal empirical Fisher matrices in place of Hessians; the rules recover a Lie-algebra average under shared isotropic curvature. Experiments report best average performance against five baselines on two backbones.
- **Assumptions and setting:** Orthogonal Finetuning adapters on SO(n), with considered points in a convex normal neighborhood; experiments cover 24 fine-tunes across twelve generative tasks on Llama 3.1 8B and Qwen 2.5 3B.
- **Caveat:** The empirical gains are reported as modest and driven by a few sensitive tasks; the geometric assumptions and performance evidence are specific to the tested adapter setting.
- **Announcement type:** new submission, 2026-12-06
- **Themes:** Geometry & topology; Machine learning theory

### 4. [The Riemann Hypothesis for humans](https://arxiv.org/abs/2612.03144)
- **Abstract:** The note gives a short route from a weighted inert-prime average and a quadratic-large-sieve twist toward the Riemann Hypothesis, but explicitly leaves its crucial signed finite-place arithmetic estimate undemonstrated.
- **Authors:** Olga Holtz
- **arXiv:** `2612.03144v1` (published 2026-12-02 04:45:37 UTC; categories: `math.NT`)
- **Evidence for ranking:** Signal score 3.847, entirely from 12 Hacker News points across 3 stories (weighted component 3.847), the strongest HN signal in this candidate pool. That measures discussion, not verification of the claimed route.
- **Claimed result:** The abstract presents a derivation framework in which sampling at j⁴ preserves relevant Mellin-transform poles in Re(s)>1/2 and a quadratic large sieve supplies a twist; it does not claim to derive the remaining arithmetic bound.
- **Assumptions and setting:** The note follows prior proof attempts, simplifications, and exposition; its argument depends on a construction by iterated theta lifts and the stated arithmetic estimate.
- **Caveat:** The abstract expressly says the arithmetic bound for the signed finite-place contribution is not derived here. This paper is therefore not evidence that RH has been proved.
- **Announcement type:** new submission, 2026-12-02
- **Themes:** Algebra & number theory

### 5. [When Shared Inputs Prevent Heavy Tails from Slowing Model Selection: A Minimax Separation](https://arxiv.org/abs/2612.30107)
- **Abstract:** For Expected-Shortfall model selection, the paper proves matching minimax rates showing that evaluating candidates on shared inputs can outperform independent evaluations under heavy-tailed losses.
- **Authors:** Tenghan Zhong
- **arXiv:** `2612.30107v2` (published 2026-12-18 06:02:24 UTC; categories: `stat.ML`, `cs.LG`, `math.ST`, `q-fin.RM`)
- **Evidence for ranking:** Signal score 2.829, from 1 Hugging Face upvote (component 2.079) and 3 cross-lists (0.750). The arXiv page labels v2 accepted at ICLR 2027, an additional status signal; the daily rollup also featured it once at rank 3.
- **Claimed result:** Under fixed moment bounds, the abstract and introduction give matching expected-simple-regret minimax rates of √(log K/n) for synchronized observations and (log K/n)^γ for independent observations, with γ(p,r)<1/2; the paper reports controlled and applied comparisons as well.
- **Assumptions and setting:** There are K candidates plus a reference; the reference loss has bounded pth moment for 1<p<2, paired candidate-reference loss differences have bounded L^r norms for 2≤r≤∞, and both designs use n observations per model. The result concerns Expected Shortfall at a fixed tail level.
- **Caveat:** The separation relies on the paired contrast moment condition and fixed class bounds; it is not a generic guarantee that common inputs help under every data-generating process.
- **Announcement type:** revision, announcement-batch date 2026-12-23 (v1 submitted 2026-12-18; v2 revised 2026-12-23)
- **Themes:** Probability & statistics; Machine learning theory

### 6. [A motivated explanation of the negative solution to the invariant subspace problem](https://arxiv.org/abs/2612.21477)
- **Abstract:** This revised exposition explains the intuition and strategic choices behind a construction of a bounded Hilbert-space operator with no nontrivial closed invariant subspaces.
- **Authors:** Terence Tao
- **arXiv:** `2612.21477v2` (published 2026-12-14 04:41:28 UTC; categories: `math.FA`)
- **Evidence for ranking:** Signal score 2.079 from 3 Hacker News points (component 2.079); its place reflects that discussion signal, not a new independent proof result. The arXiv page marks v2 as corrections and additions.
- **Claimed result:** The abstract describes an explanatory account of the recent negative solution, whose construction supplies a bounded linear operator on a Hilbert space with no nontrivial closed invariant subspaces.
- **Assumptions and setting:** The subject is the invariant-subspace problem for bounded linear operators on Hilbert spaces; this paper is an exposition of a construction rather than the original result.
- **Caveat:** The paper’s stated contribution is motivational explanation; readers seeking the construction’s full proof should consult the underlying work and assess its dependencies directly.
- **Announcement type:** revision, announcement-batch date 2026-12-18 (v1 submitted 2026-12-14; v2 revised 2026-12-18)
- **Themes:** Analysis & PDE

### 7. [A Proof of the Symmetric q-Stability Conjecture for Boolean Functions on [1/2,9]](https://arxiv.org/abs/2612.11578)
- **Abstract:** The authors prove the conjecture at q=1/2 and q=9 for balanced Boolean functions, characterize equality cases, and use interval interpolation to cover q in [1/2,1)∪(1,9].
- **Authors:** Adel Javanmard, Vahab Mirrokni, David P. Woodruff
- **arXiv:** `2612.11578v2` (published 2026-12-07 17:54:51 UTC; categories: `cs.IT`, `math.PR`)
- **Evidence for ranking:** Signal score 1.898: 2 Hacker News points (component 1.648), one cross-list (0.250), and a substantive v2 revision dated 2026-12-21. The abstract says the endpoint and balanced consequences are formally verified in Lean 4.
- **Claimed result:** For all dimensions, correlations ρ∈[-1,1], and balanced Boolean g, the endpoint inequalities hold; for 0<|ρ|<1 equality is exactly at dictators or anti-dictators. Interpolation yields the stated q-range and recovers balanced Courtade–Kumar as q→1.
- **Assumptions and setting:** The core endpoint results concern the Bonami–Beckner noise operator acting on balanced functions on {−1,1}^n; the authors also state extensions to balanced [0,1]-valued functions.
- **Caveat:** The proved interval stops at q=9 on the upper side and q=1/2 on the lower side; the abstract supplies counterexamples to dictator optimality beyond those endpoints, not a general classification there.
- **Announcement type:** revision, announcement-batch date 2026-12-21 (v1 submitted 2026-12-07; v2 revised 2026-12-21)
- **Themes:** Combinatorics & discrete mathematics; Probability & statistics

### 8. [The sausage conjecture in dimensions five and higher](https://arxiv.org/abs/2612.12173)
- **Abstract:** The paper proves Fejes Tóth’s sausage conjecture for packings of unit balls in every dimension d≥5 and reports a Lean-verified formalization of the proof.
- **Authors:** Rory Stolzenberg
- **arXiv:** `2612.12173v1` (published 2026-12-07 22:43:00 UTC; categories: `math.MG`)
- **Evidence for ranking:** Signal score 1.040, from 1 Hacker News point (component 1.040); mathematical-significance evidence beyond that modest attention signal includes a concrete all-dimension theorem, interval-arithmetic certificates, and a linked Lean 4 formalization.
- **Claimed result:** For n unit balls in R^d, d≥5, the volume of the convex hull of the centers plus the unit ball is at least 2(n−1)κ_(d−1)+κ_d, with equality exactly for collinear centers at consecutive distance 2. The abstract says Lean’s kernel verifies the formal proof and computations.
- **Assumptions and setting:** Finite packings of unit balls in Euclidean dimension d≥5; the proof combines local Voronoi-cell inequalities, analytic estimates, and finitely many interval-certified inequalities.
- **Caveat:** This is a long (116-page) preprint with a substantial computer-assisted proof; formal checking covers the encoded argument, while the modeling and translation of the mathematical statement still merit expert scrutiny.
- **Announcement type:** new submission, 2026-12-07
- **Themes:** Geometry & topology; Numerical analysis & computation

### 9. [Positive polynomials on the sphere: average-case degree bounds for sum-of-squares representations](https://arxiv.org/abs/2612.39852)
- **Abstract:** Under a fixed-dimensional centered nondegenerate Gaussian model on homogeneous polynomials, the authors derive average-case bounds for SOS hierarchy error, with extensions to smoothed analysis.
- **Authors:** Lorenzo Baldi, Khazhgali Kozhasov, Lucas Slot
- **arXiv:** `2612.39852v1` (published 2026-12-23 19:13:58 UTC; categories: `stat.ML`, `cs.LG`, `math.AG`, `math.OC`, `math.PR`)
- **Evidence for ranking:** Signal score 1.000, entirely the four cross-lists (component 1.000); no HF or HN points are recorded for this candidate. Its placement among tied low-attention entries reflects the concrete rate statement and links among random algebraic geometry, optimization, and probability, not an inference that cross-listing equals popularity.
- **Claimed result:** The abstract proves expected SOS-hierarchy error O(k^-α) for every α<14/3 and a lower bound Ω(k^-284), ruling out superpolynomial convergence on average under the stated model.
- **Assumptions and setting:** Homogeneous polynomials sampled from any centered nondegenerate Gaussian distribution in fixed dimension; the paper also treats smoothed analysis between average and worst case.
- **Caveat:** The average-case rates are model-dependent and leave a very large gap between the upper and lower exponents; they do not replace the known worst-case Θ(k^-4) rate.
- **Announcement type:** new submission, 2026-12-23
- **Themes:** Optimization & control; Probability & statistics

### 10. [On the strong spectral gap conjecture](https://arxiv.org/abs/2612.46985)
- **Abstract:** The authors prove a corrected strong spectral-gap statement for higher-rank semisimple groups and irreducible lattices, deriving several rigidity and uniform-gap consequences.
- **Authors:** Uri Bader, Alon Dogon, Michael Glasner, Yuval Gorfine
- **arXiv:** `2612.46985v1` (published 2026-12-29 17:15:24 UTC; categories: `math.GR`, `math.AT`, `math.DS`, `math.OA`, `math.RT`)
- **Evidence for ranking:** Signal score 1.000, based on four cross-listed categories (component 1.000), with no HF/HN attention recorded. Its breadth across group theory, dynamics, topology, operator algebras, and representation theory is a relevance signal, not a readership measure.
- **Claimed result:** For a higher-rank semisimple group G and irreducible lattice Γ≤G, every Γ-representation with almost invariant vectors has a subrepresentation extending to G; the authors state character rigidity, Stuck–Zimmer rigidity, coamenability consequences, property (τ), and cohomology corollaries.
- **Assumptions and setting:** Higher-rank semisimple groups and irreducible lattices, with the representation and action hypotheses specified in the paper; the abstract calls this a corrected version of the conjecture.
- **Caveat:** The breadth of the advertised consequences makes exact hypotheses and proof dependencies important; this report has checked the abstract, not independently verified those arguments.
- **Announcement type:** new submission, 2026-12-29
- **Themes:** Algebra & number theory; Geometry & topology

### 11. [Quantum Grand-Canonical Optimal Transport](https://arxiv.org/abs/2612.48058)
- **Abstract:** For quantum states with prescribed one-particle density and variable particle number, the author proves finite particle-sector support for Coulomb minimizers in R^3 and extends the result to Riesz interactions with 0<s≤2.
- **Authors:** Mihály A. Csirik
- **arXiv:** `2612.48058v1` (published 2026-12-30 09:13:09 UTC; categories: `math-ph`, `cond-mat.stat-mech`, `math.PR`, `physics.chem-ph`, `quant-ph`)
- **Evidence for ranking:** Signal score 1.000, entirely from four cross-lists (component 1.000), with no HF/HN points recorded. The abstract states that the spinless-fermion case answers an open question in density functional theory; the daily rollup featured it once at rank 1.
- **Claimed result:** Every bosonic or fermionic minimizer for Coulomb repulsion in R^3 occupies finitely many particle-number sectors; the abstract also gives interaction and kinetic-excess bounds and an extension to Riesz kernels |x|^-s for 0<s≤2.
- **Assumptions and setting:** Grand-canonical quantum optimal transport with fixed one-particle density, variable particle number, and Coulomb repulsion in R^3 for the principal finite-support theorem; the Riesz extension is limited to 0<s≤2.
- **Caveat:** This is a newly submitted mathematical-physics preprint; the result’s interpretation depends on the precise admissible states, density regularity, and energy definitions in the full paper.
- **Announcement type:** new submission, 2026-12-30
- **Themes:** Mathematical physics; Optimization & control

## Trending Research Themes

- **Sharp rates and the cost of information.** Adaptive stepsizes improve the deterministic predetermined-schedule exponent in Divilkovskiy (2612.38130), while Zhong (2612.30107) shows that shared observations change the minimax rate for tail-risk selection. Baldi, Kozhasov, and Slot (2612.39852) add an average-case hierarchy rate under a Gaussian polynomial model. These are distinct problems, but all make the assumptions behind a rate—adaptivity, coupling, or input distribution—central to the theorem.
- **Formal verification and computation as proof infrastructure.** Lean formalizations are reported for the adaptive-gradient bounds (2612.38130), q-stability endpoints (2612.11578), and the sausage conjecture (2612.12173); the last also uses interval arithmetic. This is a recurring verification practice in this selected set, not evidence of a field-wide change.
- **Mathematics connected to scientific or computational interfaces.** The PDE operator model (2612.22806) combines learned representations with classical numerical correction; the quantum transport paper (2612.48058) connects variational analysis to density-functional theory; and the SOS paper (2612.39852) relates random algebraic geometry to polynomial optimization. These are separate bridges rather than one shared method.
- **Algebraic structures with broad consequences.** The corrected spectral-gap result (2612.46985) links representation theory to rigidity and dynamics, while the motivic-sphere paper (2612.45327) connects A¹-homotopy sheaves with nonabelian group theory and Milnor–Witt K-theory. Both are individually broad cross-field results; two papers do not establish a wider shift.

## Open Problems and Research Directions

- **Author-stated gap:** Holtz (2612.03144) says the signed finite-place arithmetic estimate required by the proposed RH route is not derived. A concrete next step is to isolate and prove (or disprove) that estimate under the stated theta-lift construction; until then this exposition is not a proof of RH.
- **Boundary of the q-stability result:** Javanmard, Mirrokni, and Woodruff (2612.11578) prove the interval [1/2,9] and give endpoint counterexamples to dictator optimality outside it. A follow-up direction is to identify the correct extremizers or formulate replacement inequalities beyond those endpoints.
- **Average-case SOS rate gap:** Baldi, Kozhasov, and Slot (2612.39852) give an expected-error upper exponent arbitrarily close to 14/3 and a lower bound with exponent 284. Tightening either bound, or finding distributional conditions that narrow the gap, would clarify typical convergence under their Gaussian model.
- **Scope tests for PDE operator learning:** Toscano, Jiang, and Karniadakis (2612.22806) report 30 PDE families and solver-corrected accuracy. Testing robustness to out-of-family equations, noisy sparse data, and misidentified operators would help determine how far the claimed interface generalizes; these are proposed evaluations, not stated failures of the paper.

## Takeaway

The month’s clearest mathematical signal is a cluster of quantitative guarantees whose strength depends on explicit structure: adaptive feedback, paired inputs, distributional assumptions, or formalized local inequalities. Attention signals were concentrated in a handful of candidates, while most candidates had only cross-listing evidence; the selected papers should therefore be read as an evidence-ranked sample, not a popularity census or representative survey of all mathematics.

## Method and sources

- **Window:** monthly, 2026-11-30 19:00:00 UTC through 2026-12-30 19:00:00 UTC; arXiv announcement date 2026-12-31. Snapshot: 2026-12-31 03:17:41 UTC. This uses the specified monthly signal file rather than a daily batch.
- **Scope:** Mathematics archive `math.*`; neighboring categories were retained only where the paper was cross-listed in a mathematics category or its central contribution was mathematical. Categories are reproduced from each arXiv abstract page.
- **Candidate pool and ranking:** began with `/home/yizhuan/.research/math/monthly/arxiv-trending-math-monthly-2026-12-30.signals.json`. Its 150 candidates reflect a 5,011-item pool; the arXiv listing source is explicitly truncated at 5,000 because the window contains more papers. External-attention signals were found for only 13 candidates. We ranked primarily by the supplied weighted scores and their component values, then used concrete mathematical results, formalization/corroboration, and recency to order low-score ties. A zero or low score means little or no detected external attention, not lack of importance.
- **Unavailable signal:** the signal file reports Semantic Scholar unavailable after a rate-limit response, so no citation or influential-citation counts were used. Citation evidence is consequently absent rather than zero. No expert/seminar search results are used here.
- **Primary verification:** every selected arXiv abstract page was opened and checked for title, authors, version, dates, abstract, and categories. For the first three, the arXiv HTML full text was also inspected through the introduction and main-result statements where available. Proofs were not independently verified. A general arXiv Atom API batch was used as a metadata cross-check; it does not replace the primary abstract-page checks.
- **Daily continuity:** the supplied rollup spans 20 daily editions dated 2026-12-02 through 2026-12-31. Of the eleven selected papers, Zhong (2612.30107) appeared once (2026-12-21, daily rank 3) and Csirik (2612.48058) once (2026-12-31, daily rank 1); neither recurred. The other nine selected entries do not occur in that rollup. The Dec 31 edition falls after the monthly window’s UTC cutoff but covers a paper submitted within it.
- **Sources:** arXiv abstract pages linked above; arXiv HTML full texts for 2612.38130, 2612.22806, 2612.09279, 2612.03144, and 2612.30107; primary attention values in `/home/yizhuan/.research/math/monthly/arxiv-trending-math-monthly-2026-12-30.signals.json`; continuity data in `/home/yizhuan/.research/math/monthly/arxiv-trending-math-monthly-2026-12-31.rollup.json`.
