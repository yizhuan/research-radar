# arXiv Giant Watch - Daily - 2026-12-25

## Headline

A single qualifying paper offers a theoretical analysis of whether shared soft prompts reduce capability interference in multi-teacher on-policy distillation, concluding the question remains open for trained language models.

## Notable Papers

### 1. Do Soft Prompts Reduce Capability Interference in Multi-Teacher On-Policy Distillation?

- arXiv: `2612.40580`
- Organizations: Qwen
- Attribution: verified - Alibaba
- Problem: Whether a shared soft prompt protects a frozen language model's existing skills when several teachers supervise the same student in multi-teacher on-policy distillation.
- Method: Theoretical analysis restricting prompt and weight update kernels to logit gradients summing to zero at each prefix, comparing the resulting quadratic forms, constructing teacher pairs with identical training paths but opposite pairwise transfer signs, and deriving an exact finite-step identity for when a joint update increases a teacher's loss; illustrated with a three-context example.
- Key result: The two updates agree on the sign of first-order transfer for every full-support teacher pair if and only if the restricted quadratic forms are positive scalar multiples; otherwise one update can show positive transfer while the other shows interference, and identical training paths can yield opposite transfer signs. The paper proposes measuring regressions at matched acquisition and reporting unreachable gains.
- Caveat: The authors explicitly state that whether shared prompts reduce interference in trained language models remains open; the results are theoretical and the three-context example is illustrative rather than an empirical benchmark.
- Why it matters: It cautions against assuming soft prompts inherently mitigate capability interference and offers concrete diagnostics (matched-acquisition regression measurement, reporting unreachable gains) for evaluating multi-teacher distillation.

## Research Themes

- Capability interference and transfer in multi-teacher on-policy distillation
- Theoretical characterization of prompt versus weight updates under shared supervision

## Takeaway

Only one paper in this window met the verified-or-probable organization criterion, so the selection is narrow. It contributes a theoretical warning that shared soft prompts do not automatically prevent interference and that identical training paths can hide opposite transfer effects. The practical implication is to evaluate distillation with matched-acquisition regression measurements rather than assuming prompt-based protection.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
