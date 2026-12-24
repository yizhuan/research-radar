# arXiv Giant Watch - Daily - 2026-12-24

## Headline

A single paper qualifies for this daily window: Imagining, a text-only training method that converts a turn-based omni-modal model into a streaming interaction model.

## Notable Papers

### 1. Imagining: Text-Only Training for Streaming Omni-Modal Interaction

- arXiv: `2612.38500`
- Organizations: Qwen
- Attribution: probable - https://huggingface.co/Qwen
- Problem: Streaming omni interaction models must process audio, video, audio-visual, or text input chunk by chunk and decide after each chunk whether to reply or stay silent, but learning long silences and proactive multi-response behavior requires diverse, precisely annotated streaming data that is hard to collect as video and audio-visual recordings.
- Method: Imagining is a text-only training method in which the model is instructed to imagine a multimodal stream from successive chunks of text descriptions, each paired with a target reply or a silence marker; the instruction is removed at inference so real video and audio are processed by the original encoders. The authors fine-tune the language component of turn-based Qwen3-Omni on 36,000 text-only dialogues to produce a streaming omni interaction model.
- Key result: The resulting model is reported to outperform four open-source streaming omni interaction models on five of six benchmarks.
- Caveat: The abstract reports comparisons only against four open-source SOIMs on six benchmarks without naming them or giving margins; the Qwen organization link is a probable, best-effort match rather than a confirmed affiliation, and no author affiliations are supplied.
- Why it matters: It offers a way to train streaming, silence-aware omni-modal interaction without collecting hard-to-obtain video and audio-visual interaction recordings, by supervising the language component on text-described streams instead.

## Research Themes

- Text-only supervision for streaming omni-modal interaction
- Silence and proactive-response behavior in chunk-by-chunk models

## Takeaway

Only one paper in this window met the verified-or-probable organization bar, so the portfolio is a single entry. Imagining is notable for replacing scarce audio-visual interaction recordings with text-described stream chunks during training, while keeping the original encoders at inference. Its reported benchmark advantage over four open-source SOIMs is unquantified in the supplied metadata, and its Qwen attribution remains probable rather than confirmed.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
