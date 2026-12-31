# arXiv Giant Watch - Monthly - 2026-12-31

## Headline

December 2026 arXiv submissions show a strong push toward agentic benchmarks and self-improving systems, with notable results in autonomous physics research, website reconstruction, and test-time search. Several papers also advance efficient multimodal generation and reinforcement learning for agents.

## Notable Papers

### 1. OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics

- arXiv: `2612.18501`
- Organizations: Google
- Attribution: verified - Google (United States), Harvard University , 9 Google ,
- Problem: Measuring whether autonomous AI agents can make verifiable advances on open problems in physics, where optimal solutions are unknown.
- Method: OpenPhysics-Bench: 50 research tasks across seven physics subdomains (41 open problems), each with a research reference and programmatic verifier; validated by expert review, adversarial verifier testing, and trajectory audits. Evaluates 20 model-harness configurations over 1,200 autonomous runs with a six-hour budget per task.
- Key result: AI agents advance beyond established research references on 30 of the 41 open problems; experiments yield 35 new scientific results identified through independent verification and literature comparison, including optimal distances for seven quantum error-correcting code-table entries, proofs of periodic three-body orbits, and a five-charge configuration with more equilibrium points than conjectured by Maxwell.
- Caveat: Results are benchmark- and verifier-dependent; the abstract notes agents are more successful at advancing existing results via proofs and certified computations than through new constructions or optimization.
- Why it matters: Provides a concrete, verifier-grounded testbed for autonomous scientific discovery and reports independently verified new results, moving beyond static QA benchmarks.

### 2. WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?

- arXiv: `2612.39766`
- Organizations: Google
- Attribution: verified - Google (United States), University of California , Santa Cruz 14 Google 15
- Problem: Can AI agents rebuild a full-stack website solely by exploring a reference site through a browser, without source code access?
- Method: WebsiteBench: 70 expert-built full-stack websites; agents get 16 hours to explore and build an offline replica, evaluated by 46,916 hidden tests covering page responses, visual fidelity, multi-step interactions, and state persistence. Also tests human exploration traces as assistance on 18 websites.
- Key result: Across eight frontier models, overall test pass rates range from 7.3% to 26.1%. The best model (Claude Opus 5.5) passes 71.2% of individual page-response tests but only 21.8% of interactive workflow tests; agents fail to reproduce 89.7% of explored stateful workflows. Providing Grok 4.6 with human exploration traces raises mean per-site score from 2.8% to 9.8%.
- Caveat: Results reflect a specific benchmark and time budget; the abstract identifies failure modes (underexploration, failure to implement observed behavior, early stopping) rather than claiming general agent capability.
- Why it matters: Establishes a demanding end-to-end benchmark showing that browser-based website reconstruction remains far from solved, especially for interactive and stateful behavior.

### 3. RSIBench: Can AI Agents Improve Their Own Harnesses?

- arXiv: `2612.41450`
- Organizations: Google
- Attribution: verified - Google (United States), University of California , Santa Cruz 13 Google 14
- Problem: Can today's agents improve their own harnesses (context, tools, feedback) and generalize those gains to unseen tasks?
- Method: RSIBench: agents iteratively revise an open-source Pi harness using task trajectories while model weights stay fixed; revisions that improve training tasks replace the current harness. Evaluates seven models on 100 tasks across Terminal, Environment Learning, Software Engineering, and Science, measuring held-out RSI lift.
- Key result: Claude Opus 5 achieves an RSI lift of +8.33 percentage points across all held-out tasks. GPT-5.5 shows a small overall gain (+0.55 pp) and uneven transfer, losing 8.33 pp on held-out tasks despite improving on Science training tasks; cross-domain transfer varies.
- Caveat: Gains are model-dependent and uneven; the abstract emphasizes the importance of held-out evaluation because training-task improvements do not reliably generalize.
- Why it matters: Provides an empirical testbed for a concrete near-term step toward recursive self-improvement and highlights the gap between training-task and held-out generalization.

### 4. Thanks for Failing: Better Test-Time Search from Wrong Attempts

- arXiv: `2612.21487`
- Organizations: Meta
- Attribution: verified - Meta (United States)
- Problem: Test-time scaling methods face competing strengths: independent sampling explores diverse solutions but cannot leverage prior failures, while sequential revision uses failures but becomes less diverse and can be trapped by failed reasoning.
- Method: Failure Logit Extrapolation (FLEx), a training-free contrastive decoding algorithm that extrapolates the difference between token-level logits generated independently and sequentially. Evaluated across six math, coding, and instruction-following benchmarks and eight models from 4B to 235B parameters.
- Key result: FLEx improves solve@8 over independent sampling by 3.3 pp and over sequential sampling by 11.5 pp on average. On four math benchmarks it increases answer diversity (fraction of unique answers) by 5.9 pp, growing to 7.3 pp on problems all three methods fail to solve. Gains increase with more retained failed attempts and more sampling budget; FLEx-collected trajectories also improve downstream accuracy in rejection sampling.
- Caveat: Results are averaged across specified benchmarks and models; the abstract does not claim universal superiority across all tasks or budgets.
- Why it matters: Offers a simple, training-free way to combine the strengths of independent and sequential test-time search, with direct benefits for post-training pipelines.

### 5. Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

- arXiv: `2612.28290`
- Organizations: Google
- Attribution: verified - Google (United States), Google Cloud AI ,, Google Research
- Problem: Developing search agents requires repeated, costly searches and questions that remain challenging as the agent improves.
- Method: Cirrus-Search-35B trained from Qwen3.5-35B-A3B using its own searches to refine training questions. Uses a local environment approximating live web search over 645 million documents, evidence graphs from hyperlinked Wikipedia articles, two synthesis loops (high-throughput screening and verification-guided), SFT cold start, and asynchronous RL with outcome-gated rewards.
- Key result: On an internal evaluation set, the first RL round raises accuracy from 46.8% after SFT to 69.6%; after policy-guided synthesis, a second RL round reaches 73.1%. Cirrus-Search-35B achieves 95.5% on fixed-corpus BrowseComp-Plus, 85.6% on BrowseComp with live search, 55.4% on text-only HLE with tools, and 88.0% on DeepSearchQA; a multi-agent configuration raises these to 89.1%, 59.4%, and 90.9%.
- Caveat: Some results are on an internal evaluation set and a local search approximation; the abstract notes the model is among leading search agents with at most 35B parameters rather than claiming universal state of the art.
- Why it matters: Demonstrates a self-improving training loop where an agent's own searches guide synthesis of harder tasks, improving search capability at the 35B scale.

### 6. ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

- arXiv: `2612.21970`
- Organizations: Meta
- Attribution: verified - Meta (United States)
- Problem: In agentic RL on long-horizon tasks, fixed tasks become trivially solved or remain unsolved as the policy improves, providing no learning signal and causing performance plateaus.
- Method: ArtRL: every training task adapts its difficulty to the policy. When a task gives no signal, a coding agent rewrites the instruction, environment, reference solution, and verifier. Four designs: trace-guided rewriting, two-level task memory, decoupled verification (a second agent writes the verifier blind to the reference solution), and asynchronous task refresh.
- Key result: With RL alone (no SFT) on 1,235 seed tasks, ArtRL lifts Qwen3.5-9B from 22.2% to 40.2% on Terminal-Bench 2.1, more than doubling the gain of fixed-task RL (31.0%) and exceeding Tmax-9B trained on 15K tasks (26.5%). On 35B-A3B and 122B-A10B it rises from 31.7% and 42.9% to 46.1% and 56.0%, while fixed-task RL stalls at 39.6% and 50.8%. Gains transfer to held-out coding, enterprise, and other benchmarks and unseen harnesses.
- Caveat: Results are on specified benchmarks and model scales; the abstract notes the least reward hacking on a reward-hacking benchmark but does not claim absence of hacking.
- Why it matters: Turns training data into a living part of the RL loop, with agents rewriting the tasks that train other agents—a concrete step toward recursive self-improvement.

### 7. Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?

- arXiv: `2612.05675`
- Organizations: Google
- Attribution: verified - Google (United States), Google DeepMind (United Kingdom), Google, Google Deepmind ,
- Problem: How reliably can coding agents predict three-dimensional protein structures from amino acid sequences across a standardized set of targets?
- Method: Dream-Folding-Bench: coding agents predict all-atom structures under fixed time budgets without auxiliary neural networks, evaluated on CASP16 targets in open-book (database access) and closed-book settings. Evaluates 12 frontier coding agents from Google, OpenAI, and Anthropic.
- Key result: The best agents (Fable 5.2) achieve a mean GDT_TS of 56.9 in the open-book setting and 24.1 in the closed-book setting. With database access, agents approach AlphaFold 3 on targets with close structural templates, but their mean GDT_TS falls below half of AlphaFold 3's on targets with no template match. Rosetta and traditional force-field feedback barely outperform random guessing when selecting the better of two attempts by the same agent.
- Caveat: The abstract states these results show we have 'totally underestimated the power of coding agents on protein folding,' but performance still lags AlphaFold 3 on hard targets and feedback-based selection is weak.
- Why it matters: Extends agentic benchmarking into structural biology and reveals both surprising capability and clear limits of coding agents for scientific prediction.

### 8. NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems

- arXiv: `2612.06455`
- Organizations: Google
- Attribution: verified - Google (United States), Google , Mountain View , CA , USA
- Problem: LLM multi-agent systems increasingly rely on a central coordinator whose load grows with team size and whose failure halts the system; animal groups coordinate without one.
- Method: NatureSwarm: an adaptive organization that adopts leaderless animal-group mechanisms by task and follows a coordinator only while it serves the team promptly. Compared against a coordinator and single-mechanism designs in three testbeds with up to 1,024 agents (collective decisions, drone rescue, epidemic response).
- Key result: With 128 drones in a wildfire rescue, coordinators run by smaller LLMs saved 41% of victims versus 79% for drones using response-threshold task allocation. With 1,024 drones, NatureSwarm run by a smaller model came close to a frontier-model coordinator at under a third of the price per episode. When radio range was cut or the base fell silent, NatureSwarm rescued 9.9 to 46.9 percentage points more victims than the strongest central designs tested.
- Caveat: Results are from three specified testbeds and simulated settings; the abstract notes central control works while every agent can be reached in time.
- Why it matters: Shows that leaderless, nature-inspired coordination can scale LLM multi-agent systems more robustly and cheaply than central coordination under communication constraints.

## Research Themes

- Agentic benchmarks for complex, verifiable tasks (website reconstruction, autonomous physics research, protein folding, large-scale multi-agent coordination)
- Self-improving and self-evolving agent training loops (harness revision, policy-guided task synthesis, online task rewriting)
- Test-time search and inference-time scaling that leverage failures and diversity (contrastive decoding from failed attempts)

## Daily-edition continuity (separate from monthly ranking)

The daily editions covered 26 distinct papers in the rollup (2026-12-02–2026-12-31; 9 editions). Monthly ranking above uses the monthly window's own evidence; daily recurrence is included only for continuity.

Recurring across multiple daily editions (4):

- Do Soft Prompts Reduce Capability Interference in Multi-Teacher On-Policy Distillation? (arXiv:2612.40580; 3 appearances; 2026-12-25, 2026-12-26, 2026-12-27; best daily rank #1)
- CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows (arXiv:2612.41332; 2 appearances; 2026-12-26, 2026-12-27; best daily rank #1)
- Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own? (arXiv:2612.05675; 2 appearances; 2026-12-05, 2026-12-06; best daily rank #1)
- Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis (arXiv:2612.28290; 2 appearances; 2026-12-19, 2026-12-20; best daily rank #1)

Covered once in the daily editions (22):

- Imagining: Text-Only Training for Streaming Omni-Modal Interaction (arXiv:2612.38500; 1 appearances; 2026-12-24; best daily rank #1)
- RSIBench: Can AI Agents Improve Their Own Harnesses? (arXiv:2612.41450; 1 appearances; 2026-12-27; best daily rank #1)
- SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering (arXiv:2612.17180; 1 appearances; 2026-12-13; best daily rank #1)
- CARTER: Capability-Aware Reinforcement for Tool-Efficient visual Reasoning (arXiv:2612.16930; 1 appearances; 2026-12-13; best daily rank #2)
- RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement (arXiv:2612.05815; 1 appearances; 2026-12-06; best daily rank #2)
- ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers? (arXiv:2612.06314; 1 appearances; 2026-12-05; best daily rank #2)
- Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation (arXiv:2612.05977; 1 appearances; 2026-12-06; best daily rank #3)
- Plan Where You Can Predict: Continuous Visual Semantics for Video Generation (arXiv:2612.41068; 1 appearances; 2026-12-27; best daily rank #3)
- RRL-HOI: Reflective Reinforcement Learning for Open-Vocabulary HOI Detection (arXiv:2612.16593; 1 appearances; 2026-12-13; best daily rank #3)
- Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning (arXiv:2612.16144; 1 appearances; 2026-12-13; best daily rank #4)
- MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine (arXiv:2612.05872; 1 appearances; 2026-12-06; best daily rank #4)
- CurveK: Throughput-Curve Estimation for Batched Speculative Decoding (arXiv:2612.05252; 1 appearances; 2026-12-06; best daily rank #5)
- Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models (arXiv:2612.15996; 1 appearances; 2026-12-13; best daily rank #5)
- Why Do So Few Tokens Suffice for On-Policy Distillation? A Gradient-Based Analysis (arXiv:2612.40441; 1 appearances; 2026-12-27; best daily rank #5)
- Beyond Consensus: Anchoring Self-Evolving Reasoning in Code Execution (arXiv:2612.40227; 1 appearances; 2026-12-27; best daily rank #6)
- CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization (arXiv:2612.04850; 1 appearances; 2026-12-06; best daily rank #6)
- Surrogate Choice Shapes Black-Box Optimization Benchmarking Conclusions: An Industrial Case Study (arXiv:2612.15966; 1 appearances; 2026-12-13; best daily rank #6)
- From Stable Semantics to Fine-grained Signals: Hierarchical Semantic Residual Learning for Scalable, Robust and Predictable Recommendation (arXiv:2612.15929; 1 appearances; 2026-12-13; best daily rank #7)
- Grid Optimization Foundational Models with Multi-Task Pre-Training (arXiv:2612.39979; 1 appearances; 2026-12-27; best daily rank #7)
- TraceScope: Tracing Failures from Evidence to Decision in Upper-GI Endoscopy (arXiv:2612.05242; 1 appearances; 2026-12-06; best daily rank #7)
- A Geometric Analysis of Density and Amplitude Coupling in Classifier-Free Guidance (arXiv:2612.05170; 1 appearances; 2026-12-06; best daily rank #8)
- Auditing Evidence Use in LLM Judges: An Evidence-Contract Pilot (arXiv:2612.15729; 1 appearances; 2026-12-13; best daily rank #8)

## Takeaway

December 2026 submissions emphasize rigorous, verifier-grounded benchmarks for agentic capabilities and concrete mechanisms for self-improvement, from harness evolution to task rewriting. Results show meaningful progress—such as verified physics advances and strong search-agent performance—while also exposing persistent gaps in generalization, interactive fidelity, and hard scientific targets.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.