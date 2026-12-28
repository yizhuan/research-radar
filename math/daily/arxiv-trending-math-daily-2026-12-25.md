# arXiv Math — Daily — 2026-12-25

## Headline

Mathematics (`math.*`), latest batch shown on arXiv as Friday, 25 December 2026: 8 selected notable papers. A small but striking pattern is the construction of counterexamples or sharp bounds, alongside Lean proof artifacts in two papers. Spoken agenda: a higher-dimensional minimal-surface counterexample, a graph-saturation conjecture failure, sharp nodal estimates, then algebraic and topological classifications. arXiv has no official trending chart, and this ordering is inferred rather than a popularity ranking; here the supplied signals have no candidate scores and recent-paper citation evidence is limited.

**Window note:** The supplied signals file says 2026-12-24 19:00–2026-12-25 19:00 UTC and reports an announcement at 2026-12-28 01:00 UTC. But the current official recent listing's latest date header is Fri, 25 Dec (524 math entries), and the papers selected from that batch have first-submission timestamps on 24 Dec from 18:43:29 to 18:59:11 UTC—before the supplied window starts. An exact API query for the supplied window returned zero. I use the latest archive-list batch, identify it as a prior batch, and treat this as a notable-paper shortlist rather than claiming the records match the collector's stated interval.

## Top papers (ranked)

### 1. [Calabi's Conjectures for Hypersurfaces](https://arxiv.org/abs/2612.41446)
- **Abstract:** For every dimension `n ≥ 3`, the author constructs complete smooth minimal immersions of `D × S^(n−2)` into a bounded ball, giving counterexamples to both Calabi conjectures for hypersurfaces.
- **Authors:** Niels Martin Møller
- **arXiv:** `2612.41446v1` (published 2026-12-24T18:59:11Z; categories: `math.DG` (primary), `math.AP`)
- **Evidence for ranking:** A concrete construction refuting both conjectures in every dimension `n ≥ 3`, with a cross-list in differential geometry and PDE; the author links a Lean formalization. No per-paper attention score was supplied.
- **Claimed result:** The paper's Theorem 1 constructs the stated complete immersions; because their images are bounded, the paper says they also refute the stronger projection assertion.
- **Assumptions and setting:** Smooth complete minimal hypersurface immersions in Euclidean space, for `n ≥ 3`; the construction has domain `D × S^(n−2)` and image in the unit ball.
- **Caveat:** The result is for immersions, not an assertion of embeddedness or properness; the paper's claim is a preprint result and the Lean artifact was not independently run.
- **Announcement type:** new submission, 2026-12-25 batch shown on arXiv
- **Themes:** Geometry & topology; Analysis & PDE

### 2. [A counterexample to Tuza's saturation conjecture](https://arxiv.org/abs/2612.41430)
- **Abstract:** The authors construct a 3-connected graph `H` on 111 vertices for which the ratio of its saturation number to `n` does not converge, contradicting Tuza's conjecture.
- **Authors:** Mei Lu, Yilin Pan, Haixiang Zhang
- **arXiv:** `2612.41430v1` (published 2026-12-24T18:55:29Z; categories: `math.CO`)
- **Evidence for ranking:** The abstract states an explicit counterexample to a general convergence conjecture, with the graph's order and connectivity specified; the selection is based on that result, not external-attention data.
- **Claimed result:** The authors exhibit a 3-connected 111-vertex graph `H` for which `liminf sat(n,H)/n = 47/2` while `limsup sat(n,H)/n ≥ 47/2 + 1/58`.
- **Assumptions and setting:** For a fixed graph `H` with an edge, `sat(n,H)` is the minimum edge count of a maximal `H`-free graph on `n` vertices; the counterexample uses one particular `H`.
- **Caveat:** This disproves the universal statement but does not characterize which forbidden graphs have a convergent saturation ratio; the detailed construction still warrants expert checking.
- **Announcement type:** new submission, 2026-12-25 batch shown on arXiv
- **Themes:** Combinatorics & discrete mathematics

### 3. [Sharp nodal length for bounded real potentials on surfaces](https://arxiv.org/abs/2612.41436)
- **Abstract:** For nontrivial real solutions of `Δ_g u + Vu = 0` on a smooth closed connected Riemannian surface with `||V||∞ ≤ A`, the authors prove a sharp nodal-length scale `sqrt(A log A)` as `A` grows.
- **Authors:** Igor Kukavica, Qi Xu
- **arXiv:** `2612.41436v1` (published 2026-12-24T18:57:55Z; categories: `math.AP`)
- **Evidence for ranking:** The paper gives matching upper and lower orders under a clearly stated potential bound, and develops an auxiliary regularity estimate in arbitrary dimension; no attention score was linked to it.
- **Claimed result:** Theorem 1.1 gives a metric-dependent upper bound of order `sqrt(A log A)` and constructs smooth `u,V` attaining the same order, so the logarithmic factor cannot generally be removed in this setting.
- **Assumptions and setting:** Smooth closed connected Riemannian surface; real bounded potential with no sign or regularity restriction for the upper bound; nonzero real weak solution. The sharpness example has smooth `u,V`.
- **Caveat:** Constants depend on the surface metric, and the result concerns bounded-potential solutions, not only Laplace eigenfunctions; the paper's proof has not been checked line by line.
- **Announcement type:** new submission, 2026-12-25 batch shown on arXiv
- **Themes:** Analysis & PDE

### 4. [The section conjecture over function fields of powers of curves](https://arxiv.org/abs/2612.41407)
- **Abstract:** Under a real-place condition and either even genus or a simple Jacobian, the authors classify section classes over `k(X^n)` for every `n ≥ 1` as arising uniquely from a coordinate projection followed by a `k`-automorphism of `X`.
- **Authors:** Ma Luo, Tatsunari Watanabe
- **arXiv:** `2612.41407v1` (published 2026-12-24T18:43:29Z; categories: `math.AG`)
- **Evidence for ranking:** The abstract states a classification for every power `n` under explicit arithmetic-geometric hypotheses, including the geometrically pro-2 quotient; selected for the theorem's scope, not measured attention.
- **Claimed result:** The authors classify geometric conjugacy classes of sections of the arithmetic fundamental group sequence over `k(X^n)` and show each class comes uniquely from one coordinate projection and an automorphism.
- **Assumptions and setting:** `k` is finitely generated over `Q` with a fixed real embedding; `X/k` is smooth, proper, geometrically connected of genus at least 2, and has no real point at that embedding; additionally, the genus is even or the Jacobian is simple over `k`.
- **Caveat:** The theorem is conditional on the even-genus-or-simple-Jacobian hypothesis and the empty-real-locus condition; it does not claim this classification in all curve cases.
- **Announcement type:** new submission, 2026-12-25 batch shown on arXiv
- **Themes:** Algebra & number theory; Geometry & topology

### 5. [Finite Groups have no Nontrivial Periodic Automorphism Towers](https://arxiv.org/abs/2612.41408)
- **Abstract:** For a finite group `G`, if some iterated automorphism group `Aut^n(G)` is isomorphic to `G`, then already `Aut(G)` is isomorphic to `G`; the authors also provide a Lean formal proof.
- **Authors:** Hazel Mak
- **arXiv:** `2612.41408v1` (published 2026-12-24T18:43:56Z; categories: `math.GR` (primary), `cs.AI`)
- **Evidence for ranking:** The paper claims a definitive negative answer to a named question about finite-group automorphism towers and links a complete Lean proof; its AI-category cross-list is retained as metadata, not as evidence of popularity.
- **Claimed result:** Up to isomorphism, an automorphism tower of a finite group cannot be periodic unless constant; equivalently, `Aut^n(G) ≅ G` for some `n ≥ 1` forces `Aut(G) ≅ G`.
- **Assumptions and setting:** Finite groups and their iterated automorphism groups; the paper's proof develops inequalities for finite `p`-groups.
- **Caveat:** This is a preprint claim about finite groups only; the Lean proof is linked in the record but was not independently built or checked here.
- **Announcement type:** new submission, 2026-12-25 batch shown on arXiv
- **Themes:** Algebra & number theory; Logic & foundations

### 6. [Finite groups as full automorphism groups of holomorphic vertex operator algebras](https://arxiv.org/abs/2612.41424)
- **Abstract:** For every finite group `G` and every sufficiently large integer `m`, the authors construct a strongly rational holomorphic VOA of central charge `3456m`, with `V₁=0` and `dim V₂=m`, whose full automorphism group is `G`.
- **Authors:** Chongying Dong, Li Ren, Haowu Wang
- **arXiv:** `2612.41424v1` (published 2026-12-24T18:54:35Z; categories: `math.QA` (primary), `math.RT`)
- **Evidence for ranking:** The construction realizes arbitrary finite groups as full symmetries and cross-lists quantum algebra with representation theory; the graph encoding in the abstract gives a second concrete construction signal.
- **Claimed result:** The authors also associate such a VOA to every nonempty finite simple graph of minimum degree at least three, encoding the graph's automorphism group and edge permutation action on `V₂`.
- **Assumptions and setting:** Finite group `G`, sufficiently large `m`, central charge `3456m`, and the stated strong rationality/holomorphic conditions; the graph construction requires minimum degree at least three.
- **Caveat:** The existence is only asserted for sufficiently large `m`; the abstract does not provide an explicit threshold for each group.
- **Announcement type:** new submission, 2026-12-25 batch shown on arXiv
- **Themes:** Algebra & number theory; Mathematical physics

### 7. [Volume conjecture for the Turaev-Viro invariants of certain nonorientable 3-manifolds](https://arxiv.org/abs/2612.41433)
- **Abstract:** The authors express odd-level Turaev–Viro invariants of compact nonorientable 3-manifolds through framed colored Jones evaluations and prove volume-conjecture asymptotics for the Gieseking manifold and `N_{2_1}`.
- **Authors:** Qingtao Chen, Shengmao Zhu
- **arXiv:** `2612.41433v1` (published 2026-12-24T18:56:33Z; categories: `math.GT` (primary), `math.QA`)
- **Evidence for ranking:** It combines a new invariant formula with explicit asymptotics in two named nonorientable manifolds and bridges geometric topology and quantum algebra.
- **Claimed result:** The authors prove the Turaev–Viro volume conjecture in the two stated cases after establishing their odd-level colored-Jones formula.
- **Assumptions and setting:** Compact nonorientable 3-manifolds; the abstract's asymptotic result is specifically for the Gieseking manifold and `N_{2_1}` at odd levels.
- **Caveat:** The claim covers these examples, not all compact nonorientable 3-manifolds; the detailed asymptotic argument remains a preprint claim.
- **Announcement type:** new submission, 2026-12-25 batch shown on arXiv
- **Themes:** Geometry & topology; Mathematical physics

### 8. [Rotation numbers of Siegel disks and the growth of entire functions](https://arxiv.org/abs/2612.41412)
- **Abstract:** The author constructs transcendental entire functions with Siegel disks realizing every irrational rotation number, including examples with accessible infinity and no critical points, and studies restrictions imposed by function growth.
- **Authors:** Lukas Geyer
- **arXiv:** `2612.41412v1` (published 2026-12-24T18:46:00Z; categories: `math.DS` (primary), `math.CV`)
- **Evidence for ranking:** The abstract claims an answer to a question of Bergweiler and cross-lists complex variables with dynamical systems; placement reflects that concrete result, not external attention.
- **Claimed result:** The author shows every irrational number can occur as the rotation number of a Siegel disk of a transcendental entire function with accessible infinity; the function can be chosen without critical points, and the paper gives additional growth-constrained examples.
- **Assumptions and setting:** Transcendental entire functions and their Siegel disks; the accessibility and no-critical-points properties are part of the stated construction.
- **Caveat:** The construction does not assert the same freedom for polynomials or entire functions with finitely many singular values; the paper explicitly contrasts those settings.
- **Announcement type:** new submission, 2026-12-25 batch shown on arXiv
- **Themes:** Analysis & PDE; Geometry & topology

## Trending Research Themes

- **Counterexamples and sharpness, as a small-batch motif:** the Calabi and Tuza papers refute conjectures in geometry and extremal graph theory, while the nodal-length paper proves a matching lower bound. These are distinct problems; eight selected papers do not establish a field-wide shift.
- **Formal proof artifacts:** the Calabi and finite-group tower papers both link Lean formalizations, and both describe AI assistance in discovery or proof work. This is a shared artifact pattern in this shortlist, not an attention metric or proof of independent validation.
- **Algebraic structures encoded by geometry:** the VOA paper realizes finite groups as full automorphism groups and also encodes finite graphs in `V₂`; the Turaev–Viro paper connects quantum invariants with topology of selected nonorientable manifolds. The connections are paper-specific rather than a common method.

## Open Problems and Research Directions

- **Proposed follow-up — Calabi constructions:** the result uses immersions. Test whether bounded complete examples can satisfy additional conditions such as embeddedness, properness, or controlled curvature. This is a direction inferred from the theorem's scope, not a problem asserted by the author. [2612.41446]
- **Proposed follow-up — saturation:** after the counterexample, characterize graph classes for which `sat(n,H)/n` does converge, or determine what structural features allow nonconvergence. This is a research direction, not an author-quoted conjecture. [2612.41430]
- **Hypothesis boundary — section conjecture:** determine whether the classification can be extended beyond the even-genus/simple-Jacobian cases or when real points are present; the present theorem does not cover those cases. This extension is a synthesis, not stated as an open problem by the authors. [2612.41407]
- **Proposed follow-up — Turaev–Viro volume conjecture:** test whether the formula and asymptotics extend from the two named manifolds to broader families of nonorientable 3-manifolds. [2612.41433]

## Takeaway

The most striking results in the selected batch are a new family of bounded complete minimal immersions contradicting Calabi's hypersurface conjectures, a concrete counterexample to Tuza's saturation conjecture, and a sharp nodal-length law. With no usable per-paper attention scores or citation matches, this should be read as an evidence-based notable-paper shortlist, not a measured chart of what is trending.

## Method and sources

- **Window:** supplied signal file `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-28.signals.json` gives `2026-12-24T19:00:00Z` through `2026-12-25T19:00:00Z`, announced `2026-12-28T01:00:00Z`. The latest arXiv Mathematics recent-list date header is Fri, 25 Dec 2026; the current daily result therefore uses that prior archive batch. Its verified papers' published timestamps fall before the signal file's start time, and the exact-range arXiv API query returned zero. This date-boundary discrepancy is unresolved.
- **Snapshot:** 2026-12-28T03:15:53Z.
- **Coverage:** arXiv Mathematics (`math.*`), including its mathematical subject classes. The full latest-date group in `https://arxiv.org/list/math/recent?skip=0&show=2000` was traversed: 524 entries. Eight selected records were verified against their canonical abstract pages; the arXiv HTML introductions and main-result statements were also inspected for the top three. All eight are v1 new submissions, not revisions.
- **Ranking basis:** the supplied signal file is the primary attention source, but it has `pool_size: 0`, `with_attention: 0`, and no candidates or per-paper scores. Source collection statuses are all marked `ok`; reported raw source counts are arXiv 0, Hugging Face 84, Hacker News 18, arXiv lookup 99, and Semantic Scholar 0. These aggregate counts cannot be attributed to the selected papers. Its configured weights are HF upvotes 3.0, HN points 1.5, HN comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. None of the selected paper placements uses a measured score; the shortlist is qualitative, based on concrete claims, hypotheses, cross-list relevance, and linked proof artifacts. A zero score or empty pool is not evidence of unimportance.
- **Source availability:** the signals file reports no source-status errors, but it supplies no candidate-level results. Semantic Scholar citation and influential-citation values are consequently unavailable for these selected papers. The configured `web_extract` backend could not retrieve pages; arXiv abstracts and HTML were fetched directly from arXiv over HTTPS instead.
- **Sources:** [arXiv Mathematics recent listing](https://arxiv.org/list/math/recent); the supplied signals JSON named above; the eight arXiv abstract pages linked in the entries. arXiv does not publish an official trending chart; this is neither a most-read nor most-downloaded ranking.