# Mathematics — arXiv announcement batch 2027-01-01 — 8 notable new submissions

Today's batch spans zero distributions, random hyperbolic surfaces, singularity homology, PDE, and discrete algorithms. Spoken agenda: a conjecture-resolving analysis paper, a striking spectral statistic for high-genus surfaces, and a counterexample that changes the landscape of a knot-homology conjecture. arXiv supplies no official trending chart; this is an inferred ordering, and citation evidence is limited for such a fresh batch.

## Top papers (ranked)

### 1. [Zeros of the Deformed Exponential and Conjectures of Sokal](https://arxiv.org/abs/2612.50806)
- **Abstract:** For the deformed exponential, the authors prove simplicity and modulus separation of its zeros for the stated complex-q range, resolve a question of Eremenko and Ostrovskii, and bound Taylor coefficients of normalized zeros.
- **Authors:** Guiyu Xie, Cheng Zhang
- **arXiv:** `2612.50806v1` (published 2026-12-31T16:20:22Z; categories: `math.CA`, `math-ph`, `math.CO`, `math.NT`, `math.PR`)
- **Evidence for ranking:** Supplied signal score 1.00, entirely from 4 cross-lists (0.25 each), the highest component-based score in this selection. The paper states resolutions of named conjectures/questions and a coefficient estimate; this is a significance-based tie-break, not evidence of readership.
- **Claimed result:** The paper's Theorems 1.1–1.2 claim that for `0<|q|≤1`, `q≠1`, all zeros are simple and the indexed zeros satisfy `|x_k(q)|<|q||x_{k+1}(q)|`; normalized zeros extend holomorphically to `|q|<1`, with two-sided coefficient bounds and square-summable convergence to `1/(ke)` for fixed `k`.
- **Assumptions and setting:** The deformed exponential `F(z,q)`; the zero claims use `0<|q|≤1`, excluding `q=1`. Coefficient estimates concern positive integers `k,n` and the divisor sum `σ₁(n)`.
- **Caveat:** The boundary value `q=1` is excluded from the zero-separation theorem; the report checked the stated theorems but did not independently assess their proofs.
- **Announcement type:** new submission, announcement-batch date 2027-01-01
- **Themes:** Analysis & PDE; Combinatorics & discrete mathematics; Algebra & number theory

### 2. [Ramanujan hyperbolic surfaces of large genus](https://arxiv.org/abs/2612.50608)
- **Abstract:** For a closed hyperbolic surface sampled from Weil–Petersson measure, the authors determine the limiting expected count of positive Laplace eigenvalues at most `1/4` and deduce that more than 83% of sufficiently high-genus surfaces have first positive eigenvalue above `1/4`.
- **Authors:** Yuxin He, Tianyi Sun, Yunhui Wu
- **arXiv:** `2612.50608v1` (published 2026-12-31T14:42:02Z; categories: `math.GT`, `math.DG`, `math.NT`, `math.SP`)
- **Evidence for ranking:** Supplied signal score 0.75 from 3 cross-lists. Its main theorem gives a precise limiting spectral statistic and a consequence for existence in every sufficiently large genus; the result's concrete scope breaks a score tie.
- **Claimed result:** Theorem 1.1 gives `E[N_X(0)] → 5/36+√3/(18π)` as genus `g→∞`; Corollary 1.2 yields `lim inf P(λ₁>1/4) ≥ 31/36−√3/(18π)>0.83048`, hence a Ramanujan surface in each sufficiently large genus.
- **Assumptions and setting:** Closed connected oriented hyperbolic surfaces of curvature `−1`, sampled from Weil–Petersson probability measure on genus-`g` moduli space; eigenvalues are counted with multiplicity.
- **Caveat:** The result is asymptotic and gives a lower bound on the probability, not its exact limit or an explicit construction for a specified genus.
- **Announcement type:** new submission, announcement-batch date 2027-01-01
- **Themes:** Geometry & topology; Analysis & PDE; Algebra & number theory

### 3. [A counterexample to the Oblomkov-Rasmussen-Shende conjecture](https://arxiv.org/abs/2612.49281)
- **Abstract:** For a particular plane branch, the author proves a quantified failure of the predicted relation between Khovanov–Rozansky homology and weight polynomials of nested punctual Hilbert schemes, also refuting a related KhR-vs-Quot conjecture.
- **Authors:** Tao Su
- **arXiv:** `2612.49281v1` (published 2026-12-30T19:52:59Z; categories: `math.AG`, `math-ph`, `math.GT`, `math.RT`)
- **Evidence for ranking:** Supplied signal score 0.75 from 3 cross-lists. The abstract and Theorem 1.2 give an explicit counterexample with a large numerical discrepancy to a named conjecture; this concrete result, rather than popularity data, places it here.
- **Claimed result:** For `x=u^32`, `y=u^56+u^115`, the paper proves the reduced bottom row has at least 29,070 odd classes, forcing a coefficient discrepancy of at least 58,140 for every colength `r≥2118`; it also derives failure of the KhR-vs-Quot conjecture for this branch.
- **Assumptions and setting:** The claim concerns the specified complex plane branch with two Puiseux pairs and the paper's reduced-bottom-row comparison; it is not a statement about every plane-curve singularity.
- **Caveat:** This single branch disproves the universal conjecture but does not classify which other branches satisfy or violate it.
- **Announcement type:** new submission, announcement-batch date 2027-01-01
- **Themes:** Geometry & topology; Algebra & number theory

### 4. [The linear BBM equation on the quarter-plane, revisited: A comprehensive rigorous analytical theory via the unified transform](https://arxiv.org/abs/2612.49325)
- **Abstract:** For fully inhomogeneous initial-boundary-value problems for the linearized Benjamin–Bona–Mahony equation on the quarter-plane, the authors justify unified-transform integral formulas, identify corner compatibility conditions, and prove eventual periodicity in specified boundary cases.
- **Authors:** Jerry L. Bona, Andreas Chatziafratis, Hongqiu Chen, Spyridon Kamvissis
- **arXiv:** `2612.49325v1` (published 2026-12-30T20:31:35Z; categories: `math.AP`, `math-ph`, `math.CV`, `math.DS`)
- **Evidence for ranking:** Supplied signal score 0.75 from 3 cross-lists. The abstract combines rigorous representation formulas, necessary-and-sufficient corner compatibility, and a long-time conclusion, with analysis/PDE cross-listing.
- **Claimed result:** The authors rigorously justify explicit integral representations for admissible Dirichlet, Neumann, and Robin problems, identify necessary and sufficient corner compatibility conditions, and establish eventual periodicity at fixed spatial positions for eventually periodic Dirichlet/Neumann forcing and certain critical Robin cases.
- **Assumptions and setting:** Linearized BBM equation on the spacetime quarter-plane with admissible initial, boundary, and forcing data; the eventual-periodicity result has the narrower boundary conditions stated above.
- **Caveat:** Eventual periodicity is not asserted for every Robin parameter or arbitrary data; validity depends on the paper's admissibility and compatibility conditions.
- **Announcement type:** new submission, announcement-batch date 2027-01-01
- **Themes:** Analysis & PDE; Mathematical physics

### 5. [An Efficient Polynomial-Time Approximation Scheme for Watching Systems on Interval Graphs](https://arxiv.org/abs/2612.50079)
- **Abstract:** The authors give an EPTAS for minimum watching systems on interval graphs and complementary inapproximability results on split and bounded-degree bipartite graphs.
- **Authors:** Gennaro Cordasco, Luisa Gargano, Adele A. Rescigno
- **arXiv:** `2612.50079v1` (published 2026-12-31T08:54:22Z; categories: `cs.DS`, `cs.CC`, `cs.DM`, `math.CO`)
- **Evidence for ranking:** Supplied signal score 0.75 from 3 cross-lists. The paper pairs a near-optimal approximation guarantee with explicit hardness thresholds, giving a checkable algorithmic-combinatorics result.
- **Claimed result:** For an `n`-vertex interval graph and `0<ε≤1`, the authors give a `(1+ε)`-approximation in `2^{O(ε^{-4})} n^3 log(n+1)` time; they also prove stated hardness bounds on split/chordal graphs and APX-completeness on degree-three bipartite graphs.
- **Assumptions and setting:** Watching systems as defined in the paper; the EPTAS is for interval graphs, while the hardness and separate approximation results concern other graph classes.
- **Caveat:** The parameter dependence is exponential in `ε^{-4}` and the EPTAS applies to interval graphs, not arbitrary graphs.
- **Announcement type:** new submission, announcement-batch date 2027-01-01
- **Themes:** Combinatorics & discrete mathematics; Optimization & control

### 6. [The Glauber dynamics mixes rapidly on (Δ+2)-colorings](https://arxiv.org/abs/2612.51126)
- **Abstract:** For every finite simple graph of maximum degree `Δ` and every integer `q≥Δ+2`, the author proves a polynomial upper bound on the relaxation time of single-site heat-bath Glauber dynamics, alongside lower-bound examples.
- **Authors:** Clayton Mizgerd
- **arXiv:** `2612.51126v1` (published 2026-12-31T18:44:08Z; categories: `cs.DS`, `math.CO`, `math.PR`)
- **Evidence for ranking:** Supplied signal score 0.50 from 2 cross-lists. The abstract explicitly resolves Jerrum's conjecture in the stated range and provides matching-in-spirit lower-bound examples; ranking is significance-based, not social momentum.
- **Claimed result:** For all such graphs and `q≥Δ+2`, relaxation time is at most `C n Δ^C` for an absolute constant `C`; conversely, specified bipartite examples have mixing and relaxation times at least `c n q/(q−Δ)`, including `Ω(n^{4/3})` examples at `q=Δ+2` for sufficiently large `n`.
- **Assumptions and setting:** Finite simple graphs on `n` vertices, maximum degree at most `Δ>0`, integer `q≥Δ+2`, and single-site heat-bath dynamics on proper colorings.
- **Caveat:** The upper bound's absolute constants are not specified in the abstract, and the lower bound applies to constructed examples rather than every graph.
- **Announcement type:** new submission, announcement-batch date 2027-01-01
- **Themes:** Combinatorics & discrete mathematics; Probability & statistics

### 7. [Learning Mixtures of Linear Regressions in Polynomial Time](https://arxiv.org/abs/2612.50967)
- **Abstract:** With standard Gaussian covariates and an unknown common Gaussian noise level, the authors give a polynomial-time, polynomial-sample algorithm to learn a mixture of `k` linear regressions in total variation distance.
- **Authors:** Yang Cao, Haoran Qi, Hanzhi Wang
- **arXiv:** `2612.50967v1` (published 2026-12-31T17:33:28Z; categories: `cs.LG`, `cs.DS`, `math.ST`)
- **Evidence for ranking:** Supplied signal score 0.50 from 2 cross-lists. The authors state that the bound resolves an explicitly cited open question, with the mathematical-statistics cross-list documenting its archive relevance.
- **Claimed result:** The authors give an algorithm using `(dk/ε)^{O(1)}` samples and real-arithmetic operations, succeeding with probability at least `9/10` and outputting a sampler within `ε` total variation; in the noiseless case they exactly recover distinct slopes under a lower bound `α` on mixing weights.
- **Assumptions and setting:** Covariates are standard Gaussian in `R^d`; all components share an unknown Gaussian noise standard deviation `σ≥0`. Exact noiseless recovery assumes every mixing weight is at least a specified `α>0`.
- **Caveat:** The polynomial guarantee is for this Gaussian-covariate/common-noise model; it does not establish the same rate for arbitrary covariate or noise distributions.
- **Announcement type:** new submission, announcement-batch date 2027-01-01
- **Themes:** Machine learning theory; Probability & statistics

### 8. [A proof of the Gaitsgory--Raskin characteristic cycle identity in geometric Langlands for central quotients of SL_n](https://arxiv.org/abs/2612.51055)
- **Abstract:** For smooth complex projective curves of genus at least two, the author claims the Gaitsgory–Raskin characteristic-cycle identity for every central quotient of `SL_n`, with further computations for `GL_n`.
- **Authors:** Steven Rayan
- **arXiv:** `2612.51055v1` (published 2026-12-31T18:15:46Z; categories: `math.AG`, `math.NT`, `math.RT`)
- **Evidence for ranking:** Supplied signal score 0.50 from 2 cross-lists. The abstract states a resolution of a named identity across geometric Langlands, arithmetic, and representation theory; an ancillary Lean 4 package is available, but the geometric core is not fully formalized.
- **Claimed result:** For each irreducible parameter, the paper claims equality of the canonical Hecke eigensheaf's characteristic cycle and the Hitchin zero-fibre scheme cycle in every degree for every central quotient of `SL_n`; it also reports specified `GL_n` multiplicity computations.
- **Assumptions and setting:** Smooth complex projective curve of genus at least two; central quotients of `SL_n` and irreducible parameters. The additional `GL_n` claims have their own rank and label restrictions.
- **Caveat:** The arXiv abstract explicitly says the geometric identification of lengths and comparison of characteristic cycles lie outside the Lean formalization; the formalized arithmetic checks do not by themselves verify those geometric steps.
- **Announcement type:** new submission, announcement-batch date 2027-01-01
- **Themes:** Geometry & topology; Algebra & number theory

## Trending Research Themes

- **Explicit extremal or threshold statements recur across subfields:** the Sokal-zero separation and coefficient bounds (2612.50806), the high-genus spectral count (2612.50608), the watching-system approximation/hardness boundary (2612.50079), and the Glauber mixing bounds (2612.51126) all sharpen a boundary or threshold. These are distinct techniques, not evidence of one shared method.
- **Conjectures tested by decisive examples or theorem-strengthening:** the plane-branch counterexample (2612.49281) directly refutes a universal prediction, while the deformed-exponential paper (2612.50806) proves conjectures and answers a prior question. These are isolated but notable conjecture-level contributions.
- **Mathematical structures meet applications or neighboring fields:** spectral geometry and probability meet in the Weil–Petersson surface result (2612.50608); combinatorics and algorithms meet in coloring dynamics and watching systems (2612.51126, 2612.50079); geometric Langlands links algebraic geometry, number theory, and representation theory (2612.51055). These are cross-field bridges, not evidence of an archive-wide shift.
- **Rigorous analysis of dynamics and boundary behavior:** the quarter-plane BBM study (2612.49325) and the Glauber result (2612.51126) both analyze evolution, but the former is a PDE initial-boundary problem and the latter a finite-state Markov chain; no common technique is claimed.

## Open Problems and Research Directions

- **Author-reported comparison/prediction:** He, Sun, and Wu discuss a Tracy–Widom edge-law prediction for the Weil–Petersson model; their theorem gives a lower bound above 0.83048 for the probability of `λ₁>1/4`, while the predicted value discussed in the introduction is about 0.8319. A follow-up could seek convergence of the edge statistic or tighter control of multiple eigenvalues below `1/4` to test that prediction (2612.50608).
- **Proposed extension:** The counterexample is one plane branch with two Puiseux pairs. Testing nearby branches and identifying which geometric features force odd classes would help map the scope of the ORS and KhR-vs-Quot failures; this is a proposed program, not a claim of novelty or tractability (2612.49281).
- **Proposed sharpening:** The Glauber upper bound is polynomial for all `q≥Δ+2`, while the paper supplies lower bounds for constructed bipartite graphs. Finding graph families or parameter ranges that close the gap between these estimates would refine the mixing-time picture (2612.51126).
- **Author-stated scope gap:** The BBM paper establishes eventual periodicity only for Dirichlet/Neumann forcing and certain critical Robin cases. Extending the analysis to remaining Robin parameters, or determining which compatibility conditions are necessary there, is a concrete follow-up direction (2612.49325).

## Takeaway

The most substantial mathematical claims in this batch are the deformed-exponential zero theorems, the high-genus Weil–Petersson spectral statistic, and the plane-branch counterexample, alongside crisp algorithmic bounds in graph theory. Signals support only a cautious notable-paper ordering; they do not establish popularity or independent validation.

## Method and sources

- **Window:** 2026-12-30 19:00:00 UTC through 2026-12-31 19:00:00 UTC. The arXiv batch was announced 2027-01-01 at 01:00:00 UTC; this is the latest batch and not a fallback to an earlier announcement.
- **Snapshot:** supplied signal file generated 2027-01-02T03:10:58Z. Scope is the Mathematics archive (`math.*`), with neighboring categories retained only when cross-listed in math and centrally mathematical. The signal file reports 678 math-archive listings and 150 candidates in its scored pool; 8 selected abstract pages were verified.
- **Inference:** arXiv has no official trending chart. The pool had 0 candidates with external attention. Selected scores were solely cross-list components: 4 cross-lists = 1.00, 3 = 0.75, and 2 = 0.50 at weight 0.25 each. Ties were broken by the concreteness and mathematical scope of claimed results. Accordingly this is a notable-recent-papers ranking, not a measured popularity ranking. All selected papers are new submissions.
- **Sources:** Primary arXiv abstract pages linked per paper; HTML full text was inspected for the three highest-ranked papers. Signal file: `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2027-01-01.signals.json`. Hugging Face and Hacker News collectors were available but reported no attention-bearing candidates. Semantic Scholar was unavailable in the signal file (HTTP 429), so citation counts and age-normalized citation momentum could not be used. The configured `web_extract` backend was search-only, so primary-page checks were performed in the live browser.
