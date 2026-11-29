# AI on arXiv — weekly signals through 27 November 2026

## Headline

Ten inferred-trending papers from the supplied weekly arXiv AI signal window, whose latest announcement batch was 27 November 2026. The strongest pattern is practical agentic and embodied AI—long-horizon computer use, robot control, and physical-agency evaluation—alongside a parallel push to make looped and recurrent architectures more efficient and stable. In this report: the ranked papers, recurring research themes, and the open tests that could sharpen these claims. arXiv has no official trending chart, so this ordering is inferred from corroborated attention signals; citation evidence for these recent papers is limited because Semantic Scholar data was unavailable.

## Top papers (ranked)

### 1. [Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control](https://arxiv.org/abs/2611.29897)
- **Abstract:** Motion Mamba 2.0 combines local attention, resumable Mamba state, and persistent content memory for controllable long-horizon humanoid motion, with reported acceleration and simulation and Unitree G1 evaluations.
- **Authors:** Yue Huang, Tianshan Zhang, Zeyu Zhang, Jayeon Kang, Akide Liu, et al.
- **arXiv:** `2611.29897v1` (published 2026-11-23T01:51:57Z; categories: `cs.RO`, `cs.CV`)
- **Evidence for ranking:** 229 Hugging Face Papers upvotes, 46 linked-repository GitHub stars, and one cross-list; collector score 18.489 (16.314 upvote, 1.925 code-star, 0.250 cross-list components). Highest score in the supplied candidate pool.
- **Claimed contribution:** The authors report persistent content memory and an optimized execution path; on RTX 4090 they report 6.138× median paired speedup, and demonstrate motion control on a Unitree G1.
- **Caveat:** The authors say the framework focuses on controllable humanoid motion and does not yet address object manipulation; they identify whole-body loco-manipulation as future work.
- **Announcement type:** new submission, weekly signal window announced 2026-11-27.
- **Themes:** Robotics & control; Efficient inference & systems

### 2. [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](https://arxiv.org/abs/2611.34232)
- **Abstract:** OS-Omni is a live benchmark for long-horizon workflows across Windows, Ubuntu, macOS, iOS, Android, and web, with executable final-state evaluation and cross-device tasks.
- **Authors:** Hui Shen, Yunta Hsieh, Jianing Ma, Zhuoran Yin, Zhuhan Bao, et al.
- **arXiv:** `2611.34232v1` (published 2026-11-25T11:55:12Z; categories: `cs.CV`)
- **Evidence for ranking:** 114 Hugging Face Papers upvotes and 108 linked-repository GitHub stars; collector score 16.581 (14.235 upvote and 2.346 code-star components), second-highest in the supplied pool.
- **Claimed contribution:** The authors provide a reproducible cross-platform benchmark; on v1 they report the strongest evaluated agent at 68.5% average success versus a 77.3% human reference, with large platform-specific gaps.
- **Caveat:** The first release contains 300 tasks and 12 cross-device workflows; the authors say later waves will expand application coverage and task complexity.
- **Announcement type:** new submission, weekly signal window announced 2026-11-27.
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 3. [Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness](https://arxiv.org/abs/2611.31201)
- **Abstract:** Embo-Harness studies how prompting, planning, execution, and tool-use choices affect frontier multimodal models used directly as closed-loop robot policies.
- **Authors:** Xiao-Ming Wu, Kang Liao, Yuexiao Ma, Taolin Zhang, Mingqian Zhou, et al.
- **arXiv:** `2611.31201v1` (published 2026-11-23T18:48:54Z; categories: `cs.RO`)
- **Evidence for ranking:** 107 Hugging Face Papers upvotes and 76 linked-repository GitHub stars; collector score 16.218 (14.046 upvote and 2.172 code-star components), third-highest in the supplied pool.
- **Claimed contribution:** The authors distill six harness design findings; they report 83.3% success on RoboLab-120 and success in 15 of 20 zero-shot trials across four real-world manipulation tasks.
- **Caveat:** The authors say findings depend on current frontier-model capabilities; dexterous manipulation, locomotion, and tactile perception require additional low-level and dynamic capabilities.
- **Announcement type:** new submission, weekly signal window announced 2026-11-27.
- **Themes:** Robotics & control; Agents & reasoning

### 4. [3AGameFactory-Motion: Agentic Rigging and Reliable Complex Motion Generation for Diverse 3D Assets](https://arxiv.org/abs/2611.30013)
- **Abstract:** The paper introduces DivDynBench and an agentic motion framework in which an LLM writes compact skeleton and motion programs that a deterministic executor rigs and solves across diverse 3D morphologies.
- **Authors:** Bohan Zeng, Kaixin Zhu, Yifan Yang, Dongge Yu, Zihao Wu, et al.
- **arXiv:** `2611.30013v1` (published 2026-11-23T04:16:51Z; categories: `cs.CV`)
- **Evidence for ranking:** 62 Hugging Face Papers upvotes and 1,432 linked-repository GitHub stars; collector score 16.063 (12.429 upvote and 3.634 code-star components), fourth in the supplied pool.
- **Claimed contribution:** The authors use a six-morphology benchmark and report that compact programmatic control improves rigging reliability and motion-control accuracy while reducing generation overhead.
- **Caveat:** The reported comparison concerns benchmarked 3D-asset rigging and motion-generation paradigms; the abstract does not report physical robot deployment.
- **Announcement type:** new submission, weekly signal window announced 2026-11-27.
- **Themes:** Agents & reasoning; Multimodal & vision-language

### 5. [Mixture-of-Loops Transformer](https://arxiv.org/abs/2611.34923)
- **Abstract:** MoLT uses key-value memory across Transformer loops to trade off expressivity, training efficiency, and inference cost, with a U-shaped variant that skips unused decoder traversals.
- **Authors:** Lianghui Zhu, Shijie Wang, Xinggang Wang, Jinze Bai, Bo Wang, Xiang Bai
- **arXiv:** `2611.34923v1` (published 2026-11-25T18:58:53Z; categories: `cs.LG`, `cs.CL`)
- **Evidence for ranking:** 76 Hugging Face Papers upvotes, 114 linked-repository GitHub stars, and one cross-list; collector score 15.653 (13.031 upvote, 2.372 code-star, 0.250 cross-list components), fifth in the pool.
- **Claimed contribution:** The authors report 400B-token pretraining; U-MoLT reaches 1.7× validation cross-entropy token efficiency at 700M parameters and improves selected 3B-MoE results over OLMo3.
- **Caveat:** The reported pretraining covers 700M/1.5B dense and 3B MoE models, with a separate 0.8B Qwen adaptation; wider scale transfer is not established by these experiments.
- **Announcement type:** new submission, weekly signal window announced 2026-11-27.
- **Themes:** Training & adaptation; Efficient inference & systems

### 6. [Rewirable Circuits in Transformers with Loom Attention](https://arxiv.org/abs/2611.30634)
- **Abstract:** Loom attention adds token-wise vertical attention over earlier heads alongside ordinary token attention, creating a dual-stream Transformer with a per-token matrix memory.
- **Authors:** Da Xiao, Qingye Meng, Shengping Li, Xingyuan Yuan
- **arXiv:** `2611.30634v2` (published 2026-11-23T13:00:54Z; categories: `cs.LG`)
- **Evidence for ranking:** 95 Hugging Face Papers upvotes and 23 linked-repository GitHub stars; collector score 15.282 (13.693 upvote and 1.589 code-star components), sixth in the pool. The v2 revision was posted 2026-11-24.
- **Claimed contribution:** The authors report LoomFormer matching Transformers trained with over 3× compute and, on a 300B-token Pythia comparison, improving downstream gains over the specified residual-stream baseline.
- **Caveat:** The abstract's comparisons are in language modeling and downstream tasks at the reported model sizes and training budgets; performance outside these settings is not established here.
- **Announcement type:** revision, weekly signal window announced 2026-11-27.
- **Themes:** Training & adaptation; Efficient inference & systems

### 7. [Sage-Med: Scaling Medical Multimodal Intelligence](https://arxiv.org/abs/2611.34575)
- **Abstract:** Sage-Med-Preview is a 35B-parameter medical multimodal model, with 3B active parameters, trained through staged curation, supervised refinement, and adaptive reinforcement learning and evaluated across clinical benchmarks.
- **Authors:** Sage-Med Team; [arXiv-listed “:” entry]; Ming Hu, Cheng Tang, Wei Li, et al.
- **arXiv:** `2611.34575v1` (published 2026-11-25T15:39:45Z; categories: `cs.CV`, `cs.AI`)
- **Evidence for ranking:** 83 Hugging Face Papers upvotes, 29 linked-repository GitHub stars, and one cross-list; collector score 15.243 (13.292 upvote, 1.701 code-star, 0.250 cross-list components), seventh in the pool. The daily-edition rollup also featured it once, at rank 1 on 2026-11-26.
- **Claimed contribution:** The authors report a 58.26% average on 31 public multimodal clinical benchmarks, comparing Sage-Med-Preview with 77 models across 238 clinical tasks.
- **Caveat:** The authors explicitly note remaining challenges in complex medical reasoning and multi-step clinical workflows.
- **Announcement type:** new submission, weekly signal window announced 2026-11-27.
- **Themes:** Multimodal & vision-language; Training & adaptation

### 8. [DyLoMo-DiT: Dynamic Looped Mixture-of-Experts Diffusion Transformers](https://arxiv.org/abs/2611.30844)
- **Abstract:** DyLoMo-DiT combines weight-shared layer loops and sparse experts, allocating a variable number of passes across diffusion noise levels to use model and compute budgets more efficiently.
- **Authors:** Lernie Li, Yuanliu Liu, Pengfei Xiong, Wei Zhang
- **arXiv:** `2611.30844v1` (published 2026-11-23T15:27:20Z; categories: `cs.CV`, `cs.LG`)
- **Evidence for ranking:** 73 Hugging Face Papers upvotes, 56 linked-repository GitHub stars, and one cross-list; collector score 15.184 (12.912 upvote, 2.022 code-star, 0.250 cross-list components), eighth in the pool.
- **Claimed contribution:** The authors report lower ImageNet 256×256 FID at matched budgets and a 0.714 GenEval score for their scaled text-to-image model, versus 0.673 for FLUX.1.
- **Caveat:** The abstract reports image-generation evaluations on ImageNet 256×256 and text-to-image; it does not establish results across other modalities or application settings.
- **Announcement type:** new submission, weekly signal window announced 2026-11-27.
- **Themes:** Efficient inference & systems; Training & adaptation

### 9. [Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability](https://arxiv.org/abs/2611.34051)
- **Abstract:** The paper attributes Gated DeltaNet-2 training instability to asymmetric erasure and proposes symmetric erasure with decay-regulated residual writing to bound recurrent state growth.
- **Authors:** Xichong Zhang, Xixuan Hao, Zhichen Liu, Le Zhou, Zeyu Zhang, et al.
- **arXiv:** `2611.34051v1` (published 2026-11-25T09:30:49Z; categories: `cs.CL`, `cs.LG`)
- **Evidence for ranking:** 135 Hugging Face Papers upvotes, the highest upvote count among these ten; one cross-list and no recorded code stars; collector score 14.988 (14.738 upvote and 0.250 cross-list components), ninth in the pool.
- **Claimed contribution:** The authors derive an O(√T) recurrent-state growth bound and report stable training and improved long-context retrieval in experiments on roughly 1.6B-parameter models.
- **Caveat:** The reported experiments are at approximately 1.6B parameters and use the named retrieval and downstream evaluations; broader scale generalization is not shown in the abstract.
- **Announcement type:** new submission, weekly signal window announced 2026-11-27.
- **Themes:** Efficient inference & systems; Training & adaptation

### 10. [WorldLeague: Benchmarking Physical Agency](https://arxiv.org/abs/2611.30989)
- **Abstract:** WorldLeague evaluates physical agency on 60 simulated robot tasks using both progress toward physical goals and goal-completion rates across six capability dimensions.
- **Authors:** Xinyang Zhou, Qi Li, Xinchao Wang
- **arXiv:** `2611.30989v1` (published 2026-11-23T16:44:19Z; categories: `cs.RO`)
- **Evidence for ranking:** 86 Hugging Face Papers upvotes and 22 linked-repository GitHub stars; collector score 14.966 (13.398 upvote and 1.568 code-star components), tenth in the supplied pool.
- **Claimed contribution:** The authors compare 13 systems and report that correct final answers can coexist with zero interactive progress in 71.8% of those episodes, motivating a separate physical-agency profile.
- **Caveat:** The benchmark uses 60 simulated tasks and a shared control interface; the authors note that this interface limits which systems can be compared.
- **Announcement type:** new submission, weekly signal window announced 2026-11-27.
- **Themes:** Robotics & control; Evaluation & benchmarks

## Trending Research Themes

- **Embodied and agentic systems are evaluated as complete loops, not isolated actions.** Motion Mamba 2.0 targets sustained humanoid control; Embo-Harness studies the robot-policy harness; OS-Omni and WorldLeague score durable task outcomes or progress rather than only action-level correctness. This is a clear concentration in the selected list, not evidence that all AI research is shifting in the same way.
- **Evaluation is becoming longer-horizon and more state-aware.** OS-Omni spans platforms and persistent app states, while WorldLeague separates goal progress from completion. Both expose failure modes hidden by short tasks or final-answer-only evaluation.
- **Looping and recurrent memory are being redesigned for compute or stability.** MoLT and Loom attention reuse computation through loop-aware memory; DyLoMo-DiT varies loop depth during diffusion; Stable Gated DeltaNet-2 addresses recurrent-state growth. These papers share an architectural concern, but their tasks and evidence are not directly comparable.
- **Multimodal scaling remains domain-specific.** Sage-Med reports progress on clinical visual and language tasks, while its authors still flag complex reasoning and multi-step workflows. It is a notable single-paper signal in this ranking rather than a corpus-wide trend.
- **Primary-category mix in these ten:** four `cs.CV`, three `cs.RO`, two `cs.LG`, and one `cs.CL`; cross-lists add links among vision, language, learning, and robotics. This is the selected-paper mix, not the category distribution of the full arXiv pool.

## Open Problems and Research Directions

- **Open problem (author-stated):** Motion Mamba 2.0 does not yet cover object manipulation; Embo-Harness says dexterous manipulation, locomotion, and tactile perception need low-level and dynamic capabilities. **Research direction:** test a shared controller on whole-body loco-manipulation tasks with contact-rich and tactile feedback, reporting long-horizon completion as well as latency. [Motion Mamba 2.0](https://arxiv.org/abs/2611.29897); [Embo-Harness](https://arxiv.org/abs/2611.31201)
- **Open problem (author-stated):** OS-Omni's initial 300-task release has bounded application coverage, and platform strength does not imply robust completion across systems. **Research direction:** expand versioned cross-platform workflows and test whether state verification and recovery reduce duplicate or omitted actions on held-out applications. [OS-Omni](https://arxiv.org/abs/2611.34232)
- **Open problem (author-stated):** Sage-Med identifies complex medical reasoning and multi-step clinical workflows as unresolved. **Research direction:** evaluate multi-step, multimodal cases with error attribution across perception, evidence integration, and action sequencing, using clinically reviewed outcomes. [Sage-Med](https://arxiv.org/abs/2611.34575)
- **Open problem (synthesis from reported scope):** the efficiency and stability results for MoLT, LoomFormer, DyLoMo-DiT, and Stable Gated DeltaNet-2 are reported on different model scales, training budgets, and tasks. **Research direction:** run matched-budget, reproducible scale-up studies that measure quality, memory, training stability, and end-to-end inference cost under shared workloads. [MoLT](https://arxiv.org/abs/2611.34923); [Loom attention](https://arxiv.org/abs/2611.30634); [DyLoMo-DiT](https://arxiv.org/abs/2611.30844); [Stable Gated DeltaNet-2](https://arxiv.org/abs/2611.34051)
- **Open problem (author-stated):** WorldLeague's shared interface limits system comparability. **Research direction:** replicate its physical-goal tasks across native action interfaces and report both normalized progress and completion, making interface effects explicit. [WorldLeague](https://arxiv.org/abs/2611.30989)

## Notable shifts

The supplied daily-edition rollup covers 23–26 November and lists each entry once; no entry recurred across those editions. Of these ten ranked papers, Sage-Med appeared once (daily rank 1, 26 November) and Mixture-of-Loops Transformer appeared once (rank 2, 26 November). The other eight ranked papers were not listed in that rollup. The rollup also featured VibeVideoAgent (daily rank 3) and Improving and Expanding Video Editing Capabilities Without Videos (daily rank 4), each once on 2026-11-26; neither is in this weekly top ten. No prior weekly signal set was supplied for a week-to-week comparison.

## Takeaway

This week's strongest attention signals cluster around embodied agents and benchmarks that measure persistent, physical or cross-platform outcomes, with a second cluster around looped and recurrent architectures. The results are promising but remain preprints based on bounded tasks and scales; the ranking is an attention proxy, and the unavailable citation signal leaves their longer-term influence uncertain.

## Method and sources

- **Window:** the supplied weekly signal file defines 2026-11-19T19:00:00Z through 2026-11-26T19:00:00Z; its latest announcement timestamp is 2026-11-27T01:00:00Z (announcement date 2026-11-27). Snapshot time: 2026-11-29T02:10:01Z, the signal file's generation time. This follows the provided arXiv announcement window rather than extending the candidate pool beyond its cutoff.
- **Scope/query:** core AI categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`. Candidates were taken from `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2026-11-26.signals.json`; selected records and complete abstracts, versions, authors, timestamps, and categories were checked against arXiv's Atom API and abstract pages.
- **Ranking:** inferred from the supplied collector score, which weights Hugging Face upvotes 3.0, Hacker News points 1.5, Hacker News comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, linked-code stars 0.5, and cross-lists 0.25. Each entry reports its observed values and score components. Semantic Scholar was unavailable in the signal collection, so citation and influential-citation evidence is absent; zero score components are not evidence of lack of importance. No HN points/comments contributed to these ten entries.
- **Daily continuity:** `/home/yizhuan/.research/ai/weekly/arxiv-trending-ai-weekly-2026-11-29.rollup.json`, covering daily reports dated 2026-11-23 through 2026-11-26.
- **Primary sources:** individual arXiv abstract links above; top-three paper text was also checked at `https://arxiv.org/html/2611.29897`, `https://arxiv.org/html/2611.34232`, and `https://arxiv.org/html/2611.31201`. Attention corroboration: each candidate's linked Hugging Face Papers page and repository stars as represented in the signal file.
- **Collector source status:** arXiv, Hugging Face, Hacker News, and arXiv lookup were marked available; Semantic Scholar returned no usable signal. The supplied pool contains 3,270 arXiv records, of which 198 had attention signals.
