# arXiv Giant Watch - Weekly - 2026-12-19

## Headline

This week's notable work spans autonomous scientific research, adaptive agent training and test-time search, long-horizon software agents, image generation, attention efficiency, and online forecasting. Several papers report strong benchmark gains, though many results are benchmark-specific or internally evaluated.

## Notable Papers

### 1. OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics

- arXiv: `2612.18501`
- Organizations: Google
- Attribution: verified - Google (United States), Harvard University , 9 Google ,
- Problem: Measuring whether autonomous AI agents can make verifiable progress on open physics problems when the optimal solution is unknown.
- Method: A benchmark of 50 physics research tasks (41 open problems) with literature or verified research references, programmatic verifiers, expert review, adversarial verifier testing, and trajectory audits; 20 model-harness configurations evaluated over 1,200 runs with a six-hour budget per task.
- Key result: Agents advanced beyond established research references on 30 of 41 open problems, and the experiments yielded 35 new scientific results identified through independent verification and literature comparison, including optimal distances for seven quantum error-correcting code-table entries, proofs of periodic three-body orbits, and a five-equal-positive-charge configuration with more equilibrium points than conjectured by Maxwell.
- Caveat: Results are benchmark- and verifier-dependent, and the abstract notes agents were more successful at advancing existing results through proofs and certified computations than through new constructions or optimization.
- Why it matters: It offers a concrete, verifier-backed way to assess autonomous AI research in physics and reports independently verified new results rather than only benchmark scores.

### 2. ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

- arXiv: `2612.21970`
- Organizations: Meta
- Attribution: verified - Meta (United States)
- Problem: Fixed agentic RL tasks become trivially solved or remain out of reach as the policy improves, providing no learning signal and causing performance plateaus.
- Method: ArtRL adaptively rewrites each training task's instruction, environment, reference solution, and verifier when it gives no signal, using trace-guided rewriting, two-level task memory, decoupled blind verification, and asynchronous task refresh alongside RL.
- Key result: With RL alone on 1,235 seed tasks, ArtRL lifts Qwen3.5-9B from 22.2% to 40.2% on Terminal-Bench 2.1, versus 31.0% for fixed-task RL, and raises 35B-A3B and 122B-A10B from 31.7% and 42.9% to 46.1% and 56.0%.
- Caveat: The abstract reports gains on selected benchmarks and models and describes the approach as a step toward recursive self-improvement; broader generalization and long-term stability are not established here.
- Why it matters: It turns training tasks into an adaptive part of the RL loop, addressing the plateau problem in long-horizon agent training.

### 3. Thanks for Failing: Better Test-Time Search from Wrong Attempts

- arXiv: `2612.21487`
- Organizations: Meta
- Attribution: verified - Meta (United States)
- Problem: Independent sampling in test-time scaling explores diverse solutions but cannot use prior failures, while sequential revision uses failures but loses diversity and can get trapped by failed reasoning.
- Method: Failure Logit Extrapolation (FLEx), a training-free contrastive decoding algorithm that extrapolates the difference between token-level logits generated independently and sequentially, studied alongside four ways to combine the two sampling strategies.
- Key result: Across six math, coding, and instruction-following benchmarks and eight models from 4B to 235B parameters, FLEx improves solve@8 by 3.3pp over independent sampling and 11.5pp over sequential sampling on average, and increases answer diversity by 5.9pp on four math benchmarks.
- Caveat: Gains are averaged across the reported benchmarks and models; the abstract does not establish uniform improvement on every task or model.
- Why it matters: It shows that failed attempts can be exploited at inference time without training, with direct benefits for rejection sampling and post-training pipelines.

### 4. Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

- arXiv: `2612.28290`
- Organizations: Google
- Attribution: probable - https://huggingface.co/google
- Problem: Training search agents to retain findings over long searches, judge evidence sufficiency, and choose tools and queries requires repeated costly searches and questions that stay challenging as the agent improves.
- Method: Cirrus-Search-35B is trained from Qwen3.5-35B-A3B using its own searches to refine training questions, a local environment approximating live web search over 645 million documents, evidence graphs from hyperlinked Wikipedia articles, two synthesis loops, SFT cold start, and asynchronous RL with outcome-gated rewards.
- Key result: On an internal evaluation set, accuracy rises from 46.8% after SFT to 69.6% after the first RL round and 73.1% after a second round guided by the updated policy; the model scores 95.5% on fixed-corpus BrowseComp-Plus and 85.6% on live-search BrowseComp.
- Caveat: Organization attribution is a probable Hugging Face organization match, not a confirmed affiliation; several headline results are on an internal evaluation set, and the multi-agent configuration is reported separately.
- Why it matters: It demonstrates a policy-guided task-synthesis loop for search agents and reports strong results at the 35B scale, including transfer to live search.

### 5. Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model

- arXiv: `2612.18943`
- Organizations: Qwen
- Attribution: probable - https://huggingface.co/Qwen
- Problem: Open image generation models tend to excel in specific verticals, while proprietary general-purpose pipelines are opaque and computationally heavy, leaving a need for a general, fast, strong open foundation model.
- Method: Qwen-Image-2.1 unifies text-to-image generation, single- and multi-image editing, and transparent image generation using latent-aligned RGB and RGBA VAEs, decoupled RGB–RGBA post-training with on-policy distillation, and hybrid-granularity causal attention with reusable static KV caches.
- Key result: For 1024x1024 generation with eight same-resolution reference images, the hybrid attention yields a 6.70x end-to-end speedup over the full-attention baseline, and the model ranks first among open-source models on both text-to-image and single-image editing in LMArena.
- Caveat: Organization attribution is a probable Hugging Face organization match, not a confirmed affiliation; the abstract reports LMArena rankings and a specific speedup configuration rather than a broad independent evaluation.
- Why it matters: It targets a unified open image-generation foundation model with transparent-image support and substantially faster inference for multi-reference editing.

### 6. Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries

- arXiv: `2612.23859`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group, Alibaba Token Hub , Alibaba Group
- Problem: Long-horizon software agents rely on context compaction, but sparse terminal rewards conflate pre-compaction history with later decisions, making outcome and efficiency credit hard to localize.
- Method: Hinge treats compaction boundaries as comparison points, sampling alternative continuations from a shared pre-compaction history to separate credit for accumulated history from credit for subsequent decisions and to localize efficiency feedback.
- Key result: With Qwen3.5-9B and a 64k working context, Hinge achieves success rates of 37.66%, 52.40%, and 36.80% on SWE-rebench, SWE-bench Verified, and SWE-bench Multilingual, outperforming CompactionRL (PPO) and GRPO; on tasks solved by both Hinge and GRPO, it uses 30.7–39.1% fewer environment actions and 7.6–21.7% fewer generated tokens.
- Caveat: Results are reported for a specific 9B model and 64k context on three software benchmarks; the abstract does not establish transfer to other model scales or domains.
- Why it matters: It provides a principled way to assign credit across context compaction boundaries, improving both success and efficiency for long-horizon software agents.

### 7. BCA: Bidirectional Causal Attention

- arXiv: `2612.22625`
- Organizations: Meta
- Attribution: verified - Meta (United States)
- Problem: Causal attention reuses a frozen KV cache efficiently, but earlier keys cannot absorb right context observed after them, limiting bidirectional decoding without re-encoding the prefix.
- Method: Bidirectional Causal Attention (BCA) encodes each key's right context with segmental linear attention, uses attention folding to rewrite the right-context contribution as a query–key dot product, and keeps decoding append-only with dedicated kernels.
- Key result: On a compute-optimal ladder from 3e18 to 1e21 FLOPs, full attention needs 15–26% more compute to match BCA's loss; BCA also improves long-context performance on RULER up to 128K and mitigates the accuracy drop of standard causal attention on value-before-key retrieval.
- Caveat: The abstract reports training-step comparability with dedicated kernels and specific compute and long-context evaluations; broader deployment and kernel availability are not established here.
- Why it matters: It offers a native way to combine causal decoding efficiency with bidirectional context, with reported compute and long-context benefits.

### 8. Near-Optimal Regret in U-Calibration for Every Proper Loss

- arXiv: `2612.25866`
- Organizations: Google
- Attribution: verified - Google (United States), Google Research
- Problem: It is unknown whether a single online forecasting algorithm can achieve minimax optimal regret for every proper loss, partly because the minimax regret rate for an arbitrary proper loss was not known.
- Method: The authors propose a single algorithm and provide a general characterization of minimax regret for an arbitrary proper loss, analyzing simultaneous regret across bounded and unbounded proper losses.
- Key result: The algorithm simultaneously achieves, up to a K log T factor where K is the number of labels, the optimal regret for every proper loss, and the gap can be removed in many common cases.
- Caveat: The main guarantee includes a K log T factor in general; truly universal optimality is established only for the common loss classes where the gap is removed.
- Why it matters: It advances U-calibration toward a single universally near-optimal forecasting algorithm and supplies a simple characterization of minimax regret for arbitrary proper losses.

## Research Themes

- Adaptive training loops for agents: ArtRL rewrites tasks online, Cirrus-Search-35B synthesizes harder questions from its own searches, and Hinge localizes credit at compaction boundaries.
- Exploiting failure and feedback at inference or training time: FLEx uses failed attempts in test-time search, while Hinge and ArtRL derive learning signals from where agents fail or stall.
- Efficient long-context and long-horizon execution: BCA adds bidirectional context to causal attention, and Hinge targets efficient long-horizon software-agent rollouts.
- Open foundation models and benchmarks: Qwen-Image-2.1 targets a general open image-generation model, while OpenPhysics-Bench provides verifier-backed evaluation of autonomous AI research.

## Takeaway

The strongest signals this week are in agent training and inference: adaptive task synthesis, failure-aware search, and compaction-aware credit assignment all report meaningful gains over fixed or naive baselines. Generative media and attention efficiency also advanced, with Qwen-Image-2.1 and BCA reporting concrete speed or compute benefits. Several headline numbers remain benchmark-specific or come from internal evaluations, so independent replication is still needed.

## Daily-Edition Continuity

The supplied rollup contains 1 daily edition(s), dated 2026-12-13. It covered 8 papers; none can be called recurring across multiple daily editions from this evidence, and no entry has more than one appearance. None of the papers selected for this weekly report overlaps the daily-edition list. Weekly ranking remains based on this week's evidence.

Daily papers already covered:

- `2612.17180` — SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering (daily appearances: 1; date(s): 2026-12-13; best daily rank: 1)
- `2612.16930` — CARTER: Capability-Aware Reinforcement for Tool-Efficient visual Reasoning (daily appearances: 1; date(s): 2026-12-13; best daily rank: 2)
- `2612.16593` — RRL-HOI: Reflective Reinforcement Learning for Open-Vocabulary HOI Detection (daily appearances: 1; date(s): 2026-12-13; best daily rank: 3)
- `2612.16144` — Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning (daily appearances: 1; date(s): 2026-12-13; best daily rank: 4)
- `2612.15996` — Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models (daily appearances: 1; date(s): 2026-12-13; best daily rank: 5)
- `2612.15966` — Surrogate Choice Shapes Black-Box Optimization Benchmarking Conclusions: An Industrial Case Study (daily appearances: 1; date(s): 2026-12-13; best daily rank: 6)
- `2612.15929` — From Stable Semantics to Fine-grained Signals: Hierarchical Semantic Residual Learning for Scalable, Robust and Predictable Recommendation (daily appearances: 1; date(s): 2026-12-13; best daily rank: 7)
- `2612.15729` — Auditing Evidence Use in LLM Judges: An Evidence-Contract Pilot (daily appearances: 1; date(s): 2026-12-13; best daily rank: 8)

Recurring across multiple daily editions: none in the supplied rollup.

Weekly-selected papers also present in the daily rollup: none.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
