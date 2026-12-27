# arXiv Giant Watch - Daily - 2026-12-27

## Headline

Today's notable papers center on self-improving agents and distillation: RSIBench tests whether agents can revise their own harnesses and generalize to held-out tasks, while two Alibaba-affiliated analyses probe why sparse token supervision suffices in on-policy distillation. Professional-workflow evaluation (CADFlow) and code-anchored self-evolution round out the set.

## Notable Papers

### 1. RSIBench: Can AI Agents Improve Their Own Harnesses?

- arXiv: `2612.41450`
- Organizations: Google
- Attribution: verified - Google (United States), University of California , Santa Cruz 13 Google 14
- Problem: Whether today's agents can improve their own harnesses in a recursive self-improvement loop, and whether any gains generalize to unseen tasks.
- Method: RSIBench: at each round an agent revises its open-source Pi harness using task trajectories while model weights stay fixed; revisions that improve training performance replace the current harness, and the final harness is evaluated on held-out tasks across Terminal, Environment Learning, Software Engineering, and Science (100 tasks, seven models).
- Key result: Claude Opus 5 achieves an RSI lift of +8.33 percentage points across all held-out tasks; GPT-5.5 shows only +0.55 pp overall and uneven transfer, including an 8.33 pp loss on held-out tasks despite gains on Science training tasks.
- Caveat: Results are per-model and uneven, with cross-domain transfer varying across source-target pairs; the benchmark covers a single open-source harness (Pi) and 100 tasks, and the abstract reports no broader generalization claims.
- Why it matters: It provides an empirical testbed for a concrete near-term step toward recursive self-improvement and argues that RSI gains must be measured on held-out tasks rather than training performance.

### 2. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows

- arXiv: `2612.41332`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Token Foundry
- Problem: Whether multimodal LLM capability advances translate into reliable completion of professional CAD workflows, which existing benchmarks cover only as simple parts and isolated operations.
- Method: CADFlow: 130 professional CAD assignments across five domains (mechanical design, architecture, circuit and PCB design, among others), each pairing an engineering brief with heterogeneous materials such as drawings, specifications, and native CAD projects; evaluation combines programmatic checks of explicit constraints with independent agent inspection scoring functional correctness, engineering quality, and visual quality.
- Key result: Across twelve frontier (M)LLMs, the strongest agent reaches only 71.93 out of 100 and most score below 50; models often build plausible basic geometry but struggle with long-horizon coherence and professional assembly and manufacturing requirements.
- Caveat: Evaluation relies partly on independent agent inspection rather than purely programmatic checks, and the abstract reports aggregate scores without per-model breakdowns.
- Why it matters: It extends agent evaluation from isolated operations to complete professional workflows with explicit constraints, exposing a gap between benchmark capability and deployable expert-level productivity.

### 3. Plan Where You Can Predict: Continuous Visual Semantics for Video Generation

- arXiv: `2612.41068`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group
- Problem: Text-to-video diffusion prompts leave scene layout and motion underspecified, and quantized or re-encoded visual conditioning loses information.
- Method: Prax: an MLLM autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer, using a compact channel bottleneck, History-Adaptive Supervision (HAS) to align training and sampled histories, Temporal Semantic Alignment (TSA) to couple sampling noise across groups and inject temporal positions into cross-attention, and reward-based post-training on synthesized videos.
- Key result: With a 5B synthesizer, Prax reaches 82.83 Semantic Score and 27.93 Overall Consistency on VBench, and extends to instruction-guided video editing with 3.26 on OpenVE-Bench, remaining competitive with several larger unified models.
- Caveat: Reported metrics come from the authors' own evaluation on VBench and OpenVE-Bench; the abstract does not detail baselines or ablations beyond the stated comparisons.
- Why it matters: It shows a direct continuous-token interface between an MLLM planner and a diffusion transformer can improve semantic fidelity and consistency without quantization error or secondary re-encoding.

### 4. Do Soft Prompts Reduce Capability Interference in Multi-Teacher On-Policy Distillation?

- arXiv: `2612.40580`
- Organizations: Qwen
- Attribution: verified - Alibaba
- Problem: Whether a shared soft prompt protects existing skills when several teachers supervise the same frozen language model in multi-teacher on-policy distillation.
- Method: A theoretical analysis restricting prompt and weight update kernels to logit gradients summing to zero at each prefix, comparing restricted quadratic forms, constructing teacher pairs with identical training paths but opposite pairwise transfer signs, and deriving an exact finite-step identity for when a joint update increases a teacher's loss.
- Key result: The two updates agree on the sign of first-order transfer for every full-support teacher pair if and only if the restricted quadratic forms are positive scalar multiples; otherwise either update can show positive transfer while the other shows interference, and in a three-context example the weight update breaks one of two correct target answers while the prompt update can break neither or both.
- Caveat: The analysis is theoretical and the abstract explicitly states that whether shared prompts reduce interference in trained language models remains open.
- Why it matters: It cautions against assuming soft prompts mitigate capability interference and proposes measuring regressions at matched acquisition and reporting unreachable gains.

### 5. Why Do So Few Tokens Suffice for On-Policy Distillation? A Gradient-Based Analysis

- arXiv: `2612.40441`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Business Unit of Alibaba
- Problem: Why sparse token supervision works in on-policy distillation, given that dense supervision provides feedback on every student-generated token.
- Method: Gradient-based analysis across distinct teacher-student pairs for mathematical reasoning, code generation, and function calling; NormProxy, a lightweight token-scoring method requiring no per-token backpropagation; and decomposition of each selection method's AdamW update into components parallel and orthogonal to the full OPD update across six selection rules and three tasks.
- Key result: On average the top 5% of tokens by gradient norm account for over 90% of the net projection across tasks and training stages; with just 1% of tokens per batch, NormProxy rivals full OPD's final performance on all three tasks; training with the parallel component alone preserves most or all gains while the orthogonal component alone is ineffective or harmful.
- Caveat: Findings are empirical across three tasks and six selection rules; the abstract does not establish that the mechanism holds for other distillation settings or model scales.
- Why it matters: It offers a mechanistic explanation for sparse on-policy distillation and a cheap token-selection proxy, suggesting effective selection strategies share a gradient-direction preservation mechanism.

### 6. Beyond Consensus: Anchoring Self-Evolving Reasoning in Code Execution

- arXiv: `2612.40227`
- Organizations: Qwen
- Attribution: verified - Alibaba Group (China), Alibaba Group
- Problem: Self-evolving reasoning methods that generate their own problems lack reference answers, and Solver majority-vote pseudo-labels fail on hard boundary problems and train on shared errors.
- Method: Anchored Co-Evolution (ACE): a frozen Coder writes a program for each generated question, and that single artifact is used for verified ground-truth labels via execution consensus, privileged step reweighting of intermediate reasoning, and curriculum diversity via code embeddings.
- Key result: Across four backbones, ACE achieves the highest average accuracy on seven math benchmarks and three general reasoning benchmarks, with steady multi-round improvements and no training collapse.
- Caveat: The abstract reports aggregate benchmark rankings without per-backbone numbers, and the approach depends on a frozen Coder producing executable programs for generated questions.
- Why it matters: It replaces model consensus with deterministic code execution as the anchor for self-evolution, addressing a known failure mode of majority-vote pseudo-labels on hard problems.

### 7. Grid Optimization Foundational Models with Multi-Task Pre-Training

- arXiv: `2612.39979`
- Organizations: Google
- Attribution: verified - Google (United Kingdom), Google DeepMind (United Kingdom), Google DeepMind London , United Kingdom
- Problem: Prior neural grid optimization work focuses almost entirely on classical Optimal Power Flow, while transmission system operators must solve many other optimization problems in planning and operation.
- Method: Multi-task learning to train a foundational grid optimization model that specializes to a particular TSO's topology, operational capabilities, and responsibilities, rather than attempting topology generalization.
- Key result: On small and large test cases, models simultaneously pre-trained on three distinct optimization tasks achieve positive transfer and outperform equivalent single-task models.
- Caveat: The abstract reports positive transfer and single-task comparisons without numeric results, and the setting is specialized to a particular TSO rather than topology-general.
- Why it matters: It argues that a multi-task, single-operator setting is both more aligned with real deployment constraints and better performing than topology-general approaches.

## Research Themes

- Self-improvement and self-evolution of agents and reasoning models, evaluated against held-out tasks or deterministic anchors (RSIBench, ACE)
- Gradient- and theory-level analysis of distillation and capability interference (soft-prompt interference analysis, NormProxy token selection)
- Evaluation of agents on long-horizon professional workflows with explicit constraints (CADFlow)
- Direct continuous visual conditioning for generative video (Prax)

## Takeaway

The day's strongest signal is a shift from capability claims to verification: RSIBench measures self-improvement on held-out tasks, CADFlow scores complete professional CAD workflows, and ACE replaces majority-vote pseudo-labels with code execution. Alongside this, two analyses of on-policy distillation show that sparse token supervision works because learning concentrates in a small set of high-gradient tokens, while shared soft prompts are not guaranteed to reduce capability interference.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
