# arXiv Trending Physics — Week ending 2026-12-31

Window: 2026-12-24 19:00 UTC to 2026-12-31 19:00 UTC; arXiv announced this weekly window at 2027-01-01 01:00 UTC. Snapshot: 2027-01-02 02:27:05 UTC.

Nine selected papers trace a varied week: automated discovery from physical equations, quantum and integrable structure, and computational or hardware approaches to QCD, collisions, and photonic computing. The agenda: start with an autonomous question-finding engine, move through quantum theory and nucleon structure, then close on collision modeling and photonic hardware. This is an inferred ordering, not an official arXiv trending chart; evidence is sparse and citation signals were unavailable, so very recent work has little time to accumulate measurable citations.

## Top papers (ranked)

### 1. [An engine that derives its own scientific questions](https://arxiv.org/abs/2612.47516)
- **Abstract:** The authors present a deterministic engine that derives new questions from failures or gaps in laws obtained from governing equations, then tests resulting predictions against numerical solutions of those equations.
- **Authors:** Vladimir A. Baulin
- **arXiv:** `2612.47516v1` (published 2026-12-30T00:31:14Z; categories: `cs.AI`, `cond-mat.soft`)
- **Evidence for ranking:** Highest collected score, 1.29: one Hacker News story with 1 point and 0 comments (HN component 1.04), plus one physics cross-list (0.25). This is the only candidate in the pool with an external discussion signal; the small point count is weak attention, not broad popularity.
- **Claimed result:** Baulin reports 1,804 numerical forecasts confirmed across parameter points and examples in reaction-diffusion patterns, driven circuits, and other nonlinear systems; the engine uses failure conditions to formulate follow-up questions.
- **Evidence type:** Computational; symbolic derivations and numerical solutions of full nonlinear equations, including reaction-diffusion, circuit, population, and neuron models.
- **Caveat:** The tests are computational checks against the modeled equations, not independent physical experiments; the paper's examples do not establish generality across scientific fields or real-world measurement pipelines.
- **Announcement type:** new submission
- **Themes:** Computational & data methods

### 2. [Second moments of the nucleon helicity PDF from lattice QCD in the continuum limit](https://arxiv.org/abs/2612.48279)
- **Abstract:** The authors calculate second moments of nucleon helicity parton distributions from four physical-pion-mass lattice-QCD ensembles and extrapolate directly to the continuum.
- **Authors:** Constantia Alexandrou, Simone Bacchio, Priyajit Jana, Giannis Koutsou, Yan Li, Gregoris Spanoudes
- **arXiv:** `2612.48279v1` (published 2026-12-30T11:38:17Z; categories: `hep-lat`, `hep-ex`, `hep-ph`, `nucl-ex`, `nucl-th`)
- **Evidence for ranking:** Score 1.00, entirely from four cross-lists (0.25 each); no citation or social-attention signal was available. Among tied candidates, its concrete continuum-limit QCD result and reported statistical/systematic uncertainties made it a strong representative result. The supplied daily rollup also placed it at rank 1 on 2026-12-31.
- **Claimed result:** Alexandrou et al. report isovector and isoscalar moments of 0.1874(80)(60) and 0.1187(73)(50), respectively, in the MS-bar scheme at 2 GeV; strange and charm moments are consistent with zero.
- **Evidence type:** Computational; lattice-QCD matrix elements from four Nf=2+1+1 twisted-mass ensembles with lattice spacings about 0.05–0.08 fm, followed by continuum extrapolation.
- **Caveat:** The quoted errors include statistical and excited-state-analysis systematics; continuum model averaging and the assumed control of finite-volume effects remain relevant, and this is a numerical calculation rather than a direct measurement of the PDFs.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics

### 3. [Characterization of additive quantum Rényi divergences](https://arxiv.org/abs/2612.50025)
- **Abstract:** For faithful finite-dimensional quantum states, the paper characterizes additive extensions of classical Rényi divergence that are monotone under quantum channels, without assuming continuity.
- **Authors:** Pratik Roy
- **arXiv:** `2612.50025v1` (published 2026-12-31T07:59:52Z; categories: `quant-ph`, `cs.IT`, `hep-th`, `math-ph`, `math.FA`)
- **Evidence for ranking:** Score 1.00 from four cross-lists; no citation or social-attention signal was available. It was the newest submission in the tied group and the rollup shows one daily appearance, at rank 1 on 2027-01-01; those daily appearances are continuity evidence, not independent popularity measurements.
- **Claimed result:** Roy proves that at every positive finite order other than one the admissible extensions form a Bauer simplex whose extreme points have a two-circle interpolation representation, with a corresponding limiting construction at order one.
- **Evidence type:** Theoretical; mathematical characterization and representation theorems for finite-dimensional quantum information quantities.
- **Caveat:** The theorem is restricted to faithful states on finite-dimensional systems and to the stated additivity and channel-monotonicity axioms; it does not by itself establish which divergence is operationally preferred in a given experiment.
- **Announcement type:** new submission
- **Themes:** Quantum information

### 4. [Conserved boundary charges for integrable boundary defects](https://arxiv.org/abs/2612.49188)
- **Abstract:** The authors construct localized conserved charges for integrable defects at the edge of an open spin-1/2 XXZ chain and connect them to persistent boundary memory.
- **Authors:** Abay Zhakenov, Pradip Kattel, Yicheng Tang, Natan Andrei
- **arXiv:** `2612.49188v1` (published 2026-12-30T19:00:02Z; categories: `cond-mat.str-el`, `cond-mat.stat-mech`, `math-ph`, `nlin.SI`, `quant-ph`)
- **Evidence for ranking:** Score 1.00 from four cross-lists; no citation or social-attention signal was available. It was selected from the tied group for an explicit conserved operator linking integrability to boundary memory. The rollup lists it once, at daily rank 2 on 2027-01-01.
- **Claimed result:** Zhakenov et al. derive a bond-dimension-16 matrix-product projector with exponentially decaying weight into the chain and show that the resulting charge yields Mazur bounds on boundary autocorrelation and exponentially distance-suppressed pulse-induced flips.
- **Evidence type:** Theoretical; exact transfer-matrix construction for the integrable XXZ chain, supplemented by finite-chain tensor-network time evolution.
- **Caveat:** The dynamical autocorrelation illustrations use finite chains (including N=100) and truncated TEBD evolution; conclusions concern integrable boundary-defect models, not demonstrated device-level memory.
- **Announcement type:** new submission
- **Themes:** Condensed matter & materials; Quantum information

### 5. [Fundamental limits on locality-preserving logical gates of quantum codes](https://arxiv.org/abs/2612.46273)
- **Abstract:** The authors generalize the Clifford-hierarchy restriction on locality-preserving gates to finite-dimensional quantum codes using a correctability condition on intersecting neighborhoods.
- **Authors:** Koki Ehara, Junichi Haruna
- **arXiv:** `2612.46273v1` (published 2026-12-29T09:22:53Z; categories: `quant-ph`, `cond-mat.str-el`, `hep-lat`, `hep-th`, `math-ph`)
- **Evidence for ranking:** Score 1.00 from four cross-lists; no citation or social-attention signal was available. It adds a general theorem with links across quantum information, lattice models, and high-energy theory; the rollup lists one appearance at daily rank 2 on 2026-12-30.
- **Claimed result:** Ehara and Haruna prove a D-dimensional restriction to the Dth level of a generalized Clifford hierarchy and demonstrate consequences for gates and circuit depth in non-Abelian topological codes.
- **Evidence type:** Theoretical; mathematical proof plus examples involving non-Abelian topological codes.
- **Caveat:** The gate restriction depends on the stated locality and correctability assumptions; the paper establishes bounds, not a hardware implementation or a general prescription for attaining the bound.
- **Announcement type:** new submission
- **Themes:** Quantum information

### 6. [Scalable photonic neural processing on networking chiplets](https://arxiv.org/abs/2612.45924)
- **Abstract:** The authors demonstrate an optical networking-chiplet system that performs communication and matrix-multiplication operations in photonic hardware, including operations used by pretrained transformer models.
- **Authors:** Mitsumasa Nakajima, Hidetaka Nishi, Yasuhiro Fujiwara, Taishi Sumiya, Shiori Konisho, et al.
- **arXiv:** `2612.45924v1` (published 2026-12-29T04:39:09Z; categories: `physics.optics`, `cs.AI`, `cs.AR`, `cs.ET`, `physics.comp-ph`)
- **Evidence for ranking:** Score 1.00 from four cross-lists; no citation or social-attention signal was available. A built programmable photonic system running GPT-2/OPT-125M operations makes it a concrete instrumentation result in a score-tied pool; the rollup lists one appearance at daily rank 3 on 2026-12-30.
- **Claimed result:** Nakajima et al. report execution of dynamic attention matrix products and linear projections on optical hardware; their system-level model projects energy efficiency of tens of TOPS/W with several tens of chiplets under assumed future device parameters.
- **Evidence type:** Experimental; programmable photonic hardware combining membrane lasers, a Mach-Zehnder interferometer mesh, photonic receivers, and electronic control; large-scale efficiency is modeled.
- **Caveat:** The several-tens-of-TOPS/W figure is a projection, not a measured result from a many-chiplet system, and depends on the paper's projected component parameters.
- **Announcement type:** new submission
- **Themes:** Instrumentation & detectors; Computational & data methods

### 7. [Correlation between anisotropic flow and mean transverse momentum as a probe of nuclear deformation in light-ion collisions](https://arxiv.org/abs/2612.46336)
- **Abstract:** The authors use oxygen-oxygen and neon-neon collision simulations to study whether correlations between elliptic flow and mean transverse momentum can reveal nuclear deformation.
- **Authors:** Suraj Prasad, Aswathy Menon Kavumpadikkal Radhakrishnan, Raghunath Sahoo, Gergely Gábor Barnaföldi
- **arXiv:** `2612.46336v1` (published 2026-12-29T10:16:01Z; categories: `hep-ph`, `hep-ex`, `hep-th`, `nucl-ex`, `nucl-th`)
- **Evidence for ranking:** Score 1.00 from four cross-lists; no citation or social-attention signal was available. Its proposed observable is tied to two collision systems and two independent modeling frameworks; the rollup lists one appearance at daily rank 1 on 2026-12-30.
- **Claimed result:** Prasad et al. find a lower central-collision flow–momentum correlation for deformed neon than for oxygen in both AMPT and a hybrid hydrodynamic model, while the absolute correlation differs substantially between those models.
- **Evidence type:** Computational; AMPT and TRENTo+MUSIC+SMASH simulations with ab initio nuclear configurations from the Projected Generator Coordinate Method.
- **Caveat:** It is a model-based proposed probe, not an experimental observation; the disagreement in central-collision correlation magnitude between the two frameworks signals significant model dependence.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics

### 8. [Holographic equilibration, Part I: Conserved Charges and Beyond Membrane Theory](https://arxiv.org/abs/2612.45419)
- **Abstract:** The authors study how initial thermal conditions affect equilibration after a homogeneous quench in a charged holographic conformal field theory, relating growth and saturation of nonlocal observables through momentum-space curves.
- **Authors:** Dmitry S. Ageev, Vladimir A. Bykov
- **arXiv:** `2612.45419v1` (published 2026-12-28T19:00:02Z; categories: `hep-th`, `cond-mat.stat-mech`, `cond-mat.str-el`, `gr-qc`, `quant-ph`)
- **Evidence for ranking:** Score 1.00 from four cross-lists; no citation or social-attention signal was available. Its framework connects charged and neutral correlators, entanglement, and equilibration velocities; the rollup lists one appearance at daily rank 4 on 2026-12-30.
- **Claimed result:** Ageev and Bykov report that a final-state momentum curve unifies the growth and saturation of several observables, with the initial state selecting a point on the curve and a related construction for charged correlators.
- **Evidence type:** Theoretical; holographic calculation of a charged conformal field theory after a homogeneous quench.
- **Caveat:** The conclusions are derived within the chosen holographic CFT/quench setup; no laboratory equilibration measurement or model-independent inference for ordinary materials is provided.
- **Announcement type:** new submission
- **Themes:** Cosmology & gravitation; Particle, nuclear & high-energy physics

### 9. [Multimodal Fragmentation of Hidden-Heavy Scalar Tetraquarks with HF-NRevo](https://arxiv.org/abs/2612.42410)
- **Abstract:** The paper introduces uncertainty-aware fragmentation functions for hidden-heavy scalar tetraquarks and calculates how direct and scalar-diquark production mechanisms contribute to collider observables.
- **Authors:** Francesco Giovanni Celiberto
- **arXiv:** `2612.42410v1` (published 2026-12-25T22:25:25Z; categories: `hep-ph`, `hep-ex`, `hep-th`, `nucl-ex`, `nucl-th`)
- **Evidence for ranking:** Score 1.00 from four cross-lists; no citation or social-attention signal was available. The paper also reports public LHAPDF uncertainty-replica sets and a journal reference (Annalen der Physik); the rollup lists one appearance at daily rank 1 on 2026-12-29.
- **Claimed result:** Celiberto finds that the relative importance of direct and scalar-diquark fragmentation depends on tetraquark internal structure and that rapidity-differential observables can retain sensitivity to the mechanism after perturbative evolution.
- **Evidence type:** Computational; perturbative fragmentation phenomenology in the HF-NRevo/nonrelativistic-QCD framework, with uncertainty replicas for X(3860), X(3960), and X_b(s).
- **Caveat:** The predictions depend on the factorization and hadronization framework and the chosen nonperturbative inputs; the calculations are not detections of the listed tetraquark states.
- **Announcement type:** new submission
- **Themes:** Particle, nuclear & high-energy physics

## Trending Research Themes

- **Quantum structure meets locality and integrability.** Three distinct theoretical lines recur in the selected set: general constraints on locality-preserving code gates ([5]), operational structure of quantum Rényi divergences ([3]), and quasi-local conserved edge information in an integrable spin chain ([4]). These are related by questions about what quantum information can be preserved or distinguished, but are not the same physical system or a single shared result.
- **Hadron structure is being attacked from complementary directions.** The lattice calculation of helicity-PDF moments ([2]) targets nucleon structure from first-principles QCD; the tetraquark study ([9]) models exotic-hadron production through fragmentation. The former is a lattice numerical calculation and the latter a phenomenological prediction, not mutual confirmation.
- **Modeling remains central to nuclear observables.** The light-ion study ([7]) compares AMPT and a hybrid hydro/cascade calculation using the same collision question; their different absolute correlations show why model comparison matters before interpreting a future measurement.
- **Photonic hardware and equation-driven automation are separate compute-frontier signals.** The optical chiplet experiment ([6]) demonstrates matrix operations on photonic hardware, while Baulin's engine ([1]) automates question generation from equations and numerical checks. Both connect computation to physics, but one is a hardware demonstration and the other a computational-method paper; neither establishes a common platform.
- **Holographic work extends membrane-style descriptions beyond one observable.** The charged-CFT analysis ([8]) constructs a common momentum-space picture for entanglement, Wilson loops, and correlators; it is a theoretical bridge within holography rather than evidence of a new experimental phenomenon.

## Open Problems and Research Directions

- **Author-stated/model limitation:** Baulin's engine tests its predictions by solving the full equations numerically, not by independent experiments ([1]). **Research direction (synthesis):** evaluate it on equations calibrated against experimental data and publish preregistered blind tests across independent nonlinear systems, including cases where numerical solvers themselves are difficult to validate.
- **Author-stated systematic control:** The lattice-QCD moments rely on excited-state fits, nonperturbative renormalization, and continuum extrapolation across four lattice spacings ([2]). **Research direction (synthesis):** compare independent excited-state strategies and renormalization procedures, and add ensembles or volume variation to test whether the quoted systematic and finite-volume controls remain stable.
- **Author-stated model dependence:** AMPT and the hybrid model give different absolute central-collision correlations for the light-ion observable ([7]). **Research direction (synthesis):** measure the flow–mean-momentum correlation in O–O and Ne–Ne collisions and compare additional initial-state and transport-model variants before converting the contrast into a deformation constraint.
- **Projection rather than measurement:** The multi-chiplet photonic energy-efficiency estimate is based on projected device parameters ([6]). **Research direction (synthesis):** report measured end-to-end throughput, energy, error, and scaling as chiplet count grows, with optical/electronic conversion and control overhead included.
- **Framework dependency:** The tetraquark fragmentation extraction depends on factorization and nonperturbative modeling choices ([9]). **Research direction (synthesis):** test the released uncertainty replicas against new differential collider data and cross-process comparisons that can expose factorization breaking or distinguish the proposed fragmentation mechanisms.

## Notable shifts

The supplied daily rollup covers editions dated 2026-12-29 through 2027-01-01. Eight of these nine selected papers had already appeared once: [9] on Dec 29 (best daily rank 1); [5], [6], [7], and [8] on Dec 30 (best ranks 2, 3, 1, and 4 respectively); [2] on Dec 31 (rank 1); and [3] and [4] on Jan 1 (ranks 1 and 2). None of those rollup entries recurred on multiple dates. The HN-discussed engine paper ([1]) was not listed in the rollup. Daily ranks are continuity evidence only; the weekly ordering above uses the weekly signal file.

## Takeaway

This week's strongest visible pattern is not one experimental discovery but a broad set of formal and computational tools: from quantum locality and integrable boundary memory to lattice QCD, nuclear modeling, and photonic processing. The weekly signals support only a weak popularity inference—cross-listing dominates the scores, and the sole HN item has just one point—so treat this as a transparent shortlist of notable work, not a definitive chart of what physicists read most.

## Method and sources

- **Window and snapshot:** Weekly signal window 2026-12-24T19:00:00Z to 2026-12-31T19:00:00Z; announced 2027-01-01T01:00:00Z; report snapshot 2027-01-02T02:27:05Z. All nine papers are new submissions inside that interval, not revisions.
- **Scope:** The collector's 2,431-entry arXiv pool declared `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`. The signal file does not provide per-category counts.
- **Inference:** arXiv publishes no official trending ranking. The deterministic signal file supplies scores and components; one candidate has HN discussion (1 point, 0 comments), while the other selected papers score 1.00 from four cross-lists each. Cross-listing is a relevance/discovery signal, not a readership measure. Ordering among the tied candidates uses concrete result type and recency as disclosed tie-breakers. Daily-rollup ranks were used only for continuity. Because external attention and citations are sparse, this is best read as notable recent papers rather than a robust popularity ranking.
- **Unavailable sources:** Hugging Face signals were unavailable in the collector (HTTP 400), and Semantic Scholar citation data were unavailable (HTTP 429); neither is interpreted as zero attention. Hacker News collection succeeded, with only the single one-point story noted above. The configured web-extract backend was search-only, so primary arXiv abstract records were instead checked directly in the browser for every selected paper; arXiv HTML full text was inspected for the top three. No external coverage was added.
- **Source files:** weekly signals `/home/yizhuan/.research/physics/weekly/arxiv-trending-physics-weekly-2026-12-31.signals.json`; daily continuity rollup `/home/yizhuan/.research/physics/weekly/arxiv-trending-physics-weekly-2027-01-02.rollup.json`; primary pages linked in each paper heading.
