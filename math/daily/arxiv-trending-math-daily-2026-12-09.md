# arXiv Mathematics — 9 December 2026 announcement batch

Ten notable new papers span optimization, quantum algebra, metric geometry, combinatorics, probability, foliations, geometric measure theory, celestial mechanics, and spectral geometry. The recurring pattern is structure-sensitive mathematics: symmetry, algebraic constraints, and global geometry are used to obtain sharper comparisons, classifications, or counterexamples. Spoken agenda: start with a step-size result for random reshuffling, move through symmetry and algebra, then finish with geometric constructions and certified spectral results. This is an inferred ordering, not an official arXiv trending chart; the collector found no matched Hugging Face or Hacker News attention for this window, and Semantic Scholar citation data was unavailable, so popularity evidence for these very recent papers is limited.

## Top papers (ranked)

### 1. [Why and When Does Random Reshuffling Beat SGD?](https://arxiv.org/abs/2612.12053)
- **Abstract:** The paper analyzes expected update operators for random reshuffling versus with-replacement SGD, explaining RR's contraction mechanism and establishing an operator-norm comparison up to step sizes of order $1/\sqrt{n}$.
- **Authors:** Xingtu Liu
- **arXiv:** `2612.12053v1` (published 2026-12-07 20:35:19 UTC; categories: `stat.ML`, `cs.LG`, `math.CO`, `math.OC`, `math.ST`)
- **Evidence for ranking:** Collector score 1.00, its highest tier, derived entirely from four cross-lists (0.25 each); no candidate-level HF upvotes or HN points/comments were recorded. The mathematical case for placing it first is the abstract's concrete claimed resolution of a named open step-size-scale question, not observed readership.
- **Claimed result:** The author attributes RR's advantage to pairwise sample interactions that contract the expected update operator, and claims its norm is at most SGD's for $0\leq\alpha\lesssim1/\sqrt n$, settling the optimal scale in the RS-GD inequality posed as a COLT 2021 open problem.
- **Assumptions and setting:** The comparison is between expected update-operator norms; the paper motivates it using finite-sum quadratic objectives with positive-semidefinite component matrices bounded by the identity. The result concerns a step-size scale, not every training setup.
- **Caveat:** This operator-norm result should not be read as a universal end-to-end convergence advantage for arbitrary nonquadratic objectives or practical training pipelines.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Probability & statistics; Optimization & control; Machine learning theory

### 2. [RTT approach to shifted quantum affine algebras in super type A](https://arxiv.org/abs/2612.13601)
- **Abstract:** The authors establish an RTT realization for antidominantly shifted quantum affine superalgebras of type A and construct shifted Drinfeld-Jimbo coproducts.
- **Authors:** Kwing Lam Leung, Alexander Tsymbaliuk
- **arXiv:** `2612.13601v1` (published 2026-12-08 17:58:30 UTC; categories: `math.QA`, `hep-th`, `math-ph`, `math.RT`, `nlin.SI`)
- **Evidence for ranking:** Collector score 1.00, tied for the highest tier, derived entirely from four cross-lists (0.25 each); no candidate-level HF or HN attention was recorded. Its placement after the first entry is a tie-break based on the explicit realization and coproduct constructions claimed in the abstract, not a popularity distinction.
- **Claimed result:** The authors establish the RTT presentation in the stated super-type-A setting, extending a conjectural non-super result, and construct shifted Drinfeld-Jimbo coproducts by relating the Drinfeld and RTT presentations.
- **Assumptions and setting:** Quantum affine superalgebras of type A with antidominant shifts; the paper's results concern this algebraic setting and its associated shifted coproduct maps.
- **Caveat:** The claims are restricted to super type A and the specified shift conditions; they do not establish analogous results for all Lie superalgebra types or arbitrary shifts.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Algebra & number theory; Mathematical physics

### 3. [The $G$-Equivariant Gromov-Wasserstein distance](https://arxiv.org/abs/2612.13644)
- **Abstract:** The authors define a G-equivariant Gromov-Wasserstein distance by restricting couplings to those invariant under the diagonal group action, then establish metric properties, symmetry-sensitive lower bounds, and finite optimization formulations.
- **Authors:** Facundo Mémoli, Tom Needham, Trung Nghia Nguyen
- **arXiv:** `2612.13644v1` (published 2026-12-08 18:28:40 UTC; categories: `math.MG`, `cs.CG`, `cs.LG`, `stat.ML`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists (0.25 each), placing it in the next supplied score tier; no candidate-level HF/HN attention was recorded. The claim offers a concrete extension of a central metric-comparison framework that reaches computational geometry and learning categories.
- **Claimed result:** For $p\in[1,\infty]$, the authors claim attainment and metricity up to G-isomorphism for their symmetry-constrained distance, derive geometric/topological properties and symmetry-aware lower bounds, and give finite optimization formulations.
- **Assumptions and setting:** Metric-measure spaces carry a continuous action of a fixed topological group G and a G-invariant probability measure; admissible couplings must be invariant under the diagonal G-action.
- **Caveat:** The reported numerical illustration is for planar curves with different $C_2$ actions; it does not by itself establish practical performance across other groups or data.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Geometry & topology; Optimization & control

### 4. [The Sophie Taeuber-Arp Problem: Partitioning Hexagons into Non-Congruent Convex Polyiamonds](https://arxiv.org/abs/2612.12915)
- **Abstract:** The paper studies partitions of a triangular-lattice hexagon into pairwise non-congruent convex polyiamonds, ruling out perfect partitions with two, three, or four pieces and deriving Pell-equation criteria for some near-perfect cases.
- **Authors:** Érika Roldán
- **arXiv:** `2612.12915v1` (published 2026-12-08 10:50:41 UTC; categories: `math.CO`, `cs.DM`, `math.HO`, `math.NT`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists (0.25 each); no candidate-level HF/HN attention was recorded. The placement reflects both that supplied score tier and the abstract's explicit all-n exclusion for perfect partitions with two to four pieces.
- **Claimed result:** The author proves no perfect partition exists with two, three, or four pairwise non-congruent convex pieces for any side length; for three pieces, defect 3 occurs exactly under the stated Pell-equation condition, and exhaustive searches find no perfect partition for side lengths through 38.
- **Assumptions and setting:** The pieces are convex unions of unit triangles in a regular hexagon of side n on the triangular lattice; “defect” is the difference between the largest and smallest piece areas.
- **Caveat:** The no-perfect-partition search for all piece counts is finite (n≤38); the exact defect-3 characterization stated here is specifically for three pieces, not a full minimum-defect classification for every n and piece count.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Combinatorics & discrete mathematics; Algebra & number theory

### 5. [Group quasi-representations and stability](https://arxiv.org/abs/2612.12327)
- **Abstract:** For a countable discrete amenable group, the author proves a quantitative stabilization result for stably equivalent finite-dimensional quasi-representations, with an optimal dimension order proportional to $k/\eta$.
- **Authors:** Lily Zhang
- **arXiv:** `2612.12327v1` (published 2026-12-08 02:12:22 UTC; categories: `math.GR`, `math.FA`, `math.KT`, `math.OA`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists (0.25 each), with no candidate-level HF/HN attention recorded. The result gives an explicit quantitative bound and the abstract states its order is optimal when the test set is nontrivial.
- **Claimed result:** Given finite-set accuracy data and stable equivalence, the author claims one can add a common quasi-representation of dimension at most $Ck/\eta$ so the stabilized representations are unitarily close on $F_0^2$; the order is optimal for $F_0\ne\{e\}$.
- **Assumptions and setting:** The group Γ is countable, discrete, and amenable; the theorem fixes finite subsets and an accuracy tolerance, and applies to stably equivalent k-dimensional approximate representations.
- **Caveat:** The constants and enlarged finite set depend on the chosen finite-set and error parameters; the stated result is not a uniform bound independent of those choices.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Algebra & number theory; Geometry & topology

### 6. [Full conformal field theory of two-dimensional critical loop models](https://arxiv.org/abs/2612.13145)
- **Abstract:** The authors propose an exact formula for four-point bulk correlations in two-dimensional critical loop models and present algebraic and probabilistic derivations.
- **Authors:** Gefei Cai, Jesper Lykke Jacobsen, Shengzhi Jin, Paul Roux, Hubert Saleur et al.
- **arXiv:** `2612.13145v1` (published 2026-12-08 13:16:20 UTC; categories: `math-ph`, `cond-mat.stat-mech`, `hep-th`, `math.PR`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists (0.25 each), including a mathematics-probability cross-list; no candidate-level HF/HN attention was recorded. Its place reflects the supplied breadth signal and the paper's pairing of algebraic and probabilistic approaches, not measured popularity.
- **Claimed result:** The authors propose an exact four-point bulk-correlation formula for primary fields $V_{(r,s)}$, approached through affine Temperley-Lieb fusion/global symmetry and through conformal loop ensemble and Liouville theory.
- **Assumptions and setting:** Two-dimensional critical loop models; fields are indexed by the number of legs and a parameter describing diagonal fields or leg momentum, with the stated motivation including non-unitary random-geometry models.
- **Caveat:** The paper presents a four-point formula and argues that the approaches extend beyond its example; it does not claim a complete solution for all correlation functions.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Mathematical physics; Probability & statistics; Algebra & number theory

### 7. [Global stability of compact leaves of holomorphic foliations](https://arxiv.org/abs/2612.12205)
- **Abstract:** For codimension-two holomorphic foliations with compact leaves, the author finds an invariant compact analytic subset of codimension at most one on which the restricted foliation is stable, and also describes compact leaves in regular foliations on compact Kähler manifolds.
- **Authors:** Javier Ribón
- **arXiv:** `2612.12205v1` (published 2026-12-07 23:26:46 UTC; categories: `math.CV`, `math.AG`, `math.CA`, `math.DS`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists (0.25 each); no candidate-level HF/HN attention was recorded. The concrete invariant analytic-set result and its links to several complex-geometry categories support inclusion within that score tier.
- **Claimed result:** The author claims existence of a nontrivial invariant compact analytic subset V of codimension at most one whose restricted foliation is stable, and a countable analytic-set description of compact leaves for regular holomorphic foliations on compact Kähler manifolds.
- **Assumptions and setting:** The first theorem assumes a codimension-two holomorphic foliation on a complex manifold with compact leaves; the additional description assumes a regular foliation on a compact Kähler manifold.
- **Caveat:** Compactness of leaves and the stated codimension/Kähler hypotheses are essential to the reported conclusions; the abstract does not assert stability for arbitrary holomorphic foliations.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Geometry & topology

### 8. [Non-flat metric currents in Euclidean spaces](https://arxiv.org/abs/2612.13549)
- **Abstract:** The authors construct a metric 2-current in $\mathbb{R}^3$ that is not a flat chain and use it to disprove the flat-chain conjecture in every previously open dimension and degree range.
- **Authors:** Giovanni Alberti, Martina Bellettini, Andrea Marchese, Jakub Takáč
- **arXiv:** `2612.13549v1` (published 2026-12-08 17:23:02 UTC; categories: `math.AP`, `math.FA`, `math.MG`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists (0.25 each), with no candidate-level HF/HN attention recorded. An independent CVGMT preprint listing corroborates the paper's presence in the geometric-measure-theory community; this is publication/discovery context, not evidence of readership.
- **Claimed result:** The authors claim a counterexample in the case of metric 2-currents in $\mathbb{R}^3$, which yields a metric k-current in $\mathbb{R}^d$ that is not a flat chain for every $2\leq k<d$.
- **Assumptions and setting:** Metric currents in Euclidean spaces, in the intermediate-dimensional range $2\leq k<d$; the abstract says the construction reduces to the $k=2,d=3$ case.
- **Caveat:** This refutes the conjectured general property, but does not rule out positive flat-chain results under stronger regularity or other added hypotheses.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Geometry & topology; Analysis & PDE

### 9. [The figure eight is the unique action minimiser in its symmetry class](https://arxiv.org/abs/2612.12537)
- **Abstract:** In the equal-mass planar Newtonian three-body problem, the author proves that the figure-eight orbit is the unique action minimizer within its $D_6$ symmetry class, using a calibration and interval-arithmetic certificate.
- **Authors:** Oleksii Stavriianov
- **arXiv:** `2612.12537v1` (published 2026-12-08 06:13:37 UTC; categories: `math.DS`, `math-ph`, `math.CA`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists (0.25 each), with no candidate-level HF/HN attention recorded. The abstract reports resolution of a long-standing uniqueness question and links a checkable computer-assisted certificate; the latter supports verifiability, not popularity.
- **Claimed result:** The author claims the only minimizers are the figure eight and its images under plane isometries preserving the symmetry class, and that the minimizer is nondegenerate; finite interval-arithmetic inequalities are packaged in a certificate with code and logs linked by the paper.
- **Assumptions and setting:** Equal masses, Newtonian attraction, planar three-body motion, and loops in the figure-eight's $D_6$ symmetry class.
- **Caveat:** The theorem is limited to that symmetry class and those physical parameters; the certificate is an auditable computational component, not a substitute here for independently checking the proof.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Mathematical physics; Optimization & control

### 10. [First Eigenfunctions and Horizontal Heegaard Splittings of Brieskorn Homology Spheres](https://arxiv.org/abs/2612.13559)
- **Abstract:** For a specified curvature-normalized metric on hyperbolic-base Brieskorn homology spheres, the authors determine the first positive Laplace eigenvalue and eigenspace and identify the first eigenfunctions' nodal sets with horizontal Heegaard surfaces.
- **Authors:** Carlos A. Cadavid, Juan D. Vélez
- **arXiv:** `2612.13559v1` (published 2026-12-08 17:29:43 UTC; categories: `math.SP`, `math.DG`, `math.GT`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists (0.25 each); no candidate-level HF/HN attention was recorded. The explicit eigenvalue/eigenspace determination and the link between spectral nodal geometry and Heegaard splittings justify inclusion among notable entries in this lower score tier.
- **Claimed result:** The authors claim the first positive eigenvalue is $h+h^2$, with a two-dimensional real eigenspace, and identify nodal sets as horizontal Heegaard surfaces; they further claim strong irreducibility when $r>pq$.
- **Assumptions and setting:** Pairwise-coprime integers $2\leq p<q<r$ with hyperbolic base orbifold, using a fixed curvature-normalized locally homogeneous $\widetilde{SL_2(\mathbb{R})}$ metric; the spectral proof is analytic for $r\geq200$ and computer-assisted below that threshold.
- **Caveat:** The formula is for the specified metric and Brieskorn family; the range $r<200$ relies on computer-assisted certificates rather than a purely analytic argument.
- **Announcement type:** new submission, 2026-12-09 announcement batch
- **Themes:** Geometry & topology; Analysis & PDE; Numerical analysis & computation

## Trending Research Themes

- **Structure-preserving algebra and symmetry:** The RTT realization and shifted coproducts in Leung–Tsymbaliuk, the diagonal-action constraint in the equivariant Gromov-Wasserstein paper, and the algebraic/probabilistic pairing for loop-model correlations all retain underlying structure as part of the mathematical object rather than treating it as incidental.
- **Global geometry recovered from analytic or algebraic data:** Ribón's invariant analytic subsets for compact leaves, the metric-current counterexample, and Cadavid–Vélez's eigenfunction nodal sets connect local analytic constructions to global geometric or topological conclusions. These are adjacent outcomes, not one shared proof technique.
- **Sharp bounds and classification in discrete settings:** Liu's operator comparison, Roldán's defect/Pell conditions, and Zhang's optimal $k/\eta$ stability dimension illustrate quantitative thresholds or classifications, but arise from different methods and should not be read as a single field-wide trend.
- **Computer-assisted proof appears in selected geometry problems:** The figure-eight uniqueness result and Brieskorn spectral classification use interval-arithmetic or computational certificates; Roldán also reports finite exhaustive searches. This is a feature of these papers, not evidence of a broad shift across mathematics.

## Open Problems and Research Directions

- **Author-stated / paper scope:** Roldán gives an exact Pell-equation criterion for defect 3 with three pieces and finite searches through side length 38, while ruling out perfect partitions with two to four pieces. A follow-up, as synthesis, is to characterize minimum defect beyond those piece counts and beyond the searched side lengths; the finite search must not be mistaken for an all-n result.
- **Author-stated result with a natural boundary:** Liu says the result settles the optimal step-size scale for the RS-GD inequality. A useful next test is whether related operator comparisons yield guarantees for broader component losses or nonquadratic settings, without assuming that an operator-norm ordering alone implies practical speedups.
- **Synthesis from a counterexample:** Alberti, Bellettini, Marchese, and Takáč disprove the flat-chain conjecture for $2\leq k<d$. One follow-up is to identify regularity, boundary, or geometric hypotheses that restore flat-chain structure, and to test which part of their construction obstructs such positive theorems.
- **Synthesis from the stated CFT aim:** Cai et al. give a four-point formula and say the approaches advance general correlation functions. Extending the derivations to higher-point correlations and checking which steps persist across other non-unitary loop models would probe that scope.
- **Synthesis from the three-body theorem:** Stavriianov resolves uniqueness for the equal-mass Newtonian $D_6$ class. Extending the calibration/certificate framework to nearby mass ratios or other symmetry classes would test how much of the uniqueness mechanism is tied to the figure-eight setting.

## Takeaway

The strongest mathematical claims in this batch are specific: an operator-norm step-size result for random reshuffling, a counterexample to a conjecture about metric currents, and a certified uniqueness proof for the figure-eight minimizer. The available signals do not establish that these papers are broadly popular; this is a mathematically informed shortlist from a sparse, very recent attention window.

## Method and sources

- **Window:** Daily arXiv announcement batch from 2026-12-07 19:00:00 UTC through 2026-12-08 19:00:00 UTC; announced 2026-12-09 01:00:00 UTC. This is today's batch, not a prior batch. Signal snapshot generated 2026-12-09 08:44:16 UTC.
- **Coverage:** Core corpus `math.*`, retaining the specific primary and cross-list categories for selected papers. The collector reports 411 arXiv entries for the batch and 150 candidates in its signal pool; ten candidates were selected and their primary arXiv abstract records, version, publication/update date, author order, and categories were checked against arXiv's API/abstract pages. All ten are v1 new submissions, not revisions.
- **Inference:** The collector reports `with_attention: 0`. Hugging Face and Hacker News collectors completed, but no matching upvotes, points, or comments were attached to these candidates. Scores for the selected papers are supplied scores: 1.00 (four cross-lists), 0.75 (three cross-lists), or 0.50 (two cross-lists), with each cross-list contributing 0.25 and no social or citation component. These measure cross-category breadth in this pool, not popularity. Ties were ordered using the specificity of the claimed result and mathematical breadth, not author reputation. A title search found a CVGMT listing for the metric-current preprint, but this is not a readership metric. The recent-listing count is the collector's reported count; I did not independently re-page all 411 entries.
- **Source availability:** arXiv, Hugging Face, Hacker News, and arXiv lookup are marked `ok` in the supplied signals file. Semantic Scholar is marked unavailable in that file, so citation and influential-citation evidence could not be used; no citation totals are asserted. No journal references or DOIs were returned for these ten in the arXiv records checked.
- **Primary sources:** [arXiv Math recent listing](https://arxiv.org/list/math/recent); the ten linked arXiv abstract pages above; [CVGMT listing for Non-flat metric currents](https://cvgmt.sns.it/paper/8335/); supplied signal file `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-09.signals.json`.
