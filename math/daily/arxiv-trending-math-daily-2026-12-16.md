# arXiv mathematics — 16 December 2026 announcement batch

Six notable recent papers: the snapshot ranges from distribution-valued dependence models to combinatorial lower bounds, knot invariants, and classification results. A recurring feature of this small selection is sharp structural conclusions, not a shared technique. Spoken agenda: dependence, obstructions, invariants, and classifications. This is an inferred ordering, not an official arXiv trending chart; measured citation evidence is limited for papers this new, and the available attention signals are especially sparse.

## Top papers (ranked)

### 1. [Nonparametric Graphical Models for Distributional Random Objects](https://arxiv.org/abs/2612.23604)
- **Abstract:** The authors model nodes as random probability measures on function spaces and use a two-layer kernel approach to characterize and estimate additive conditional-dependence graphs.
- **Authors:** Dianjun Lin, Kuang-Yao Lee, Qi Zhang, Bing Li, Lingzhou Xue
- **arXiv:** `2612.23604v1` (published 2026-12-15 02:39:25 UTC; categories: `stat.ME` (primary), `cs.LG`, `math.ST`, `stat.AP`, `stat.ML`)
- **Evidence for ranking:** Candidate score 1.00, the highest in the pool; its four cross-lists contribute 1.00. No Hugging Face or Hacker News attention was recorded for this candidate. The Semantic Scholar citation source was unavailable for this run.
- **Claimed result:** The abstract claims that, under its assumptions, vanishing off-diagonal blocks of the mean additive precision operator characterize additive conditional independence, and reports estimation rates and graph-selection consistency as node count grows.
- **Assumptions and setting:** Distribution-valued nodes on function spaces, represented with a two-layer reproducing-kernel Hilbert-space construction; the characterization requires the paper's stated regularity assumptions.
- **Caveat:** This is additive conditional independence, not a claim about unrestricted conditional independence; the theorem depends on Assumptions 1–3. The paper also reports an application to one dataset, ADHD-200 rsfMRI.
- **Announcement type:** new submission, 2026-12-16 announcement batch
- **Themes:** Probability & statistics; Machine learning theory

### 2. [A negative answer to Linial and Nisan's adaptive approximate inclusion-exclusion question and a sharp threshold for model pool selection](https://arxiv.org/abs/2612.23797)
- **Abstract:** The authors give exponential worst-case query lower bounds for adaptive union estimation and show a matching threshold phenomenon for selecting between model pools under specified accuracy and query-access assumptions.
- **Authors:** Andrew Gao, William Gao
- **arXiv:** `2612.23797v1` (published 2026-12-15 05:53:10 UTC; categories: `cs.DS` (primary), `cs.CC`, `cs.LG`, `math.CO`)
- **Evidence for ranking:** Candidate score 0.75, with three cross-lists contributing 0.75; among the pool's tied candidates at this score, the stated negative answer and sharp threshold provide a concrete mathematical result. No Hugging Face or Hacker News attention was recorded for this candidate. The Semantic Scholar citation source was unavailable for this run.
- **Claimed result:** For `U=2^{ceil(sqrt(n))}`, relative-error `1/5` union estimation with success probability `2/3` needs `2^{Theta(sqrt(n))}` exact intersection queries in the worst case. In the paper's pool-selection model, any fixed additive tolerance below `1/2` can likewise require exponentially many queries; the fixed-error union lower bound has Lean 4 ancillary formalization.
- **Assumptions and setting:** Adaptive randomized algorithms query exact intersections of `n` sets. The pool result assumes every model has accuracy `1/2` and all pairwise outcome tables are known; it is a worst-case statement, not a claim about typical model pools.
- **Caveat:** The formalized result is the fixed-error union lower bound; the paper says its more general accuracy dependence and other results are proved in the text, not covered by that formalization.
- **Announcement type:** new submission, 2026-12-16 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Machine learning theory

### 3. [Ruling polynomials and Kauffman invariants of even-valent rigid-vertex spatial graphs](https://arxiv.org/abs/2612.23788)
- **Abstract:** The authors construct a two-variable Kauffman-type invariant for unframed rigid-vertex spatial graphs of every positive even valency and identify a coefficient with the ungraded ruling polynomial for a specified class of Legendrian fronts.
- **Authors:** Byung Hee An, Hyoungjun Kim
- **arXiv:** `2612.23788v1` (published 2026-12-15 05:45:17 UTC; categories: `math.GT` (primary), `math.CO`, `math.QA`, `math.SG`)
- **Evidence for ranking:** Candidate score 0.75, with three cross-lists contributing 0.75. The paper supplies a concrete invariant construction and a cross-link between spatial-graph skein theory and Legendrian ruling polynomials. No Hugging Face or Hacker News attention was recorded for this candidate. The Semantic Scholar citation source was unavailable for this run.
- **Claimed result:** The paper's Theorem 1.1 states that the shifted Kauffman evaluation is invariant under rigid-vertex Reidemeister moves RI–RV and, for the specified Legendrian graphs, its coefficient at the Rutherford degree bound equals the ungraded ruling polynomial.
- **Assumptions and setting:** Unframed rigid-vertex spatial graphs with positive even valencies; the coefficient identity is for closed Legendrian graphs whose vertices have types `(0, 2n_v)`.
- **Caveat:** The ruling-polynomial identity is not asserted for arbitrary vertex types, and the specified coefficient is zero when the degree bound is not sharp.
- **Announcement type:** new submission, 2026-12-16 announcement batch
- **Themes:** Geometry & topology; Combinatorics & discrete mathematics

### 4. [Cluster algebras and Jacobian algebras with dense g-fans](https://arxiv.org/abs/2612.24232)
- **Abstract:** The authors establish dense g-fans in specified exceptional types, complete a classification for skew-symmetrizable integer matrices using prior results, and describe the support closure for type X7.
- **Authors:** Toshiya Yurikusa
- **arXiv:** `2612.24232v1` (published 2026-12-15 11:04:00 UTC; categories: `math.CO` (primary), `math.RA`, `math.RT`)
- **Evidence for ranking:** Candidate score 0.50, with two cross-lists contributing 0.50. Its result completes a stated classification across cluster and associated Jacobian algebras. No Hugging Face or Hacker News attention was recorded for this candidate. The Semantic Scholar citation source was unavailable for this run.
- **Claimed result:** The abstract proves density for the listed exceptional types `G_2^(∗,+)`, `G_2^(∗,∗)`, `F_4^(∗,+)`, `F_4^(∗,∗)`, and `X_6`; combined with known results this completes the relevant classifications, while the support closure for each `X_7` quiver is a closed half-space.
- **Assumptions and setting:** Cluster algebras associated with skew-symmetrizable integer matrices, and finite-dimensional Jacobian algebras with non-degenerate potentials.
- **Caveat:** The completion explicitly uses known results in addition to this paper; the abstract does not claim a classification outside these specified classes.
- **Announcement type:** new submission, 2026-12-16 announcement batch
- **Themes:** Algebra & number theory; Combinatorics & discrete mathematics

### 5. [Generalized Mittag-Leffler conditions and vanishing of higher derived limits](https://arxiv.org/abs/2612.24255)
- **Abstract:** The authors define a hierarchy of generalized Mittag-Leffler conditions and characterize each condition by the vanishing of a higher derived limit after tensoring with every module, under a cofinality hypothesis.
- **Authors:** Chris Lambie-Hanson, Raúl Momblona Rodríguez
- **arXiv:** `2612.24255v1` (published 2026-12-15 11:19:04 UTC; categories: `math.LO` (primary), `math.AC`, `math.RA`)
- **Evidence for ranking:** Candidate score 0.50, with two cross-lists contributing 0.50. The paper links a hierarchy of algebraic conditions to higher derived-limit vanishing and reports an application answering a previously posed question. No Hugging Face or Hacker News attention was recorded for this candidate. The Semantic Scholar citation source was unavailable for this run.
- **Claimed result:** For finite `n` and inverse systems of modules indexed by a directed partial order of cofinality `aleph_n`, the paper proves `gML_n` holds exactly when `lim^(n+1)(A tensor E)=0` for every module `E`; it also answers a question about inverse systems arising from Thomason subsets and gives a combinatorial proof of Mitchell's cofinality theorem.
- **Assumptions and setting:** The equivalence is for module-valued inverse systems over directed partial orders of cofinality `aleph_n`, with the vanishing tested after tensoring by every module.
- **Caveat:** The equivalence is stated at those finite aleph-indexed cofinalities; it should not be read as a result for arbitrary indexing cofinalities or other categories.
- **Announcement type:** new submission, 2026-12-16 announcement batch
- **Themes:** Logic & foundations; Algebra & number theory

### 6. [Bipartite Turán numbers without asymptotic leading coefficients](https://arxiv.org/abs/2612.24129)
- **Abstract:** The authors disprove the Erdős–Simonovits asymptotic-leading-coefficient conjecture by constructing infinitely many bipartite graphs whose extremal-number ratio has order `n^(3/2)` but does not converge.
- **Authors:** Liying Kang, Yuanpei Wang, Xiamiao Zhao
- **arXiv:** `2612.24129v1` (published 2026-12-15 09:55:30 UTC; categories: `math.CO` (primary))
- **Evidence for ranking:** Candidate score 0.00 with no cross-list component or external-attention signal recorded; this is not evidence of unimportance. It is placed last because the measured pool score offers no attention basis for elevating it, while the authors' abstract states a concrete disproof of a longstanding conjecture. The Semantic Scholar citation source was unavailable for this run.
- **Claimed result:** The authors construct infinitely many 2-connected, 2-degenerate bipartite graphs `H` with `ex(n,H)=Theta(n^(3/2))` while `ex(n,H)/n^(3/2)` does not converge; they identify the exact limsup as `sqrt(3)/2` and characterize sequences attaining it asymptotically.
- **Assumptions and setting:** The counterexamples are an infinite family of 2-connected, 2-degenerate bipartite graphs; the construction disproves the conjecture's universal claim, not an asymptotic formula for every bipartite graph.
- **Caveat:** The abstract describes a family of counterexamples and does not imply that the ratio fails to converge for all bipartite forbidden graphs.
- **Announcement type:** new submission, 2026-12-16 announcement batch
- **Themes:** Combinatorics & discrete mathematics

## Trending Research Themes

- **Sharp structural conclusions, rather than a common technique:** The adaptive-query paper gives a worst-case lower bound and threshold (Gao & Gao); the cluster-algebra paper closes classifications in named classes (Yurikusa); the Turán paper gives a counterexample to a universal asymptotic claim (Kang, Wang & Zhao). This is a pattern among these selected papers, not evidence of a field-wide shift.
- **Graphs as mathematical objects, in distinct senses:** Lin et al. infer conditional-dependence graphs whose nodes are distributions; An & Kim define invariants of spatial graphs. These are separate methods and problems, not a shared graph-theoretic technique.
- **Algebraic structure and topology:** Yurikusa's g-fan classifications and Lambie-Hanson & Momblona Rodríguez's derived-limit criteria each connect algebraic structure to a classification or vanishing condition, but concern different objects and do not establish a common method.

## Open Problems and Research Directions

- **Reported scope / proposed extension — Lin et al.:** Their MAPO characterization assumes the paper's Assumptions 1–3. A concrete next check is which conditions can be weakened while preserving graph-selection consistency when both the number of nodes and within-distribution sampling grow.
- **Reported scope / proposed extension — An & Kim:** The ruling-polynomial coefficient statement is for vertices of types `(0, 2n_v)`. One follow-up is to test whether an analogous coefficient identity can be formulated for other vertex types or mixed types.
- **Reported scope / proposed extension — Lambie-Hanson & Momblona Rodríguez:** The equivalence uses module systems with cofinality `aleph_n` for finite `n`. Investigating what formulation, if any, persists for other cofinalities or other abelian categories would probe the theorem's boundary.
- **Open-ended follow-up — Kang, Wang & Zhao:** Their examples have a specified limsup and asymptotically maximizing sequences. A further analysis could determine the full set of subsequential limits of the normalized extremal number for these constructions, or identify graph restrictions that restore convergence. This is a proposed direction, not a problem asserted by the authors.

## Takeaway

This batch contains several crisp mathematical endpoints—new invariant and classification constructions alongside lower bounds and counterexamples—but the selected results span distinct subfields. Because no candidate had recorded HF/HN attention and Semantic Scholar citations were unavailable, this is best read as a signal-informed notable-paper scan, not a reliable measure of popularity.

## Method and sources

- **Window:** daily arXiv announcement batch dated 2026-12-16; first-submission window 2026-12-14 19:00 UTC through 2026-12-15 19:00 UTC; announcement at 2026-12-16 01:00 UTC. This uses the current batch, not a prior batch.
- **Snapshot:** signals file generated 2026-12-16 03:13:30 UTC.
- **Coverage:** arXiv Mathematics archive (`math.*`); candidate pool size 280, comprising the window listing plus candidate papers discussed on Hugging Face or Hacker News. The collector notes the pool is capped and may not be exhaustive for very large categories. Neighboring categories are retained only where the paper is cross-listed in math or has a central mathematical contribution.
- **Inference:** ordering starts from the supplied candidate scores. For selected candidates the nonzero score components were cross-lists only: 4 -> 1.00; 3 -> 0.75; 2 -> 0.50. The score is a log1p-damped weighted sum; for these entries it does not measure demonstrated readership. The ranking is called notable recent papers because external attention was sparse. A zero score means no external attention was found, not that a paper is unimportant. Semantic Scholar was unavailable for this run, so citation momentum and influential-citation corroboration could not be assessed. Candidate score values and cross-list counts are reported per paper.
- **Primary-page verification:** all six arXiv abstract pages were checked. For the leading three, the arXiv HTML full texts were also consulted for introduction and main-result statements; this was not a proof review. No independent expert discussion was used.
- **Sources:** supplied signals file `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-16.signals.json`; the six linked arXiv abstract pages and arXiv HTML full texts for `2612.23604v1`, `2612.23797v1`, and `2612.23788v1`.
