# Mathematics on arXiv — monthly window ending 2026-11-27

Eight notable recent papers, selected from the monthly candidate signals for the 2026-11-30 announcement batch. The strongest measured attention is around early-career mathematicians' perspectives on AI, followed by a foundations paper on Frege; the mathematical results span certified search, differential algebra, combinatorics, learning theory, and analysis. Spoken agenda: first the AI/community and logic conversation, then a set of explicit decision, certification, and stability results. This is an inferred ranking, not an official arXiv trending chart, and citation evidence for these very recent papers is limited.

## Top papers (ranked)

### 1. [Early Career Researcher Responses to AI in Math](https://arxiv.org/abs/2610.40584)
- **Abstract:** The authors report anonymous survey responses from more than 260 early-career mathematicians at nearly 60 institutions and at least five countries, using multiple-choice and free-response questions about AI in mathematics.
- **Authors:** Anna Brandenberger, Hanna Mularczyk, Dora Woodruff
- **arXiv:** `2610.40584v2` (published 2026-10-29T17:46:24Z; categories: `math.HO`)
- **Evidence for ranking:** Collector score 2.688, the highest among this report's selected papers, from Hacker News 5 points across 2 stories; 0 comments ([item](https://news.ycombinator.com/item?id=50330023)). The signal file records no cross-list. This is community discussion, not a citation or readership count.
- **Claimed result:** The authors present the survey responses and their organization; they explicitly describe the work as an informal temperature check, not a statistical estimate of what all mathematicians believe.
- **Assumptions and setting:** Anonymous voluntary online survey of graduate students and postdocs in mathematics or adjacent fields, distributed through colleagues, department lists, word of mouth, and conference/workshop chats; 260+ responses were collected in September–October 2026.
- **Caveat:** The authors say this is not rigorous scientific data collection, note possible selection and question-design biases, and caution against generalizing. Almost all responses predate the October 6 release of 700+ AI-generated problems; only about half of the free responses are included.
- **Announcement type:** revision (v2; first submitted 2026-10-29, revised 2026-11-04), announcement batch 2026-11-04.
- **Themes:** Mathematics community research

### 2. [Frege's logic in Grundgesetze is nonclassical](https://arxiv.org/abs/2611.19892)
- **Abstract:** The author constructs a nonstandard model for the horizontal in the first-order subsystem of Frege's Grundgesetze without value-ranges, then proves soundness and completeness for that fragment under a new semantics of boolean truncation.
- **Authors:** Bruno Bentzen
- **arXiv:** `2611.19892v1` (published 2026-11-15T09:15:50Z; categories: `math.HO`, `math.LO`)
- **Evidence for ranking:** Collector score 2.664, from Hacker News 4 points, 0 comments, 1 story ([item](https://news.ycombinator.com/item?id=50550443)), plus 1 cross-list; the arXiv page also gives a 2026 journal reference in Notre Dame Journal of Formal Logic. The external-attention evidence is modest.
- **Claimed result:** The author claims a countermodel confirming Landini's conjecture that a stated identity is unprovable in the subsystem, and soundness/completeness for the first-order fragment with respect to boolean-truncation semantics.
- **Assumptions and setting:** The result concerns the first-order fragment of Grundgesetze der Arithmetik with value-ranges omitted, and a formalization in which the horizontal is treated as a term-forming operator.
- **Caveat:** It does not establish the same semantics or conclusion for the full Grundgesetze system with value-ranges; that boundary matters when interpreting the broad title.
- **Announcement type:** new submission, announcement batch date not separately listed on the abstract page.
- **Themes:** Logic & foundations

### 3. [Certified pandigital approximations of π, γ, δ and e](https://arxiv.org/abs/2611.25358)
- **Abstract:** The author determines optimal digit-once expressions for π, γ, and δ through nine digits and for e through six, using exhaustive search backed by an independent rigorous certifier and public code and certificates.
- **Authors:** Daniel Bendjema Garcia
- **arXiv:** `2611.25358v2` (published 2026-11-19T01:56:42Z; categories: `math.NT`, `cs.MS`)
- **Evidence for ranking:** Collector score 1.983, comprising Hacker News 1 point and 1 comment (1 story; [item](https://news.ycombinator.com/item?id=50613260)) plus 1 cross-list. The paper also links public code, data, and certificates; v2 acknowledges an independent discovery of the optimal 1–9 π expression.
- **Claimed result:** The author claims optimality for every stated constant/digit range, with rigorous enclosures and exact arithmetic; the 1–9 π expression has error about 2.81×10⁻¹⁴.
- **Assumptions and setting:** Expressions use each digit 1,…,n exactly once, with the specified arithmetic operations, exponentiation, parentheses, and decimal point; a separate in-order variant is also treated. For e, the abstract's broad optimality range is n≤6.
- **Caveat:** For e beyond the stated general range, the paper proves optimality only within a specified natural family of power-tower identities; unrestricted optimality for those cases remains open.
- **Announcement type:** revision (v2; first submitted 2026-11-19, revised 2026-11-20), announcement batch date not separately listed on the abstract page.
- **Themes:** Algebra & number theory; Numerical analysis & computation

### 4. [The Ritt problem is decidable](https://arxiv.org/abs/2611.27008)
- **Abstract:** The authors give an affirmative solution to the Ritt problem, deciding containment questions for prime differential ideals and related computational differential-algebra problems.
- **Authors:** Jason Fang, James Freitag, Matthew Harrison-Trainor
- **arXiv:** `2611.27008v1` (published 2026-11-20T02:37:11Z; categories: `math.AC`, `math.CA`, `math.LO`)
- **Evidence for ranking:** Collector score 1.54: Hacker News 1 point (0 comments, 1 story; [item](https://news.ycombinator.com/item?id=50616812)) and 2 cross-lists. The monthly daily-edition rollup also records it once, at rank 9 on 2026-11-23; that is continuity evidence, not an input to this monthly ordering.
- **Claimed result:** The paper's Theorem 1.1 claims decidability, under its stated field assumptions, of primality and non-redundant prime decomposition for finitely generated radical differential ideals, recovery of generators from a characteristic set, and containment of prime differential ideals.
- **Assumptions and setting:** Computable ordinary differential fields of characteristic zero with a splitting algorithm; the proof uses differential specializations and model-theoretic results for nontrivially valued existentially closed monotone differential fields.
- **Caveat:** The authors say the current algorithm is impractical and give no bounds on its search times; one intermediate existence argument is ineffective. The paper also explicitly discloses that the argument was generated using ChatGPT-6 Astra, with the authors taking responsibility for correctness; this report has not independently checked the proof.
- **Announcement type:** new submission, announcement batch date not separately listed on the abstract page.
- **Themes:** Algebra & number theory; Logic & foundations

### 5. [Heap-type permutation generation with a prescribed final arrangement](https://arxiv.org/abs/2611.22780)
- **Abstract:** The author derives the net permutation of Heap's recursive calls and proves that any chosen order of items parked at the final position determines exactly one valid schedule, yielding cyclic and extremal variants.
- **Authors:** Luís M. S. Russo
- **arXiv:** `2611.22780v1` (published 2026-11-17T13:44:49Z; categories: `math.CO`, `cs.DM`, `cs.DS`)
- **Evidence for ranking:** Collector score 1.54: Hacker News 1 point (0 comments, 1 story) and 2 cross-lists. Software is archived with a DOI.
- **Claimed result:** The author gives a group-theoretic formula for the net permutation of a complete recursive call and a one-to-one correspondence between final-position orders and valid schedules; the even-size cyclic variant rotates by one position.
- **Assumptions and setting:** Heap-style enumeration lists permutations by a single swap between successive arrangements. The extremal construction is proved for n divisible by 4 and computer-verified for even n≤10,000.
- **Caveat:** The stated proof covers n divisible by 4 for the extremal construction; verification for other even sizes is computational rather than a general proof in the abstract.
- **Announcement type:** new submission, announcement batch date not separately listed on the abstract page.
- **Themes:** Combinatorics & discrete mathematics; Numerical analysis & computation

### 6. [Near-Quadratic Sample Compression for All VC Classes](https://arxiv.org/abs/2611.25011)
- **Abstract:** The authors prove the polynomial-size version of the sample-compression conjecture for binary concept classes of VC dimension d, by constructing a scheme of size O(d² log² d).
- **Authors:** Yang Cai, Vineet Gupta, Yanchen Jiang, Christopher Liaw, Aranyak Mehta et al.
- **arXiv:** `2611.25011v1` (published 2026-11-18T18:57:23Z; categories: `cs.LG`, `cs.AI`, `cs.DS`, `math.CO`, `stat.ML`)
- **Evidence for ranking:** Collector score 1.0, entirely from 4 cross-listed categories; no separate HF or HN attention value is attached to this candidate. The result itself addresses a longstanding conjecture, but that potential significance is not popularity evidence.
- **Claimed result:** The authors claim a sample compression scheme of size O(d² log² d) for every binary concept class with VC dimension d, proving the weaker polynomial-size conjecture.
- **Assumptions and setting:** Binary concept classes of finite VC dimension; the result is a combinatorial learning-theory bound, not a proof of the conjectured linear O(d) bound.
- **Caveat:** The original O(d) sample-compression conjecture remains unresolved; this paper proves only the weaker polynomial-size form.
- **Announcement type:** new submission, announcement batch date not separately listed on the abstract page.
- **Themes:** Machine learning theory; Combinatorics & discrete mathematics

### 7. [One-shot identification of analytic systems](https://arxiv.org/abs/2611.30470)
- **Abstract:** The authors characterize single-input identification of linearly parameterized analytic systems by injectivity of a finite-dimensional recovery map and show a zero-one dichotomy for degenerate inputs.
- **Authors:** Nicolas Boullé, Diana Halikias, Samuel E. Otto, Alex Townsend
- **arXiv:** `2611.30470v1` (published 2026-11-23T10:59:00Z; categories: `math.NA`, `cs.AI`, `cs.LG`, `math.DS`, `math.FA`)
- **Evidence for ranking:** Collector score 1.0, entirely from 4 cross-listed categories; the candidate carries no separate HF/HN attention value. The framework's breadth across numerical analysis, dynamical systems, and functional analysis supports its relevance, not a claim of measured popularity.
- **Claimed result:** The authors prove that coefficient recovery is possible exactly when the induced linear map is injective; otherwise either all admissible inputs are degenerate or the degenerate set is compactly slice-null and null under every nondegenerate Gaussian measure. They give applications to matrices, ODEs, and differential operators.
- **Assumptions and setting:** A finite dictionary of analytic operators and a linearly parameterized system observed through one input-solution pair; explicit degenerate-set descriptions are provided for several ODE/PDE classes.
- **Caveat:** The zero-one result is a structural dichotomy, not a guarantee that every system is identifiable; the paper gives explicit classifications only for selected system classes.
- **Announcement type:** new submission, announcement batch date not separately listed on the abstract page.
- **Themes:** Numerical analysis & computation; Machine learning theory

### 8. [Spectral characterizations of sub-Gaussian heat kernel bounds](https://arxiv.org/abs/2611.31712)
- **Abstract:** The authors give a planar counterexample to an eigenvalue-only heat-kernel criterion and characterize sub-Gaussian heat-kernel upper bounds using both Dirichlet eigenvalue scaling and first-eigenfunction control under geometric and Poincaré hypotheses.
- **Authors:** Phanuel Mariano, Jing Wang
- **arXiv:** `2611.31712v1` (published 2026-11-24T00:03:42Z; categories: `math.PR`, `math.AP`, `math.FA`, `math.MG`)
- **Evidence for ranking:** Collector score 0.75, entirely from 3 cross-lists; no separate HF/HN attention value is attached to this candidate. The monthly daily-edition rollup featured it at rank 1 on 2026-11-25, recorded here only as continuity evidence, not used to boost its monthly rank.
- **Claimed result:** The authors disprove the eigenvalue-only version of a proposed heat-kernel characterization and prove an alternative using the first Dirichlet eigenpair; under an elliptic Harnack inequality they also equate mean-exit-time and bottom-spectrum scales.
- **Assumptions and setting:** The stated equivalence assumes an unbounded proper geodesic Dirichlet space with volume doubling, reverse volume doubling, and a scale-rᵝ Poincaré inequality; additional claims use elliptic Harnack hypotheses.
- **Caveat:** The characterization depends on these geometric and analytic assumptions; the planar counterexample specifically shows that eigenvalue information alone is insufficient in general.
- **Announcement type:** new submission, announcement batch date not separately listed on the abstract page.
- **Themes:** Probability & statistics; Analysis & PDE; Geometry & topology

## Trending Research Themes

- **AI and mathematics as a community question:** The highest-scoring candidate is an early-career survey, while the Frege paper is about foundations and the Ritt paper explicitly discloses AI-generated argument development. These are related by the current AI-in-mathematics conversation, not by a shared mathematical method; the survey's convenience sample cannot stand for the whole profession.
- **From conjectural or qualitative questions to explicit certificates and procedures:** The pandigital paper certifies finite optima, Ritt et al. give a decision procedure, and the Heap paper makes the terminal permutation/schedule structure explicit. These are distinct results in number theory, differential algebra, and combinatorics; the common thread is explicit verification or construction, not evidence of a field-wide shift.
- **Structural bounds meet applications:** Sample compression translates VC dimension into a near-quadratic compression size, while one-shot identification turns analytic-system recovery into an injectivity question. Both bridge abstract structure and learning/system identification, but their settings and guarantees differ.
- **Analysis links spectra, geometry, and dynamics:** The heat-kernel paper couples spectral data to eigenfunction behavior and metric hypotheses; the Benjamin–Ono stability paper (covered in the daily rollup) uses integrability-derived conservation laws and a coercive Lyapunov functional. This is a small set of cross-area examples, not a claim of an archive-wide trend.

## Open Problems and Research Directions

- **Author-stated / reported:** The survey authors say the results are time-bound, nonrepresentative, and collected mostly before October 6, 2026. A follow-up could use a preregistered sampling frame and repeat measurements after later AI developments, testing which concerns change. ([2610.40584](https://arxiv.org/abs/2610.40584))
- **Scope boundary:** Bentzen treats the first-order fragment without value-ranges. Extending or comparing the boolean-truncation semantics with the full system that includes value-ranges would test how far the conclusion reaches. ([2611.19892](https://arxiv.org/abs/2611.19892))
- **Author-stated:** For e, unrestricted optimality beyond the certified general range remains open; the paper proves optimality only within a natural family of identities. A concrete next step is to search for and certify expressions outside that family. ([2611.25358](https://arxiv.org/abs/2611.25358))
- **Author-stated:** The Ritt decision algorithm has no useful complexity bounds in its current form, and the paper identifies making the intermediate-prime construction effective and extending from ordinary to partial differential cases as future work. ([2611.27008](https://arxiv.org/abs/2611.27008))
- **Author-reported boundary:** The extremal Heap variant is proved for n divisible by 4 but only computer-verified for the other even sizes up to 10,000. A uniform proof for all even n, or a counterexample beyond the tested range, would close that gap. ([2611.22780](https://arxiv.org/abs/2611.22780))
- **Author-stated:** The linear O(d) sample-compression conjecture remains open after the O(d² log² d) result. It is natural to investigate which additional structure on concept classes narrows that gap. ([2611.25011](https://arxiv.org/abs/2611.25011))
- **Synthesis:** One-shot identification leaves a useful boundary question: for which broader ODE/PDE operator families can the degenerate inputs be described explicitly, and can the recovery map's conditioning be quantified? ([2611.30470](https://arxiv.org/abs/2611.30470))
- **Synthesis:** Since eigenvalue scaling alone fails in the planar example, test whether the eigenfunction supremum-to-center condition can be weakened or replaced on spaces outside volume-doubling/Poincaré regimes. ([2611.31712](https://arxiv.org/abs/2611.31712))

## Notable shifts

The supplied rollup covers 19 daily editions dated 2026-11-02 through 2026-11-26 and records 165 distinct papers. Four entries recurred twice, all on 2026-11-22 and 2026-11-23: “Equivariant extension of I_N-finite tempered distributions on real flag varieties” (best rank 1 across its appearances), “On the interplay between the anisotropy and the regularity of the coefficients in non autonomous problems” (best rank 1), “Planar cut-and-project sets with interval windows are bi-Lipschitz equivalent to lattices” (best rank 2), and “The weighted fundamental lemma for non-split groups” (best rank 3). The rollup also shows that several papers were already prominent in daily editions: the Ritt paper appeared once (Nov 23, rank 9), the Benjamin–Ono stability paper once (Nov 22, rank 6; not in this ranked set), and the sub-Gaussian heat-kernel paper once (Nov 25, rank 1). Thus two of the eight papers ranked here were previously covered, while six do not appear in the supplied rollup. These daily appearances are continuity evidence only; this monthly ordering uses the monthly signal file.

## Takeaway

The measurable attention signal is thin and concentrated in community-facing discussion and a few HN-linked papers, while several mathematically strong-looking entries have only cross-listing scores. The window's clearest recurring story in this selected set is a spread of explicit results—certified optima, decidability, combinatorial structure, and spectral criteria—across quite different branches, with claims still requiring specialist proof review.

## Method and sources

- **Window:** monthly arXiv window from 2026-10-28T19:00:00Z through 2026-11-27T19:00:00Z, as specified in the supplied signals file; the file says the associated announcement was 2026-11-30. Snapshot used: 2026-11-30T03:24:21Z. The named report date is the window end date, 2026-11-27.
- **Coverage:** arXiv Mathematics (`math.*`) was the core scope; neighboring-category papers were kept only when cross-listed in math or centrally mathematical. The signals file reports an arXiv listing truncated at 5,000 entries for a window exceeding that size (candidate pool size 5,004), so this is not an exhaustive census. The 150 provided candidates were the starting pool; every selected abstract page was verified on arXiv. For the top three selected items, arXiv HTML was also read for the introduction/main-result context where practical; no proof has been independently verified.
- **Inference:** arXiv provides no official trend ranking. The collector score was used as a transparent attention signal, then concrete mathematical results, cross-field relevance, revisions, and recency informed ordering. Collector score components use `weight × ln(1+count)` for count-based signals and `0.25 × cross-list count`; weights are HF upvotes 3.0, HN points 1.5, HN comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. A score based only on cross-lists is not evidence of popularity or unimportance.
- **Sources:** supplied monthly signals `/home/yizhuan/.research/math/monthly/arxiv-trending-math-monthly-2026-11-27.signals.json`; supplied daily continuity rollup `/home/yizhuan/.research/math/monthly/arxiv-trending-math-monthly-2026-11-30.rollup.json`; selected arXiv abstract and HTML pages linked above; linked Hacker News items in the signal file. Hugging Face and Hacker News collectors reported available sources, but most selected candidates had no HF signal attached. Semantic Scholar was unavailable (HTTP 429), so citation and influential-citation evidence could not be used; that is missing evidence, not evidence of no attention. The configured `web_extract` backend was search-only, so arXiv pages were verified in the browser instead.
