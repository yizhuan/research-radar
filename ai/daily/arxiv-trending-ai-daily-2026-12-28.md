# Inferred AI arXiv trending — announcement batch 2026-12-28

The latest AI-category announcement batch (Friday 25 December listings, announced 28 December) yielded five selected papers. The strongest paper-level attention is on agent evaluation and self-improvement; multimodal benchmark design is also represented. I’ll cover the attention-bearing pair first, then benchmark breadth and the sustained-research system. arXiv has no official trending chart: this ordering is inferred from limited, checkable signals, and recent papers have little or no usable citation history.

## Top papers (ranked)

### 1. [3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://arxiv.org/abs/2612.41291)
- **Abstract:** Introduces a benchmark of browser-based 3D games with evolving user requirements, replaying tests across saved builds to check both new requests and earlier requirements that remain in force.
- **Authors:** Yuanhang Xiao, Weijia Zhang, Qiyi Wang, Dongming Zhang, Zetao Lian, et al.
- **arXiv:** `2612.41291v1` (published 2026-12-24T17:24:14Z; categories: `cs.SE`, `cs.AI`)
- **Evidence for ranking:** The Hugging Face Daily Papers card for 25 December showed 232 upvotes and 8 comments; its linked repository showed 37 stars. This was the highest HF upvote count among selected entries (snapshot 2026-12-28 03:09 UTC): [HF daily listing](https://huggingface.co/papers/date/2026-12-25).
- **Claimed contribution:** The arXiv abstract reports 65 games, 529 user requests, and 1,525 evaluated builds; among 53 deliveries passing every final-turn test, 25 failed at least one earlier test.
- **Caveat:** The authors’ discussion says the retention cases are too narrow to estimate benchmark-wide regression rates or rank agents by retention; the 53 deliveries passing all final-turn tests came from only 10 of 61 games with both test suites.
- **Announcement type:** new submission, 2026-12-28 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 2. [RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)
- **Abstract:** Introduces a benchmark for whether agents can iteratively revise their tool-and-context harnesses while model weights stay fixed, finding that held-out gains vary by model and domain.
- **Authors:** Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, Weichu Xie, Hao Zhang, et al.
- **arXiv:** `2612.41450v1` (published 2026-12-24T18:59:37Z; categories: `cs.CL`)
- **Evidence for ranking:** The Hugging Face Daily Papers card for 25 December showed 187 upvotes and 7 comments; its linked repository showed 62 stars (snapshot 2026-12-28 03:09 UTC). This is the second-highest checkable paper-level upvote count among selected entries: [HF daily listing](https://huggingface.co/papers/date/2026-12-25).
- **Claimed contribution:** The arXiv abstract presents RSIBench as an empirical testbed for harness-level recursive self-improvement; its seven-model, 100-task evaluation reports Claude Opus 5 at +8.33 percentage points on held-out tasks and notes weaker or uneven results for other models.
- **Caveat:** The authors’ Limitations section says one five-round search per model-domain pair and only 8–15 held-out tasks per domain make small differences unstable; without a fixed-proposer control, the results do not isolate proposer evolution from non-recursive search.
- **Announcement type:** new submission, 2026-12-28 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Training & adaptation

### 3. [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332)
- **Abstract:** Presents 130 professional CAD assignments across five domains and evaluates multimodal agents on end-to-end workflows using native CAD environments, with separate checks for function, engineering quality, and visual quality.
- **Authors:** Yuchi Wang, Xinyu Fang, Rongyao Fang, Tiancheng Gu, Weihao Yu, et al.
- **arXiv:** `2612.41332v1` (published 2026-12-24T17:55:10Z; categories: `cs.CL`, `cs.AI`, `cs.CV`)
- **Evidence for ranking:** No candidate-level HF or HN attention score was recoverable from the supplied signals file for this paper. Among the remaining notable papers, it has three core-AI category listings; it precedes the other three-category benchmark below by its later v1 timestamp. The official category listing and [abstract page](https://arxiv.org/abs/2612.41332) verify the cross-listing.
- **Claimed contribution:** The arXiv abstract introduces the CADFlow benchmark and a dual-track evaluator; across twelve tested models, the strongest score is 71.93/100 and most score below 50.
- **Caveat:** The reported evidence is bounded to 130 assignments, five CAD domains, and twelve evaluated models; it does not establish performance across all professional engineering workflows.
- **Announcement type:** new submission, 2026-12-28 announcement batch
- **Themes:** Multimodal & vision-language; Agents & reasoning; Evaluation & benchmarks

### 4. [MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions](https://arxiv.org/abs/2612.41301)
- **Abstract:** Pairs floor-plan images with written logic-puzzle descriptions and reports a substantial text-versus-screenshot performance gap, while finding that adding accurate text descriptions can improve screenshot-based solving.
- **Authors:** Kefei Yan, Ziyi Yang, Hanlong Liu
- **arXiv:** `2612.41301v1` (published 2026-12-24T17:33:01Z; categories: `cs.AI`, `cs.CL`, `cs.CV`)
- **Evidence for ranking:** No candidate-level HF or HN score was recoverable from the supplied signals file. It is a three-category core-AI cross-list and a directly relevant multimodal reasoning benchmark; it follows CADFlow on the tie-break of v1 timestamp. The [arXiv abstract page](https://arxiv.org/abs/2612.41301) verifies its categories and reported evaluation.
- **Claimed contribution:** The arXiv abstract describes 1,000 paired puzzles and 60 larger text puzzles; three models solve 98.1–98.7% in text but 47.3–71.0% from screenshots, while the effects of model-generated transcription are mixed.
- **Caveat:** The transcription comparison is inconclusive in the reported evaluation: both 95% paired intervals include zero, and the abstract reports results for only three models on this puzzle set.
- **Announcement type:** new submission, 2026-12-28 announcement batch
- **Themes:** Multimodal & vision-language; Evaluation & benchmarks; Agents & reasoning

### 5. [Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](https://arxiv.org/abs/2612.41435)
- **Abstract:** Describes a multi-agent research system that maintains a program-managed tree of claims across campaigns and reports two proofs for the worst-case stretch factor of planar Delaunay triangulations, alongside a separate dense-retrieval study.
- **Authors:** Guanlin Mo, Kangke Cheng, Hu Ding
- **arXiv:** `2612.41435v1` (published 2026-12-24T18:57:07Z; categories: `cs.AI`)
- **Evidence for ranking:** No candidate-level external attention signal was recovered for this entry. It is a directly relevant AI-agent system, but unlike the three-category benchmark papers above it is listed only in `cs.AI`; it is therefore placed below them under the disclosed cross-list-breadth tie-break, not treated as unimportant.
- **Claimed contribution:** The authors report that Ramulus produced two proofs of a long-open geometric result, with numerical steps checked using interval arithmetic, and generated a separate complete study from a question it posed.
- **Caveat:** The authors explicitly state that closing one long-open problem does not show how often such campaigns succeed; the reported results concern different questions, and the proofs are not included in the paper body.
- **Announcement type:** new submission, 2026-12-28 announcement batch
- **Themes:** Agents & reasoning; Retrieval & knowledge

## Trending Research Themes

- **Agent improvement is being measured as a system property, not just a model-weight change.** RSIBench tests harness revision with fixed weights; Ramulus carries work across agents and campaigns; 3DGameAgentBench checks whether agent-built artifacts preserve earlier requirements. Only RSIBench and 3DGameAgentBench have independently recovered HF attention counts in this batch.
- **Evaluation is shifting toward persistent, stateful work.** 3DGameAgentBench replays tests over saved game builds, while CADFlow evaluates complete native CAD workflows rather than isolated geometry operations. These papers make a shared methodological move toward checking intermediate constraints and final deliverables, not just single-turn outputs.
- **Multimodal reasoning still degrades when work moves from text to visual input.** MurdokuBench reports a screenshot-versus-text gap; CADFlow reports low end-to-end scores on professional CAD tasks. The evidence points to a measurement concern across two benchmarks, not proof of one common underlying failure mechanism.

## Open Problems and Research Directions

- **Do harness gains recur, and what causes them?** RSIBench reports small domain holdouts, variable runs, and no control isolating proposer evolution. Run many independent searches with matched compute, re-evaluate incumbents, and add a fixed-proposer control; report uncertainty by domain and task.
- **Can agents preserve constraints throughout long workflows?** 3DGameAgentBench finds earlier-rule failures among deliveries that pass final-turn tests; CADFlow reports difficulty with long-horizon coherence, assemblies, and manufacturing requirements. A useful next test is a larger cross-domain benchmark with versioned artifacts, replayable constraint checks, and external expert adjudication.
- **Where does visual-to-text conversion help or hurt?** MurdokuBench’s accurate-description gains contrast with uncertain effects from self-generated transcription. Separate perception, transcription, and reasoning in a factorial evaluation across more models and puzzle families, preserving the paired visual/text tasks.
- **How often can autonomous research reach a verified closure?** Ramulus explicitly says one closed problem cannot estimate campaign success frequency. Replicate the system across independent questions with predeclared closure criteria and independently checkable proof artifacts.

## Takeaway

The clearest independently checked attention is on agent harness evolution and coding-agent evaluation, while the broader selected batch also highlights realistic multimodal workflow benchmarks. These are early preprint results: the signals file did not provide a usable candidate ranking, citation evidence is absent at paper level, and the papers themselves emphasize small or bounded evaluations.

## Method and sources

- **Window:** daily; signal metadata gives 2026-12-24T19:00:00Z through 2026-12-25T19:00:00Z. The latest announcement is dated 2026-12-28T01:00:00Z; the arXiv recent pages group the selected new submissions under Friday 2026-12-25. This is the latest batch, not a prior-batch fallback.
- **Snapshot:** 2026-12-28T03:09:30Z.
- **Window caveat:** the verified v1 histories show timestamps on 2026-12-24 between 17:24:14Z and 18:59:37Z, before the signal file’s stated 19:00Z start, although these papers appear in the official Friday 25 December listings and belong to the 28 December announcement batch. The daily batch grouping is used here; the supplied window bounds and this timestamp mismatch are both disclosed.
- **Scope/query:** the configured core corpus was checked through the official recent listings for `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; each selected entry was then checked on its arXiv abstract page. This is a focused, attention-led selection, not a claim of exhaustive field coverage.
- **Inference:** first two ranks use HF Daily Papers upvotes/comments for 25 December (3DGameAgentBench 232/8; RSIBench 187/7); linked repository stars were 37 and 62 respectively and are secondary corroborating signals. Remaining entries are notable recent papers ranked by core-category cross-list breadth and then v1 timestamp. The supplied signals JSON had an empty candidate pool: its arXiv listing source was unavailable (HTTP 429), so paper-level HN and Semantic Scholar records could not be used; its source summary lists HF/HN collectors as available in aggregate (84/18 records) and Semantic Scholar with zero candidate records. HF metrics were independently visible for only the two papers above. A zero or missing score is not evidence of unimportance.
- **arXiv primary pages:** [RSIBench](https://arxiv.org/abs/2612.41450), [3DGameAgentBench](https://arxiv.org/abs/2612.41291), [CADFlow](https://arxiv.org/abs/2612.41332), [MurdokuBench](https://arxiv.org/abs/2612.41301), [Ramulus](https://arxiv.org/abs/2612.41435). The top three papers’ arXiv HTML versions were also checked for discussion/results and limitations where available.
- **Attention source:** [Hugging Face Daily Papers, 2026-12-25](https://huggingface.co/papers/date/2026-12-25).
