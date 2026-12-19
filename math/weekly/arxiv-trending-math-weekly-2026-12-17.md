# arXiv Trending Mathematics — weekly window ending 2026-12-17

Ten notable papers from the mathematics archive and mathematics-cross-listed work cover public debate about AI in mathematics, equation-aware PDE learning, and results spanning operator theory, geometry, quantum algebra, probability, and combinatorics. The agenda: distinguish discussion momentum from mathematical results, then look at theorem-led bridges across fields. This is an inferred ordering, not an official arXiv trending chart; the window is recent enough that citation evidence is limited.

## Top papers (ranked)

### 1. [The Deterioration of Mathematics by Artificial Intelligence](https://arxiv.org/abs/2612.20301)
- **Abstract:** The author argues that AI use in mathematics creates serious pragmatic and moral problems and advocates rejecting it without exception.
- **Authors:** Jason Polak
- **arXiv:** `2612.20301v1` (published 2026-12-12 23:21:46 UTC; categories: `math.HO`)
- **Evidence for ranking:** Highest collector score in this pool, 3.178: Hacker News recorded 3 points and 2 comments across 2 stories (score components 2.079 and 1.099); no cross-listing. This is discussion momentum around an opinion essay, not evidence of mathematical consensus or result quality. [HN item](https://news.ycombinator.com/item?id=50904994).
- **Claimed result:** No theorem or mathematical result is claimed; the paper advances an argument about the effects of AI on mathematical work (arXiv abstract).
- **Assumptions and setting:** A perspective essay in the history and overview category, not a technical mathematics paper.
- **Caveat:** Its categorical position is an argument by the author, not a demonstrated result or a measured consensus of mathematicians.
- **Announcement type:** new submission, v1 first submitted 2026-12-12; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Logic & foundations

### 2. [Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806)
- **Abstract:** The authors introduce a JEPA-trained operator language model that maps text, sparse observations, or examples to solutions across 30 PDE families and uses classical solver refinement to reduce errors to solver precision.
- **Authors:** Juan Diego Toscano, Qile Jiang, George Em Karniadakis
- **arXiv:** `2612.22806v1` (published 2026-12-14 17:57:26 UTC; categories: `cs.LG`, `cs.AI`, `math.NA`, `physics.comp-ph`)
- **Evidence for ranking:** Collector score 2.398: 2 Hacker News points (1.648 score component) plus 3 cross-lists (0.750); one HN story and no comments. The cross-listing spans numerical analysis and computational physics. [HN item](https://news.ycombinator.com/item?id=50909635).
- **Claimed result:** The authors report a shared latent representation for 30 PDE families and a predictor-corrector method; their paper reports median in-context errors of 1.9% in-distribution and 3.4% out-of-distribution before refinement, with refinement near solver precision (paper, Introduction and Results).
- **Assumptions and setting:** Tests cover the authors' selected PDE families from 1D to 3D; the model is trained on example solutions, and its refinement uses the identified equation and a classical solver.
- **Caveat:** The authors explicitly say OLM is limited to its training families and inherits spectral-method limitations, including shocks and costly representations of complex systems; extending its family coverage is future work (paper, Discussion).
- **Announcement type:** new submission, v1 first submitted 2026-12-14; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Numerical analysis & computation; Analysis & PDE; Machine learning theory

### 3. [A motivated explanation of the negative solution to the invariant subspace problem](https://arxiv.org/abs/2612.21477)
- **Abstract:** The note explains the intuition and strategic choices in a recent construction of a bounded Hilbert-space operator with no non-trivial closed invariant subspaces.
- **Authors:** Terence Tao
- **arXiv:** `2612.21477v1` (published 2026-12-14 04:41:28 UTC; categories: `math.FA`)
- **Evidence for ranking:** Collector score 2.079, entirely from 3 Hacker News points (one story; no comments; score component 2.079); no cross-listing. This is independent discussion evidence, but the score measures attention rather than mathematical validation. [HN item](https://news.ycombinator.com/item?id=50916186).
- **Claimed result:** The note presents the cited negative solution: there exists a bounded operator on a complex Hilbert space of dimension greater than one with no non-trivial closed invariant subspace (paper, Introduction, Theorem 1.1); the present note's contribution is an explanation of its construction.
- **Assumptions and setting:** The discussion takes Hilbert spaces to be complex and separable; the cited counterexample is infinite-dimensional.
- **Caveat:** This is an explanatory note relying on a separately cited construction; this report has not independently checked that construction's proof.
- **Announcement type:** new submission, v1 first submitted 2026-12-14; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Analysis & PDE; Logic & foundations

### 4. [Fundamentals of Topological Deep Learning: Domains, Operators, and Architectures](https://arxiv.org/abs/2612.26624)
- **Abstract:** This book frames topological deep learning around three coupled elements: higher-order computational domains, signals or cochains on their cells, and operators that propagate those signals along incidences.
- **Authors:** Mustafa Hajij, Vincent P. Grande, Theodore Papamarkou, Tolga Birdal, Michael T. Schaub
- **arXiv:** `2612.26624v1` (published 2026-12-16 14:14:58 UTC; categories: `cs.LG`, `cs.CV`, `cs.SI`, `math.AT`, `stat.ML`)
- **Evidence for ranking:** Collector score 2.040: 1 Hacker News point (1.040 component) and 4 cross-lists (1.000); one HN story and no comments. The mathematics cross-list is algebraic topology. [HN item](https://news.ycombinator.com/item?id=50954196).
- **Claimed result:** The authors organize topological deep learning as a common mathematical framework of domains, cell-level signals, and incidence-aware operators (arXiv abstract); this is a foundations/book contribution rather than a single new theorem.
- **Assumptions and setting:** The framework concerns representation learning on domains with higher-order relational and topological structure.
- **Caveat:** The abstract establishes a conceptual framework; it does not itself claim a general performance theorem for all architectures or tasks.
- **Announcement type:** new submission, v1 first submitted 2026-12-16; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Geometry & topology; Machine learning theory

### 5. [Oracularized Quantum Isomorphism and Homomorphism Counts from String Graphs](https://arxiv.org/abs/2612.25378)
- **Abstract:** The authors characterize perfect strategies for an edge-and-vertex-query quantum isomorphism game by homomorphism counts from string graphs, prove undecidability, and establish strict separations from classical and ordinary quantum isomorphism.
- **Authors:** Prem Nigam Kar, Amin Karamlou, Nihil Shah, Peter Zeman
- **arXiv:** `2612.25378v1` (published 2026-12-15 19:23:34 UTC; categories: `quant-ph`, `cs.CC`, `math.CO`, `math.OA`, `math.QA`)
- **Evidence for ranking:** Collector score 1.000, solely from 4 cross-lists (0.25 each); no Hacker News attention was recorded. The paper connects combinatorics, operator algebras, and quantum algebra, and its abstract states concrete characterization and undecidability results.
- **Claimed result:** For finite graphs, the authors prove that a perfect commuting-operator strategy for the oracularized game is equivalent to equal homomorphism counts from every string graph; they also prove undecidability in both finite-dimensional tensor-product and commuting-operator frameworks (arXiv abstract).
- **Assumptions and setting:** The characterization concerns the oracularized game, where players may be asked about edges as well as vertices; it is distinct from the standard graph-isomorphism game.
- **Caveat:** These results are specific to the paper's oracularized variant and stated quantum frameworks; they should not be read as a characterization of ordinary graph isomorphism.
- **Announcement type:** new submission, v1 first submitted 2026-12-15; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Combinatorics & discrete mathematics; Mathematical physics; Algebra & number theory

### 6. [Contractive orbit closures and the classification of totally geodesic submanifolds of Teichmuller space](https://arxiv.org/abs/2612.29359)
- **Abstract:** The authors construct four primitive rank-two orbit closures and classify totally geodesic submanifolds of Teichmuller space and invariant subvarieties in specified principal strata.
- **Authors:** Paul Apisa, Longsong Jia
- **arXiv:** `2612.29359v1` (published 2026-12-17 18:41:27 UTC; categories: `math.GT`, `math.AG`, `math.CV`, `math.DG`, `math.DS`)
- **Evidence for ranking:** Collector score 1.000, solely from 4 cross-lists (0.25 each), across five geometry, dynamics, and complex/algebraic categories; no external HN attention was recorded. The abstract states new constructions and classifications.
- **Claimed result:** The authors claim the four constructions and classifications stated in the abstract, including invariant subvarieties in principal strata of abelian and quadratic differentials of rank at least two.
- **Assumptions and setting:** The invariant-subvariety classification is restricted to principal strata and rank at least two; the paper also classifies totally geodesic submanifolds of Teichmuller space.
- **Caveat:** The abstract's invariant-subvariety result does not cover lower-rank cases or non-principal strata.
- **Announcement type:** new submission, v1 first submitted 2026-12-17; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Geometry & topology

### 7. [Screening operators and Lie algebra symmetry of q-characters](https://arxiv.org/abs/2612.29346)
- **Abstract:** For a simply-laced quantum affine algebra, the authors extend screening operators to a Grothendieck ring, prove Serre relations, and describe a representation ring as invariants of the resulting action.
- **Authors:** Edward Frenkel, David Hernandez
- **arXiv:** `2612.29346v1` (published 2026-12-17 18:35:17 UTC; categories: `math.QA`, `hep-th`, `math-ph`, `math.RT`, `nlin.SI`)
- **Evidence for ranking:** Collector score 1.000, solely from 4 cross-lists (0.25 each), linking quantum algebra and representation theory with mathematical physics; no external HN attention was recorded. The abstract gives an explicit algebraic result and a conjecture.
- **Claimed result:** The authors prove the screening operators satisfy the Serre relations for the nilpotent Lie subalgebra of g, define a Borel-subalgebra action on K_0(O), and describe the finite-dimensional representation Grothendieck ring as its invariants (arXiv abstract).
- **Assumptions and setting:** The proved construction is for simply-laced quantum affine algebras and the stated category O; the paper separately formulates a conjecture for the non-simply-laced case.
- **Caveat:** The non-simply-laced extension is a conjecture, not part of the proved result in the abstract.
- **Announcement type:** new submission, v1 first submitted 2026-12-17; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Algebra & number theory; Mathematical physics

### 8. [Continuous non-invertible symmetries in the Potts model](https://arxiv.org/abs/2612.29417)
- **Abstract:** The authors construct continuous families of non-invertible symmetries for the one-dimensional quantum Q-state Potts model when Q is at least four, including away from criticality and with disorder, and use them to show Hilbert-space fragmentation for Q at least five.
- **Authors:** Arkya Chatterjee, Nathanan Tantivasadakarn
- **arXiv:** `2612.29417v1` (published 2026-12-17 18:57:02 UTC; categories: `cond-mat.str-el`, `cond-mat.stat-mech`, `hep-th`, `math.QA`, `quant-ph`)
- **Evidence for ranking:** Collector score 1.000, solely from 4 cross-lists (0.25 each), including quantum algebra and quantum physics; no external HN attention was recorded. The stated symmetry and fragmentation results are concrete mathematical-physics claims.
- **Claimed result:** The authors say quantum permutation groups produce continuous non-invertible symmetries commuting with the Hamiltonian for Q≥4 and reveal Hilbert-space fragmentation for Q≥5 (arXiv abstract).
- **Assumptions and setting:** The result concerns the 1+1D Q-state Potts model, with the stated thresholds on Q; the authors claim the symmetries persist away from criticality and in disorder.
- **Caveat:** The thresholds and symmetry statements are model-specific and do not assert fragmentation for Q=4.
- **Announcement type:** new submission, v1 first submitted 2026-12-17; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Mathematical physics; Algebra & number theory

### 9. [Nonparametric Graphical Models for Distributional Random Objects](https://arxiv.org/abs/2612.23604)
- **Abstract:** The authors propose a kernel-based graphical model whose nodes are random probability measures on function spaces and establish conditions under which a mean additive precision operator encodes conditional independence.
- **Authors:** Dianjun Lin, Kuang-Yao Lee, Qi Zhang, Bing Li, Lingzhou Xue
- **arXiv:** `2612.23604v1` (published 2026-12-15 02:39:25 UTC; categories: `stat.ME`, `cs.LG`, `math.ST`, `stat.AP`, `stat.ML`)
- **Evidence for ranking:** Collector score 1.000, solely from 4 cross-lists (0.25 each), including statistics theory and machine learning; no external HN attention was recorded. Its stated operator characterization and consistency results make it a mathematically substantive cross-listed entry.
- **Claimed result:** The authors introduce DASG and MAPO, state that vanishing off-diagonal blocks characterize additive conditional independence under suitable conditions, and report uniform error bounds, convergence, and graph-selection consistency (arXiv abstract).
- **Assumptions and setting:** Nodes are distribution-valued random objects on function spaces; the results rely on the abstract's unspecified “suitable conditions” and account for between-subject and within-distribution sampling.
- **Caveat:** The assumptions behind the guarantees require the paper's technical conditions; the reported application is one ADHD-200 rsfMRI dataset, not evidence of broad clinical validation.
- **Announcement type:** new submission, v1 first submitted 2026-12-15; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Probability & statistics; Machine learning theory

### 10. [Gilbreath's conjecture for a sieved random set: Granville's model](https://arxiv.org/abs/2612.17568)
- **Abstract:** The authors prove almost surely that a Gilbreath-type property holds for gaps in a random set following Granville's sieve-refined model, with an eventual interval of admissible gap values.
- **Authors:** Miguel Esteban Perez Ibarra, Jaziel Flores Rodriguez
- **arXiv:** `2612.17568v1` (published 2026-12-10 19:13:48 UTC; categories: `math.PR`, `math.CO`, `math.MG`, `math.NT`)
- **Evidence for ranking:** Collector score 0.750, solely from 3 cross-lists (0.25 each), across probability, combinatorics, metric geometry, and number theory; no external HN attention was recorded. The paper extends a stated earlier random-model result to a more structured sieve model.
- **Claimed result:** In the dyadic specification of Granville's model, started at the first block sieved by 2, the authors prove almost surely that, eventually, gap values preserving the next diagonal entry in {0,1} form a full interval [0, σ_n+1], with σ_n≥c n/log n (arXiv abstract).
- **Assumptions and setting:** This is a theorem for a single random set in the stated Granville-type model, not a theorem about the actual prime sequence.
- **Caveat:** The conclusion is model-specific; its almost-sure statement does not settle Gilbreath's conjecture for primes.
- **Announcement type:** new submission, v1 first submitted 2026-12-10; per-paper announcement-batch date not shown on the abstract page.
- **Themes:** Probability & statistics; Combinatorics & discrete mathematics; Algebra & number theory

## Trending Research Themes

- **Learning operators rather than only fitting outputs:** The OLM paper combines latent equation identification with classical numerical refinement; the topological deep-learning book instead organizes learning on higher-order domains through cell signals and incidence operators. This is a modest, cross-listed bridge between numerical analysis, topology, and machine learning, not evidence of a field-wide shift.
- **Algebraic structures as classification or recognition tools:** Screening operators link quantum affine algebras to Lie algebra actions, while the Potts-model paper uses quantum permutation groups to expose non-invertible symmetries; the string-graph paper turns homomorphism counts into a characterization of a quantum game. These are separate results, but all make hidden structure explicit through operators, symmetries, or invariants.
- **Classification and probability give complementary forms of structure:** The Teichmuller-space paper claims geometric classifications; the Granville-model paper proves an almost-sure pattern under a sieve-conditioned random model; the distributional graphical-model paper gives conditional-independence and recovery guarantees under assumptions. These are distinct techniques rather than a shared method.
- **Attention around AI is not the same as a mathematical trend:** The two highest-attention AI-related items include an opinion essay and a PDE-learning study; the topological deep-learning book supplies another math-cross-listed learning framework. Hacker News activity is evidence of discussion, not expert validation.

## Open Problems and Research Directions

- **Author-stated open problem:** Frenkel and Hernandez formulate a conjecture extending their screening-operator action to the non-simply-laced case. A direct follow-up is to identify which Serre-type relations and invariant descriptions survive outside the simply-laced setting. [2612.29346](https://arxiv.org/abs/2612.29346)
- **Author-stated limitation and proposed direction:** Toscano, Jiang, and Karniadakis say OLM is limited to its training families and note spectral representations struggle with shocks and complex systems; they identify other bases, such as piecewise polynomials, and broader equation coverage as future work. Tests on held-out families and non-smooth solutions would probe those limits. [2612.22806](https://arxiv.org/abs/2612.22806)
- **Boundary-case direction (synthesis):** Apisa and Jia's invariant-subvariety classification is for principal strata and rank at least two. Extending the analysis to lower rank or non-principal strata would test which parts of the classification depend on those hypotheses. [2612.29359](https://arxiv.org/abs/2612.29359)
- **Model-scope direction (synthesis):** The Gilbreath result is almost sure within one Granville-type random model. Comparing variants of the sieve specification or deriving sharper finite-n probabilities could clarify which features drive the interval conclusion; this would still not by itself prove the conjecture for primes. [2612.17568](https://arxiv.org/abs/2612.17568)
- **Assumption audit (synthesis):** The DASG paper states its operator characterization under suitable conditions. Checking how the graph-recovery guarantees behave as within-distribution sampling becomes sparse, or when node distributions are misspecified, would make the scope of those assumptions more concrete. [2612.23604](https://arxiv.org/abs/2612.23604)

## Notable shifts

The daily editions in the supplied roll-up had already covered two of these ten picks: “Gilbreath's conjecture for a sieved random set: Granville's model” appeared on 2026-12-14 (best daily rank 1), and “Nonparametric Graphical Models for Distributional Random Objects” on 2026-12-16 (best daily rank 1). Neither recurred in another daily edition; no selected paper appeared more than once in the roll-up. The other eight selected papers were not listed there. This is continuity evidence only; the weekly ordering above uses the weekly signal pool.

## Takeaway

The clearest attention is concentrated on AI's role in mathematics and an equation-aware PDE model, while the strongest technical variety lies in geometry, algebra, mathematical physics, and probabilistic structure. Much of the lower ranking is driven only by cross-listing because independent attention and citation evidence are sparse; treat the ordering as a useful shortlist, not a popularity census or an endorsement of the preprints' proofs.

## Method and sources

- **Window:** 2026-12-10 19:00:00 UTC through 2026-12-17 19:00:00 UTC, from the supplied weekly signals file. The latest arXiv announcement batch in that file was announced 2026-12-18 01:00:00 UTC (batch date 2026-12-18); this report uses the full weekly window, not only that final batch. Snapshot: 2026-12-19 02:21:20 UTC.
- **Coverage:** arXiv Mathematics archive (`math.*`) and cross-listed neighboring papers only when they include a `math.*` category. The signals collector reports 3,053 arXiv records in the pool window and 150 candidates with ranking metadata; all ten selected abstract pages were checked directly on arXiv. This is a ranked selection, not a claim to represent all mathematical work in the 3,053 records.
- **Inference:** Started from the supplied candidate scores and components. Ranking used external Hacker News points/comments when present, cross-listing, and the specificity of the claimed mathematical result as a significance signal; recency only broke ties. Scores are the collector's weighted signal values, not a new score devised here: the supplied weights are HF upvotes 3.0, HN points 1.5, HN comments 1.0, citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. A zero or cross-list-only score does not imply a paper is unimportant. Semantic Scholar citation data and Hugging Face upvotes were unavailable in the supplied collection (both source statuses were errors); no citation comparisons are made. Hacker News and arXiv collection sources were marked available.
- **Verification:** arXiv abstract metadata and author order were checked for each selected paper. The introductions and results sections were inspected for the PDE paper and the invariant-subspace explanatory note; selected reported claims are attributed to their authors. No proof was independently verified. arXiv abstract extraction through the configured web-extraction service was unavailable, so direct browser access to the arXiv abstract pages was used instead.
- **Continuity:** The supplied daily roll-up spans editions dated 2026-12-14, 15, 16, and 18. It records the two prior daily appearances reported above, each once.
- **Sources:** [arXiv Mathematics recent listing](https://arxiv.org/list/math/recent); the ten linked arXiv abstract pages above; supplied signal file `arxiv-trending-math-weekly-2026-12-17.signals.json`; supplied daily roll-up `arxiv-trending-math-weekly-2026-12-19.rollup.json`; linked Hacker News items for ranks 1–4. arXiv supplies no official trending chart, and recent-paper citation evidence is limited.
