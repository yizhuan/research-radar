# arXiv Giant Watch - Daily - 2026-12-26

## Headline

Two papers from the 2026-12-26 window probe agent reliability and distillation interference: CADFlow benchmarks multimodal agents on full professional CAD workflows, while a theoretical study questions whether shared soft prompts reduce capability interference in multi-teacher on-policy distillation.

## Notable Papers

### 1. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows

- arXiv: `2612.41332`
- Organizations: Qwen
- Attribution: probable - https://huggingface.co/Qwen
- Problem: Existing CAD benchmarks focus on simple parts and isolated operations, leaving complete professional CAD workflows underexplored, so it is unclear whether multimodal agent capability gains translate into reliable completion of expert workflows.
- Method: Introduces CADFlow, a benchmark of 130 professional CAD assignments across five domains (mechanical design, architecture, circuit and PCB design, among others), each pairing an engineering brief with heterogeneous materials such as drawings, specifications, and native CAD projects; evaluation combines programmatic checks of explicit constraints with independent agent inspection, scoring functional correctness, engineering quality, and visual quality separately.
- Key result: Across twelve frontier (M)LLMs, the strongest agent reaches only 71.93 out of 100 and most score below 50; models often construct plausible basic geometry but struggle to maintain coherence across long-horizon workflows and satisfy professional assembly and manufacturing requirements.
- Caveat: The Qwen organization attribution is probable, not verified, and rests on a Hugging Face organization link rather than a stated arXiv affiliation; the abstract reports aggregate scores without per-model breakdowns.
- Why it matters: It shifts multimodal agent evaluation from isolated CAD operations toward end-to-end professional deliverables, exposing a substantial gap between plausible geometry generation and coherent, manufacturable design.

### 2. Do Soft Prompts Reduce Capability Interference in Multi-Teacher On-Policy Distillation?

- arXiv: `2612.40580`
- Organizations: Qwen
- Attribution: verified - Alibaba
- Problem: It is unclear whether a shared soft prompt protects existing skills when several teachers supervise the same student in multi-teacher on-policy distillation into one prompt on a frozen language model.
- Method: A theoretical analysis restricting prompt and weight update kernels to logit gradients that sum to zero at each prefix, comparing the resulting quadratic forms, constructing teacher pairs with identical training paths but opposite signs of pairwise transfer, and deriving an exact finite-step identity for when a joint update increases either teacher's loss; the paper proposes measuring regressions at matched acquisition and reporting unreachable gains.
- Key result: The two updates agree on the sign of first-order transfer for every full-support teacher pair if and only if the restricted quadratic forms are positive scalar multiples; otherwise either update can show positive transfer while the other shows interference, and teacher pairs can produce identical training paths yet opposite signs of pairwise transfer. In a three-context example, the weight update breaks one of two correct target answers while the prompt update can break neither or both.
- Caveat: The analysis is theoretical and the abstract explicitly states that whether shared prompts reduce interference in trained language models remains open; the three-context example is illustrative rather than an empirical model result.
- Why it matters: It cautions against assuming shared soft prompts mitigate capability interference in multi-teacher distillation and offers concrete diagnostics for detecting regressions and unreachable gains.

## Research Themes

- Reliability of learned systems under multi-objective or multi-teacher pressure: CADFlow shows agents failing long-horizon professional constraints, while the distillation study shows updates can trade off teachers' capabilities.
- Evaluation and diagnosis beyond aggregate scores: CADFlow separates functional, engineering, and visual quality, and the distillation paper proposes measuring regressions at matched acquisition and reporting unreachable gains.

## Takeaway

Both selected papers concern whether capability gains hold up under demanding conditions: CADFlow finds frontier multimodal agents far from reliable on complete professional CAD workflows, and the distillation analysis shows shared soft prompts do not automatically prevent capability interference. The CADFlow Qwen attribution is only probable and should be treated as best-effort, while the distillation paper's Qwen attribution is verified via its Alibaba affiliation.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
