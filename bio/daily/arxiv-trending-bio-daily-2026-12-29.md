# arXiv Biology & Biomedicine — 29 December 2026 announcement batch

One eligible paper was found in the configured bio/biomedical arXiv window. Its focus is simulated CT reconstruction, where observer-based lesion detectability changes with pooling and background variation. Agenda: reconstruction design → model-observer evidence → boundaries before physical or reader validation. This is a relevance-ranked notable-paper report, not a measured popularity chart: arXiv has no official trending ranking, and its biomedical coverage is incomplete.

## Notable recent papers

### 1. [A task-based framework for evaluating low-contrast lesion detectability in simulated wide-cone helical head CT](https://arxiv.org/abs/2612.42375)
- **Abstract:** The authors test why a CT reconstruction can improve pooled lesion detectability while making lesions less detectable at matched anatomical sites and scan angles, using simulated head phantoms and model observers.
- **Authors:** Zeyu Yang, Yipeng Sun, Qizhe Xu, Hexu Liu, Frank G. Zöllner
- **arXiv:** `2612.42375v1` (published 2026-12-25T20:28:29Z; categories: `eess.IV`, `physics.med-ph`)
- **Evidence for ranking:** Sole candidate in the supplied daily pool. Signal score 0.25, entirely from one cross-list (`cross_lists=1`, weighted component 0.25); no per-paper HF or HN attention value was recorded. Semantic Scholar citation data was unavailable (HTTP 429), not zero. This is evidence of category breadth, not popularity.
- **Claimed contribution:** In simulations using two digital head phantoms, four reconstruction methods, and three model observers, the fixed-reference non-prewhitening observer's pooled AUC for FS-Hybrid versus WFBP was 0.995 versus 0.701 across six posterior-fossa sites and eight starting angles. At matched site-angle strata, detectability d′ fell from 5.90 to 4.69. The authors attribute the pooled gain chiefly to narrower background-offset variation (50.1 to 5.6 HU), not a large local-contrast change. [Paper abstract](https://arxiv.org/abs/2612.42375); [author study repository and limits](https://github.com/musetee/prism-ct/blob/main/studies/lesion_detectability/README.md).
- **Caveat:** This is simulated-phantom/model-observer evidence, not a human-reader or patient study. The authors' repository notes that anatomy, sites, and angles are fixed, reported intervals reflect noise only, no multiple-comparison correction was applied, and the chosen WFBP settings are not its best case.
- **Announcement type:** new submission, 2026-12-29 announcement batch
- **Themes:** Medical physics & imaging; Quantitative methods

## Trending Research Themes

No recurring theme can be inferred from one eligible paper. This paper applies task-based model-observer analysis to CT reconstruction and demonstrates that pooled and matched-stratum detectability can move in different directions.

## Open Problems and Research Directions

The authors' study repository identifies fixed anatomy/sites/angles, noise-only uncertainty intervals, no multiple-comparison correction, and non-optimal WFBP settings as boundaries on interpretation. Follow-up work could tune WFBP under matched reconstruction constraints; vary anatomy, lesion characteristics, scanner geometry, and acquisition conditions; then test the same task-based measures with physical phantoms and human readers. These are proposed validation steps, not evidence that the reported simulated gain transfers to clinical scans.

## Takeaway

This batch yielded one relevant paper, with a small cross-list-only signal rather than corroborated attention. Its useful methodological point is that pooled detectability gains can reflect background stability and should be reported alongside matched-condition performance. The evidence remains computational and needs broader, independently validated observer testing.

## Method and sources

- **Window:** 2026-12-25T19:00:00Z to 2026-12-28T19:00:00Z (end exclusive); snapshot 2026-12-29T03:08:56Z. The latest batch was announced 2026-12-29T01:00:00Z, so no prior-batch fallback was used.
- **Categories queried:** `q-bio.BM`, `q-bio.GN`, `q-bio.MN`, `q-bio.SC`, `q-bio.CB`, `q-bio.TO`, `q-bio.QM`, `cs.BI`, `physics.med-ph`. The arXiv API listing was traversed in submitted-date order: one of the first 200 results fell in-window; the next page began with a 2026-12-12 result, earlier than the window. The supplied signal pool also contained one candidate, verified against its arXiv abstract page.
- **Ranking:** The signal collector's score is a log1p-damped weighted sum. This candidate's score is 0.25 solely from one cross-list; it had no recorded per-paper HF upvotes, HN points/comments, or citation counts. A zero external-attention signal would not imply low importance. The sole paper is therefore listed as notable by relevance, not as a popularity-ranked trend.
- **Source availability:** arXiv listing and lookup succeeded. Hugging Face (63 source records) and Hacker News (22) collectors succeeded, but neither supplied a per-paper attention value for this candidate. Semantic Scholar was unavailable with HTTP 429, so citations and influential citations are unknown. No missing value is treated as zero.
- **Sources:** [arXiv abstract and metadata](https://arxiv.org/abs/2612.42375); [author study repository README](https://github.com/musetee/prism-ct/blob/main/studies/lesion_detectability/README.md); signal data: `/home/yizhuan/.research/bio/daily/arxiv-trending-bio-daily-2026-12-29.signals.json`.

This report covers only the configured arXiv categories, not bioRxiv, medRxiv, or biomedical research as a whole. It is not clinical guidance.
