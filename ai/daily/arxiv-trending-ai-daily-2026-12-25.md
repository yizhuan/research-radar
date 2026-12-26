# AI arXiv daily — announcement batch 2026-12-25

## Headline

AI — 2026-12-25 announcement batch — 10 ranked papers from the 2026-12-23 19:00 to 2026-12-24 19:00 UTC window. This is a prior batch relative to the 2026-12-26 snapshot; the supplied signals cover the 2026-12-25 batch. The dominant pattern is hands-on agent evaluation alongside video/3D systems for embodied tasks; today's agenda is agent harnesses and reliability, then controllable visual worlds and efficient model execution. arXiv has no official trending chart: this ordering is inferred from the collected attention signals, and citation evidence is limited because these papers are new and Semantic Scholar data was unavailable.

## Top papers (ranked)

### 1. [3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://arxiv.org/abs/2612.41291)
- **Abstract:** Introduces a benchmark that replays tests against evolving game requirements, showing that agents can satisfy the latest request while breaking earlier requirements that remain in force.
- **Authors:** Yuanhang Xiao, Weijia Zhang, Qiyi Wang, Dongming Zhang, Zetao Lian, et al.
- **arXiv:** `2612.41291v1` (published 2026-12-24 17:24:14 UTC; categories: `cs.SE`, `cs.AI`)
- **Evidence for ranking:** Collector score 16.079 (HF component 14.412, code-star component 1.417, cross-list component 0.250); 121 Hugging Face paper upvotes, 16 GitHub stars, and one cross-list. [HF signal](https://huggingface.co/papers/2612.41291) · [project](https://3dgameagentbench.github.io/)
- **Claimed contribution:** The abstract presents 3DGameAgentBench: 65 browser-based games, 529 user requests, and tests conditioned on which past requirements still apply; among 1,525 builds, 25 of 53 that passed all final-turn tests failed an earlier test.
- **Caveat:** The evidence is bounded to the benchmark's 65 games, 25 agent configurations, and simulated request histories; the abstract does not establish the same failure rate in other software workflows.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Evaluation & benchmarks; Agents & reasoning

### 2. [RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)
- **Abstract:** Tests whether agents can iteratively improve a tool-using harness with model weights fixed, and whether those gains carry over to held-out tasks.
- **Authors:** Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, Weichu Xie, Hao Zhang, et al.
- **arXiv:** `2612.41450v1` (published 2026-12-24 18:59:37 UTC; categories: `cs.CL`)
- **Evidence for ranking:** Collector score 15.373 (HF component 13.875, code-star component 1.498); 101 Hugging Face paper upvotes and 19 GitHub stars. [HF signal](https://huggingface.co/papers/2612.41450) · [project](https://rsigym.org/)
- **Claimed contribution:** RSIBench evaluates seven models on 100 tasks across four domains using held-out tasks; the abstract reports an +8.33 percentage-point lift for Claude Opus 5, while transfer varies across models and domains.
- **Caveat:** The test uses one open-source Pi harness, a fixed set of seven models and 100 tasks, with model weights held constant; the paper's abstract itself reports uneven cross-domain transfer.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Training & adaptation

### 3. [PixRenderer: VAE-Free Streaming Generative Reference Rendering](https://arxiv.org/abs/2612.41443)
- **Abstract:** Presents a VAE-free streaming video renderer that conditions on reference geometry while decoding directly to pixels, aiming to improve control and reduce latency and memory use.
- **Authors:** Guian Fang, Dongyue Lu, Shengju Qian, Hanlin Chen, Dixuan Lin, et al.
- **arXiv:** `2612.41443v1` (published 2026-12-24 18:59:08 UTC; categories: `cs.CV`)
- **Evidence for ranking:** Collector score 11.670 (HF component 9.657, code-star component 2.013); 24 Hugging Face paper upvotes and 55 GitHub stars. [HF signal](https://huggingface.co/papers/2612.41443) · [code](https://github.com/Enderfga/PixRenderer)
- **Claimed contribution:** The abstract reports quality matching an otherwise identical 3D-VAE model while running twice as fast on one GPU, using nearly half the peak memory, responding 2.3× sooner, and reaching 25.65 FPS on two workstation GPUs.
- **Caveat:** The headline throughput claims are tied to the authors' stated single-GPU and two-workstation-GPU setups; broader hardware and deployment performance is not established by the abstract.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Multimodal & vision-language; Efficient inference & systems

### 4. [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://arxiv.org/abs/2612.41368)
- **Abstract:** Combines per-task harness evolution, a large task-and-harness collection, and supervised distillation of successful trajectories into a general agent.
- **Authors:** Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, et al.
- **arXiv:** `2612.41368v1` (published 2026-12-24 18:21:59 UTC; categories: `cs.AI`)
- **Evidence for ranking:** Collector score 10.397, entirely from its HF component; 31 Hugging Face paper upvotes. No code-star or cross-list component was recorded. [HF signal](https://huggingface.co/papers/2612.41368)
- **Claimed contribution:** The abstract reports gains from plug-and-play harness evolution on AutomationBench, MCPMark Verified, and SkillsBench, plus higher scores after distilling evolved traces into Qwen3.6-27B.
- **Caveat:** Reported benchmark gains are tied to the named task suites and model configurations (including DeepSeek-V4.1-Flash-1017 for test-time evolution and Qwen3.6-27B for internalization); broader model and deployment transfer remains to be tested.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Agents & reasoning; Training & adaptation; Evaluation & benchmarks

### 5. [MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964)
- **Abstract:** Introduces a hybrid video-and-3D robot simulator and a data-generation pipeline for training policies from simulated views and verified trajectories.
- **Authors:** Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, et al.
- **arXiv:** `2612.40964v1` (published 2026-12-24 13:25:18 UTC; categories: `cs.CV`, `cs.RO`)
- **Evidence for ranking:** Collector score 10.307 (HF component 8.671, code-star component 1.386, cross-list component 0.250); 17 Hugging Face paper upvotes, 15 GitHub stars, and one cross-list. [HF signal](https://huggingface.co/papers/2612.40964)
- **Claimed contribution:** The abstract describes pretraining on over 5,000 hours of manipulation video and reports that, across three tabletop and two mobile tasks, policies trained or fine-tuned with OMP data raised mean real-robot success from 18% to 66%.
- **Caveat:** The real-robot result covers five specified tasks; the abstract does not demonstrate transfer across a broad range of robot embodiments, environments, or manipulation skills.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Robotics & control; Multimodal & vision-language; Data & synthetic data

### 6. [Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?](https://arxiv.org/abs/2612.41441)
- **Abstract:** Introduces RetakeBench, which builds pseudo-4D references for evaluating whether video models follow redirected camera paths while preserving moving objects.
- **Authors:** Wei Cao, Hao Zhang, Jiapeng Tang, Yuxuan Xue, Yulun Wu, et al.
- **arXiv:** `2612.41441v1` (published 2026-12-24 18:58:34 UTC; categories: `cs.CV`)
- **Evidence for ranking:** Collector score 9.735 (HF component 8.318, code-star component 1.417); 15 Hugging Face paper upvotes and 16 GitHub stars. [HF signal](https://huggingface.co/papers/2612.41441) · [project](https://retakebench.cvmlgroup.web.illinois.edu/)
- **Claimed contribution:** The abstract reports 83 cases across seven models and proposes camera-accuracy and object-fidelity metrics; it says common realism/semantic metrics can reward outputs that miss the trajectory or distort the subject.
- **Caveat:** Its reference is pseudo-ground-truth produced by reconstructing and completing scenes from source videos, rather than direct capture at every target view; the abstract does not quantify how errors in that construction affect the metrics.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Evaluation & benchmarks; Multimodal & vision-language

### 7. [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://arxiv.org/abs/2612.41432)
- **Abstract:** Has an LLM write a deterministic algorithmic step into a transformer block and repeats that block, reporting strong results on maze and other algorithmic benchmarks.
- **Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan
- **arXiv:** `2612.41432v1` (published 2026-12-24 18:56:31 UTC; categories: `cs.LG`, `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Collector score 9.645 (HF component 6.592, code-star component 2.553, cross-list component 0.500); 8 Hugging Face paper upvotes, 164 GitHub stars, and two cross-lists. [HF signal](https://huggingface.co/papers/2612.41432) · [code and weights](https://github.com/mbzuai-oryx/LoopedWSP)
- **Claimed contribution:** The abstract reports 100% test-maze success with a 20K-weight written transformer where gradient descent on the same architecture scores 0%, and reports transfer of the recipe to eight more benchmarks.
- **Caveat:** The reported tasks are algorithmic benchmarks with a repeated deterministic step; the abstract does not show that the method transfers to open-ended natural-language reasoning or tasks without an explicit algorithm.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Training & adaptation; Evaluation & benchmarks; Interpretability

### 8. [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454)
- **Abstract:** Compares a world-action model and a vision-language-action model with matched action experts, demonstrations, and schedules, reporting better WAM results on most tested tasks.
- **Authors:** Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, et al.
- **arXiv:** `2612.41454v1` (published 2026-12-24 18:59:52 UTC; categories: `cs.RO`, `cs.AI`, `cs.CV`)
- **Evidence for ranking:** Collector score 9.581 (HF component 7.695, code-star component 1.386, cross-list component 0.500); 12 Hugging Face paper upvotes, 15 GitHub stars, and two cross-lists. [HF signal](https://huggingface.co/papers/2612.41454) · [code](https://github.com/iPPLab/WAM-vs-VLA)
- **Claimed contribution:** The abstract reports W-WAM wins on 62 of 114 simulated benchmark tasks, with higher aggregate success on three suites, and completes 78% of standard versus 72% of Q-VLA's trials across four real-world tasks.
- **Caveat:** This is a controlled comparison of two specified pretrained backbones and a fixed training setup; the real-robot evaluation covers four tasks, so the result should not be generalized to every WAM/VLA design.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Robotics & control; Multimodal & vision-language; Evaluation & benchmarks

### 9. [The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache](https://arxiv.org/abs/2612.40502)
- **Abstract:** Compresses each token's keys and values into a shared 2 KB code and attends to it directly, targeting long-context memory and throughput bottlenecks.
- **Authors:** Lucian Bicsi
- **arXiv:** `2612.40502v1` (published 2026-12-24 07:40:39 UTC; categories: `cs.LG`, `cs.CL`, `cs.DC`)
- **Evidence for ranking:** Collector score 8.976 (HF component 7.194, code-star component 1.282, cross-list component 0.500); 10 Hugging Face paper upvotes, 12 GitHub stars, and two cross-lists. [HF signal](https://huggingface.co/papers/2612.40502)
- **Claimed contribution:** The abstract reports 98.8–99.3% of exact-bf16 LongBench performance on two model families, matching bf16 on 32k RULER needle retrieval, and up to 64 concurrent 32k sequences on one 24 GB L4.
- **Caveat:** Evaluation is limited to Qwen3-4B and Llama-3.1-8B-Instruct and the named benchmarks and L4 setup; the abstract does not establish performance across larger model families or other hardware.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Efficient inference & systems; Training & adaptation; Evaluation & benchmarks

### 10. [Nesterov Policy Optimization](https://arxiv.org/abs/2612.41057)
- **Abstract:** Proposes an off-policy reinforcement-learning update with a moving Nesterov-style anchor to reduce instability from stale asynchronous rollouts.
- **Authors:** Yuzhong Zhao, Lingjie Jiang, Yilin Jia, Xun Wu, Daixuan Cheng, et al.
- **arXiv:** `2612.41057v1` (published 2026-12-24 14:32:00 UTC; categories: `cs.LG`, `cs.CL`)
- **Evidence for ranking:** Collector score 8.543 (HF component 7.194, code-star component 1.099, cross-list component 0.250); 10 Hugging Face paper upvotes, 8 GitHub stars, and one cross-list. [HF signal](https://huggingface.co/papers/2612.41057) · [code](https://github.com/callsys/NPO)
- **Claimed contribution:** The abstract claims NPO prevents collapse in the authors' FP4 asynchronous-training setting, improves task accuracy over off-policy baselines, and keeps general-text perplexity near the base model.
- **Caveat:** The results are tied to the described asynchronous FP4 training regime and selected reasoning/agent benchmarks; the abstract does not establish stability under other rollout, precision, or model scales.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Training & adaptation; Agents & reasoning; Evaluation & benchmarks

## Trending Research Themes

- Agent evaluation is becoming more workflow-aware: 3DGameAgentBench checks requirement continuity across revisions, RSIBench measures harness changes on held-out tasks, and RSI-Galaxy treats harness evolution and internalization as a system-level capability. This is a visible cluster in this day's selected papers, not proof of a field-wide breakthrough.
- Video and 3D models are being tested as controllable environments and tools, not only as generators. PixRenderer targets reference-conditioned streaming, MoRA-World couples generated views with robot actions and a physics engine, RetakeBench measures camera redirection under dynamic motion, and WAM tests video supervision for robot action prediction.
- Explicit controls and measurement recur across otherwise different methods: Looped Weight-Space Programming uses a repeated deterministic algorithmic step; the KV-cache paper focuses on direct attention to compressed state; Nesterov Policy Optimization addresses stale updates in asynchronous RL. These are separate mechanisms with distinct assumptions, not a common new paradigm.
- The selected papers' primary categories are spread across cs.CV (3), cs.LG (3), and one each in cs.SE, cs.CL, cs.AI, and cs.RO. The cross-category links make the sample broader than a single ML subfield, but the list still reflects a 10-paper attention-ranked shortlist rather than the whole 522-record pool.

## Open Problems and Research Directions

- Open problem (reported by RSIBench): harness improvements do not transfer uniformly across source and target domains; reported gains vary by model and task. Direction (synthesis): test multiple independently built harnesses, models, and held-out domains, separating gains from task-specific prompt or tool tuning.
- Open problem (scope in 3DGameAgentBench): its evidence covers 65 browser-based games and 529 request histories; broader software products and longer, more diverse requirement changes remain untested in the abstract. Direction (synthesis): evaluate persistent requirements across longer sessions, more application types, and independent test-generation pipelines.
- Open problem (method boundary in RetakeBench): pseudo-4D references depend on scene reconstruction and subject completion, while the abstract does not quantify sensitivity to those steps. Direction (synthesis): validate its camera/object metrics against synchronized multi-view capture and report uncertainty from reconstructed ground truth.
- Open problem (scope in MoRA-World and WAM): the reported real-robot and controlled-comparison results cover five and four specified tasks, respectively. Direction (synthesis): test longer-horizon tasks, new robot embodiments, and distribution shifts, with matched data and hardware reporting.
- Open problem (scope in the 2KB Token paper): results cover two model families and a specified L4 setup. Direction (synthesis): measure accuracy, memory, energy, and throughput across additional architectures, context lengths, and deployment GPUs.

## Takeaway

The strongest attention cluster today is practical evaluation of agents and their harnesses, while a second cluster applies video and explicit 3D structure to robotics and controllable visual worlds. The methods report measurable gains, but their evidence remains benchmark- and setup-specific; the signal ordering is an inferred snapshot, not an arXiv popularity ranking.

## Method and sources

- Window: latest supplied announcement batch, with eligible first submissions or revisions from 2026-12-23 19:00:00 UTC through 2026-12-24 19:00:00 UTC. Batch announced 2026-12-25 01:00:00 UTC. Snapshot: 2026-12-26 03:05:25 UTC. This is a prior batch relative to the snapshot; the supplied signals file covers the 2026-12-25 batch.
- Scope: `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`, including cross-listed papers with an unambiguous AI contribution. The supplied signal file reports 522 candidates and 20 with detected attention. The ten entries above are the highest-scoring eligible candidates, ordered by the supplied score; the collector's attention signals are the primary ranking evidence.
- Inference: the score components are reported as supplied, alongside their observable values. Hugging Face paper upvotes and GitHub stars provide the main attention signals; cross-list breadth is a smaller relevance signal. For the selected ten, no Hacker News values were present in their candidate records. Zero score or missing attention does not imply low scientific value. No popularity claim is made.
- Source availability: arXiv, Hugging Face, Hacker News, and arXiv lookup collection were marked available in the signal file. Semantic Scholar citation signals were unavailable, so citation totals, influential citations, and citation velocity were not used. No journal reference or DOI was returned for these selected arXiv records.
- Verification: all ten primary arXiv abstract pages were opened and their titles/submission metadata and abstract text checked; one batched arXiv API query confirmed version, publication/update timestamps, author order, categories, abstracts, comments, journal references, DOI fields, and PDF links. The configured `web_extract` backend is search-only and could not extract URL content. PDFs for the top three were downloaded to scratch, but PDF text extraction tools were unavailable; therefore their caveats above are based on abstract-supported evaluation boundaries, not a full-paper limitations review. Claims are attributed to the preprints.
- Signal file: `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-25.signals.json`. Primary source links appear in each paper entry; example Hugging Face source links are included with the ranking evidence.
