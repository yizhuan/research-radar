# arXiv Mathematics — 21 December 2026 announcement batch (11 papers)

A mathematically varied batch: exact structural results and threshold theorems sit alongside sharp stochastic/optimization rates. In brief: groupoids and words, then extremal combinatorics, and finally heavy-tail models. This is an inferred selection, not an official arXiv trending chart; the ordering rests on weak cross-listing signals, with no recorded external-attention or citation counts for this fresh batch.

## Top papers (ranked)

### 1. [The First Homology Groupoid](https://arxiv.org/abs/2612.30537v1)
- **Abstract:** The paper constructs a homology groupoid whose isotropy recovers first homology, relates it to the abelianized fundamental groupoid, and classifies additive functions on it.
- **Authors:** Nikita Nikolaev
- **arXiv:** `2612.30537v1` (published 2026-12-18 11:23:13 UTC; categories: `math.AT` (primary), `math.CV`, `math.DG`, `math.GT`)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists; the abstract states links to algebraic topology, Lie groupoids, and complex analytic/Stein geometry. No external-attention component contributed to the score.
- **Claimed result:** The author constructs the groupoid and proves that, on a connected manifold, every differentiable additive function on it is integration of a unique closed one-form (arXiv abstract).
- **Assumptions and setting:** Path-connected spaces for the abelianization statement; locally path-connected Hausdorff spaces for the covering-topology criterion; differentiable manifolds in smooth, real-analytic, or holomorphic categories for the Lie-groupoid results.
- **Caveat:** The covering-topology result has the stated local path-connectivity and Hausdorff hypotheses; the abstract does not give a classification for arbitrary topological spaces.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Geometry & topology; Algebra & number theory

### 2. [Disproof of Fibonacci-Regularity of the Prefix Palindromic Length of the Fibonacci Word](https://arxiv.org/abs/2612.29775)
- **Abstract:** The authors disprove Fibonacci-regularity of the Fibonacci word's prefix-palindromic-length sequence and prove associated structural bounds on palindromic factorizations.
- **Authors:** Georgii Khaziev, Timur Kuptsov
- **arXiv:** `2612.29775v1` (published 2026-12-17 23:28:30 UTC; categories: `cs.DM` (primary), `cs.FL`, `math.CO`, `math.LO`)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists; the abstract reports proofs of conjectures by Frid, Laborde, and Peltomäki and a non-regularity result. No external-attention component contributed to the score.
- **Claimed result:** The authors prove that the prefix palindromic length is not Fibonacci-regular and its first difference is not Fibonacci-automatic; for sums of K Fibonacci numbers with distinct odd indices, they obtain exact length 2K under the stated gap condition (arXiv abstract).
- **Assumptions and setting:** The Fibonacci word; the exact 2K factorization result requires the least index and successive gaps to be at least 128K.
- **Caveat:** The explicit factorization formula covers a restricted family of Fibonacci-number sums; it is not a general formula for every prefix.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Logic & foundations

### 3. [When Shared Inputs Prevent Heavy Tails from Slowing Model Selection: A Minimax Separation](https://arxiv.org/abs/2612.30107)
- **Abstract:** The paper compares Expected-Shortfall model selection using shared versus independent evaluation inputs and proves matching minimax rates under heavy-tail moment assumptions.
- **Authors:** Tenghan Zhong
- **arXiv:** `2612.30107v1` (published 2026-12-18 06:02:24 UTC; categories: `stat.ML` (primary), `cs.LG`, `math.ST`, `q-fin.RM`)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists; the arXiv page also states acceptance at ICLR 2027. The external-attention score components were zero.
- **Claimed result:** For K candidates and a reference, the author establishes expected simple-regret rates of √(log K/n) with synchronized inputs and (log K/n)^γ(p,r) with independent inputs, where γ(p,r)<1/2 under the abstract's moment conditions (arXiv abstract).
- **Assumptions and setting:** Expected Shortfall at a fixed upper-tail fraction; reference loss has bounded p-th moment for 1<p<2, and paired candidate-reference differences have uniformly bounded L^r norms for 2≤r≤∞.
- **Caveat:** The minimax separation is proved over the specified fixed-moment class; its practical examples do not establish that synchronization helps every model-selection objective or dataset.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Probability & statistics; Machine learning theory

### 4. [Trust-Region Interior-Point Stochastic Sequential Quadratic Programming for Expectation Constrained Optimization with Heavy-Tailed Noise](https://arxiv.org/abs/2612.29905)
- **Abstract:** The authors propose a stochastic trust-region/interior-point SQP method for expectation-constrained nonlinear optimization with heavy-tailed sample noise and give convergence guarantees.
- **Authors:** Yuchen Fang, Sen Na, James Demmel, Javad Lavaei
- **arXiv:** `2612.29905v1` (published 2026-12-18 02:30:49 UTC; categories: `math.OC` (primary), `cs.LG`, `math.NA`, `stat.ML`)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists; the abstract combines equality and inequality expectation constraints with finite-moment noise and states both asymptotic and finite-horizon guarantees. No external-attention component contributed to the score.
- **Claimed result:** Under stated standard assumptions, the method has a liminf almost-sure convergence guarantee and an expected-KKT-residual rate of O(T^(-(p-1)/(4p))) for parameter choices independent of p, or O(T^(-(p-1)/(6p-4))) when choices may use p (arXiv abstract).
- **Assumptions and setting:** Noisy stochastic access to objective, constraints, and derivatives; bounded p-th moments for p in (1,2]; polynomial schedules and other standard algorithmic assumptions.
- **Caveat:** The rates depend on the specified schedules and moment assumptions; the reported numerical tests cover only a subset of CUTEst problems.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Optimization & control; Numerical analysis & computation; Machine learning theory

### 5. [Inverse Scattering Method Solves the Problem of Full Statistics of Local Time in the Symmetric Simple Exclusion Process](https://arxiv.org/abs/2612.30150)
- **Abstract:** The authors derive the long-time large-deviation function, and hence full local-time statistics, for one-dimensional symmetric simple exclusion from an equilibrium initial state using inverse scattering.
- **Authors:** Baruch Meerson, Naftali R. Smith
- **arXiv:** `2612.30150v1` (published 2026-12-18 06:40:50 UTC; categories: `cond-mat.stat-mech` (primary), `math-ph`, `math.PR`, `nlin.SI`)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists, including `math.PR`; the abstract claims an exact long-time large-deviation function. No external-attention component contributed to the score.
- **Claimed result:** The authors use inverse scattering to obtain the exact long-time large-deviation function and show a scaling relation reduces the required information to the final-time density at the observation point (arXiv abstract).
- **Assumptions and setting:** One-dimensional symmetric simple exclusion process, initially in uniform equilibrium; the result concerns long-time local-time statistics.
- **Caveat:** The stated setup is the one-dimensional equilibrium case; the abstract does not claim the same formula for non-equilibrium initial data or other processes.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Probability & statistics; Mathematical physics

### 6. [The homogeneous dual Ramsey theorem via Hales-Jewett with prescribed variable density](https://arxiv.org/abs/2612.30251)
- **Abstract:** The authors prove a homogeneous dual Ramsey theorem for finite colorings of equipartitions, using a prescribed-density Hales-Jewett extension, and formally verify the main results in Lean.
- **Authors:** Jan Hubička, Matěj Konečný, Miodrag Sokić, Stevo Todorčević
- **arXiv:** `2612.30251v1` (published 2026-12-18 07:55:14 UTC; categories: `math.CO` (primary), `cs.DM`, `math.LO`)
- **Evidence for ranking:** Collector score 0.50, entirely from 2 cross-lists; the arXiv abstract reports answers to named questions and a Lean formalization of the main results and proofs.
- **Claimed result:** For positive integers k,m with k dividing m and any finite number of colors, a finite ground set exists so that every coloring of its k-equipartitions has an m-equipartition whose k-coarsenings are monochromatic (arXiv abstract).
- **Assumptions and setting:** Finite equipartitions, k|m, and finitely many colors; the theorem is homogeneous in the stated sense.
- **Caveat:** The abstract gives an existence theorem rather than optimal size bounds; it also shows the ground-set size cannot always be a power of two, even when k and m are powers of two.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Logic & foundations

### 7. [Upper Quantum Turán Numbers](https://arxiv.org/abs/2612.30075)
- **Abstract:** The author determines the maximum dimension of an operator system with no quantum clique, matching Weaver's lower bound throughout the nontrivial range.
- **Authors:** Abdulrahman Sahmoud
- **arXiv:** `2612.30075v1` (published 2026-12-18 05:28:29 UTC; categories: `math.OA` (primary), `math.CO`, `quant-ph`)
- **Evidence for ranking:** Collector score 0.50, entirely from 2 cross-lists; the abstract gives an exact extremal value and describes a semialgebraic/Sard-theorem dimension argument. No external-attention component contributed to the score.
- **Claimed result:** For n≥3 and 1≤k≤n−2, the author proves T↑(n,k)=2(k−1)n−(k−1)^2+3; together with k=n−1 this attains Weaver's lower bound for all 1≤k≤n−1 (arXiv abstract).
- **Assumptions and setting:** Operator systems V⊆M_n(C) with no quantum (k+1)-clique, where a quantum k-clique is defined by a rank-k projection P satisfying PVP=PM_n(C)P.
- **Caveat:** The exact formula is for the stated finite-dimensional operator-system extremal problem; the abstract does not classify all extremizers.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Mathematical physics

### 8. [The Marcus--de Oliveira conjecture for one spectrum on a circle or a line](https://arxiv.org/abs/2612.30246)
- **Abstract:** The author proves the Marcus--de Oliveira conjecture for normal matrices when either summand's spectrum lies on a circle or line, and gives stability and determinant-convexity results.
- **Authors:** Huajun Huang
- **arXiv:** `2612.30246v1` (published 2026-12-18 07:51:34 UTC; categories: `math.SP` (primary), `math.FA`, `math.RA`)
- **Evidence for ranking:** Collector score 0.50, entirely from 2 cross-lists; the abstract states a conjecture resolution under a precise spectral hypothesis and a sharp exponent 1/2 stability bound for generic data.
- **Claimed result:** For normal matrices of arbitrary order, the conjecture holds when one summand's spectrum lies on a circle or line, without restricting the other spectrum; for generic data, near-extremal bases are within a bound with exponent 1/2, optimal in general (arXiv abstract).
- **Assumptions and setting:** Normal matrix summands; the conjecture result requires the spectrum of either summand to lie on a circle or a line. The stability claim is for generic spectral data.
- **Caveat:** The conjecture is not claimed for arbitrary spectra of both summands; the geometric spectral condition is essential to the stated result.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Analysis & PDE; Algebra & number theory

### 9. [Exact Tiling Probabilities for Arbitrary Cardinalities](https://arxiv.org/abs/2612.30438)
- **Abstract:** For each fixed cardinality m≥2, the authors give a finite rational formula for the limiting probability that a uniformly sampled m-subset of a long integer interval tiles the integers by translation.
- **Authors:** Xianyang Xu, Wenchuan Hu, Chao Wang, Erxiao Wang, Fuhai Zhu
- **arXiv:** `2612.30438v1` (published 2026-12-18 10:10:08 UTC; categories: `math.CO` (primary), `math.NT`, `math.PR`)
- **Evidence for ranking:** Collector score 0.50, entirely from 2 cross-lists; the abstract combines an explicit counting polynomial with number-theoretic tiling conditions and a limiting distribution result for m≥5.
- **Claimed result:** The authors provide a finite formula for the rational limiting tiling probability for every fixed m≥2 and identify a nondegenerate limiting distribution for the second-order error when m≥5 (arXiv abstract).
- **Assumptions and setting:** Uniform m-element subsets of increasingly long integer intervals; the counting argument uses Coven--Meyerowitz conditions and the necessity of (T2).
- **Caveat:** The identification with all integer tiles uses the necessity of (T2) established in recent preprints, so the argument depends on that external result.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Algebra & number theory; Probability & statistics

### 10. [The strong Cercignani inequality for the Boltzmann equation with and without exponential moments](https://arxiv.org/abs/2612.30248)
- **Abstract:** For homogeneous Boltzmann equations with power-law product kernels, the authors establish a sharp criterion for the strong Cercignani inequality, with a modified threshold under exponential-moment bounds.
- **Authors:** Qihang Wang, Zhiyi Li
- **arXiv:** `2612.30248v1` (published 2026-12-18 07:52:13 UTC; categories: `math.AP` (primary), `math-ph`)
- **Evidence for ranking:** Collector score 0.25, entirely from 1 cross-list; the abstract gives an if-and-only-if exponent criterion and supplies a Lean 4 formalization link in the arXiv comment.
- **Claimed result:** At fixed mass, momentum, and energy with only an upper entropy bound, the strong inequality holds exactly when γ+ν≥2; with the stated exponential moment, the criterion becomes γ+ν+(1−ν/2)η≥2 (arXiv abstract).
- **Assumptions and setting:** Homogeneous equation in dimension d≥2; product kernels with γ>−d, 0≤ν<2, finite strictly positive second angular moment, and the normalization/moment hypotheses stated in the abstract.
- **Caveat:** The criterion is established for the specified product-kernel class and moment conditions; it is not asserted for all collision kernels.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Analysis & PDE; Mathematical physics

### 11. [Topological Tverberg theorems with tolerance](https://arxiv.org/abs/2612.30206)
- **Abstract:** The authors bound the number of simplex vertices needed to guarantee an r-fold common intersection that remains after deletion of any t vertices, for continuous maps into R^d.
- **Authors:** Minki Kim, Aleksey Lopez, Jaehyeon Seo, Pablo Soberón
- **arXiv:** `2612.30206v1` (published 2026-12-18 07:23:46 UTC; categories: `math.CO` (primary), `math.AT`)
- **Evidence for ranking:** Collector score 0.25, entirely from 1 cross-list; the abstract gives both a prime-power upper bound and fixed-(r,d) asymptotics, plus colorful versions.
- **Claimed result:** For small t and prime-power r, N≤(t+1)(r−1)(d+1)+1; for fixed r,d as t→∞, N=rt+Θ_{r,d}(t^(1/2−1/(2d))) (arXiv abstract).
- **Assumptions and setting:** Integers r≥2, d≥1, t≥0; every continuous map from the stated simplex to R^d; the two bounds apply in the respective prime-power/small-t and fixed-(r,d) regimes.
- **Caveat:** These are upper bounds/asymptotics in the stated regimes, not an exact value of the minimum N for every r,d,t.
- **Announcement type:** new submission, 2026-12-21 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Geometry & topology

## Trending Research Themes

- **Exact structure, thresholds, and conjecture tests:** The Fibonacci-word paper (2) disproves regularity conjectures and gives a restricted exact factorization law; the operator-system paper (7) closes an extremal dimension bound; the matrix paper (8) proves a named conjecture under a spectral condition; and the Boltzmann paper (10) gives an if-and-only-if parameter threshold. These are separate techniques, not evidence of a single shared method.
- **Combinatorics meets logic and topology:** The dual Ramsey theorem (6) combines finite coloring, Hales--Jewett structure, and Lean verification; Tverberg with tolerance (11) studies robust common intersections; and exact tiling probabilities (9) connect subset counting, arithmetic conditions, and probability. The mathematical objects differ, but each turns a qualitative structure into a finite or asymptotic statement.
- **Heavy tails and paired information:** Model selection (3) quantifies how common evaluation inputs improve minimax rates under heavy tails; stochastic constrained optimization (4) gives rates under finite-moment noise. These are separate statistical/optimization settings, not evidence of a broad field-wide shift.
- **Groupoid geometry as a cross-field construction:** The first homology groupoid (1) links fundamental-groupoid abelianization and first homology to Lie-groupoid and complex-analytic settings; it is a distinct bridge in this batch rather than a recurring method across multiple papers.

## Open Problems and Research Directions

- **Author-stated scope/gap:** The tiling formulas (9) use the necessity of Coven--Meyerowitz (T2) from recent preprints. A useful follow-up is to make the dependency explicit theorem-by-theorem or establish the needed implication within the same framework.
- **Author-stated hypothesis boundary:** The Marcus--de Oliveira result (8) assumes one spectrum is contained in a circle or line. A natural extension to test is whether intermediate geometric constraints on both spectra yield weaker inequalities or stability estimates; this is a proposed direction, not a result claimed by the paper.
- **Author-stated regime boundary:** The Tverberg bounds (11) distinguish small t with prime-power r from fixed r,d and large t. Closing the gap between these regimes, especially for non-prime-power r, is a concrete follow-up suggested by the theorem's stated scope.
- **Author-stated dependence on tails:** The model-selection separation (3) assumes 1<p<2 and paired differences with bounded L^r norms, while the optimization method (4) assumes bounded p-th moments. Testing whether weaker tail controls preserve comparable rates would connect the two results, but is a proposed synthesis.
- **Author-stated structural threshold:** The Fibonacci-word exact factorization statement (2) requires gaps at least 128K. Determine whether this sufficient gap can be reduced, or characterize the transition when the gaps fall below it; the abstract does not claim optimality of 128K.
- **Scope extension:** The local-time result (5) is for equilibrium one-dimensional SSEP. Deriving analogous formulas for non-equilibrium initial states or related integrable particle systems would test the limits of its scaling reduction; this is a proposed direction, not an author-stated conjecture.

## Takeaway

The batch is strongest in exact structural statements: a new groupoid framework, a combinatorial non-regularity proof, sharp finite-moment rates, and several parameter-conditional conjecture or threshold results. The order should be read as a weak cross-listing-based shortlist, not as a reliable measure of mathematical readership or community consensus.

## Method and sources

- Window: daily announcement batch covering 2026-12-17 19:00:00 UTC through 2026-12-18 19:00:00 UTC; announced 2026-12-21 01:00:00 UTC. This is the latest batch announced on the report date, not a prior batch.
- Snapshot: collector generated the supplied signals file at 2026-12-21 03:15:04 UTC.
- Scope: arXiv Mathematics archive (`math.*`) candidate pool, with neighboring categories included only where cross-listed in math; 238 candidates in the supplied signal file. All 11 selected abstract pages were checked directly on arXiv, including the versioned page for `2612.30537v1`. The three downloaded PDFs were not text-extractable with the available local tools, so claims are from the verified abstracts and no proof has been assessed.
- Inference: the supplied candidate scores and components were primary. The selected scores were 0.75 (3 cross-lists), 0.50 (2), or 0.25 (1); cross-listing was the only populated score component. `with_attention` was 0 for the whole pool. Thus ordering within tied scores uses concrete stated results and corroborating paper metadata, not measured popularity. A zero score elsewhere is not evidence of unimportance.
- Sources: supplied collector file `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-21.signals.json`; primary arXiv abstract/version pages linked above. Collector reported arXiv listing 238, Hugging Face 104, Hacker News 31, and arXiv metadata lookup 133 as available. Semantic Scholar was unavailable in the collector run, so citation and influential-citation signals could not be checked. The collector's Hugging Face and Hacker News sources were available but supplied no recorded attention for this candidate pool.
