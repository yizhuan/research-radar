# Mathematics on arXiv — daily batch, 14 December 2026

Seven selected papers, led by probability-driven models that turn stochastic structure into explicit asymptotics, bounds, or existence results; the set also includes geometric combinatorics, causal statistics, and a computer-assisted fluid theorem. Spoken agenda: sieve models and cascade competition, then limit laws, geometric capacity, and certified computation. This is an inferred ordering, not an official arXiv trending chart; citation evidence is unavailable for this very recent batch and no Hugging Face or Hacker News attention was recorded, so read it as notable recent work—not measured popularity.

## Top papers (ranked)

### 1. [Gilbreath's conjecture for a sieved random set: Granville's model](https://arxiv.org/abs/2612.17568)
- **Abstract:** The authors prove an almost-sure analogue of Gilbreath's conjecture for normalized gaps in a tail of Granville's sieved random-set model, where local sieving creates dependent gaps.
- **Authors:** Miguel Esteban Perez Ibarra, Jaziel Flores Rodriguez
- **arXiv:** `2612.17568v1` (published 2026-12-10 19:13:48 UTC; categories: `math.PR`, `math.CO`, `math.MG`, `math.NT`)
- **Evidence for ranking:** Signal score 0.75, entirely from 3 cross-lists (0.25 each); this is the only positive ranking component. No HF/HN attention was recorded for this candidate, so the score reflects subject breadth, not observed readership.
- **Claimed result:** The arXiv abstract and Theorem 1.2 of the HTML paper claim that, almost surely, the left diagonal of the difference array for the specified tail of Granville's model is eventually in {0,1}; the authors also prove a stronger interval property for admissible next gaps.
- **Assumptions and setting:** A dyadic Granville random set beginning at a sieve block k₀ ≥ 13 (the first blocks sieved by 2), with independently selected sieve survivors and the model's prescribed probabilities; this is a theorem about the random model, not the actual prime gaps.
- **Caveat:** The authors explicitly note that the result does not formally cover Banks's full set from its initial terms; removing an initial segment can change the left diagonal.
- **Announcement type:** new submission, 2026-12-14 batch
- **Themes:** Algebra & number theory; Probability & statistics; Combinatorics & discrete mathematics

### 2. [Large deviations for the hierarchical Lorentz mirror model](https://arxiv.org/abs/2612.17868)
- **Abstract:** For the hierarchical Lorentz mirror model, the authors derive a limiting scaled cumulant generating function, a full large-deviation principle, and the predicted 2/3 variance-to-mean law for crossing counts.
- **Authors:** Raphaël Lefevere, Ignacio Madrid
- **arXiv:** `2612.17868v1` (published 2026-12-11 02:21:41 UTC; categories: `math.PR`, `cond-mat.dis-nn`, `cond-mat.stat-mech`, `math-ph`)
- **Evidence for ranking:** Signal score 0.75, entirely from 3 cross-lists (0.25 each); no HF/HN attention was recorded. The placement reflects cross-field reach and the abstract's concrete fluctuation results, not a citation or readership signal.
- **Claimed result:** The abstract and introduction of the HTML paper claim a full large-deviation principle with an explicit strongly convex rate function, the zero-crossing exponential decay rate, and a proof of the previously predicted variance-to-mean limit 2/3.
- **Assumptions and setting:** The recursively defined hierarchical model pools independent crossing counts and uses uniform matching between endpoint pools; its idealized matching rule is part of the model.
- **Caveat:** The authors distinguish this hierarchy from the original lattice Lorentz mirror system: independence and uniform interface matching are assumptions of the hierarchy, not consequences proved for the lattice model.
- **Announcement type:** new submission, 2026-12-14 batch
- **Themes:** Probability & statistics; Mathematical physics

### 3. [Territories of Competing Cascades above the Epidemic Threshold](https://arxiv.org/abs/2612.18328)
- **Abstract:** In a sparse stochastic block model, the paper analyzes how spectral modes beyond the leading Perron mode shape competing cascades' territories and the resulting seed-allocation game.
- **Authors:** Anirban Karmakar
- **arXiv:** `2612.18328v1` (published 2026-12-11 10:57:13 UTC; categories: `math.PR`, `cs.GT`, `cs.SI`, `econ.TH`)
- **Evidence for ranking:** Signal score 0.75, entirely from 3 cross-lists (0.25 each); no HF/HN attention was recorded. The paper's cross-listing and explicit spectral corrections break the tie with other candidates at the same signal score.
- **Claimed result:** The abstract and introduction claim next-order territory formulas and eigenvalue-dependent, sometimes log-periodic, corrections to the giant-component lottery approximation; for small budgets they also claim a pure equilibrium under the stated model.
- **Assumptions and setting:** Competing independent cascades on an irreducible sparse stochastic block model above the epidemic threshold, with the paper's multi-community seed-allocation and tie rules.
- **Caveat:** The results are model-specific; the authors leave open Conjectures 1 and 2 concerning monotonicity of the spectral tilt and convexity of territories, which constrain broader equilibrium conclusions.
- **Announcement type:** new submission, 2026-12-14 batch
- **Themes:** Probability & statistics; Combinatorics & discrete mathematics; Optimization & control

### 4. [Direct and Indirect Effects of Stochastic Interventions under Unmeasured Confounding](https://arxiv.org/abs/2612.18353)
- **Abstract:** The authors develop proximal identification and estimation methods for total and mediated effects of stochastic treatment policies despite unmeasured confounding, using observed proxies.
- **Authors:** Yang Bai, Baoluo Sun, Yifan Cui
- **arXiv:** `2612.18353v1` (published 2026-12-11 11:20:00 UTC; categories: `stat.ME`, `econ.EM`, `math.ST`, `stat.ML`)
- **Evidence for ranking:** Signal score 0.75, entirely from 3 cross-lists (0.25 each); no HF/HN attention was recorded. The ranking reflects the mathematical-statistical cross-listing and the paper's multiple identification and estimation results.
- **Claimed result:** The arXiv abstract claims outcome-regression, weighting, and doubly robust representations under bridge-existence conditions, semiparametric efficiency results, and cross-fitted estimators with joint asymptotic normality under stated projected product-rate conditions.
- **Assumptions and setting:** Continuous-treatment stochastic policies, proxy variables for treatment/outcome/mediator confounding, bridge existence, and the paper's identification and convergence-rate conditions.
- **Caveat:** The identification and asymptotic guarantees are conditional on bridge and rate assumptions; they do not remove the need to justify those conditions in a given application.
- **Announcement type:** new submission, 2026-12-14 batch
- **Themes:** Probability & statistics; Machine learning theory

### 5. [The VC-dimension of vertex-bounded polytopes](https://arxiv.org/abs/2612.18511)
- **Abstract:** For full-dimensional polytopes in Rᵈ with at most k vertices, the authors determine the VC-dimension up to universal constant factors as Θ(dk log₂ binom(k,d)) for d ≥ 4 and k ≥ d+1.
- **Authors:** Daniel Kalmanovich, Aryeh Kontorovich
- **arXiv:** `2612.18511v1` (published 2026-12-11 13:42:39 UTC; categories: `cs.CG`, `cs.LG`, `math.CO`)
- **Evidence for ranking:** Signal score 0.50, entirely from 2 cross-lists (0.25 each); no HF/HN attention was recorded. Cross-listing is the ranking signal; the claimed resolution of a previously posed VC-dimension problem is a mathematical-significance tie-break, not an attention metric.
- **Claimed result:** The abstract claims matching upper and lower bounds up to universal constants, resolving the open problem posed by Kupavskii (Combinatorica, 2020).
- **Assumptions and setting:** Full-dimensional polytopes in Euclidean dimension d ≥ 4, with k ≥ d+1 vertices; the result is an order-of-growth formula, not an exact value.
- **Caveat:** The stated theorem does not cover dimensions d=2 or 3, and leaves the universal multiplicative constants unspecified.
- **Announcement type:** new submission, 2026-12-14 batch
- **Themes:** Combinatorics & discrete mathematics

### 6. [A Computer-Assisted Existence Proof of Three-Dimensional Traveling Waves in Circular Hagen-Poiseuille Pipe Flow](https://arxiv.org/abs/2612.18061)
- **Abstract:** A computer-assisted argument certifies five isolated smooth three-dimensional traveling-wave solutions of the unforced incompressible Navier–Stokes equations in a circular pipe at five specified Reynolds numbers.
- **Authors:** Kristoffer Selberg
- **arXiv:** `2612.18061v1` (published 2026-12-11 07:02:18 UTC; categories: `math.AP`, `math.NA`, `physics.flu-dyn`)
- **Evidence for ranking:** Signal score 0.50, entirely from 2 cross-lists (0.25 each); no HF/HN attention was recorded. The attached certificate bundle and independently checkable CPU components make the computational proof artifact a concrete tie-break, not a popularity signal.
- **Claimed result:** The abstract claims existence and local uniqueness, at fixed phase, of five isolated non-laminar waves at Re_P ∈ {2048, 2112, 2176, 2240, 2304}, with the stated symmetry and wavenumber.
- **Assumptions and setting:** Unit-radius Hagen–Poiseuille pipe, incompressible unforced Navier–Stokes, exact wavenumber 39/16, shift-reflect D₃ symmetry, and the five listed Reynolds numbers.
- **Caveat:** The abstract says the global dense operator norms and related bounds rely on a closed-source directed-rounding GPU engine; the CPU suite checks only selected portions of the certification chain.
- **Announcement type:** new submission, 2026-12-14 batch
- **Themes:** Analysis & PDE; Numerical analysis & computation

### 7. [Matrix approximation of free stochastic differential equations](https://arxiv.org/abs/2612.18397)
- **Abstract:** Under specified growth and regularity conditions, the authors prove convergence of empirical spectral measures for Hermitian matrix SDEs to their free-SDE counterparts, along with trace and operator-norm convergence under stronger assumptions.
- **Authors:** Jiaxin Wei, Zhi Yin
- **arXiv:** `2612.18397v1` (published 2026-12-11 12:01:21 UTC; categories: `math.PR`, `math.FA`, `math.OA`)
- **Evidence for ranking:** Signal score 0.50, entirely from 2 cross-lists (0.25 each); no HF/HN attention was recorded. The score comes from probability, functional-analysis, and operator-algebra cross-listing, not external readership.
- **Claimed result:** The arXiv abstract claims weak convergence of empirical spectral measures and, under local operator-Lipschitz regularity and strongly convergent deterministic initial matrices, almost-sure convergence of normalized polynomial traces and operator norms.
- **Assumptions and setting:** Hermitian matrix-valued SDEs with locally Lipschitz real coefficients applied by functional calculus; the drift has at most the stated quadratic growth and the squared diffusion kernel has quadratic growth.
- **Caveat:** No convergence rate is claimed in the abstract, and the stronger trace and norm conclusions require additional operator-Lipschitz and initial-matrix assumptions.
- **Announcement type:** new submission, 2026-12-14 batch
- **Themes:** Probability & statistics; Analysis & PDE

## Trending Research Themes

- **Probability as a bridge to explicit asymptotics.** The selected pool contains several probabilistic settings, but not one shared method: the sieve paper uses a tower argument and local survivor configurations; the Lorentz hierarchy uses matching recursions and size-biased coupling; competing cascades use multi-type branching and spectral expansion; free SDEs use matrix/free-process comparison. This is a concentration within this selected set, not evidence of an archive-wide shift.
- **Spectral and geometric structure controls complexity.** The cascade paper reads community-by-community corrections from eigenvalues of an offspring matrix, while the VC-dimension paper's lower bounds exploit vertex excess, deformed products, and polarity. These are distinct techniques, linked by the role of structural decomposition in sharp bounds.
- **Mathematics travels across application boundaries.** Cross-lists connect random-set number theory with probability/combinatorics/metric geometry (2612.17568), stochastic transport with statistical mechanics (2612.17868), networks with game theory and economics (2612.18328), and causal inference with statistics/ML (2612.18353).
- **Certified computation is a notable isolated item, not a trend.** The pipe-flow paper (2612.18061) reports a substantial computer-assisted existence proof and a certificate bundle, but its abstract also identifies a closed-source GPU component in the global bounds.

## Open Problems and Research Directions

- **Authors' scope limitation —** The sieve theorem is for a Granville-model tail and does not formally settle the analogous statement for Banks's full sequence from its initial terms (2612.17568). **Research direction (synthesis):** analyze how finitely many unsieved initial gaps affect the diagonal and whether the proof can be adapted without the tail restriction.
- **Authors' conjectures —** The cascade paper states that monotonicity of φ/ψ may suffice for a spectral tilt condition (Conjecture 1) and formulates a territory-convexity conjecture (Conjecture 2) (2612.18328). **Research direction (synthesis):** test both conjectures on multi-community matrices with negative, near-unit, and repeated non-Perron eigenvalues, then compare predicted equilibria with finite-network simulations.
- **Authors' model boundary —** The Lorentz results concern a hierarchy whose independent pooling and uniform matching are built into the model, not derived for the original lattice system (2612.17868). **Research direction (synthesis):** identify conditions under which the lattice crossing-count recursion approximates this hierarchy, and test whether the large-deviation rate survives correlations at interfaces.
- **Authors' stated conditions —** Proximal causal estimation depends on bridge existence and projected product-rate conditions (2612.18353). **Research direction (synthesis):** investigate observable diagnostics and sensitivity analyses for weak or unstable bridges in the Job Corps-style setting.
- **Boundary case —** The polytope theorem gives order bounds only for d ≥ 4 and up to unspecified universal constants (2612.18511). **Research direction (synthesis):** determine exact VC-dimensions in low dimensions and sharpen constants or identify extremal configurations.
- **Verification gap —** The pipe-flow paper's abstract places global operator-norm bounds partly in a closed-source GPU engine (2612.18061). **Research direction (synthesis):** independently reimplement that directed-rounding component or produce a compact verifier for every bound, then test nearby Reynolds numbers and symmetry classes.

## Takeaway

The strongest mathematical signals in this batch are several precise results in probability and stochastic modeling, including an almost-sure sieve-model theorem, large deviations, and spectral corrections for competing cascades. The selection has no measured readership or usable citation momentum, so its ordering is a transparent short-window judgment over cross-listing breadth and concrete claims—not evidence that these are the field's most popular papers.

## Method and sources

- **Window:** daily arXiv math archive (`math.*`), submissions from 2026-12-10 19:00 UTC through 2026-12-11 19:00 UTC; announcement timestamp 2026-12-14 01:00 UTC (announcement date 2026-12-14). This is the latest available daily batch for the 14 Dec report; its source submissions are grouped under Fri, 11 Dec on arXiv's recent listing. Snapshot: 2026-12-14 03:14:34 UTC.
- **Candidate evidence:** `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-14.signals.json`, used as the primary candidate and ranking source. It reports 205 arXiv listings and `pool_size: 205` but contains 150 candidate objects; the live math recent page displays 481 entries under Fri, 11 Dec. Those totals do not reconcile, so this report is candidate-pool based and not a comprehensive archive ranking. All seven selected abstract pages were checked directly on arXiv; the HTML full text and introductions/main-results statements were also checked for the first three.
- **Inference:** arXiv publishes no official trending chart. The signal-file weights are HF upvotes 3, HN points 1.5, HN comments 1, citations 2, influential citations 1, code stars 0.5, and cross-lists 0.25. For every paper selected here, only cross-listing contributed positively (scores 0.75 for 3 cross-lists, or 0.50 for 2); HF/HN attention was not recorded. Scores tied on cross-listing were ordered using the specificity and mathematical breadth of the abstract's result, then recency. They are signal-file scores, not readership counts.
- **Sources and availability:** arXiv recent listing at https://arxiv.org/list/math/recent; individual canonical abstract pages linked above; HTML full text for 2612.17568, 2612.17868, and 2612.18328. Hugging Face and Hacker News collectors completed but recorded no candidate attention. Semantic Scholar citation and influential-citation data were unavailable in the signals snapshot; no citation totals are used. No independent seminar/expert-discussion signal was used.
