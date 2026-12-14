# AI on arXiv — Announcement 14 December 2026: 1 notable recent paper on real-device GUI agents

The supplied signal pool was sparse, so this report presents one notable recent paper with the strongest available attention evidence; it points to model–harness co-evolution for reliable mobile GUI agents. A quick agenda: what ColorGUI combines, what it reports, and where its evidence remains bounded. arXiv has no official trending chart, so this ordering is inferred; citation evidence is limited for recent papers and was unavailable from Semantic Scholar for this run.

## Top papers (ranked)

### 1. [ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution](https://arxiv.org/abs/2612.18323)
- **Abstract:** ColorGUI combines a mobile-agent harness, failure-driven procedural knowledge, harness-aware training data, and offline/online reinforcement learning; the authors report strong results on an internal 1,000-task benchmark and MobileWorld, as well as latency reductions from asynchronous memory compression.
- **Authors:** Teng Wang, Qiqiang Lin, Hongjiang Chen, Jinxiang Xia, Jiamu Zhou, et al.
- **arXiv:** `2612.18323v1` (published 2026-12-11 10:50:41 UTC; categories: `cs.AI` (primary), `cs.LG` (cross-list))
- **Evidence for ranking:** The sole candidate with external attention in the supplied daily signal pool: Hacker News showed 1 point, 0 comments, and 1 story; the paper had 1 cross-list. The collector's transparent score was 1.29 (HN-points component 1.04; cross-list component 0.25). These sparse signals justify placing it first in this narrow report, not a claim of broad popularity.
- **Claimed contribution:** The paper presents a production-oriented agent that co-evolves its model and execution harness, with a harness-aware data flywheel, decision-level offline RL, online RL, validated SOP knowledge evolution, and asynchronous memory compression (arXiv abstract and paper).
- **Caveat:** The authors report a 1.1 percentage-point decline in out-of-domain success after online RL relative to the offline checkpoint and identify broader application coverage as a need; their headline results also include a manually authored internal benchmark.
- **Announcement type:** new submission, 2026-12-14 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Efficient inference & systems

## Trending Research Themes

- **Agent reliability through system-level co-design — isolated signal, not a corpus-wide trend:** ColorGUI treats the harness, external procedural knowledge, training data, model updates, and runtime latency as a coupled system rather than optimizing the policy alone. This is the strongest specific research pattern in the one attention-backed paper available.
- **Evaluation beyond a single success score:** ColorGUI reports both a 1,000-task internal benchmark and the GUI-only MobileWorld split, plus structured failure analysis. The evidence is promising but does not establish generalization across the full range of mobile applications.

## Open Problems and Research Directions

- **Open problem (authors):** Online RL improved in-domain performance but reduced out-of-domain success by 1.1 percentage points relative to the offline checkpoint; the authors point to broader application coverage. (ColorGUI, [arXiv:2612.18323](https://arxiv.org/abs/2612.18323))
- **Research direction (synthesis):** Test the same co-evolution loop on held-out applications, app versions, and interaction patterns, reporting separate in-domain and out-of-domain results and regressions before and after SOP-assisted execution. This would probe whether the measured gains transfer beyond the current benchmark mix. (ColorGUI)
- **Open problem (evidence boundary):** One internal manually authored benchmark and one external split do not by themselves show how robust the system is to app updates or distribution shift. (ColorGUI)

## Takeaway

The most defensible signal today is a systems-oriented mobile-agent report: reliability is addressed through the harness, reusable knowledge, training loop, and asynchronous execution together. Its reported results are substantial, but the sparse attention pool and the authors' out-of-domain decline make broader transfer the key unresolved test.

## Method and sources

- **Window:** daily announcement batch for 2026-12-14; eligible arXiv submission window 2026-12-10 19:00 UTC through 2026-12-11 19:00 UTC. This does not use a prior announcement date: it is the latest daily batch announced on 2026-12-14 at 01:00 UTC; the batch's submission window closed on 2026-12-11.
- **Snapshot:** 2026-12-14 03:07:05 UTC.
- **Scope/query:** core AI categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; the candidate pool was the supplied daily signals file, supplemented by the selected paper's arXiv abstract and HTML full text.
- **Inference:** ranking is based first on the supplied attention evidence. The signal pool contained one candidate with attention; one paper is therefore reported rather than implying a well-supported multi-paper popularity ranking. Zero or missing signals are not evidence of unimportance.
- **Source availability:** the signal collector reported its arXiv-listing collection and Semantic Scholar lookup as unavailable (HTTP 429); Semantic Scholar citation/influential-citation counts are consequently not used. Hugging Face and Hacker News collection ran successfully. The selected paper's primary arXiv abstract and HTML full text were directly verified.
- **Sources:** [arXiv abstract](https://arxiv.org/abs/2612.18323); [arXiv HTML full text](https://arxiv.org/html/2612.18323); [Hacker News story](https://news.ycombinator.com/item?id=50884524); supplied signals: `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-14.signals.json`.
