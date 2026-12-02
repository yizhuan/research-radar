# Mathematics on arXiv — latest batch, 2 December 2026

The latest Mathematics listing available is labeled Tuesday, 1 December 2026 (announced 2 December); six notable papers stand out for conjecture resolution, sharp regularity, probabilistic thresholds, and new approximation tools. In this short agenda: graph ideals, complex Monge–Ampère regularity, Ewens permutations, higher-order couplings, additive combinatorics, and nonlinear waves. This is an inferred editorial shortlist, not an arXiv trending chart: the supplied attention-signal file has an empty candidate pool, so paper-level popularity cannot be measured and recent citation evidence is sparse.

## Top papers (ranked)

### 1. [A proof of Minh's conjecture](https://arxiv.org/abs/2611.41902)
- **Abstract:** For every finite simple graph over any field, the ordinary, symbolic, and integrally closed powers of its edge ideal have equal Castelnuovo–Mumford regularity at every positive exponent.
- **Authors:** Hao Chen, Yulin Hu
- **arXiv:** `2611.41902v1` (published 2026-11-30 18:59:27 UTC; categories: `math.AC`, `math.CO`)
- **Evidence for ranking:** The abstract states an all-graphs, all-exponents resolution of Minh's conjecture and a second equality for integral closures; it is cross-listed between commutative algebra and combinatorics and advertises a Lean 4 formalization. This is mathematical-scope evidence, not a readership measure.
- **Claimed result:** Theorem 1.1 proves equality of the three regularities for every finite simple graph, field, and exponent; the authors reduce the comparison to bounds on quotient modules and short exact sequences.
- **Assumptions and setting:** Edge ideals in a standard graded polynomial ring over an arbitrary field; the graph is finite and simple, and the exponent is any integer at least one.
- **Caveat:** The result is a preprint claim; the advertised Lean formalization and its coverage of the full theorem should be checked independently.
- **Announcement type:** new submission, Tuesday 1 December 2026 listing batch (announced 2 December)
- **Themes:** Algebra & number theory; Combinatorics & discrete mathematics

### 2. [An Optimal Interior C^{2,β} Estimate for the Complex Monge-Ampère Equation](https://arxiv.org/abs/2611.41865)
- **Abstract:** For positive Hölder density and plurisubharmonic C^{1,α} solutions with α>1−2/n, the authors prove an interior C^{2,β} estimate; a distributional lower bound on Δ(f^{1/n}) also yields an interior C^{1,1} estimate.
- **Authors:** Jie Deng, Jingchen Hu, Liding Huang, Jiawei Liu, Li Sheng, Xi Zhang
- **arXiv:** `2611.41865v1` (published 2026-11-30 18:47:03 UTC; categories: `math.AP`, `math.CV`)
- **Evidence for ranking:** The authors say the estimate optimizes earlier interior bounds and resolves a named regularity conjecture for smooth positive density; the paper also treats a weaker-density condition. Its placement reflects the specific theorem claim, not measured attention.
- **Claimed result:** Theorem 1.1 gives interior C^{2,β} regularity, and Theorem 1.2 gives interior C^{1,1} regularity under the stated distributional Laplacian condition; Corollary 1.1 derives smoothness for smooth positive f.
- **Assumptions and setting:** Local complex Monge–Ampère equation in dimension n≥2; u is plurisubharmonic and C^{1,α} with α>1−2/n. For the C^{2,β} conclusion, 0<β<1 and f is positive C^β; the C^{1,1} alternative assumes f^{1/n} has a distributional Euclidean Laplacian lower bound and a positive lower bound.
- **Caveat:** These are interior estimates, and the Hölder theorem requires α strictly above the threshold; it is not a boundary or global regularity result.
- **Announcement type:** new submission, Tuesday 1 December 2026 listing batch (announced 2 December)
- **Themes:** Analysis & PDE

### 3. [Invariant subsets and invariable generation of Ewens random permutations and cyclations](https://arxiv.org/abs/2611.41875)
- **Abstract:** The paper links common subset-sum structure in Ewens cycle profiles to invariant sets and invariable generation, deriving threshold and asymptotic probability results, including at a critical parameter.
- **Authors:** Charles Burnette
- **arXiv:** `2611.41875v1` (published 2026-11-30 18:49:37 UTC; categories: `math.PR`, `math.CO`, `math.GR`)
- **Evidence for ranking:** The results bridge probability, combinatorics, and group theory; the abstract supplies explicit critical thresholds and asymptotic orders and extends conclusions to random cyclations. This is cross-field and theorem-content evidence, not a paper-level attention score.
- **Claimed result:** At θc=1/(2 log 2), the authors claim that two Ewens permutations invariably generate S_n with probability of order (log n)^{-1/2}, while three have a positive limiting probability; they also identify a common-sum threshold for all fixed θ>0 and give uniform estimates for invariant k-sets.
- **Assumptions and setting:** Ewens permutations have fixed parameter θ>0 and degree n tending to infinity; the critical statement uses θc=1/(2 log 2). The invariant-set estimates are uniform for 1≤k≤n/2, with separate regimes below, at, and above θc.
- **Caveat:** At higher integer transition points the authors reduce the exact threshold to whether a Poisson sumset-intersection probability is positive; the preprint does not claim to settle that test in every such case.
- **Announcement type:** new submission, Tuesday 1 December 2026 listing batch (announced 2 December)
- **Themes:** Probability & statistics; Combinatorics & discrete mathematics; Algebra & number theory

### 4. [Higher-order Yurinskii coupling](https://arxiv.org/abs/2611.41795)
- **Abstract:** The authors generalize Yurinskii coupling by approximately matching moments beyond the mean and covariance, allowing non-Gaussian targets and deriving refined coupling bounds with bootstrap applications.
- **Authors:** Matias D. Cattaneo, Ricardo P. Masini, William G. Underwood
- **arXiv:** `2611.41795v1` (published 2026-11-30 18:20:39 UTC; categories: `math.ST`, `math.PR`, `stat.ME`)
- **Evidence for ranking:** The paper combines a general coupling framework with explicit VC-type bootstrap rates and confidence-band applications, and is cross-listed across probability and statistics. Its 120-page scope signals a substantial technical development, not attention.
- **Claimed result:** The authors present higher-order moment-matching couplings, sharper ℓp error bounds, empirical-process strong approximations, and bootstrap confidence bands for local polynomial estimators under weaker bandwidth conditions than cited second-order results.
- **Assumptions and setting:** Sums of independent random vectors and empirical processes in VC-type classes; the bootstrap application concerns local polynomial estimators under the paper's stated bandwidth and regularity conditions.
- **Caveat:** The abstract's best-available-bound comparisons are setting-dependent; the manuscript's detailed assumptions and comparisons need expert review before treating them as universally sharper.
- **Announcement type:** new submission, Tuesday 1 December 2026 listing batch (announced 2 December)
- **Themes:** Probability & statistics; Machine learning theory

### 5. [Bounds for Sidon-Ramsey and van der Waerden numbers](https://arxiv.org/abs/2611.41715)
- **Abstract:** The authors improve bounds on Sidon-Ramsey numbers for 8–20 colors and on van der Waerden numbers W(r,3) for 13≤r≤17, using constructions and certified searches.
- **Authors:** Edgardo Roldán-Pensado, Miguel Raggi, Tania Garibay
- **arXiv:** `2611.41715v1` (published 2026-11-30 17:41:36 UTC; categories: `math.CO`)
- **Evidence for ranking:** The paper reports explicit numerical improvements in two classical extremal problems and says each result comes with a certificate checkable by a short program. The placement is based on concrete bounds and verifiability, not external attention.
- **Claimed result:** For example, it raises the lower bound SR(8) to 82 and gives 103≤SR(9)≤109; it also improves lower bounds for W(r,3) over 13≤r≤17.
- **Assumptions and setting:** SR(k) concerns partitions of {1,…,n} into k Sidon sets; W(r,3) concerns partitions into r sets avoiding 3-term arithmetic progressions. The numerical bounds apply only to the stated parameter ranges.
- **Caveat:** The paper improves bounds but does not determine the exact values of these numbers across the reported ranges; computational certificates should be independently checked.
- **Announcement type:** new submission, Tuesday 1 December 2026 listing batch (announced 2 December)
- **Themes:** Combinatorics & discrete mathematics

### 6. [Conformal oscillation, a global Kelvin tower, and concentric Type II blow-up for the three-dimensional quintic wave equation](https://arxiv.org/abs/2611.41699)
- **Abstract:** For the three-dimensional focusing energy-critical wave equation, the authors construct nonradial global and finite-time blow-up dynamics with two interacting cores at distinct scales, including a concentric two-bubble Type II blow-up.
- **Authors:** Xuwen Chen, Justin Holmer, Shunlin Shen
- **arXiv:** `2611.41699v1` (published 2026-11-30 17:32:46 UTC; categories: `math.AP`)
- **Evidence for ranking:** The abstract claims several explicit nonradial dynamics that go beyond a one-profile description, including two-core towers and a finite-time two-bubble construction. This is a potentially significant PDE result, not evidence of measured popularity.
- **Claimed result:** The authors construct a bounded global solution that defeats fixed-profile soliton resolution, a pure two-core global tower, and concentric Type II blow-up with core scales asymptotic to a(T−t)^4 and b(T−t)^16.
- **Assumptions and setting:** Three-dimensional focusing, energy-critical quintic wave equation; the constructions are nonradial and concern the specific stationary state and scale regimes described by the authors.
- **Caveat:** These are delicate construction claims in a specialized setting; the abstract does not establish analogous dynamics for other equations, dimensions, or initial-data classes.
- **Announcement type:** new submission, Tuesday 1 December 2026 listing batch (announced 2 December)
- **Themes:** Analysis & PDE; Mathematical physics

## Trending Research Themes

- **Sharp estimates and regularity thresholds:** The complex Monge–Ampère paper improves interior Hölder regularity under an explicit α threshold, while the nonlinear-wave paper constructs dynamics beyond a fixed-profile picture; both analyze sharp behavior at the edge of regularity or decomposition assumptions, but by very different methods.
- **Random structures translated into algebraic thresholds:** The Ewens-permutation paper converts cycle-length sumsets into generation and invariant-set probabilities. Its cross-listing in probability, combinatorics, and group theory marks a specific bridge, not evidence of a wider field shift.
- **Certified discrete bounds and formal checking:** The Sidon-Ramsey paper provides program-checkable certificates, while the edge-ideal paper advertises Lean formalization. These are isolated verification signals in different areas, not a shared method across the six papers.
- **Higher-order approximation:** The Yurinskii paper extends moment matching to improve distributional approximations and bootstrap bounds; its link to the Ewens paper is probabilistic in subject matter, not a common technique.

## Open Problems and Research Directions

- **Author-identified threshold question:** For higher integer values xθ=m≥3, the Ewens paper says deciding between m and m+1 samples reduces to determining whether p₀,ₘ(θ)>0. One follow-up is to characterize this positivity at those boundary parameters and compare the Poisson model with finite-degree behavior. [2611.41875]
- **Remaining extremal values:** The Sidon-Ramsey bounds improve known intervals without closing them; exact SR(k) values for the reported k=8–20 range remain unresolved by these results. A concrete next step is to test whether the certificate/search constructions can close individual intervals. [2611.41715]
- **Beyond interior regularity:** The Monge–Ampère result is local. Extending the estimates to boundary or global settings, or weakening the density hypotheses while preserving the α>1−2/n threshold, would test how essential the current assumptions are. This is a proposed direction, not a claim of novelty. [2611.41865]
- **Broader coupling regimes:** The Yurinskii framework's performance for other empirical-process classes and bootstrap procedures is a natural test of how far its higher-order moment matching improves rates beyond the stated VC-type applications. [2611.41795]

## Takeaway

The strongest mathematical claims in this batch are concrete: a conjecture resolved for all graph edge ideals, a regularity conjecture for complex Monge–Ampère solutions, and precise critical thresholds for random permutations. The shortlist is about mathematical substance because available signals do not support a defensible popularity ranking; the preprints' claims and any formal or computational certificates still warrant independent scrutiny.

## Method and sources

- **Window:** daily; collector window 2026-11-30 19:00:00 UTC to 2026-12-01 19:00:00 UTC. The latest arXiv Mathematics page available at snapshot time was labeled Tuesday, 1 December 2026; the supplied signal file records announcement time 2026-12-02 01:00:00 UTC and announcement date 2026-12-02. The selected arXiv pages show first submissions on 30 November, immediately before the collector's listed 19:00 UTC start; inclusion follows the latest announcement-listing batch. This cutoff-boundary discrepancy is disclosed rather than silently treating the timestamp window as exact.
- **Snapshot:** 2026-12-02 03:18 UTC.
- **Coverage:** arXiv Mathematics archive, all `math.*` categories; selected pages retain primary and cross-list categories. Six papers were checked against their arXiv abstract pages; introductions/main results were additionally inspected for the first three.
- **Inference:** arXiv supplies no official trending chart. The supplied signals JSON has `pool_size: 0` and `with_attention: 0`; its arXiv listing and arXiv lookup sources were reported as errors, while Semantic Scholar returned zero records. Hugging Face and Hacker News collection summaries reported 176 and 24 records, respectively, but the empty candidate pool provides no paper-level mapping or score for the selected entries. Search checks surfaced arXiv records, not independent expert discussion. Consequently, this is labeled a notable-paper shortlist and ordered by explicit claimed results, cross-field scope, and verifiability—not by popularity. Zero or missing attention data is not evidence of unimportance.
- **Sources:** [arXiv Mathematics recent listing](https://arxiv.org/list/math/recent); supplied signals file `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-02.signals.json`; each paper's linked arXiv abstract page; HTML full text for 2611.41902, 2611.41865, and 2611.41875; web searches on the first four titles. 