# arXiv Giant Watch - Daily - 2026-12-06

## Headline

A day of benchmarks and serving-systems work: coding agents are tested on protein folding, decision models on linked clinical encounters, and endoscopy models on evidence-scoped tasks, while Alibaba-affiliated teams push LLM serving, speculative decoding, and FP4 quantization.

## Notable Papers

### 1. Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?

- arXiv: `2612.05675`
- Organizations: Google
- Attribution: verified - Google DeepMind (United Kingdom), Google Deepmind ,
- Problem: Whether general-purpose coding agents can reliably predict all-atom protein structures from sequence across standardized targets, without auxiliary neural networks.
- Method: A benchmark over CASP16 targets with fixed time budgets, evaluating 12 frontier coding agents in open-book (database access) and closed-book settings, plus a test of Rosetta/force-field feedback for selecting between two attempts.
- Key result: The best agent reaches mean GDT_TS 56.9 open-book and 24.1 closed-book; with database access agents approach AlphaFold 3 on template-rich targets but fall below half of AlphaFold 3's mean GDT_TS where no template match is found, and Rosetta feedback barely beats random guessing at attempt selection.
- Caveat: Results are on CASP16 targets only; the abstract reports no independent replication, and the Rosetta-based selection finding is a negative result about that feedback signal rather than a general claim about force fields.
- Why it matters: It reframes protein structure prediction as an agentic, tool-use task and quantifies how much of agent performance depends on database access versus genuine structural reasoning.

### 2. RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement

- arXiv: `2612.05815`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group • open-agent-infra/RSInfer
- Problem: Existing LLM serving engines force 1-15.5 minute restarts when coding agents rewrite scheduler, cache, or kernel code during recursive self-improvement, and in-place patching risks stale graphs, deadlocks, and masked bugs.
- Method: A serving engine that keeps early GPU binding on the data plane while making state ownership, bindings, and identity statically checked control-plane contracts, with a microkernel decoupling resident state from stateless logic, typed GPU bindings under a TLA+-checked epoch-aligned multi-rank transaction, and canonical state identities for reverts and cold-start verification.
- Key result: Commits 1-GPU code and configuration edits in 1.00-2.22 s (32x-99x faster than warm vLLM/SGLang restarts) and 4-GPU graph reloads in a 5.18 s median; across 4-12 h campaigns on three 27B-1.0T models it blocks 12 silent-corrupting kernels and reaches 19.0%-31.8% higher output throughput on unseen 256K AgentX traces.
- Caveat: Throughput and safety claims come from the authors' own campaigns on 1-4 GPUs and three 27B-1.0T models; no independent reproduction is reported.
- Why it matters: It treats self-improving agents as a systems problem, arguing that safe, fast code mutation requires serving-engine contracts rather than restart-and-patch workflows.

### 3. Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation

- arXiv: `2612.05977`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group (United States), AMAP , Alibaba Group , China
- Problem: World action models can generate individually plausible future observations and actions that do not describe the same physical transition, a mismatch the authors call the Visual-Action Consistency Gap.
- Method: NaviX-WAM represents observations and waypoint actions as an interleaved latent sequence in one diffusion backbone, bootstraps from pseudo-trajectories recovered from egocentric video, and adds Transition-Consistent Anchor Conditioning plus Visual-Action Intra-Sample Trajectory Alignment with RL post-training; the same architecture is adapted to ground robots, UAVs, and autonomous vehicles.
- Key result: Reports leading or competitive results on CityWalker, OpenFly, and nuScenes, including a 9.3 degree scenario-mean MAOE on CityWalker and OpenFly test-unseen success rate improving from 26.2% to 64.3% and SPL from 18.0% to 52.4% over the benchmark baseline.
- Caveat: Gains are measured against benchmark baselines on three named datasets; ablations are the authors' own, and cross-embodiment transfer is shown through separate adaptations rather than a single unified policy.
- Why it matters: It names and directly optimizes within-sample visual-action consistency, a gap that joint-generation objectives leave unaddressed, and tests one recipe across three embodiment types.

### 4. MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine

- arXiv: `2612.05872`
- Organizations: Qwen
- Attribution: verified - Alibaba DAMO Academy (China), Alibaba Group (Cayman Islands), Alibaba Group (China), DAMO Academy , Alibaba Group
- Problem: Existing medical benchmarks evaluate disconnected text or image tasks, leaving unclear whether single-pass decision models sustain calibrated probabilities across linked clinical encounters and how visual evidence propagates to risk estimates.
- Method: A benchmark linking chest radiographs and clinical records within explicit time windows across 7,515 encounters and 14 finding, risk, and visit-attribute tasks, auditing three decision models against six general and medical generative VLMs.
- Key result: The leading decision model shows about 10x lower direct-query latency and highest AUROC point estimates on 6/8 radiographic findings, but the top generative VLM attains higher risk AUROC and lower Brier error after patient-grouped calibration; downstream model choice dominates probability variance in risk prediction, and blank images or conflicting reports cause large, sometimes inverted, certainty shifts.
- Caveat: Findings are point estimates from a specific audit set of three decision models and six VLMs; calibration conclusions depend on patient-grouped calibration and are reported under a 5% prior-odds sensitivity check.
- Why it matters: It shifts medical model evaluation from isolated tasks to linked, time-windowed encounters and shows that calibration and robustness, not raw scale, separate decision models from generative VLMs.

### 5. CurveK: Throughput-Curve Estimation for Batched Speculative Decoding

- arXiv: `2612.05252`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group 
- Problem: Speculative decoding efficiency depends on the draft length k, but in batched serving diverse requests share one k while exhibiting different acceptance patterns, and existing adaptive signals are coarse.
- Method: Formulates draft-length selection as estimating the batch throughput curve over candidate draft lengths and choosing its peak, using accepted-token depths already returned by the verifier; requires no extra training or changes to verification.
- Key result: Reports throughput improvements over baselines with 8B and 70B models in vLLM across diverse and mixed workloads, with ablations supporting the curve-estimation design.
- Caveat: The abstract gives no specific throughput numbers or baseline names, so the magnitude of gains cannot be assessed from the supplied metadata.
- Why it matters: It offers a lightweight, verifier-signal-only way to tune speculative decoding in batched serving, where per-request tuning is impractical.

### 6. CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization

- arXiv: `2612.04850`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Qwen Business Unit of Alibaba
- Problem: MXFP4 and NVFP4 share one low-precision scale per small block, and that scale cannot be optimized continuously then rounded, because new scales move code boundaries and new codes move the best scale.
- Method: Optimizes the deployable configuration (codes, stored scales, global multiplier) under one frozen quadratic objective on layer output, solving the global multiplier in closed form per candidate, scoring candidates with an incremental verifier, and sweeping codes and scales jointly to an epsilon-locally optimal configuration.
- Key result: Across ten model-format blocks (three Qwen, two Llama-3.1), perplexity stays within 0.09 of the strongest baseline in eight, CHALICE leads the average in four blocks and AIME25 in three by up to 2.6 points on Qwen3.5-9B at NVFP4; an ablation lowers calibration layer loss from 3.82 to 3.13 and WikiText-2 perplexity from 9.28 to 8.81.
- Caveat: The method is epsilon-locally optimal only on a declared neighborhood, and the reported wins are mixed: it trails the strongest baseline on perplexity in two of ten blocks.
- Why it matters: It treats hardware-legal FP4 scale selection as a joint discrete optimization rather than a rounding afterthought, which matters for deploying 4-bit LLM weights on real formats.

### 7. TraceScope: Tracing Failures from Evidence to Decision in Upper-GI Endoscopy

- arXiv: `2612.05242`
- Organizations: Qwen
- Attribution: verified - Alibaba DAMO Academy (China), Alibaba Group (Cayman Islands), Alibaba Group (China), DAMO Academy , Alibaba Group
- Problem: Upper-GI endoscopy spans local visual assessment, examination-level interpretation, and guideline-guided decisions requiring different evidence scopes, yet benchmarks rarely align task definitions with evidence requirements.
- Method: A report-grounded multimodal benchmark with 9,106 task-specific items from 4,893 examinations and 70,386 item-frame references, organized into six task families by a shared clinical specification, evaluated across 22 multimodal models with within-case analyses of image presentation and guideline-sign polarity.
- Key result: Finds a stage-selective capability profile where local readout performance does not extend uniformly to clinical composition, that selected multi-image presentation consistently beats equal-count uniformly sampled video, and that making guideline-sign polarity explicit yields the largest positive fleet-level change along the clinical-state cascade.
- Caveat: Results are benchmark-level across 22 models; the abstract reports no per-model breakdown, and the guideline-polarity finding is a fleet-level effect rather than a per-model guarantee.
- Why it matters: It makes evidence scope an explicit evaluation axis, enabling failure tracing from visual evidence to clinical decision rather than scoring isolated tasks.

### 8. A Geometric Analysis of Density and Amplitude Coupling in Classifier-Free Guidance

- arXiv: `2612.05170`
- Organizations: Google
- Attribution: verified - Google (United States), Google
- Problem: At high guidance scales, classifier-free guidance changes sample density (and thus detail) and oversaturates images, and existing corrections fix at most one component even though the two directions are not orthogonal.
- Method: Shows guidance changes density only through its component along the conditional score and oversaturates through its component along the clean-image estimate, then projects the update orthogonally to both at once, yielding Density-Decoupled CFG with a separate quantile parameter for density.
- Key result: Proves exact decoupling for Gaussian data and verifies it with exact likelihoods in linear diffusion models of ImageNet; at high guidance scales on SDXL and SD3.5 it reduces oversaturation while matching or slightly improving prompt alignment and improving FID at the highest scales, with no additional network evaluations.
- Caveat: On SD3.5 the projection must be paired with a spherical retraction that controls norm growth, and the retraction accounts for most of the improvement while the projection adds a smaller gain.
- Why it matters: It gives a geometric account of why CFG couples prompt alignment to density and offers a correction that separates the two controls without extra model evaluations.

## Research Themes

- Benchmarks that align task definitions with evidence or resource constraints: Dream-Folding-Bench fixes time budgets and database access, MedDM-Bench links encounters in time windows, and TraceScope ties tasks to evidence scope.
- LLM inference efficiency as a systems and algorithm problem: RSInfer re-architects serving for in-place code reloads, CurveK tunes batched speculative decoding, and CHALICE optimizes hardware-legal FP4 scales.
- Consistency and calibration as first-class evaluation targets: NaviX-WAM targets within-sample visual-action consistency, MedDM-Bench stresses calibrated probabilities, and Dream-Folding-Bench tests whether feedback signals actually select better attempts.

## Takeaway

Today's notable work is dominated by evaluation and serving infrastructure rather than single-model capability claims: agentic protein folding, linked clinical decision modeling, and evidence-scoped endoscopy benchmarks each make the evaluation setup the contribution. In parallel, Alibaba-affiliated teams address the cost side of deployment through serving-engine re-architecture, throughput-curve-based speculative decoding, and hardware-legal FP4 quantization. Several results are deliberately mixed or negative, such as Rosetta feedback barely beating random guessing and CHALICE trailing the strongest baseline on two of ten blocks, which makes the caveats as informative as the headline numbers.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
