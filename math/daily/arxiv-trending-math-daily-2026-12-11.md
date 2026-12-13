# arXiv Mathematics — 11 December 2026 announcement batch

Ten notable recent papers from the latest announcement batch, spanning quantum representation theory, combinatorial rigidity, index theory, free-boundary analysis, and probability. The standout pattern is a run of precise structural theorems and classifications, several of them linked to neighboring fields; the agenda is to separate those mathematical contributions from the much weaker evidence about attention. This is an inferred ordering, not an official arXiv trending chart: the collected pool found no Hugging Face or Hacker News attention for candidates, and Semantic Scholar citation data was unavailable, so recent papers have especially limited popularity evidence.

## Top papers (ranked)

### 1. [q-Mullineux involution from quantum monodromy](https://arxiv.org/abs/2612.17214)
- **Abstract:** The authors model quantum monodromy for Hilbert schemes of points on the plane in a level-one quantum Fock space and identify a half-monodromy operator with a q-weighted extended Mullineux involution in a newly constructed basis.
- **Authors:** Galyna Dobrovolska, Eugene Gorsky, Andrey Smirnov
- **arXiv:** `2612.17214v1` (published 2026-12-10 18:02:25 UTC; categories: `math.RT`, `math-ph`, `math.AG`, `math.CO`, `math.QA`)
- **Evidence for ranking:** The signal file assigns score 1.00, entirely from four cross-lists; it reports no HF-upvote or HN-point contribution. The introduction connects the operator to quantum-connection monodromy and the commuting quantum affine/Heisenberg actions, giving a concrete cross-area result rather than an attention count.
- **Claimed result:** The authors construct a square root of the monodromy operator and a Fock-space basis on which its half-monodromy acts by a q-weighted extended Mullineux involution; the basis agrees with the Leclerc–Thibon canonical basis on n-regular partitions but differs more generally.
- **Assumptions and setting:** The stated construction is for the quantum connection of `Hilb^m(C^2)` at a root-of-unity singularity, represented using the level-one Fock space and its commuting quantum affine and Heisenberg actions.
- **Caveat:** This is a specialized identification in the stated Hilbert-scheme/Fock-space setting; the abstract does not claim a corresponding formula for general quantum connections.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Algebra & number theory; Mathematical physics

### 2. [Two-Element Extension Dichotomy for Conway-Guy Tails and a Machine-Checked Classification for n = 11](https://arxiv.org/abs/2612.17291)
- **Abstract:** For the Conway–Guy sum-distinct sets, the authors prove an all-n dichotomy for bounded two-element extensions of the tail and give a Lean-verified local classification for n=11.
- **Authors:** Le Shen
- **arXiv:** `2612.17291v1` (published 2026-12-10 18:49:39 UTC; categories: `cs.DM`, `cs.LO`, `math.CO`, `math.NT`)
- **Evidence for ranking:** The signal file assigns score 0.75 from three cross-lists, with no HF/HN attention contribution. The paper's introduction states the all-n dichotomy and a 55-core classification, and its comment links a Lean 4.19.0 verification suite; these are checkable significance signals, not popularity measures.
- **Claimed result:** For n≥5, with `C_{n-2}` the Conway–Guy set after removing its two smallest elements, any sum-distinct extension `C_{n-2} ∪ {x,y}` satisfying `0<x<y<a_0(n)+a_1(n)` is the original pair except at triangular transition indices, where one specified twin pair is the only alternative. For n=11, the authors machine-check all 55 nine-element cores up to maximum 718.
- **Assumptions and setting:** The extension theorem requires the specified tail, `x,y` outside it, and the displayed positive, ordered, bounded replacement constraints. The n=11 classification concerns sets sharing at least nine elements with `S_11` and bounded above by 718.
- **Caveat:** The local classification does not determine the global minimum `f(11)`; the paper explicitly leaves `526 ≤ f(11) ≤ 594` unresolved.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Logic & foundations

### 3. [A family index theorem for contact degree](https://arxiv.org/abs/2612.15767)
- **Abstract:** The authors extend the contact-degree index theorem to proper families of cooriented contact manifolds, identify the family index with a spin-c Dirac index on a mapping-torus fibration, and give examples of nonzero contact degree.
- **Authors:** Robin J. Deeley, Magnus Goffeng, Ada Masters, Erfan Rezaei
- **arXiv:** `2612.15767v1` (published 2026-12-09 20:39:30 UTC; categories: `math.KT`, `math.DG`, `math.OA`, `math.SG`)
- **Evidence for ranking:** The signal file assigns score 0.75 from three cross-lists, with no HF/HN attention contribution. The introduction gives the family index statement and describes nonzero examples as answering a problem posed by Schrohe and Zelditch.
- **Claimed result:** For a proper family over a compact base and a fibrewise contactomorphism, the authors identify the Fredholm index defining family contact degree with the family spin-c Dirac index of the mapping-torus fibration; they also construct nonzero examples.
- **Assumptions and setting:** The family consists of cooriented contact manifolds; the stated theorem assumes a proper family over compact base and a coorientation-preserving fibrewise contactomorphism. The equivariant extension has additional groupoid hypotheses.
- **Caveat:** The family and equivariant conclusions depend on these geometric and groupoid conditions; the paper's introduction also leaves open nonvanishing for contactomorphisms of certain cosphere bundles over higher even-dimensional manifolds.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Geometry & topology; Mathematical physics

### 4. [On the instability of rotating jets and the stability of rotating drops for incompressible fluids with surface tension](https://arxiv.org/abs/2612.16470)
- **Abstract:** For free-boundary incompressible fluids with surface tension, the authors use Delaunay geometry to exhibit an unstable direction for rotating jets and prove constrained stability for rotating drops.
- **Authors:** Xinliang An, Shiguang Ma, Zijian Wang
- **arXiv:** `2612.16470v1` (published 2026-12-10 10:03:07 UTC; categories: `math.AP`, `math-ph`, `math.DG`, `physics.flu-dyn`)
- **Evidence for ranking:** The signal file assigns score 0.75 from three cross-lists, with no HF/HN attention contribution. The paired instability/stability claims and the stated exact Morse index of one provide a concrete mathematical result across PDE, geometry, and fluid dynamics.
- **Claimed result:** The authors show the rotating jets have Morse index exactly one per spatial period and prove stability of rotating drops under perturbations satisfying volume and centroid constraints.
- **Assumptions and setting:** The problem is a free-boundary problem for incompressible fluids with surface tension; the drop stability result is restricted to perturbations preserving volume and centroid.
- **Caveat:** The stability assertion is constrained, not unconditional; the abstract does not state a general stability result for arbitrary perturbations.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Analysis & PDE; Geometry & topology; Mathematical physics

### 5. [Rectangular sandpile rings and their p-primary structure](https://arxiv.org/abs/2612.16423)
- **Abstract:** The authors give the sandpile group of a wired rectangle a commutative ring structure and use it to describe its p-primary decomposition for every odd prime p.
- **Authors:** Turgay Akyar, Konstantin Delchev, Ernesto Lupercio, Higinio Serrano, Mikhail Shkolnikov
- **arXiv:** `2612.16423v1` (published 2026-12-10 09:32:09 UTC; categories: `math.RA`, `math.AC`, `math.DS`, `math.NT`)
- **Evidence for ranking:** The signal file assigns score 0.75 from three cross-lists, with no HF/HN attention contribution. The ring construction links the combinatorial sandpile group to commutative algebra and yields explicit arithmetic structure factors.
- **Claimed result:** Choosing a corner makes configurations into a quotient ring built from two path matrices; the authors determine the odd-prime primary factors, including cyclic-factor orders and multiplicities, with divisibility criteria in the case `p` does not divide `(m+1)(n+1)`.
- **Assumptions and setting:** The object is the sandpile group of an `m×n` wired rectangle; the stated primary-structure results concern odd primes, with formulas depending on `M=m+1` and `N=n+1`.
- **Caveat:** The abstract's all-prime-odd statement does not establish an analogous classification for the 2-primary part.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Algebra & number theory; Combinatorics & discrete mathematics

### 6. [On the topology of the space of Szegő projections](https://arxiv.org/abs/2612.16432)
- **Abstract:** The authors compute the homotopy groups of the connected components of the space of Szegő projectors, whose components are indexed by integers.
- **Authors:** Clément Cren, Erfan Rezaei
- **arXiv:** `2612.16432v1` (published 2026-12-10 09:37:07 UTC; categories: `math.FA`, `math.AT`, `math.DG`, `math.SG`)
- **Evidence for ranking:** The signal file assigns score 0.75 from three cross-lists, with no HF/HN attention contribution. The operator space connects functional analysis with algebraic topology, differential geometry, and symplectic geometry.
- **Claimed result:** The authors compute the homotopy groups of each connected component of the space of Szegő projectors.
- **Assumptions and setting:** The abstract describes Szegő projectors as operator generalizations of projections onto square-integrable holomorphic sections of a complex vector bundle; the space has integer-indexed connected components.
- **Caveat:** The abstract does not spell out the computed groups or detailed hypotheses, so those specifics require consulting the full paper before applying the classification.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Geometry & topology; Analysis & PDE

### 7. [Groups with Property (T) and the Zimmer program](https://arxiv.org/abs/2612.17293)
- **Abstract:** Under regularity and invariant-measure assumptions, the authors promote measurable invariant metrics for Property (T) actions to smoother invariant metrics and derive applications including the surface case of Zimmer's conjecture.
- **Authors:** Homin Lee, Nicholas Miller
- **arXiv:** `2612.17293v1` (published 2026-12-10 18:50:51 UTC; categories: `math.DS`, `math.DG`, `math.GR`)
- **Evidence for ranking:** The signal file assigns score 0.50 from two cross-lists, with no HF/HN attention contribution. The claimed surface theorem and higher-rank lattice applications are concrete bridges among group theory, dynamics, and geometry.
- **Claimed result:** For a second-countable Hausdorff Property (T) group acting by sufficiently regular diffeomorphisms on a closed connected manifold while preserving a Borel probability measure, the authors regularize a measurable invariant metric; in particular, for `r≥9`, measure-preserving `C^r` actions of discrete Property (T) groups on closed surfaces have finite image.
- **Assumptions and setting:** The metric-regularization theorem has a dimension-dependent threshold `r_0(d)` and assumes an invariant probability measure and a measurable invariant Riemannian metric. The listed lattice applications have additional hypotheses, including dimension restrictions in some cases.
- **Caveat:** The threshold `r_0(d)` and the lattice/dimension hypotheses matter; the broad abstract summary should not be read as a finite-image result for arbitrary groups or low-regularity actions.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Geometry & topology; Algebra & number theory

### 8. [Quantitative conformal Steklov gaps and criticality with boundary densities](https://arxiv.org/abs/2612.16192)
- **Abstract:** For compact smooth manifolds with boundary, the authors prove quantitative lower bounds for conformal Steklov eigenvalue suprema, establish strict successive gaps, and characterize critical metric-density pairs.
- **Authors:** Daguang Chen, Chengxi Yang
- **arXiv:** `2612.16192v1` (published 2026-12-10 06:14:28 UTC; categories: `math.DG`, `math.AP`, `math.SP`)
- **Evidence for ranking:** The signal file assigns score 0.50 from two cross-lists, with no HF/HN attention contribution. The abstract explicitly says the gap estimates answer one open question and the criticality criterion answers another, while connecting geometry, PDE, and spectral theory.
- **Claimed result:** For dimension `n≥2`, the authors prove a lower growth bound of order `k^(2/n)` and strict increase of the conformal Steklov suprema, and show that criticality of the mixed-normalized eigenvalue is equivalent to criticality of the metric-density pair, including indices inside multiplicity blocks.
- **Assumptions and setting:** The setting is a compact connected smooth Riemannian manifold of dimension at least two with nonempty smooth boundary; the estimates are for a fixed conformal class and the stated normalization.
- **Caveat:** On the Euclidean ball the claimed exact value at index two is not attained by any smooth conformal metric with positive smooth boundary density.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Analysis & PDE; Geometry & topology

### 9. [Tangent spaces of smooth Schubert varieties](https://arxiv.org/abs/2612.16949)
- **Abstract:** For flag varieties of connected semisimple complex groups, the authors characterize which B-submodules occur as tangent spaces of smooth Schubert varieties, completing the classification in classical types and listing the exceptional cases.
- **Authors:** Jaehyun Hong, Donggun Lee, Eunjeong Lee
- **arXiv:** `2612.16949v1` (published 2026-12-10 15:39:25 UTC; categories: `math.AG`, `math.CO`, `math.RT`)
- **Evidence for ranking:** The signal file assigns score 0.50 from two cross-lists, with no HF/HN attention contribution. The paper reports a necessary-and-sufficient classification in types B, C, and D, complementing the known type-A result, plus an exceptional-type list.
- **Claimed result:** The authors answer Carrell's realizability question by giving explicit necessary and sufficient conditions in types B, C, and D, derive counting formulas there, and provide a complete list for exceptional types.
- **Assumptions and setting:** The setting is a connected semisimple algebraic group over `C`, its Borel subgroup `B`, and smooth Schubert varieties in the full flag variety `G/B`.
- **Caveat:** The classification is stated for this flag-variety setting; the abstract does not assert an extension to partial flag varieties or other singularity classes.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Algebra & number theory; Combinatorics & discrete mathematics

### 10. [Gaussian limit profiles for cut-and-paste processes](https://arxiv.org/abs/2612.17338)
- **Abstract:** Under a mild hypothesis, the authors prove a Gaussian total-variation limit profile with a square-root-logarithmic cutoff window for a cut-and-paste process and apply it to Bose–Einstein chains.
- **Authors:** Ivan Z. Feng, J. E. Paguyo
- **arXiv:** `2612.17338v1` (published 2026-12-10 18:59:44 UTC; categories: `math.PR`, `math.CO`)
- **Evidence for ranking:** The signal file assigns score 0.25 from one cross-list, with no HF/HN attention contribution. This is a lower-signal inclusion: the result is a concrete extension of earlier cutoff and limit-profile work, but the collected attention indicators do not establish that it is unusually popular.
- **Claimed result:** Under the paper's mild hypothesis, the cut-and-paste process has a Gaussian total-variation limit profile and a `sqrt(log n)` cutoff window; the result extends to twisted Bose–Einstein chains and resolves the total-variation part of a conjecture for the non-twisted chain.
- **Assumptions and setting:** The theorem is conditional on a mild hypothesis not specified in the abstract; applications concern twisted and non-twisted Bose–Einstein Markov chains on `[k]^n`.
- **Caveat:** Because the abstract does not state the mild hypothesis, its exact scope should be checked in the theorem before applying the result.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Probability & statistics; Combinatorics & discrete mathematics

## Trending Research Themes

- **Structural classification across different mathematical objects:** the Conway–Guy paper gives a two-replacement dichotomy and a formally checked local classification; the Schubert paper classifies realizable tangent submodules; and the sandpile paper determines primary factors through a quotient-ring model. These are separate methods and domains, not evidence of one shared technique.
- **Geometry, operators, and index/topology:** the family contact-degree theorem identifies an index with a family Dirac index, while the Szegő-projector paper studies homotopy groups of spaces of related operators. Together they mark an isolated operator-theoretic/topological cluster in this batch, not a field-wide shift.
- **Geometric analysis and spectral constraints:** rotating-fluid stability is constrained by volume and centroid, while the Steklov paper gives conformal spectral growth and criticality results. Both combine geometric hypotheses with analytic conclusions, but the abstracts do not establish a common proof method.
- **A single probability signal:** the Gaussian cutoff result extends mixing-profile work for specific chains. It is a notable theorem-level development, but one paper is insufficient to infer a broader probability trend.

## Open Problems and Research Directions

- **Author-stated open problem — exact sum-distinct minimum:** the Conway–Guy paper leaves `f(11)` between 526 and 594. Its local classification up to maximum 718 does not close that gap. A follow-up could test whether stronger global constraints on replacements or additional machine-checked cases improve the lower bound; this is a proposed direction, not a claim of tractability. ([Conway–Guy tails](https://arxiv.org/abs/2612.17291))
- **Author-stated open problem — nonzero contact degree on cosphere bundles:** the family-index paper reports nonzero examples but notes the higher-even-dimensional cosphere-bundle case remains open. One concrete direction is to specialize the family index formula to such bundles and identify which characteristic-number or mapping-torus conditions force vanishing or permit nonvanishing. ([Family contact index](https://arxiv.org/abs/2612.15767))
- **Author-reported obstruction and follow-up — Steklov attainment:** on the Euclidean ball, the stated index-two supremum is not attained by any smooth conformal metric with positive smooth boundary density. Studying optimizing sequences and whether weaker regularity or relaxed boundary densities change attainment would test the boundary of this result. ([Conformal Steklov gaps](https://arxiv.org/abs/2612.16192))

## Takeaway

The batch is mathematically broad, but the strongest clearly checkable material here is a cluster of structural theorems: a q-Mullineux description of quantum monodromy, a formally verified sum-distinct extension dichotomy, and geometric index/classification results. The evidence supports “notable recent papers,” not a reliable popularity ranking: cross-listing is the only nonzero signal in the collected pool, and citation data for this run was unavailable.

## Method and sources

- **Window:** daily; arXiv submission/revision interval `2026-12-09 19:00:00 UTC` through `2026-12-10 19:00:00 UTC`; announcement batch `2026-12-11` at `01:00 UTC`. This is the latest batch available for the Sunday 2026-12-13 request, rather than a Sunday batch.
- **Snapshot:** `2026-12-13T03:11:55Z`; deterministic signals file generated `2026-12-13T03:11:30Z`.
- **Coverage:** core archive `math.*`; selected papers preserve their primary and cross-listed categories. The supplied collector reports 403 arXiv listing records, 150 candidates in the signals file, and 10 selected entries. Cross-listed neighboring-area papers were included only when math categories were present.
- **Inference:** arXiv publishes no trending chart. The supplied scores have weights `HF upvotes 3.0`, `HN points 1.5`, `HN comments 1.0`, `citations 2.0`, `influential citations 1.0`, `code stars 0.5`, and `cross-lists 0.25`; every selected candidate's nonzero score came only from cross-lists. The file reports zero candidates with attention signals, so the order is a transparent notable-paper ordering using cross-list support and concrete mathematical results, not measured popularity. Zero attention is not evidence of low importance. Semantic Scholar citation data was unavailable in the supplied run (HTTP 429); no citation totals are asserted. Hugging Face and Hacker News collectors completed but returned no attention signals for this candidate pool.
- **Verification and sources:** selected arXiv abstract pages, version/date/category metadata, and abstracts were checked directly at the linked arXiv pages. For the top three, the arXiv source archives were inspected for introduction/main-result statements; no proof verification is claimed. The configured `web_extract` backend was search-only and could not extract pages, so direct arXiv page/source retrieval was used instead. No independent expert/seminar attention claim is made.
- **Selection limit:** this is not a comprehensive representation of mathematics and should not be read as one; the ranked sample is dominated by papers with multiple math cross-lists and readily identifiable theorem-level claims.
