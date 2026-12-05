# arXiv Giant Watch - Daily - 2026-12-05

## Headline

Two arXiv preprints probe agent and tokenizer scaling: a benchmark tests whether coding agents can fold proteins without auxiliary neural networks, and ScaleTok asks how latent token budgets should scale for diffusion transformers.

## Notable Papers

### 1. Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?

- arXiv: `2612.05675`
- Organizations: Google
- Attribution: probable - https://huggingface.co/google
- Problem: The paper asks how reliably coding agents can predict three-dimensional protein structures from amino acid sequences across a standardized set of targets, without using auxiliary neural networks.
- Method: The authors introduce Dream-Folding-Bench, which asks coding agents to predict all-atom structures under fixed time budgets. They evaluate 12 frontier coding agents from Google, OpenAI, and Anthropic on CASP16 targets in open-book (database access) and closed-book (no database access) settings.
- Key result: The best agents, Fable 5.2, achieve a mean GDT_TS of 56.9 in the open-book setting and 24.1 in the closed-book setting. With database access, agents approach AlphaFold 3 on targets with close structural templates, while their mean GDT_TS falls below half of AlphaFold 3's on targets for which template search finds no match. Rosetta and traditional force-field feedback barely outperforms random guessing when selecting the better of two attempts by the same agent during a session.
- Caveat: Organization attribution is probable, not confirmed. The abstract's claims are limited to the benchmark's CASP16 targets and fixed time budgets; the reported comparison is against AlphaFold 3 as described in the abstract.
- Why it matters: It offers a standardized test of coding agents as protein-structure predictors and reports a large gap between database-assisted and closed-book performance.

### 2. ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?

- arXiv: `2612.06314`
- Organizations: Google
- Attribution: probable - https://huggingface.co/google
- Problem: Training generative vision models natively across multiple resolutions and aspect ratios is costly with standard patch-based tokenizers, because visual token count grows linearly with image area while self-attention cost in a diffusion transformer grows quadratically with token count.
- Method: The authors introduce ScaleTok, a continuous visual tokenizer that decouples latent sequence length from the patch grid. Its Continuous Aspect-Aware Positional Embeddings (CAPE) crop a shared coordinate grid to each aspect ratio before interpolation, enabling comparison of fixed, square-root, and linear allocation while training a single tokenizer per configuration jointly across four ImageNet-1K geometries. They also vary padded text positions while holding the class name and visual budget fixed.
- Key result: With a ViT-B/16 backbone, additional padded text positions improve reconstruction FID under fixed and square-root allocation at larger image sizes but worsen it under linear allocation. The visual budget can grow with the square root of image area while retaining reconstruction fidelity and generation quality; at 512x512 with 256 text-token positions, square-root allocation approaches linear reconstruction fidelity with half as many visual tokens and yields comparable generation FID at roughly half the estimated DiT-XL cost per denoising step.
- Caveat: Organization attribution is probable, not confirmed. Results are reported for a ViT-B/16 backbone and ImageNet-1K geometries; cost figures are described as estimated.
- Why it matters: It proposes a token-budget scaling rule that could reduce visual token counts and estimated denoising cost for diffusion transformers without sacrificing generation quality in the reported settings.

## Research Themes

- Scaling behavior of general-purpose models under constrained budgets
- Benchmarking and evaluation of model capabilities
- Efficiency trade-offs in token or time budgets

## Takeaway

Both selected papers examine how model capability and cost scale under explicit budgets: Dream-Folding-Bench tests coding agents on protein structure prediction with fixed time budgets, while ScaleTok studies latent token allocation for diffusion transformers. Organization attribution for both is only probable, based on a Hugging Face listing rather than confirmed affiliations.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
