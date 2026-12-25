# arXiv Physics — Daily notable papers, 25 December 2026

Eight notable papers from the 25 December announcement batch are ranked below. The strongest shared pattern is engineering and analysis of quantum systems, alongside fresh dark-matter and gravitational-wave studies. I’ll cover quantum-network hardware and simulation, then particle/galaxy dark matter, nuclear tomography, and black-hole populations. Global caveat: arXiv supplies no official trending chart; this is an inferred ordering, not measured popularity. The collector found no matched Hugging Face or Hacker News attention for its candidate pool, and Semantic Scholar citation data was unavailable, limiting popularity evidence for these very recent papers.

## Top papers (ranked)

### 1. [Inverse design of a nanophotonic atom-cavity interface for photonic entanglement links](https://arxiv.org/abs/2612.39961)
- **Abstract:** The authors numerically inverse-design silicon-nitride nanobeam cavities that improve the rate–visibility trade-off of atom-mediated photonic entanglement links while modeling thermal motion, multiple excitation, detector gating, and fabrication constraints.
- **Authors:** Nathaniel Morrison, Ian Christen, Runjiu Jiang, Makayla Hu, Xujia He, et al.
- **arXiv:** `2612.39961v1` (published 2026-12-23T20:53:07Z; categories: `quant-ph`, `physics.app-ph`, `physics.atom-ph`, `physics.comp-ph`, `physics.optics`)
- **Evidence for ranking:** Collector score 1.00, composed of four cross-lists (4 × 0.25), the highest candidate score; no matching HF/HN engagement signal was present.
- **Claimed result:** The authors report simulated 23–34% higher photon-pair rates at target Hong–Ou–Mandel visibilities of 0.95–0.99, or 15–35% lower infidelity at fixed rates, versus hand-tuned cavities.
- **Evidence type:** computational; numerical inverse-design and cavity/emission modeling for a proposed 87Rb–SiN interface.
- **Caveat:** The gains are simulated under assumptions including ideal detectors, resonant cavities, and neglected frequency noise; the authors note that full entanglement rate also depends on protocol and experimental losses.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Quantum information; Atomic, molecular & optical physics; Computational & data methods

### 2. [High-Efficiency Beam Arrays with Simultaneous Phase and Amplitude Control for Qubit Manipulation](https://arxiv.org/abs/2612.39902)
- **Abstract:** The authors experimentally demonstrate a UV optical system using one phase-only spatial light modulator to create over a thousand focused beams with independent phase and amplitude control, reporting up to tenfold higher diffraction efficiency than conventional Fourier-plane implementations.
- **Authors:** Midhuna Duraisamy Suganthi, George Tomaras, Abhishek Menon, April Sheffield, Rayan Wehbe, et al.
- **arXiv:** `2612.39902v1` (published 2026-12-23T19:48:18Z; categories: `quant-ph`, `cond-mat.quant-gas`, `physics.atom-ph`, `physics.optics`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists; among equal-score candidates, the directly demonstrated, scalable quantum-control hardware gives it a strong cross-field application case. No matching HF/HN engagement signal was present.
- **Claimed result:** The authors report experimentally generated one- and two-dimensional arrays with independently programmable complex fields; for representative arrays they report up to 10× diffraction-efficiency improvement and predicted complex-field fidelity above 99% for most configurations.
- **Evidence type:** experimental; UV spatial-light-modulator beam arrays, with measured field and efficiency and fidelity estimates.
- **Caveat:** The 100 × 100 array is a numerical scaling projection, not a demonstrated array; preserving field of view, spot size, and spacing is the stated scaling challenge.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Quantum information; Atomic, molecular & optical physics; Instrumentation & detectors

### 3. [A Pfaffian Weight Formula for Simulations of Interacting Majorana Zero Modes](https://arxiv.org/abs/2612.39786)
- **Abstract:** The authors derive an interaction-expansion Monte Carlo weight as a single sign-resolving Pfaffian whose matrix dimension depends on expansion order, then use it in quantum Monte Carlo simulations of an interacting honeycomb-lattice Majorana model.
- **Authors:** Mark Johnston, Emilie Huffman
- **arXiv:** `2612.39786v1` (published 2026-12-23T19:00:01Z; categories: `cond-mat.str-el`, `hep-lat`, `nucl-th`, `quant-ph`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists. Its stable Pfaffian method connects condensed-matter simulation with quantum information and lattice-field techniques; no matching HF/HN engagement signal was present.
- **Claimed result:** The authors show that the weight can be evaluated with a Pfaffian matrix scaling with expansion order, and their simulations find an extended semimetal regime favoring the Haldane mass channel in the studied time-reversal-symmetric model.
- **Evidence type:** computational; a mathematical Pfaffian derivation and continuous-time QMC on a honeycomb Zigzag Majorana–Hubbard model.
- **Caveat:** A possible phase transition lies at finite coupling outside the simulation window, so the phase beyond the simulated range is not established.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Condensed matter & materials; Computational & data methods; Quantum information

### 4. [Exothermic inelastic scattering in two-fermion Higgs-portal dark matter](https://arxiv.org/abs/2612.40034)
- **Abstract:** The author studies a two-component fermionic Higgs-portal dark-matter model and finds that an approximate joint fit can accommodate the 248 keV LUX-ZEPLIN recoil candidate while remaining below cited gamma-ray and neutrino constraints.
- **Authors:** Parsa Ghorbani
- **arXiv:** `2612.40034v1` (published 2026-12-23T22:10:30Z; categories: `hep-ph`, `astro-ph.HE`, `hep-ex`, `hep-th`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists. The connection between a specific xenon recoil candidate and particle, astrophysical, and experimental constraints makes this a notable phenomenology paper; no matching HF/HN engagement signal was present.
- **Claimed result:** The author finds parameter points passing an approximate joint LZ search/sideband test at 90% confidence, with a best-fit likelihood above background-only; this is a model interpretation, not confirmation of dark matter.
- **Evidence type:** theoretical; a two-fermion Higgs-portal model scan and approximate likelihood analysis of LZ data, compared with INTEGRAL/SPI and IceCube limits.
- **Caveat:** The analysis uses an approximate likelihood and is motivated by a single reported recoil candidate; it does not establish that the candidate is signal.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Particle, nuclear & high-energy physics; Astrophysics

### 5. [The Core-Cusp Problem and the Cascading Dark Matter Tower](https://arxiv.org/abs/2612.39898)
- **Abstract:** The authors model decaying Kaluza–Klein dark matter in the Dark Dimension scenario and report that velocity kicks can turn dwarf-galaxy halo cusps into cores, fitting rotation curves from seven LITTLE THINGS galaxies better than the stable-cold-dark-matter NFW profiles they compare against.
- **Authors:** David Fulcher, Georges Obied, Cumrun Vafa, David H. Wu, Oliver Zier
- **arXiv:** `2612.39898v1` (published 2026-12-23T19:46:57Z; categories: `astro-ph.GA`, `astro-ph.CO`, `hep-ph`, `hep-th`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists. Its explicit rotation-curve comparison links a particle model to an astrophysical small-scale problem; no matching HF/HN engagement signal was present.
- **Claimed result:** The authors report a better fit than NFW for seven LITTLE THINGS halos, with interpolated best-fit Δχ² = −187 and inferred present-day kick velocity about 55 ± 5 km/s.
- **Evidence type:** observational; model fits to published dwarf-galaxy rotation curves, interpreted using a cascading dark-matter model.
- **Caveat:** The result is model-dependent and based on seven galaxies; the fit does not independently verify the proposed Kaluza–Klein dark-matter mechanism.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Astrophysics; Cosmology & gravitation; Particle, nuclear & high-energy physics

### 6. [Connecting Nuclear Tomography to Jet Transport](https://arxiv.org/abs/2612.39785)
- **Abstract:** The authors show theoretically how spatial variation of the QCD jet-transport coefficient in cold nuclei could imprint on coherent nuclear DVCS diffraction, proposing an Electron-Ion Collider test of whether that coefficient follows local density.
- **Authors:** John Terry, Ivan Vitev
- **arXiv:** `2612.39785v1` (published 2026-12-23T19:00:00Z; categories: `hep-ph`, `hep-ex`, `nucl-ex`, `nucl-th`)
- **Evidence for ranking:** Collector score 0.75 from three cross-lists. Its proposed link between nuclear imaging and jet transport spans theory, nuclear experiment, and a future facility; no matching HF/HN engagement signal was present.
- **Claimed result:** The authors predict that the spatial distribution of jet transport changes the nuclear diffraction pattern and that the Electron-Ion Collider can test the local-density hypothesis.
- **Evidence type:** forecast/proposal; theoretical relation between coherent deeply virtual Compton scattering on nuclei and jet transport.
- **Caveat:** This is a proposed future measurement, not an existing constraint; the claimed test depends on the modeled relation between rescattering corrections and the diffraction pattern.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Particle, nuclear & high-energy physics

### 7. [Coherence-Induced Entanglement in Ideal Dicke Superradiance](https://arxiv.org/abs/2612.40739)
- **Abstract:** The author proves that ideal collective Dicke decay generates pairwise entanglement from coherent product preparations, identifies its dependence on excitation probability, and numerically studies finite-size squeezing and entanglement witnesses.
- **Authors:** Stephan Hartmann
- **arXiv:** `2612.40739v1` (published 2026-12-24T10:41:10Z; categories: `quant-ph`, `physics.atom-ph`, `physics.optics`)
- **Evidence for ranking:** Collector score 0.50 from two cross-lists; the result bridges collective atomic emission, entanglement, and squeezing, a concrete multi-subfield theoretical result. No matching HF/HN engagement signal was present.
- **Claimed result:** The author shows that every emitter pair becomes entangled at sufficiently late finite times for coherent product preparations with 0 < p < 1, while phase-randomized preparations with the same Dicke populations remain separable.
- **Evidence type:** theoretical; exact ideal-Dicke dynamics with numerical results up to N = 128 and an assessment of additional decay and dephasing.
- **Caveat:** The central proof concerns ideal collective decay; its robustness under realistic non-collective loss and dephasing requires experimental and platform-specific assessment.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Quantum information; Atomic, molecular & optical physics

### 8. [Identifying Subpopulations and Outliers in the GWTC-5.0 Binary Black Hole Merger Population With UMAP](https://arxiv.org/abs/2612.39814)
- **Abstract:** The authors apply UMAP, clustering, and hierarchical inference to 259 GWTC-5.0 binary-black-hole mergers, reporting several chirp-mass groups and outliers that may trace different formation channels.
- **Authors:** Julius Gassert, A. J. Amsellem, I. Magaña Hernandez, A. Palmese, B. Poczos
- **arXiv:** `2612.39814v1` (published 2026-12-24T13:20:12Z; categories: `astro-ph.HE`, `astro-ph.GA`)
- **Evidence for ranking:** Collector score 0.25 from one cross-list, below the higher cross-list candidates; retained as a timely catalog-scale analysis with an explicit 259-event dataset and an independent clustering approach. No matching HF/HN engagement signal was present.
- **Claimed result:** The authors identify four population groups and three outliers, and report mass-dependent spin correlations; they suggest the groups may reflect changing binary formation channels.
- **Evidence type:** observational; UMAP/clustering and hierarchical analysis of 259 GWTC-5.0 binary-black-hole merger posterior samples.
- **Caveat:** The inferred groups and formation-channel interpretations depend on representation, clustering, and population modeling; they are not direct identifications of progenitor channels.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Astrophysics; Computational & data methods

## Trending Research Themes

- **Quantum control and entanglement hardware:** The atom–cavity inverse design paper optimizes simulated link rate and visibility, while the beam-array experiment measures programmable optical fields for atom-based control. Dicke superradiance studies a complementary route in which collective decay itself generates entanglement. These are distinct systems and evidence types, not independent replications of one result.
- **Numerical tools for quantum many-body physics:** The Majorana work supplies a sign-resolving Pfaffian weight for QMC; the cavity work folds thermal and emission physics into a photonic design objective. Both show computation aimed at physical-system design or inference, but only the former reports QMC phase behavior.
- **Dark matter tested through different observables:** The Higgs-portal paper interprets an LZ recoil candidate, whereas the cascading-tower paper fits dwarf-galaxy rotation curves. They are separate model explanations and neither is a discovery claim.
- **New data-analysis leverage in high-energy and nuclear physics:** The GWTC paper uses UMAP and clustering to explore a 259-merger population; the DVCS/jet-transport paper proposes a future EIC observable to probe spatial structure in cold nuclei. One analyzes an existing catalog, while the other forecasts a measurement.

## Open Problems and Research Directions

- **Atom–cavity link realism (author-stated):** Morrison et al. identify ideal detectors, omitted frequency noise, near-chip cooling, and protocol-dependent losses as limitations. Follow-up work could validate optimized geometries with measured noise and realistic heralding, and test whether the simulated rate–visibility gains survive fabrication and operation (2612.39961).
- **Scaling programmable beam arrays (author-stated):** Suganthi et al. note that larger field of view must preserve spot waist and spacing; their 100 × 100 example is simulated. Measure larger arrays and quantify phase/intensity uniformity, crosstalk, and update stability under the proposed geometry (2612.39902).
- **Majorana phase boundary (author-stated):** Johnston and Huffman place any transition beyond their simulated coupling range and identify unequal-time correlations as a route to energy gaps. Extend QMC to stronger coupling and add gap-sensitive observables to test whether and how Haldane order develops (2612.39786).
- **Dark-matter interpretations (synthesis):** The LZ fit is approximate and candidate-driven, while the dwarf-galaxy fit covers seven systems and is model-dependent. Reanalyze with robust likelihoods and broader, independently selected recoil and rotation-curve samples to test whether either explanation remains preferred (2612.40034; 2612.39898).
- **GW population structure (synthesis):** Gassert et al. report groups whose astrophysical interpretation may depend on embedding, clustering, and population priors. Compare alternative representations and selection-aware hierarchical models, then check whether the group structure predicts out-of-sample catalog features (2612.39814).
- **Nuclear tomography (author proposal):** Terry and Vitev propose using coherent DVCS at the EIC to test the local-density assumption for jet transport. A concrete next step is to quantify the predicted diffraction sensitivity against experimental acceptance and competing nuclear corrections (2612.39785).

## Takeaway

The clearest scientific pattern in this batch is practical control and modeling of quantum systems, with several papers translating abstract design or inference methods into testable optical, many-body, or collider/astrophysical settings. The ordering is not a readership leaderboard: cross-list breadth supplies nearly all of the available candidate-level signal, so it should be read as a transparent guide to notable work rather than evidence of broad attention or consensus.

## Method and sources

- **Window:** daily arXiv announcement batch spanning first submissions/revisions from 2026-12-23 19:00:00 UTC through 2026-12-24 19:00:00 UTC; announced 2026-12-25 01:00:00 UTC. This is the 25 December batch, not a prior-day fallback.
- **Snapshot:** signal collection generated at 2026-12-25 03:14:47 UTC.
- **Archive coverage:** the collector checked the configured physics groups `physics.*`, `astro-ph.*`, `cond-mat.*`, `gr-qc`, `hep-ex`, `hep-lat`, `hep-ph`, `hep-th`, `nucl-ex`, `nucl-th`, and `quant-ph`; arXiv collection status was OK with 256 records. The deduplicated candidate pool contains 150 entries. Selected abstracts and metadata were verified against their linked arXiv abstract pages.
- **Inference:** all eight selected candidate scores consist only of cross-listing weights (0.25 per cross-list): 4 lists/1.00; five candidates with 3 lists/0.75; one with 2 lists/0.50; and one with 1 list/0.25. Their relative order within score ties uses concrete result and cross-subfield relevance, with recency as a tie-breaker. No candidate in the pool matched HF/HN attention in this collection (`with_attention: 0`); this is not proof of unimportance.
- **Sources:** supplied signal file `/home/yizhuan/.research/physics/daily/arxiv-trending-physics-daily-2026-12-25.signals.json`; primary arXiv abstract pages linked above; full text inspected for the top three where HTML was available. Hugging Face and Hacker News collectors completed, but no candidate-level matches were found. Semantic Scholar was unavailable in the collected signals, so citation totals and influential-citation evidence could not be assessed. No prior-window comparison was made.
