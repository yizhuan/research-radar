# arXiv Trending AI — Daily — 2026-12-29

Headline: Five papers from the 29 December announcement batch make this a notable-recent-papers shortlist, not a popularity chart: the strongest validated signals span visual-reasoning controls, agent evaluation and reward-aware learning. The list focuses on what the studies test, what evidence they offer, and where their boundaries lie. arXiv has no official trending chart; ordering is inferred from sparse cross-list evidence, with no matched external-attention signals and limited citation evidence for papers this recent.

## Top papers (ranked)

### 1. [Evaluating LoRA on Visual Spatial Reasoning with Matched, Shuffled, Blank, and Text-Only Inputs](https://arxiv.org/abs/2612.42431)
- **Abstract:** Across two vision-language model families, the paper tests how LoRA adaptation changes visual-spatial benchmark performance under matched-image, shuffled-image, blank-image, and text-only controls, reporting higher matched-image accuracy after tuning.
- **Authors:** Khagendra Khatri
- **arXiv:** `2612.42431v1` (published 2026-12-25T23:29:16Z; categories: `cs.CV`, `cs.CL`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** Candidate-pool score 0.75, entirely from three cross-list categories beyond the primary category—the highest score among candidates whose arXiv pages were verified. The cross-list breadth, not a popularity count, places it first.
- **Claimed contribution:** The author presents a repeated-run audit of LoRA adaptation using four image-input conditions and paired relation/reflection edits; the abstract reports matched-image gains of 5.06 points at 7B and 3.16 points at 2B.
- **Caveat:** The author says edited labels lack independent human validation; 22.4% of evaluation rows share a source image with the training partition, although image–statement pairs are disjoint.
- **Announcement type:** new submission, announcement-batch date 2026-12-29
- **Themes:** Evaluation & benchmarks; Multimodal & vision-language; Training & adaptation

### 2. [Teaching Coding Agents Engineering Judgment](https://arxiv.org/abs/2612.42393)
- **Abstract:** The paper trains a coding agent with expert-written, severity-weighted rubrics for engineering judgment and reports gains on its staff-engineer benchmark and two external coding-agent benchmarks.
- **Authors:** Sushant Mehta, Nick Heiner, Edwin Chen
- **arXiv:** `2612.42393v1` (published 2026-12-25T21:28:22Z; categories: `cs.LG`, `cs.AI`, `cs.SE`)
- **Evidence for ranking:** Candidate-pool score 0.50, all from two cross-list categories, including `cs.AI`; tied on score with three other verified candidates. Its direct focus on coding-agent behavior breaks the tie for this AI-focused shortlist.
- **Claimed contribution:** The authors report that rubric-rewarded RL post-training GLM-5.3 improved pass@1 from 14.4% to 30.3% on sudo L7, from 34.8% to 59.1% on Terminal-Bench 4, and from 66.9% to 75.2% on DeepSWE.
- **Caveat:** The reported training uses one backbone and 2,209 single-request tasks from 73 codebases; the benchmark results do not establish performance across all agent models or software work.
- **Announcement type:** new submission, announcement-batch date 2026-12-29
- **Themes:** Agents & reasoning; Training & adaptation; Evaluation & benchmarks

### 3. [Where Rewards Lie](https://arxiv.org/abs/2612.42432)
- **Abstract:** The paper argues that placing a social objective in an agent's learned reward can produce different cooperation outcomes from applying the preference at action selection, and studies the distinction through theory, simulations, a transformer, and a preregistered human experiment.
- **Authors:** Samridh Aggarwal
- **arXiv:** `2612.42432v1` (published 2026-12-25T23:29:31Z; categories: `cs.LG`, `cs.GT`, `cs.MA`)
- **Evidence for ranking:** Candidate-pool score 0.50, entirely from two cross-list categories, including `cs.MA`; tied on score with other verified candidates. Its multi-agent learning focus makes it directly relevant to agent research.
- **Claimed contribution:** The author introduces “reservation dominance” and reports that, in the studied settings, inequality aversion placed in the reward can lower cooperation while a choice-level fairness preference can raise it relative to a self-interested learner.
- **Caveat:** The general result is proved for learners that update values by weighted averaging; the empirical evidence covers specified games, a small transformer, and one preregistered human experiment rather than arbitrary agents or social objectives.
- **Announcement type:** new submission, announcement-batch date 2026-12-29
- **Themes:** Agents & reasoning; Training & adaptation

### 4. [Learning Controllers with Certified Regions of Attraction via Fitted Value Iteration and Second-Order Taylor Bounds](https://arxiv.org/abs/2612.42447)
- **Abstract:** The authors combine a GPU verifier based on second-order Taylor models with fitted-value-iteration controller learning, reporting larger certified attraction regions and shorter verification times on 2-D, 4-D, and 6-D benchmarks.
- **Authors:** Yasin Sonmez, Murat Arcak
- **arXiv:** `2612.42447v1` (published 2026-12-26T00:29:23Z; categories: `eess.SY`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** Candidate-pool score 0.50, entirely from two cross-list categories (`cs.LG`, `cs.RO`); tied with other verified candidates. It follows the more directly agent-focused tied papers in this AI shortlist.
- **Claimed contribution:** The authors report that a single value-function network can also provide a Lyapunov certificate and controller, and that their verifier certifies regions in 13 ms to 64 s on the reported benchmarks.
- **Caveat:** The approach is developed for smooth networks and smooth dynamics, with the value-gradient controller derived for control-affine systems under suitable costs; results are benchmark-specific.
- **Announcement type:** new submission, announcement-batch date 2026-12-29
- **Themes:** Robotics & control; Evaluation & benchmarks; Efficient inference & systems

### 5. [How Wrong Can the Standard Error of Cross-Validation Be? Sharp Bounds for Fitting, Choosing, and Testing on the Same Labels](https://arxiv.org/abs/2612.42377)
- **Abstract:** The authors derive worst-case bounds for how much cross-validation error can exceed its naive standard error when the same labels are used for fitting, model selection, and testing, and distinguish error bars from valid tests.
- **Authors:** Honghui Du, Zhiguang Liu, Xin Li, Binyao Guo, Runze Liu
- **arXiv:** `2612.42377v1` (published 2026-12-25T20:35:18Z; categories: `cs.LG`, `math.ST`, `stat.ME`)
- **Evidence for ranking:** Candidate-pool score 0.50, entirely from two cross-list categories; tied with other verified candidates. It ranks fifth because its methodological contribution is less directly about AI systems than the other tied papers.
- **Claimed contribution:** The authors give sharp bounds for the ratio between cross-validation RMSE and its naive standard error, and propose a finite-sample test for sequential updates where each fold tests a model trained on earlier folds.
- **Caveat:** The paper explicitly warns that an error-bar correction is not itself a test: even its factor-adjusted interval can exceed its nominal level in some settings when model selection reuses labels.
- **Announcement type:** new submission, announcement-batch date 2026-12-29
- **Themes:** Evaluation & benchmarks; Training & adaptation

## Trending Research Themes

- **Evaluation is becoming more process-aware in this shortlist.** Khatri’s visual-input controls separate image dependence from answer accuracy; Mehta et al. score engineering judgment from full agent transcripts; Du et al. analyze uncertainty after reuse of labels; Sonmez and Arcak use formal verification rather than sampled checks for stability. These are related evaluation concerns, not one shared new technique.
- **Learning objectives and agent behavior are being examined together.** Aggarwal’s reward-placement analysis asks how a training signal changes multi-agent cooperation, while Mehta et al. show rubric-shaped rewards can change coding-agent behaviors beyond passing tests. The evidence comes from distinct setups and should not be read as a general result about reward design.
- **The selected cross-list shortlist is broader than its primary-category mix suggests, but still concentrated:** three of the five selected papers have primary category `cs.LG`; in the full 56-paper candidate pool, `cs.LG` is also the largest primary category (16 papers). This reflects the pool and signal ranking, not the full distribution of AI research.

## Open Problems and Research Directions

- **Open problem — visual evaluation validity (author-stated):** Khatri notes that edited relation/reflection labels lack independent human validation, and some evaluation rows share source images with training. Follow-up: independently annotate the transformed examples and repeat the analysis with image-disjoint splits (2612.42431).
- **Open problem — transfer of agent judgment:** Mehta et al. report results from one trained backbone and a bounded set of tasks/codebases. Follow-up: replicate rubric-based training across backbones, repositories, and longer multi-step maintenance tasks, while separately measuring regressions and human review burden (2612.42393).
- **Open problem — scope of reward-placement theory:** Aggarwal's theorem covers weighted-averaging learners and the empirical work uses specific games and a small transformer. Follow-up: test other learning rules, social objectives, and partner adaptation, preregistering outcomes that distinguish selection effects from corrupted learning signals (2612.42432).
- **Open problem — verification assumptions:** Sonmez and Arcak rely on smooth systems/networks and control-affine structure with suitable costs. Follow-up: quantify how model uncertainty, actuator limits, and nonsmooth dynamics affect certified regions, then validate certificates against physical systems (2612.42447).
- **Open problem — label reuse in model development:** Du et al. show that naive cross-validation error bars can fail after fitting and selection on the same labels. Follow-up: evaluate their finite-sample sequential test prospectively in iterative model-development workflows and compare its compute cost with held-out-label strategies (2612.42377).

Takeaway: The five papers are notable recent work rather than a defensible popularity ranking. Their clearest shared direction is tighter measurement—testing what models rely on, what agent rewards teach, and when evaluation claims are actually supported—while the reported results remain bounded by their specific datasets, assumptions, and experimental settings.

Method and sources

- Window: daily announcement batch dated 2026-12-29; arXiv window 2026-12-25 19:00:00 UTC through 2026-12-28 19:00:00 UTC; batch announced 2026-12-29 01:00:00 UTC. This is the current batch for today, not a prior-batch fallback. Snapshot checked at 2026-12-29T03:05:26Z; signal file generated at 2026-12-29T03:05:01Z.
- Corpus query: `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`; collected pool contains 56 candidates across the configured AI categories. `cs.LG` is the largest primary category (16/56).
- Ranking: used the supplied signal file as the primary evidence. No candidate had matched Hugging Face or Hacker News attention in the pool (`with_attention: 0`); the selected papers’ scores therefore come only from cross-list breadth (0.75 for the first paper; 0.50 for the remaining four). Equal-score ties were ordered by relevance to the AI topic. A zero social-attention score is not evidence of low importance. Semantic Scholar citation data was unavailable in the collector run, so no citation momentum is claimed.
- Verification and exclusions: all five selected records were checked against their arXiv abstract pages, including v1, submission timestamps, authors, categories, and abstracts. Two other candidates with high cross-list scores (2612.42468 and 2612.42353) returned “article not found” on their primary pages and were excluded. The selected entries are new submissions, not revisions. The pool is a signal-based shortlist, not comprehensive field coverage.
- Sources: [daily signal file](file:///home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-29.signals.json); primary arXiv pages [2612.42431](https://arxiv.org/abs/2612.42431), [2612.42393](https://arxiv.org/abs/2612.42393), [2612.42432](https://arxiv.org/abs/2612.42432), [2612.42447](https://arxiv.org/abs/2612.42447), [2612.42377](https://arxiv.org/abs/2612.42377). Full-text HTML was checked for the top three.
