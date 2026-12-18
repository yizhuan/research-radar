# arXiv Mathematics — 18 December 2026

No valid “hottest papers” ranking can be produced from the supplied signals and the live arXiv archive for this window. ArXiv has no official trending chart, and the data sources conflict on both paper identity and eligibility. No paper entries are included rather than presenting an unsupported list.

## Trending Research Themes

Not reported: the candidate pool could not be reconciled with the verified archive batch, so no cross-paper trend claim is grounded.

## Method and sources

- **Requested window:** 2026-12-16 19:00 UTC to 2026-12-17 19:00 UTC; supplied signal file says announcement at 2026-12-18 01:00 UTC. Snapshot checked at 2026-12-18 03:22:16 UTC.
- **Signal file:** `/home/yizhuan/.research/math/daily/arxiv-trending-math-daily-2026-12-18.signals.json` reports 150 candidates, arXiv source count 291, and `with_attention: 0`. None of the 150 candidate IDs is among the 628 records in the live `math/recent` listing. Its top score is 0.75, entirely three cross-lists at 0.25 each; this score is not applicable to the live records. A zero score is not evidence of unimportance.
- **Primary-source check:** The top signal candidate, `2612.28397`, returns “Article not found” on arXiv. The live recent listing instead begins at `2612.27205`. Its arXiv submission history gives 2026-12-16 18:55:14 UTC, before the signal file's stated window start; another live-list entry, `2612.27157`, was submitted 2026-12-16 18:38:55 UTC, also before the stated window. Thus the live listing does not resolve which entries belong to the supplied time window.
- **Attention and citations:** Hugging Face and Hacker News collectors are marked `ok`, but their signal pool does not contain the live records, so there are no usable per-paper values. Semantic Scholar was unavailable (collector reported HTTP 400); citation comparisons could not be made.
- **Sources checked:** [arXiv Mathematics recent listing](https://arxiv.org/list/math/recent), [signal candidate 2612.28397](https://arxiv.org/abs/2612.28397), [live-list entry 2612.27205](https://arxiv.org/abs/2612.27205), and [live-list entry 2612.27157](https://arxiv.org/abs/2612.27157).

A corrected signal file or a confirmed announcement-window boundary is needed before selecting and ranking eligible papers. This is an exception report, not a summary of the day's math research.
