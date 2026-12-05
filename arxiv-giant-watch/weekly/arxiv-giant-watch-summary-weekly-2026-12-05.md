# arXiv Giant Watch - Weekly - 2026-12-05

## Headline

This week's notable work centers on agentic evaluation and self-improvement: new benchmarks probe streaming driving alerts, 3D-previsualized video creation, and protein folding by coding agents, while serving and alignment papers target the reliability and cost of agentic pipelines.

## Daily Edition Continuity

The supplied daily rollup contains one edition, dated 2026-12-05. It had already covered [Dream-Folding-Bench](https://arxiv.org/abs/2612.05675) (daily rank 1) and [ScaleTok](https://arxiv.org/abs/2612.06314) (daily rank 2), each appearing once. Dream-Folding-Bench also ranks first in this weekly report; ScaleTok was in this week's candidate pool with probable Google attribution but did not make the weekly selection. Neither entry kept recurring across daily editions: the rollup records one appearance apiece, so there is no repeat-coverage signal.

## Notable Papers

### 1. Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?

- arXiv: `2612.05675`
- Organizations: Google
- Attribution: verified - Google DeepMind (United Kingdom), Google Deepmind ,
- Problem: Whether general-purpose coding agents can reliably predict all-atom protein structures from sequence under standardized conditions, without auxiliary neural networks.
- Method: A benchmark evaluating 12 frontier coding agents from Google, OpenAI, and Anthropic on CASP16 targets under open-book (database access) and closed-book settings with fixed time budgets.
- Key result: Best agent (Fable 5.2) reaches mean GDT_TS 56.9 open-book and 24.1 closed-book; with database access agents approach AlphaFold 3 on targets with close structural templates but fall below half of AlphaFold 3's mean GDT_TS when template search finds no match; Rosetta/force-field feedback barely beats random guessing when choosing between two attempts.
- Caveat: Results are on CASP16 targets with a specific agent set and time budgets; the abstract's framing that the community has 'totally underestimated' coding agents is the authors' interpretation, and the comparison to AlphaFold 3 is conditional on template availability.
- Why it matters: It reframes protein structure prediction as an agentic, tool-use task and quantifies where database access substitutes for learned folding, with clear failure modes for template-free targets.

### 2. DriveStreamBench: Evaluating User-Conditioned Watch-and-Notify in Streaming Driving Video

- arXiv: `2611.40972`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), AMAP , Alibaba Group
- Problem: Existing driving benchmarks assess offline perception and short-term reasoning, not whether a model can continuously monitor a causal driving video stream and issue a calibrated alert when a user-specified condition is met.
- Method: A driving and streaming video benchmark organizing the capability spectrum into four cognitive levels from a shared pool of driving events, with level-wise profiling and gated evaluation; models are compared under a unified streaming protocol against a supervised reference baseline (DriveStream-SFT).
- Key result: All evaluated vision-language models fall short of the benchmark's basic capability, leading the authors to conclude current VLMs are not yet ready for user-conditioned alerting in driving.
- Caveat: The abstract reports a qualitative shortfall rather than per-model numbers; the claim of unreadiness is scoped to the benchmark's four-level design and streaming protocol.
- Why it matters: It targets a practically important in-vehicle capability (continuous, user-conditioned alerting) that offline driving benchmarks do not measure.

### 3. PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization

- arXiv: `2612.02018`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group
- Problem: Agentic video pipelines combine code agents, execution harnesses, proxy granularity, prompting, and generative backends, so evaluating only final videos obscures each component's contribution and the key bottlenecks.
- Method: A benchmark with three proxy levels (spatial blockouts L1, articulated actions L2, detailed part geometry L3) across 205 tasks with text, image, and video inputs, using an evidence-grounded protocol tracking requirements from upstream proxy correctness to downstream conditioning fidelity and realism; experiments with eight frontier code agents and six omni-reference video models.
- Key result: The study disentangles how upstream 3D construction, cross-modal prompting, and downstream reference conditioning interact across proxy levels, yielding design principles for controllable agentic video generation.
- Caveat: The abstract describes design principles rather than headline scores; findings are tied to the specific set of eight code agents and six video models evaluated.
- Why it matters: It provides a component-level diagnostic for agentic video creation, where end-to-end video scores alone cannot localize failures.

### 4. Progress-Aware On-Policy Distillation for Multimodal Agents

- arXiv: `2611.40952`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group
- Problem: Standard on-policy distillation applies a uniform objective across student-visited states, so in long-horizon multimodal tasks local teacher alignment can decouple from realized student progress, producing 'low-progress continuation'.
- Method: Delta-OPD conditions teacher supervision on measured progress (step-wise change in answer readiness), retaining reverse KL for progressing interactions and applying forward KL to low-progress ones, with masking of low-progress losses on verified-success trajectories; it uses only student-generated trajectories with no extra rollouts or inference overhead.
- Key result: On OmniGAIA, Delta-OPD raises Qwen3.5-4B accuracy from 40.8% under standard OPD to 45.4% and cuts budget-exhaustion from 15.3% to 9.8% (a 35.9% relative reduction); average accuracy improves on OmniGAIA, VideoDR, and VisualSimpleQA for both 4B and 2B students.
- Caveat: Gains are reported for Qwen3.5-4B and 2B students on three benchmarks; ablations indicate where forward KL is applied matters more than its frequency.
- Why it matters: It offers a cheap, rollout-free fix for a concrete failure mode of distilling long-horizon multimodal agents.

### 5. RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement

- arXiv: `2612.05815`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group • open-agent-infra/RSInfer
- Problem: In agent-driven recursive self-improvement, coding agents rewrite serving code every few minutes, but existing engines bind mutable code to GPU weights, memory pools, and CUDA graphs, forcing 1-15.5 minute restarts and risking silent stale-graph replay, deadlocks, or masked bugs.
- Method: A serving engine that keeps early GPU binding on the data plane while making state ownership, bindings, and identity statically checked control-plane contracts, with a microkernel decoupling resident state from stateless logic, typed GPU bindings under a TLA+-checked epoch-aligned multi-rank transaction, and canonical state identities for residue-free reverts plus asynchronous cold-start verification.
- Key result: Commits 1-GPU code and configuration edits in 1.00-2.22 s (32x-99x faster than warm vLLM/SGLang restarts) and 4-GPU graph reloads in a 5.18 s median; across 4-12 h campaigns it blocks 12 silent-corrupting kernels, reverts regressions with zero HBM residue, and catches a warm-masked cold-start bug, with evolved engines reaching 19.0%-31.8% higher output throughput on unseen 256K AgentX traces.
- Caveat: Evaluated on three 27B-1.0T models across 1-4 GPUs and specific autonomous campaigns; throughput comparisons are against SGLang and prefix-cached DeepInfer.
- Why it matters: It treats the serving engine itself as an object of automated self-improvement, addressing safety and accountability gaps that block fast iteration.

### 6. FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation

- arXiv: `2611.37090`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), AMAP , Alibaba Group
- Problem: Video diffusion models generate convincing footage but routinely violate physical laws, and existing physics-aware reasoning agents that rewrite prompts gain little over a hand-written template.
- Method: Learns a model-specific prompt-communication policy through iterative self-improvement: a judge agent scores videos against physical criteria, an evolution agent revises the policy based on which criteria failed, and only revisions improving held-out performance are kept; at test time the frozen policy adds one prompt-writing step per task.
- Key result: On Physics-IQ and StEvo across three VDMs, FantasyEvo beats raw prompting by 8.5 and 24.7 points on average and surpasses prior agent-based methods by 3.4 and 13.3 points.
- Caveat: Results cover three VDMs and two physics benchmarks; the authors' motivating comparison shows prior agents exceeding a hand-written template by at most 4.6 points and falling below it in three of six settings.
- Why it matters: It reframes physics faithfulness as a model-specific communication problem learned offline, avoiding test-time feedback loops.

### 7. Stable3R: Streaming 3D Reconstruction with Stable Geometric References

- arXiv: `2611.41722`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), AMAP , Alibaba https :// venite-xjc.github 
- Problem: Streaming 3D reconstruction built by adapting offline feedforward models with causal attention and KV-caching suffers from irreversible bias in early frames, due to information-poor early caches and pose constraints anchored to the initial frame.
- Method: Establishes stable geometric references by refining historical caches and anchoring poses to prefixes rather than a single initial frame, using a lookahead-augmented attention mechanism that integrates future observations into past caches and a frame-equivariant architecture with relative-pose supervision adapted to causal prefixes.
- Key result: Experiments across multiple benchmarks show consistent reconstruction-quality gains within a strictly causal inference schedule.
- Caveat: The abstract reports consistent improvements without headline numbers; gains are scoped to strictly causal streaming inference.
- Why it matters: It identifies and addresses a structural instability in causal streaming reconstruction that affects real-time applications.

### 8. VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video Understanding

- arXiv: `2612.01732`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Taobao & Tmall Group of Alibaba
- Problem: Long-video question answering agents err in searching, retaining, or interpreting information, and as the execution harness improves the causes of remaining errors change, making fixed diagnostic guidance less effective.
- Method: Co-evolves the solver harness and its diagnostic policy with frozen model weights: a diagnostic agent groups failures into issue cards by hypothesized mechanism, guidance drives targeted harness revisions, paired validation measures repairs, regressions, and API cost, and feedback refines the diagnostic policy when harness evolution stalls.
- Key result: Across five long-video benchmarks, VideoCoEvo reaches 80.28% mean accuracy, improving over the initial harness, evolution with a fixed diagnostic policy, and direct editing from raw traces by 3.80, 1.30, and 2.05 points; over the first ten rounds policy evolution reduces mean validation regression rate by 21.7% relative to a fixed policy at similar repair rate.
- Caveat: Model weights are frozen and gains are measured on five long-video benchmarks; the co-evolution loop adds diagnostic-agent overhead whose cost is tracked but not summarized in the abstract.
- Why it matters: It shows that evolving the diagnostic policy alongside the harness reduces regressions, a failure mode of fixed-feedback agent improvement.

## Research Themes

- Agentic evaluation benchmarks that decompose pipelines into components or capability levels (Dream-Folding-Bench, PrevisWorld, DriveStreamBench, VideoCoEvo)
- Self-improving and self-evolving loops with verification or held-out acceptance to avoid regressions (RSInfer, FantasyEvo, VideoCoEvo, Delta-OPD)
- Streaming and causal inference for video and 3D (DriveStreamBench, Stable3R)
- Distillation and supervision conditioned on realized progress or model-specific behavior (Delta-OPD, FantasyEvo)

## Takeaway

This week's strongest papers pair new agentic benchmarks with methods that make self-improvement loops safer or cheaper. Dream-Folding-Bench and PrevisWorld show that component-level evaluation reveals where agents succeed and fail, while RSInfer, FantasyEvo, and VideoCoEvo add verification, held-out acceptance, or co-evolved diagnostics to keep iterative improvement from regressing. Streaming driving and 3D reconstruction work (DriveStreamBench, Stable3R) highlights persistent gaps in causal, continuous-time settings.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
