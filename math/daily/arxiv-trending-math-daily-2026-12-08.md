# Mathematics on arXiv — 8 December 2026

Latest announcement batch: 8 December 2026; 6 selected papers. This batch brings together sharp characterizations of nonlocal limits, dimension-efficient statistical estimation, and geometry-driven spectral results; the short agenda is analysis first, then learning and probability, then graph geometry. This is a notable-recent-papers selection rather than a popularity ranking: arXiv publishes no official trending chart, and the ordering is inferred from sparse signals, with no external attention or citation evidence found for these candidates and very recent work especially under-cited.

Window: 4 December 2026 19:00 UTC–7 December 2026 19:00 UTC. Announcement batch: 8 December 2026 01:00 UTC. Snapshot: 8 December 2026 03:10:06 UTC.

## Top papers (ranked)

### 1. [Necessary and sufficient conditions for the MS and BBM formulas in fractional Sobolev and Besov spaces](https://arxiv.org/abs/2612.08998)
- **Abstract:** The authors characterize nonnegative kernels yielding the Maz’ya–Shaposhnikova norm limit and a fixed-order Bourgain–Brezis–Mironescu seminorm limit across specified fractional Sobolev and Besov spaces, including the endpoint summability case.
- **Authors:** Elisa Davoli, Giovanni Di Fratta, Rossella Giorgio, Andrea Pinamonti
- **arXiv:** `2612.08998v1` (published 2026-12-05 15:58:15 UTC; categories: `math.FA`, `math.AP`, `math.CA`, `math.MG`, `math.PR`)
- **Evidence for ranking:** Highest candidate score, 1.00, entirely from four cross-lists (`math.AP`, `math.CA`, `math.MG`, `math.PR`); no Hugging Face or Hacker News attention signal was recorded for the pool.
- **Claimed result:** The authors give necessary-and-sufficient kernel conditions for both limits on the prescribed spaces, and characterize dependence on the Besov summability exponent, including q=∞ (arXiv abstract and introduction).
- **Assumptions and setting:** Nonnegative measurable kernel families on R^N; fractional Sobolev or Besov functions, with the fixed-order BBM analogue retaining its fractional order as the kernel varies.
- **Caveat:** The characterizations are specific to the function spaces, limit formulas, and kernel families considered; the paper does not claim a universal criterion independent of those choices.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Analysis & PDE

### 2. [A General Approach to Polynomial-Time Truncated Learning via Low-Degree Moments](https://arxiv.org/abs/2612.08812)
- **Abstract:** For estimating an unknown high-dimensional Gaussian from samples truncated to an unknown set, the authors use low-degree moments to obtain polynomial-time learning for broad polynomially described boundaries.
- **Authors:** Andor Vári-Kakas, Manuel Wiedmer
- **arXiv:** `2612.08812v1` (published 2026-12-05 11:51:50 UTC; categories: `math.ST`, `cs.DS`, `cs.LG`, `stat.ML`)
- **Evidence for ranking:** Score 0.75, entirely from three cross-lists (`cs.DS`, `cs.LG`, `stat.ML`); the result also gives explicit polynomial-time and sample lower-bound statements. No external-attention signal was recorded.
- **Claimed result:** If the truncation boundary lies in the zero set of a degree-k polynomial, the authors report a learning algorithm with runtime d^O(k)/ε² and an information-theoretic sample lower bound d^Ω(k) under degree-k polynomial threshold truncation (abstract; main results inspected).
- **Assumptions and setting:** Samples come from an unknown Gaussian N(μ,Σ) conditioned on an unknown truncation set; the stated complexity depends on a degree-k polynomial containing the set boundary.
- **Caveat:** The polynomial runtime is polynomial in dimension and accuracy for constant k; the degree dependence is exponential in k, and the result does not cover arbitrary unknown truncation sets.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Probability & statistics; Machine learning theory

### 3. [Lower-point-based and dimension-free mean squared errors estimators of derivatives with parametric convergence rates](https://arxiv.org/abs/2612.08867)
- **Abstract:** The paper constructs randomized, lower-query estimators for cross-partial derivatives and Hessians, claiming dimension-free mean-squared-error bounds and parametric convergence rates in regimes where derivative order is not close to ambient dimension.
- **Authors:** Matieyendou Lamboni
- **arXiv:** `2612.08867v1` (published 2026-12-05 13:19:10 UTC; categories: `math.ST`, `math.PR`, `stat.CO`, `stat.ME`)
- **Evidence for ranking:** Score 0.75, entirely from three cross-lists (`math.PR`, `stat.CO`, `stat.ME`); arXiv’s abstract and introduction state dimension-free bounds and sharpened upper bounds. No external-attention signal was recorded.
- **Claimed result:** The author proposes kernel-based estimators using any L≥1 randomized function queries and reports dimension-free MSEs with parametric rates, including for Hessian estimation (abstract and introduction).
- **Assumptions and setting:** Uses ℓ_p-spherically distributed random vectors, derivative-order kernels, and structural assumptions on the function; the stated dimension-free regimes require suitable p and derivative order |u|<d, particularly |u|≪d.
- **Caveat:** The stated benefits do not extend uniformly to derivative orders near d; the paper’s convergence analysis relies on structural assumptions and parameter choices described in its technical sections.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Probability & statistics; Numerical analysis & computation

### 4. [Minimax-Optimal Quantile Rank-Score Test Across Multiple Quantiles](https://arxiv.org/abs/2612.09067)
- **Abstract:** The authors construct a quantile rank-score test that balances power for common shifts and tail contrasts by minimizing worst-case asymptotic power loss over a working family of local alternatives.
- **Authors:** Roulan Jiang, Tianying Wang
- **arXiv:** `2612.09067v1` (published 2026-12-05 17:40:59 UTC; categories: `stat.ME`, `math.ST`, `stat.AP`, `stat.ML`)
- **Evidence for ranking:** Score 0.75, entirely from three cross-lists (`math.ST`, `stat.AP`, `stat.ML`); the abstract reports a closed-form minimax rule and analysis of 373,143 UK Biobank participants. No external-attention signal was recorded. Tied on score with papers ranked 2–3; ordering among ties reflects the specificity of the stated theoretical and empirical results, not measured popularity.
- **Claimed result:** Under a population orthogonality condition, the minimax problem reduces to a one-parameter rule determined by the two pure patterns; simulations and the UK Biobank analysis are reported by the authors (abstract).
- **Assumptions and setting:** A specified family of local alternatives varying signal strength and effect homogeneity, with power loss measured against an oracle; the closed-form reduction requires population orthogonality.
- **Caveat:** The minimax guarantee is relative to the paper’s working alternative family and asymptotic loss criterion; it is not a uniform guarantee over every possible phenotype-effect pattern.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Probability & statistics

### 5. [Character estimates in compact Lie groups and L^{q}-mixing of word measures](https://arxiv.org/abs/2612.09211)
- **Abstract:** The authors establish trace-dependent bounds on irreducible characters of compact classical Lie groups and apply them to mixing bounds for word measures and conjugacy-class random walks.
- **Authors:** Nir Avni, Itay Glazer, Peter Keevash, Noam Lifshitz
- **arXiv:** `2612.09211v1` (published 2026-12-05 22:07:56 UTC; categories: `math.GR`, `math.PR`, `math.RT`)
- **Evidence for ranking:** Score 0.50, entirely from two cross-lists (`math.PR`, `math.RT`); the abstract reports applications to L∞ and L¹ mixing and cutoff. No external-attention signal was recorded. Tied on score with paper 6; placement reflects the range of applications stated in the abstract, not measured popularity.
- **Claimed result:** The authors give uniform character bounds |ρ(g)|≤ρ(1)^(1−ε), with ε depending on |tr(g)|, and derive L∞ mixing time O(ℓ(w)²) when rank is sufficiently large in terms of the word; they also report an L¹ upper bound of 2 and cutoff (abstract).
- **Assumptions and setting:** Compact classical Lie groups and irreducible characters; the mixing-time conclusion is for compact connected simple Lie groups with rank sufficiently large relative to the nontrivial word.
- **Caveat:** The stated L∞ mixing bound has a rank condition depending on the word, so it is not presented as a uniform fixed-rank estimate for all words.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Algebra & number theory; Probability & statistics

### 6. [Canonical midsphere realizations, packing distortion, and spectral geometry of polyhedral graphs](https://arxiv.org/abs/2612.09205)
- **Abstract:** The author connects canonical circle-packing realizations of planar three-connected graphs with degree, distortion, and random-walk spectral properties, and reports formalized geometric constructions.
- **Authors:** P. Suárez-Serrato
- **arXiv:** `2612.09205v1` (published 2026-12-05 22:00:12 UTC; categories: `math.CO`, `math.MG`, `math.PR`)
- **Evidence for ranking:** Score 0.50, entirely from two cross-lists (`math.MG`, `math.PR`); the abstract reports bounds linking packing distortion to spectral gaps, and the arXiv entry links a formalization. No external-attention signal was recorded.
- **Claimed result:** For planar three-connected triangulations, the author proves bounded maximum degree alone gives a uniform bound on canonical circumradius, and relates packing distortion to conformal modulus, graph diameter, and simple-random-walk spectral gaps (abstract).
- **Assumptions and setting:** Centered canonical midsphere realization of planar three-connected graphs; the circumradius statement is specifically for planar three-connected triangulations.
- **Caveat:** The principal geometric and spectral conclusions concern planar three-connected graph classes and their canonical realizations, not arbitrary polyhedral graphs.
- **Announcement type:** new submission, 8 December 2026 batch
- **Themes:** Combinatorics & discrete mathematics; Geometry & topology; Probability & statistics

## Trending Research Themes

- **Characterizing what nonlocal energies recover:** Davoli et al. distinguish the kernel conditions for the MS norm limit from those for a fixed-order BBM seminorm limit, with Besov summability endpoints included. This is one selected analysis paper, so it is a focused signal rather than evidence of a field-wide shift.
- **High-dimensional statistical estimation with explicit efficiency regimes:** Vári-Kakas and Wiedmer use low-degree moments to learn Gaussian parameters under structured truncation, while Lamboni studies query-efficient derivative estimation with dimension-free MSE claims. Both papers make dimension and accuracy dependence explicit, but their algorithms and assumptions differ.
- **Geometry translated into stochastic behavior:** Suárez-Serrato relates circle-packing distortion to random-walk spectral gaps; Avni et al. turn compact-Lie-group character estimates into word-measure mixing bounds. These are distinct mechanisms, but each links structural geometry/algebra to quantitative mixing or spectral behavior.
- **Robust inference across effect shapes:** Jiang and Wang’s proposed minimax test balances common-shift and tail-contrast alternatives rather than optimizing for a single quantile pattern; this is an isolated selected signal, not evidence of a broad shift.

## Open Problems and Research Directions

- **Author-stated scope boundary:** Vári-Kakas and Wiedmer obtain d^O(k) runtime for boundaries contained in degree-k polynomial zero sets and a d^Ω(k) sample lower bound for polynomial-threshold truncations. A follow-up suggested by these results is to identify intermediate geometric complexity measures or boundary classes that improve runtime without contradicting the stated lower bound. (2612.08812)
- **Author-stated regime boundary:** Lamboni’s claimed dimension-free results apply when derivative order is not too close to dimension and require suitable distribution and function assumptions. A useful test is to map the transition as |u| approaches d and compare empirical error with the stated bounds across admissible p and L. (2612.08867)
- **Synthesis direction:** The kernel characterizations of Davoli et al. distinguish MS and fixed-order BBM limits and treat q=∞. It would be informative to test the criteria on anisotropic or multi-scale kernel families used in nonlocal models, carefully checking the exact space and endpoint hypotheses. (2612.08998)
- **Author-stated scope boundary:** Avni et al.’s L∞ mixing estimate assumes rank sufficiently large in terms of the word. Determining sharper dependence on word length or the rank threshold, and testing whether comparable bounds persist at fixed rank, are direct extensions of the stated result. (2612.09211)

## Takeaway

The strongest mathematical content in this batch is a set of explicit characterizations and complexity-dependent bounds, alongside applications that connect algebraic or geometric structure to mixing. The available attention data do not establish that any paper is popular: the ordering mainly reflects cross-list breadth, and the reported claims remain preprint results rather than independently assessed proofs.

## Method and sources

- **Window:** daily; 4 December 2026 19:00 UTC through 7 December 2026 19:00 UTC; latest announcement batch on 8 December 2026 at 01:00 UTC. This is the current batch, not a prior batch.
- **Snapshot:** 8 December 2026 03:10:06 UTC.
- **Coverage:** arXiv Mathematics archive (`math.*`), with neighboring areas included only where candidates were cross-listed in mathematics. The supplied signal file contained 241 candidates; the arXiv metadata lookup returned 171 records, and the file notes the pool may not be exhaustive for very large categories. The primary abstract pages for all six selected papers were verified.
- **Inference:** the collector found zero candidates with external attention (`with_attention: 0`). The selected papers’ available scores were solely cross-list components: 1.00 for four math cross-lists, 0.75 for three, and 0.50 for two. Equal-score placement uses the mathematical scope and explicit results described above as a tie-break, not as attention measurement. A zero score elsewhere in the candidate file is not treated as evidence of low importance. The attention-score ordering is therefore too sparse to support a popularity ranking.
- **Source availability:** arXiv recent-listing and metadata-lookup collectors completed; the metadata lookup returned 171 records. Hugging Face and Hacker News collectors ran, but no attention signal was recorded for the candidate pool. Semantic Scholar citation and influential-citation data were unavailable for this run, so no citation totals or momentum are reported.
- **Primary pages checked:** [2612.08998](https://arxiv.org/abs/2612.08998), [2612.08812](https://arxiv.org/abs/2612.08812), [2612.08867](https://arxiv.org/abs/2612.08867), [2612.09067](https://arxiv.org/abs/2612.09067), [2612.09211](https://arxiv.org/abs/2612.09211), [2612.09205](https://arxiv.org/abs/2612.09205). The introductions and main-result descriptions were inspected for the first three; no proofs were independently checked.
- **Signals file:** `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-08.signals.json`
