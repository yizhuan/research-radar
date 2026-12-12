# Notable recent mathematics papers on arXiv — 2026-12-11 announcement batch

Seven papers from the mathematics archive's 2026-12-03 19:00 to 2026-12-10 19:00 UTC window, announced 2026-12-11. The strongest observed pattern is a set of exact structural results, including three papers using Lean formalization, alongside cross-listed geometry, representation theory, and analysis; the spoken agenda is the two small Hacker News signals first, then the formalized and cross-field results. The attention data is too sparse for a measured popularity ranking, so read this as notable recent papers ordered by inferred signals and mathematical substance. Global caveat: arXiv publishes no official trending chart, so this ordering is inferred from sparse signals—especially one-point Hacker News stories and cross-list counts—and citation evidence is limited or unavailable for these very recent papers; a zero score is not evidence of low importance.

## Top papers (ranked)

### 1. [A Proof of the Symmetric q-Stability Conjecture for Boolean Functions on [1/2,9]](https://arxiv.org/abs/2612.11578)
- **Abstract:** The authors prove the two endpoint inequalities at q=1/2 and q=9 for balanced Boolean functions under the Bonami–Beckner noise operator, characterize equality, and interpolate to the symmetric q-stability conjecture for q in [1/2,1) ∪ (1,9].
- **Authors:** Adel Javanmard, Vahab Mirrokni, David P. Woodruff
- **arXiv:** `2612.11578v1` (published 2026-12-07 17:54:51 UTC; categories: `cs.IT`, `math.PR`)
- **Evidence for ranking:** Candidate score 1.29, made from the recorded Hacker News component 1.04 (one point, zero comments, one story) and one math cross-list component 0.25. The story is a modest attention trace, not evidence of broad readership.
- **Claimed result:** The authors prove sharp q=1/2 and q=9 inequalities for every dimension and correlation, with dictators and anti-dictators as the only equality cases for nonzero, non-extreme correlations; their interpolation yields the conjecture on the stated q-range. The abstract also reports Lean 4 verification of the endpoint theorems and balanced consequences.
- **Assumptions and setting:** The endpoint inequalities are stated for balanced Boolean functions on `{−1,1}^n` and all correlations ρ∈[−1,1]; the paper also extends them to balanced [0,1]-valued functions, strictly for non-Boolean inputs when ρ≠0.
- **Caveat:** The proved interpolation interval is bounded: the authors state that odd majority defeats dictator optimality below q=1/2, while their result does not cover q>9.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Probability & statistics; Combinatorics & discrete mathematics

### 2. [The sausage conjecture in dimensions five and higher](https://arxiv.org/abs/2612.12173)
- **Abstract:** For packings of unit balls in every dimension d≥5, the author proves Fejes Tóth's lower bound on the volume of the convex hull of the centers thickened by a unit ball, with equality exactly for equally spaced collinear centers.
- **Authors:** Rory Stolzenberg
- **arXiv:** `2612.12173v1` (published 2026-12-07 22:43:00 UTC; categories: `math.MG`)
- **Evidence for ranking:** Candidate score 1.04 from one Hacker News point (zero comments, one story); this is the only recorded attention component. The abstract also identifies a substantial theorem and a Lean 4 formalization, which support mathematical significance but are not popularity metrics.
- **Claimed result:** The author proves the conjecture for all d≥5. The new range is d≤39; for d≥40 the proof is independent of prior proofs. The paper's abstract describes local Voronoi-cell inequalities, finite interval-arithmetic certificates, estimates uniform in large dimensions, and a Lean-verified formalization.
- **Assumptions and setting:** A packing of n≥1 unit balls in R^d, d≥5; the volume is that of `conv C + B^d`, where C is the center set. Equality requires collinear centers with consecutive spacing 2.
- **Caveat:** The preprint is 116 pages and its computer-assisted finite-dimensional estimates are part of the argument; the formalization is a strong checkable artifact, but this report has not independently audited the proof or formalization.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Geometry & topology; Numerical analysis & computation

### 3. [q-Mullineux involution from quantum monodromy](https://arxiv.org/abs/2612.17214)
- **Abstract:** In the level-one quantum Fock space for the Hilbert scheme of points on C², the authors construct a square root of root-of-unity quantum monodromy and a basis in which its half-monodromy acts by a q-weighted extended Mullineux involution.
- **Authors:** Galyna Dobrovolska, Eugene Gorsky, Andrey Smirnov
- **arXiv:** `2612.17214v1` (published 2026-12-10 18:02:25 UTC; categories: `math.RT`, `math-ph`, `math.AG`, `math.CO`, `math.QA`)
- **Evidence for ranking:** Candidate score 1.00, entirely from four cross-list categories (0.25 each in the collector's score); its near-end-of-window submission is only a recency tie-breaker. No external-attention component is recorded for this candidate.
- **Claimed result:** The authors construct B=H² for the quantum-connection monodromy B and show that H acts in their full-Fock-space basis by a q-weighted extended Mullineux involution; the basis matches the Leclerc–Thibon canonical basis on n-regular partitions but differs in general.
- **Assumptions and setting:** The result concerns level-one quantum Fock space, commuting quantum affine and Heisenberg actions, and monodromy around the specified root-of-unity singularity for `Hilb^m(C²)`.
- **Caveat:** The abstract's construction is specific to this level-one/root-of-unity setup; it does not establish the same action for arbitrary Fock-space levels or monodromy singularities.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Algebra & number theory; Mathematical physics; Combinatorics & discrete mathematics

### 4. [The Hitchin fibration for twisted Higgs bundles over the projective line](https://arxiv.org/abs/2612.14024)
- **Abstract:** The author describes the Hitchin fibration for O(t)-twisted Higgs bundles on P¹, proving geometric properties for positive twist and deriving models, nilpotent-cone data, and topology results in specified rank and degree regimes.
- **Authors:** Steven Rayan
- **arXiv:** `2612.14024v1` (published 2026-12-08 21:58:12 UTC; categories: `math.AG`, `hep-th`, `math.DG`, `math.RT`, `math.SG`)
- **Evidence for ranking:** Candidate score 1.00 from four cross-list categories (collector component 1.00); no external-attention component is recorded. The result's wide algebraic-geometry/representation/symplectic-geometry scope is additional mathematical context, not an attention count.
- **Claimed result:** For t>0 the Hitchin map is projective and flat with connected Cohen–Macaulay fibres. The author also gives a birational Grassmannian model in coprime degree, identifies nilpotent-cone components for positive twist and coprime degree, and derives the ordinary Poincaré polynomial and its independence of coprime degree.
- **Assumptions and setting:** Twisted Higgs bundles on P¹ in rank r, degree d, and twist t≥0; the Grassmannian and nilpotent-cone statements require coprime degree, while the blow-up identification is for rank two and odd degree.
- **Caveat:** Several finer descriptions have narrower hypotheses than the general fibration statement: in particular, the blow-up result is rank two/odd degree, and the component count assumes positive twist and coprime degree.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Geometry & topology; Algebra & number theory; Mathematical physics

### 5. [Necessary and sufficient conditions for the MS and BBM formulas in fractional Sobolev and Besov spaces](https://arxiv.org/abs/2612.08998)
- **Abstract:** The authors characterize the nonnegative kernels for which Maz’ya–Shaposhnikova and a fixed-order Bourgain–Brezis–Mironescu formula hold for every function in a prescribed fractional Sobolev or Besov space on R^N, including the Besov endpoint q=∞.
- **Authors:** Elisa Davoli, Giovanni Di Fratta, Rossella Giorgio, Andrea Pinamonti
- **arXiv:** `2612.08998v1` (published 2026-12-05 15:58:15 UTC; categories: `math.FA`, `math.AP`, `math.CA`, `math.MG`, `math.PR`)
- **Evidence for ranking:** Candidate score 1.00 from four cross-list categories (collector component 1.00); no external-attention component is recorded. Its appearance in one daily edition is continuity context only and does not increase its weekly signal score.
- **Claimed result:** The authors give necessary and sufficient kernel conditions for both formulas, describing when the MS expression recovers twice the L^p norm power and when the fixed-order BBM energies recover the Sobolev Gagliardo or Besov difference seminorm.
- **Assumptions and setting:** Nonnegative kernel families on R^N and a prescribed fractional Sobolev or Besov space; the kernel conditions depend on the Besov summability exponent, including q=∞.
- **Caveat:** The characterizations are stated for the specified Euclidean function spaces and kernel families; the abstract does not claim an extension to manifolds or other underlying domains.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Analysis & PDE

### 6. [Why and When Does Random Reshuffling Beat SGD?](https://arxiv.org/abs/2612.12053)
- **Abstract:** Using probability and combinatorics, the author explains random reshuffling's contraction through pairwise sample interactions and proves its expected-update-operator norm is no larger than SGD's for step sizes α≲1/√n.
- **Authors:** Xingtu Liu
- **arXiv:** `2612.12053v1` (published 2026-12-07 20:35:19 UTC; categories: `stat.ML`, `cs.LG`, `math.CO`, `math.OC`, `math.ST`)
- **Evidence for ranking:** Candidate score 1.00, entirely from four cross-list categories (collector component 1.00); no external-attention component is recorded. The daily rollup also featured it once (2026-12-09, daily rank 1), reported separately as continuity evidence rather than as an added weekly score.
- **Claimed result:** The author proves an operator-norm comparison between random reshuffling and sampling-with-replacement SGD for all step sizes in the stated scale, settling the optimal step-size scale for the RS-GD inequality posed as an open problem at COLT 2021.
- **Assumptions and setting:** The abstract compares expected update operators for n samples; the guarantee is restricted to step sizes 0≤α≲1/√n and is framed as an operator-norm proxy for convergence speed.
- **Caveat:** The reported comparison is for expected update-operator norms and the specified step-size range; it should not be read as a universal finite-time or all-step-size guarantee for every loss and data model.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Optimization & control; Probability & statistics; Machine learning theory

### 7. [Two-Element Extension Dichotomy for Conway-Guy Tails and a Machine-Checked Classification for n = 11](https://arxiv.org/abs/2612.17291)
- **Abstract:** For specified tails of the Conway–Guy sum-distinct sequence, the author proves an all-n dichotomy for two-element extensions and gives a Lean-verified bounded classification of 11-element extensions near S₁₁.
- **Authors:** Le Shen
- **arXiv:** `2612.17291v1` (published 2026-12-10 18:49:39 UTC; categories: `cs.DM`, `cs.LO`, `math.CO`, `math.NT`)
- **Evidence for ranking:** Candidate score 0.75, solely from three math cross-list categories (collector component 0.75); no external-attention component is recorded. The all-n statement and machine-checked n=11 classification support its inclusion as a notable result despite the lower signal score.
- **Claimed result:** The author proves that below the stated bound, two-element extensions are unique except at specified triangular transitions, where exactly one twin alternative occurs; for n=11, all 55 nine-element cores yield only S₁₁ or 15 listed alternatives under the stated 718 bound. The abstract says the main results are checked by Lean 4.19.0.
- **Assumptions and setting:** Sum-distinct finite positive-integer sets; the dichotomy concerns the defined Conway–Guy tail Cₙ₋₂ and extensions with 0<x<y<a₀(n)+a₁(n). The n=11 classification bounds the maximum element by 718 and requires at least nine elements shared with S₁₁.
- **Caveat:** The authors explicitly state that neither the 11-element classification nor a separate three-replacement computation changes the known bounds 526≤f(11)≤594; the three-replacement computation is not formalized in Lean.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Logic & foundations; Algebra & number theory

## Trending Research Themes

- Formal proof artifacts stand out across three different areas: Boolean-function inequalities (Javanmard, Mirrokni & Woodruff), high-dimensional packing (Stolzenberg), and sum-distinct sets (Shen) all report Lean formalization. This is a shared verification practice, not evidence that the underlying mathematical methods are the same.
- Several selected papers formulate exact classifications or sharp conditions rather than only asymptotic heuristics: the q-stability interval, the equality case in the sausage bound, the Conway–Guy extension dichotomy, and the necessary-and-sufficient kernel criteria (2612.11578, 2612.12173, 2612.17291, 2612.08998). This is a pattern among this selection, not a field-wide shift.
- A geometry/algebra interface is visible in the Hitchin-fibration study and in the q-Mullineux construction from quantum monodromy (2612.14024, 2612.17214). The first links moduli-space geometry with representation-theoretic and symplectic settings; the second links quantum monodromy, Fock-space actions, and partitions.
- A distinct stochastic-optimization thread appears in the random-reshuffling analysis (2612.12053), where probability and combinatorics are used to compare sampling schemes. No selected paper independently corroborates a broader surge in this topic.

## Open Problems and Research Directions

- **Author-stated boundary, 2612.11578:** The result establishes the conjecture only for q∈[1/2,1)∪(1,9], and the authors give counterexamples to dictator optimality below 1/2. A follow-up could determine whether any useful non-dictator extremal classification or replacement inequality holds beyond the upper endpoint q=9; this is a proposed extension, not an assertion that the conjecture should continue unchanged.
- **Author-stated residual bounds, 2612.17291:** The Lean-verified n=11 classification leaves 526≤f(11)≤594 unchanged. One concrete direction is to turn the reported three-replacement computation into a formal argument and test whether stronger structural exclusions narrow this interval.
- **Scope extension, 2612.08998 and 2612.14024:** Both abstracts give precise results on restricted settings—Euclidean fractional function spaces and twisted Higgs bundles on P¹, respectively. It would be natural to test which hypotheses survive on other domains or for the non-coprime/exceptional-rank cases, while first identifying the right analogue of the stated kernel or moduli-space objects.
- **Assumption boundary, 2612.12053:** The operator comparison is proved at the scale α≲1/√n. A follow-up could map the sharp constants and identify loss/data assumptions under which stronger step-size ranges do or do not preserve the norm comparison.

## Notable shifts

The supplied daily-edition rollup shows three of these seven papers had already appeared once: 2612.14024 on 2026-12-10 (daily rank 1), 2612.12053 on 2026-12-09 (rank 1), and 2612.08998 on 2026-12-08 (rank 1). None recurred across daily editions: all 44 rollup entries appeared exactly once. The other four selected papers do not appear in that rollup. These are continuity facts only; the weekly ranking above uses the weekly candidate signals.

## Takeaway

The most concrete mathematical headlines are the proof of the sausage conjecture in every d≥5, the q-stability interval with formal verification, and several explicit classification or characterization results. The attention evidence is very thin—only two candidate papers had a recorded Hacker News story, each at one point—and the social/citation gaps prevent a robust claim about field-wide popularity.

## Method and sources

- **Window:** 2026-12-03 19:00:00 UTC through 2026-12-10 19:00:00 UTC; announcement batch 2026-12-11. Signal snapshot generated 2026-12-12 02:17:40 UTC; report snapshot 2026-12-12 02:21:07 UTC.
- **Coverage:** arXiv Mathematics archive, `math.*`; the supplied signal file reports 2,481 arXiv records in the window and a 150-paper candidate pool. The neighboring `cs.*`, statistics, and physics subjects appear only when cross-listed with mathematics. All seven selected candidates were checked against their official arXiv abstract pages for title, authors, version, submission time, categories, and abstract.
- **Inference:** Ranking starts from the supplied weekly signals JSON. The only recorded external-attention component among the selected entries is Hacker News: two stories, each one point and zero comments. The remaining selected candidates rank on cross-list counts (four categories for scores 1.00; three for 0.75), together with concrete result claims and recency as a tie-breaker. Scores are the collector's transparent values, not an arXiv ranking. The daily rollup is used only for continuity.
- **Unavailable signals:** The collector reports Hugging Face unavailable (HTTP 400) and Semantic Scholar unavailable (HTTP 429); these are missing signals, not zero attention or zero citations. Hacker News collection succeeded (86 stories scanned), and arXiv lookup succeeded (84 records). The retrieved top-three PDFs could not be text-extracted in this runtime, so paper-level summaries rely on the verified abstracts and comments; no proof was independently checked.
- **Sources:** [arXiv weekly signals JSON](arxiv-trending-math-weekly-2026-12-10.signals.json); [daily continuity rollup](arxiv-trending-math-weekly-2026-12-12.rollup.json); official abstracts for [2612.11578](https://arxiv.org/abs/2612.11578), [2612.12173](https://arxiv.org/abs/2612.12173), [2612.17214](https://arxiv.org/abs/2612.17214), [2612.14024](https://arxiv.org/abs/2612.14024), [2612.08998](https://arxiv.org/abs/2612.08998), [2612.12053](https://arxiv.org/abs/2612.12053), and [2612.17291](https://arxiv.org/abs/2612.17291); the two recorded [Hacker News stories](https://news.ycombinator.com/item?id=50859969) and (https://news.ycombinator.com/item?id=50826302).
