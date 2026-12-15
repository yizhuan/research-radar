# arXiv Mathematics — daily announcement, 2026-12-15

Eight notable recent mathematics papers from the 15 December announcement batch, spanning cohomology and quantum complexity, Gibbs measures, algebraic Lefschetz theory, probability, statistics, functional analysis, and coding. The strongest shared pattern is the extension of structural mathematics into adjacent fields, alongside sharper quantitative bounds and counterexamples. The supplied signals found no external-attention hits, and Semantic Scholar data was unavailable, so this is an inferred notable-paper ordering—not an official arXiv trend chart or a popularity ranking; very recent papers have limited citation evidence.

## Top papers (ranked)

### 1. [Lie Algebra Cohomology and the Quantum Satisfiability Problem](https://arxiv.org/abs/2612.20269)
- **Abstract:** The authors construct a gadget-free correspondence between strictly 2-local quantum satisfiability instances and basic cohomology of 2-step nilpotent Lie algebras, deriving complexity classifications and an extension to arbitrary locality via higher brackets.
- **Authors:** Marco Aldi, Sevag Gharibian, Dorian Rudolph
- **arXiv:** `2612.20269v1` (published 2026-12-12 21:57:25 UTC; categories: `quant-ph` (primary), `math-ph`, `math.QA`, `math.RA`)
- **Evidence for ranking:** Supplied signals: score 0.75, entirely from 3 cross-lists (0.25 each); no Hugging Face or Hacker News attention was detected for the candidate pool. Semantic Scholar citation evidence was unavailable. The mathematical-complexity/cohomology connection and breadth across three mathematical cross-lists support its placement among notable results, not a popularity claim.
- **Claimed result:** The authors prove that non-vanishing of basic cohomology is PSPACE-complete, and QMA-complete under an inverse-polynomial spectral-gap promise; for graphs the corresponding problem is Independent Set and NP-complete. They also prove PSPACE-completeness for non-vanishing basic cohomology of compact 2-step nilmanifolds in a given degree. The introduction and main-result statements were checked in the arXiv HTML.
- **Assumptions and setting:** The core correspondence is for strictly 2-local QSAT on n qudits and 2-step nilpotent Lie algebras; the QMA classification assumes an inverse-polynomial spectral promise. Higher brackets in 2-step nilpotent L-infinity algebras cover arbitrary clause locality.
- **Caveat:** The QMA-completeness statement depends on the spectral promise; the authors note that their hardness framework inherits earlier QMA-hardness constructions for 2-QSAT. These are complexity results about encoded decision problems, not a claim of practical algorithmic efficiency.
- **Announcement type:** new submission, announcement batch 2026-12-15
- **Themes:** Algebra & number theory; Mathematical physics; Geometry & topology

### 2. [Kernel approximation and quantitative stability of Gibbs boundary laws](https://arxiv.org/abs/2612.19858)
- **Abstract:** For Gibbs boundary laws on regular trees, the authors bound how interaction-kernel and fixed-point residual errors propagate to total-variation and conditional-prediction errors, including numerical approximation errors.
- **Authors:** Farrukh Mukhamedov
- **arXiv:** `2612.19858v1` (published 2026-12-12 11:10:11 UTC; categories: `math.PR` (primary), `math-ph`, `math.FA`, `math.NA`)
- **Evidence for ranking:** Supplied signals: score 0.75, entirely from 3 cross-lists; no Hugging Face or Hacker News attention was detected for the candidate pool. Semantic Scholar citation evidence was unavailable. The paper links probability, analysis, mathematical physics, and numerical analysis; its score is cross-list evidence, not readership.
- **Claimed result:** The authors derive a single error estimate in the Birkhoff-contraction regime controlling kernel approximation and recursion residuals, then convert it into total-variation and conditional-prediction bounds. The introduction and quantitative main-result statements were checked in the arXiv HTML.
- **Assumptions and setting:** The framework uses a compact metric spin space, a full-support Borel probability measure, a strictly positive continuous interaction kernel, and homogeneous boundary laws on regular trees. The basic stability bound assumes a projective contraction gap.
- **Caveat:** Outside the contraction regime, the paper requires branch-specific approximation or validation of the full solution set; its coexistence analysis treats homogeneous positive boundary laws and their splitting Gibbs measures, not all Gibbs states. The authors explicitly caution that a small interaction representation error alone does not control predictions.
- **Announcement type:** new submission, announcement batch 2026-12-15
- **Themes:** Probability & statistics; Analysis & PDE; Numerical analysis & computation

### 3. [Lefschetz modules over noncommutative algebras](https://arxiv.org/abs/2612.19484)
- **Abstract:** The authors extend a decomposition theorem for Lefschetz modules to specified noncommutative algebra actions, including finite symmetries and Zhang twists, and apply the framework to quantum affine spaces and Coxeter-group coinvariants.
- **Authors:** Yassine Ait Mohamed, Asmae El-Baz
- **arXiv:** `2612.19484v1` (published 2026-12-11 23:33:47 UTC; categories: `math.RA` (primary), `math.AG`, `math.CO`, `math.RT`)
- **Evidence for ranking:** Supplied signals: score 0.75, entirely from 3 cross-lists; no Hugging Face or Hacker News attention was detected for the candidate pool. Semantic Scholar citation evidence was unavailable. Four mathematical categories and a generalization connecting representation theory, algebra, and geometry contribute to its notable-paper placement.
- **Claimed result:** Under stated anti-involution and filtration conditions, the authors prove an equivariant decomposition package for Lefschetz modules, with unique invariant forms and endomorphism algebras R, C, or H; they also give a Clifford-theoretic obstruction to extending summands and establish twisted packages in examples. The introduction and Theorems A and B were checked in the arXiv HTML.
- **Assumptions and setting:** The main theorem assumes a graded algebra action with an anti-involution, preservation of the perverse filtration, and commutation with a relative Lefschetz element, in addition to the paper's Lefschetz-module hypotheses.
- **Caveat:** The decomposition depends on these structural hypotheses. The authors state that the commutation condition is not necessary in every case but show that conclusions can fail when it is dropped without replacement.
- **Announcement type:** new submission, announcement batch 2026-12-15
- **Themes:** Algebra & number theory; Geometry & topology; Combinatorics & discrete mathematics

### 4. [Exponentially Sharp Mixing Bounds for Non-Convex Projected Langevin Monte Carlo](https://arxiv.org/abs/2612.19641)
- **Abstract:** For projected Langevin Monte Carlo with smooth non-convex potentials on compact convex domains, the authors obtain an exponential mixing-time upper bound and a one-dimensional example showing it is sharp up to a logarithmic factor.
- **Authors:** Alireza Daeijavad, Shahab Asoodeh
- **arXiv:** `2612.19641v1` (published 2026-12-12 04:46:29 UTC; categories: `stat.ML` (primary), `cs.IT`, `cs.LG`, `math.ST`)
- **Evidence for ranking:** Supplied signals: score 0.75, entirely from 3 cross-lists; no Hugging Face or Hacker News attention was detected for the candidate pool. Semantic Scholar citation evidence was unavailable. Its cross-listing across statistics theory, information theory, and machine learning, together with an explicit matching lower-bound construction, supports inclusion.
- **Claimed result:** The authors prove a total-variation mixing bound with exponential dependence e^(Lambda/8), and construct a one-dimensional concave quadratic example giving a matching lower bound up to a logarithmic factor. They also extend the analysis to certain f-divergences.
- **Assumptions and setting:** The potential is smooth and non-convex on a compact convex domain; the statement fixes c = 1 + eta M > 1, with M the gradient-Lipschitz constant and eta the step size. The non-convex analysis permits nonempty i.i.d. batches independent of Gaussian noise.
- **Caveat:** The upper and lower bounds still differ by a logarithmic factor; the claimed rates apply under the paper's smoothness, domain, and parameter conditions.
- **Announcement type:** new submission, announcement batch 2026-12-15
- **Themes:** Probability & statistics; Machine learning theory; Optimization & control

### 5. [Sharp minimax rates for estimating Gaussian mixture scores under tail constraints](https://arxiv.org/abs/2612.20249)
- **Abstract:** For Gaussian location mixtures with specified tail-moment constraints, the author derives minimax integrated squared-error rates for score estimation and gives an estimator attaining those rates.
- **Authors:** Jingbo Liu
- **arXiv:** `2612.20249v1` (published 2026-12-12 21:20:24 UTC; categories: `math.ST` (primary), `cs.IT`, `stat.ML`)
- **Evidence for ranking:** Supplied signals: score 0.50, entirely from 2 cross-lists; no Hugging Face or Hacker News attention was detected for the candidate pool. Semantic Scholar citation evidence was unavailable. Its results bridge statistical theory, information theory, and machine learning, with the paper stating that it answers a question of Polyanskiy and Wu.
- **Claimed result:** The author gives matching minimax rates under general admissible tail functions and explicit special-case rates for polynomial and exponential moments; an estimator based on clipped logarithmic gradients of weighted polynomial fits attains the stated rate.
- **Assumptions and setting:** The observations are n independent samples from a d-dimensional Gaussian location mixture with standard Gaussian noise; the mixing variable obeys the paper's specified univariate or directional tail-moment constraint, with the stated shape/growth conditions on Phi.
- **Caveat:** The rate depends on the chosen tail constraint and concerns integrated squared score error (equivalently, empirical-Bayes denoising regret by Tweedie's formula), not unrestricted pointwise estimation.
- **Announcement type:** new submission, announcement batch 2026-12-15
- **Themes:** Probability & statistics; Machine learning theory

### 6. [Counterexamples for West decomposition, the Salinas and Lindenstrauss--Tzafriri problems, and some other questions on Banach spaces](https://arxiv.org/abs/2612.19979)
- **Abstract:** The authors construct Banach-space operators and spaces that give negative answers to several operator-decomposition and approximation-property questions and distinguish approximation properties from related geometric conditions.
- **Authors:** Zakariae Aznay, Fadil Chabbabi
- **arXiv:** `2612.19979v1` (published 2026-12-12 14:11:02 UTC; categories: `math.FA` (primary), `math.OA`, `math.SP`)
- **Evidence for ranking:** Supplied signals: score 0.50, entirely from 2 cross-lists; no Hugging Face or Hacker News attention was detected for the candidate pool. Semantic Scholar citation evidence was unavailable. Its several explicit counterexamples and links among functional analysis, operator algebras, and spectral theory support inclusion.
- **Claimed result:** The authors construct a Riesz operator whose square is a norm limit of finite-rank operators while compact perturbations retain a prescribed eigenvalue decay, deriving negative answers to named problems. They also give further examples concerning approximation properties and cotype.
- **Assumptions and setting:** The counterexamples concern specifically constructed Banach spaces and operators; the abstract's first construction imposes the stated compact-perturbation eigenvalue behavior.
- **Caveat:** These are existence counterexamples, not universal properties of Banach spaces or operators; the constructions are detailed in a 56-page preprint and have not been independently assessed here.
- **Announcement type:** new submission, announcement batch 2026-12-15
- **Themes:** Analysis & PDE; Algebra & number theory

### 7. [Local weak limits of the random-cluster model](https://arxiv.org/abs/2612.19376)
- **Abstract:** For random-cluster models with q > 2 on essentially large-girth regular graphs, the authors identify typical local statistics across subcritical, supercritical, and critical regimes and prove giant-component behavior on uniform edge expanders.
- **Authors:** Ferenc Bencs, Márton Borbényi
- **arXiv:** `2612.19376v1` (published 2026-12-11 20:51:54 UTC; categories: `math.PR` (primary), `math-ph`, `math.CO`)
- **Evidence for ranking:** Supplied signals: score 0.50, entirely from 2 cross-lists; no Hugging Face or Hacker News attention was detected for the candidate pool. Semantic Scholar citation evidence was unavailable. The result connects probabilistic graph models, mathematical physics, and combinatorics.
- **Claimed result:** The authors prove that below the transition the local limit is the free random-cluster measure on the regular tree, above it the wired measure, and at criticality local statistics concentrate near their convex hull; on uniform edge expanders the critical limit is restricted to the two measures. They also establish concentration of a unique giant component in the wired phase on such expanders.
- **Assumptions and setting:** The main result assumes degree d >= 3, q > 2, w > 0, and essentially large-girth sequences of d-regular graphs; the two-point critical statement and giant-component conclusions additionally assume uniform edge expansion.
- **Caveat:** The paper's critical and giant-component conclusions use the extra expander hypothesis; the reported phase description is for q > 2.
- **Announcement type:** new submission, announcement batch 2026-12-15
- **Themes:** Probability & statistics; Combinatorics & discrete mathematics; Mathematical physics

### 8. [Trifferent codes have exponential growth strictly below 3/2](https://arxiv.org/abs/2612.20309)
- **Abstract:** For ternary codes in which every triple of distinct words realizes all three symbols in some coordinate, the authors prove that the asymptotic exponential growth factor is strictly below 3/2 and provide a Lean 4 formalization of both main theorems.
- **Authors:** Filippo Girardi, Stefano Della Fiore, Ludovico Lami, Marco Dalai
- **arXiv:** `2612.20309v1` (published 2026-12-12 23:44:20 UTC; categories: `math.CO` (primary), `cs.IT`)
- **Evidence for ranking:** Supplied signals: score 0.25, entirely from 1 cross-list; no Hugging Face or Hacker News attention was detected for the candidate pool. Semantic Scholar citation evidence was unavailable. The explicit improvement over the classical 3/2 bound and an included Lean 4 formalization make this a concrete combinatorics/information-theory result; the low score is not evidence of low mathematical importance.
- **Claimed result:** The authors prove a strict upper bound below 3/2 for the exponential growth factor and state an explicit exponential improvement, using random restrictions and a fourth-moment argument; ancillary files include Lean 4 formalizations of both main theorems.
- **Assumptions and setting:** The objects are ternary codes where every three distinct codewords display all three alphabet symbols in at least one coordinate; the result concerns asymptotic exponential growth.
- **Caveat:** The abstract does not state the improved numerical base or establish a matching lower bound, so the optimal asymptotic growth remains undetermined by the reported result.
- **Announcement type:** new submission, announcement batch 2026-12-15
- **Themes:** Combinatorics & discrete mathematics

## Trending Research Themes

- Algebraic structures as complexity encodings: the QSAT/cohomology dictionary uses 2-step nilpotent Lie algebras to translate quantum constraint satisfaction into basic cohomology (Aldi, Gharibian & Rudolph); the Lefschetz-module paper extends decomposition structures to noncommutative algebra actions (Ait Mohamed & El-Baz). These are distinct bridges, not evidence of a single shared method.
- Stability and quantitative guarantees: the Gibbs-boundary-law paper turns kernel and recursion errors into prediction bounds (Mukhamedov), while the Langevin paper obtains sharp exponential dependence in a non-convex sampling bound (Daeijavad & Asoodeh) and the Gaussian-mixture paper establishes minimax score-estimation rates (Liu). All put explicit error or complexity scales at the center, but in different mathematical settings.
- Extremal and structural results: the random-cluster work describes critical local limits on large-girth graphs (Bencs & Borbényi), the trifferent-code paper improves a coding bound and supplies formal proof artifacts (Girardi et al.), and the Banach-space work settles several named questions by counterexample (Aznay & Chabbabi). These are separate signals across probability, combinatorics, and functional analysis, not a field-wide shift.

## Open Problems and Research Directions

- Author-stated limitation — Gibbs laws: outside the projective-contraction regime, the paper calls for branch-specific approximation or validation of the whole solution set, especially where several laws coexist (Mukhamedov). A follow-up could seek certified global error bounds across branch changes or degeneracies.
- Author-stated gap — projected Langevin sampling: the constructed lower bound matches the upper bound only up to a logarithmic factor (Daeijavad & Asoodeh). A concrete direction is to determine whether that factor is necessary or can be removed under the same assumptions.
- Research direction (synthesis) — trifferent codes: the paper proves a strict improvement below 3/2 and mentions an explicit improvement, but its abstract gives neither a matching lower bound nor the optimal base (Girardi et al.). Quantifying the best asymptotic base and relating it to constructions approaching capacity would clarify the bound's sharpness.
- Research direction (synthesis) — noncommutative Lefschetz theory: the theorem uses a commutation condition and the authors exhibit failure when it is dropped outright (Ait Mohamed & El-Baz). It would be useful to identify weaker substitute hypotheses that still guarantee the decomposition package.

## Takeaway

The selected papers offer concrete advances—complexity correspondences, quantitative stability and mixing bounds, minimax rates, and counterexamples—across a broad slice of mathematics. Because the available attention indicators were empty and citation data could not be retrieved, this is a transparent, result-focused selection from the day's candidate pool, not a defensible measure of what readers found most popular.

## Method and sources

- Window: daily arXiv announcement batch for 2026-12-15; submissions in [2026-12-11 19:00:00 UTC, 2026-12-14 19:00:00 UTC), announced 2026-12-15 01:00:00 UTC. This is the current batch, not a prior announcement batch.
- Scope: arXiv Mathematics archive (`math.*`) and the supplied cross-listed candidates where the mathematical contribution is central. The collector recorded 278 arXiv listing entries; selected papers were individually checked on their primary arXiv abstract pages. The top three introductions/main-result statements were also inspected through arXiv HTML.
- Snapshot: 2026-12-15 03:26:09 UTC (signal collection time).
- Inference: the supplied signal file was the primary ranking evidence. Its candidate-level scores here are entirely cross-list weights: 3 cross-lists = 0.75, 2 = 0.50, and 1 = 0.25. No Hugging Face or Hacker News attention was detected in the pool (`with_attention` = 0). A zero score means no external attention signal was found, not that a paper is unimportant. Results and cross-field relevance were used to order notable candidates; recency only broke ties. No citation counts are reported.
- Sources: supplied signals at `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-15.signals.json`; primary pages linked in each entry. Hugging Face and Hacker News sources were available but yielded no attention hits in the collected pool. Semantic Scholar citation data was unavailable in the supplied signals and is excluded.
