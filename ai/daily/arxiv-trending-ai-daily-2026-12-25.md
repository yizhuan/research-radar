# arXiv Trending AI — 2026-12-25

## Headline

AI papers in the arXiv announcement batch of 2026-12-25 (10 papers ranked): the strongest attention cluster is agent harness self-improvement and evaluation, alongside practical video/robotics systems and efficiency work. Spoken agenda: how agents improve their scaffolds, what robust evaluation reveals, and where deployment constraints are shifting. arXiv has no official trending chart; this is an inferred ranking from available attention signals, and citation evidence is limited because Semantic Scholar data was unavailable and these papers are very recent.

## Top papers (ranked)

### 1. [RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)
- **Abstract:** RSIBench tests whether agents can iteratively revise a fixed-weight model's harness and transfer improvements to held-out tasks, finding gains that vary substantially by model and domain.
- **Authors:** Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, Weichu Xie, Hao Zhang, et al.
- **arXiv:** `2612.41450v1` (published 2026-12-24T18:59:37Z; categories: `cs.CL`)
- **Evidence for ranking:** Collector score 17.548; Hugging Face Papers showed 181 upvotes and the linked project had 47 GitHub stars. The score components were 15.612 from Hugging Face upvotes and 1.936 from code stars. [Hugging Face Papers](https://huggingface.co/papers/2612.41450); project: https://rsigym.org/.
- **Claimed contribution:** The authors introduce a 100-task, seven-model benchmark that evaluates harness self-revision on held-out tasks while keeping model weights fixed.
- **Caveat:** The authors report uneven transfer: GPT-5.5's overall gain was small, and it lost 8.33 percentage points on held-out tasks in one setting.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 2. [3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://arxiv.org/abs/2612.41291)
- **Abstract:** This benchmark tests coding agents across changing requirements in 65 browser-based 3D games, showing that passing final-turn tests can miss regressions in earlier requirements that still apply.
- **Authors:** Yuanhang Xiao, Weijia Zhang, Qiyi Wang, Dongming Zhang, Zetao Lian, et al.
- **arXiv:** `2612.41291v1` (published 2026-12-24T17:24:14Z; categories: `cs.SE`, `cs.AI`)
- **Evidence for ranking:** Collector score 16.856; 142 Hugging Face Papers upvotes, 30 project GitHub stars, and one cross-list into `cs.AI`. Score components: 14.889 (upvotes), 1.717 (code stars), 0.25 (cross-list). [Hugging Face Papers](https://huggingface.co/papers/2612.41291); project: https://3dgameagentbench.github.io/.
- **Claimed contribution:** The authors introduce history-conditioned tests for saved builds and evaluate 25 agent configurations over 529 user requests and 1,525 builds.
- **Caveat:** In the reported benchmark, 25 of the 53 builds passing every final-turn test failed at least one earlier test; the results are tied to this browser-game task suite.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Evaluation & benchmarks; Agents & reasoning

### 3. [PixRenderer: VAE-Free Streaming Generative Reference Rendering](https://arxiv.org/abs/2612.41443)
- **Abstract:** PixRenderer removes the inference-time 3D VAE from a streaming reference renderer, reporting faster rendering, lower memory use, and real-time performance on two workstation GPUs.
- **Authors:** Guian Fang, Dongyue Lu, Shengju Qian, Hanlin Chen, Dixuan Lin, et al.
- **arXiv:** `2612.41443v1` (published 2026-12-24T18:59:08Z; categories: `cs.CV`)
- **Evidence for ranking:** Collector score 12.904; Hugging Face Papers showed 32 upvotes and the linked code had 124 GitHub stars. Score components: 10.490 (upvotes) and 2.414 (code stars). [Hugging Face Papers](https://huggingface.co/papers/2612.41443); [code](https://github.com/Enderfga/PixRenderer).
- **Claimed contribution:** The authors propose VAE-free structure conditioning and a feature-coupled streaming decoder; they report 2× speed, nearly half the peak memory, and 2.3× faster response than an otherwise identical VAE-based model at similar quality.
- **Caveat:** The reported real-time result is 25.65 FPS on two workstation GPUs; the abstract does not establish performance across broader hardware or deployment conditions.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Multimodal & vision-language; Efficient inference & systems

### 4. [MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964)
- **Abstract:** MoRA-World combines video generation with explicit 3D guidance to simulate robot interactions and train policies, with reported gains across three tabletop and two mobile tasks.
- **Authors:** Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, et al.
- **arXiv:** `2612.40964v1` (published 2026-12-24T13:25:18Z; categories: `cs.CV`, `cs.RO`)
- **Evidence for ranking:** Collector score 10.930; 20 Hugging Face Papers upvotes, 21 project GitHub stars, and one cross-list into `cs.RO`. Score components: 9.134 (upvotes), 1.546 (code stars), 0.25 (cross-list). [Hugging Face Papers](https://huggingface.co/papers/2612.40964).
- **Claimed contribution:** The authors combine a hybrid neural simulator, viewpoint memory, and the One-to-Many-to-Photorealistic policy-data pipeline; in five tasks, mean real-robot success increased from 18% for baseline policies to 66% for policies trained or fine-tuned with OMP data.
- **Caveat:** The reported policy-learning evaluation covers five tasks; the abstract does not establish generalization to a wider range of robots or manipulation settings.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Robotics & control; Multimodal & vision-language; Training & adaptation

### 5. [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://arxiv.org/abs/2612.41368)
- **Abstract:** RSI-Galaxy evolves task-specific agent harnesses, scales them across a task/service collection, and distills successful traces into a general agent, reporting gains on several agent benchmarks.
- **Authors:** Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, et al.
- **arXiv:** `2612.41368v1` (published 2026-12-24T18:21:59Z; categories: `cs.AI`)
- **Evidence for ranking:** Collector score 10.666; 34 Hugging Face Papers upvotes. The score component was 10.666 from upvotes; the collector recorded no code-star contribution. [Hugging Face Papers](https://huggingface.co/papers/2612.41368).
- **Claimed contribution:** The authors present a three-stage framework—harness evolution, task/harness scaling, and supervised fine-tuning from passing traces—and report improvements on AutomationBench, MCPMark Verified, and SkillsBench.
- **Caveat:** The headline test-time gains are reported for DeepSeek-V4.1-Flash-1017, with reproduction on Codex; benchmark transfer beyond these tested setups remains open.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Agents & reasoning; Training & adaptation

### 6. [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://arxiv.org/abs/2612.41432)
- **Abstract:** The paper asks an LLM to write a deterministic algorithmic step into a transformer block that is looped at inference, reporting perfect test performance on nine algorithmic benchmarks under the stated setups.
- **Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan
- **arXiv:** `2612.41432v1` (published 2026-12-24T18:56:31Z; categories: `cs.LG`, `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Collector score 10.318; 10 Hugging Face Papers upvotes, 189 project GitHub stars, and two cross-lists into core AI categories. Score components: 7.194 (upvotes), 2.624 (code stars), 0.5 (cross-lists). [Hugging Face Papers](https://huggingface.co/papers/2612.41432); [code and weights](https://github.com/mbzuai-oryx/LoopedWSP).
- **Claimed contribution:** The authors propose looped weight-space programming and report a 20K-parameter written transformer solving all Maze-Hard test mazes, while gradient-trained versions of the same architecture solve none.
- **Caveat:** The results concern a set of algorithmic benchmarks and deterministic written solutions; they do not show that gradient-trained language models acquire the same long-horizon algorithmic ability.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Agents & reasoning; Interpretability

### 7. [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454)
- **Abstract:** In a controlled comparison using matched action experts and robot demonstrations, the authors report that a video-pretrained world action model outperforms a vision-language-action baseline on most simulated tasks and four real-world tasks.
- **Authors:** Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, et al.
- **arXiv:** `2612.41454v1` (published 2026-12-24T18:59:52Z; categories: `cs.RO`, `cs.AI`, `cs.CV`)
- **Evidence for ranking:** Collector score 10.146; 14 Hugging Face Papers upvotes, 20 project GitHub stars, and two cross-lists into core AI categories. Score components: 8.124 (upvotes), 1.522 (code stars), 0.5 (cross-lists). [Hugging Face Papers](https://huggingface.co/papers/2612.41454); [code](https://github.com/iPPLab/WAM-vs-VLA).
- **Claimed contribution:** The authors report that video supervision improves W-WAM by 10.65–16.00 percentage points across six benchmark/data-scale settings, while removing it makes W-WAM trail Q-VLA in all six.
- **Caveat:** Real-world comparisons cover four tasks, and the reported margins depend on the specified pair of pretrained backbones, shared data, and matched action-expert setup.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Robotics & control; Multimodal & vision-language

### 8. [The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache](https://arxiv.org/abs/2612.40502)
- **Abstract:** This work stores each token's cross-layer keys and values as a shared 2 KB int4 code and attends to it directly, reporting near-bf16 task scores and higher throughput on two language models.
- **Authors:** Lucian Bicsi
- **arXiv:** `2612.40502v1` (published 2026-12-24T07:40:39Z; categories: `cs.LG`, `cs.CL`, `cs.DC`)
- **Evidence for ranking:** Collector score 10.118; 13 Hugging Face Papers upvotes, 29 project GitHub stars, and two cross-lists into core AI categories. Score components: 7.917 (upvotes), 1.701 (code stars), 0.5 (cross-lists). [Hugging Face Papers](https://huggingface.co/papers/2612.40502).
- **Claimed contribution:** The author reports a 64–72× per-token KV reduction, 98.8–99.3% of exact-bf16 LongBench performance, and up to 64 concurrent 32k-token sequences on a 24 GB L4.
- **Caveat:** The reported experiments use Qwen3-4B and Llama-3.1-8B-Instruct, with throughput measurements on one 24 GB L4; the abstract does not establish scaling across other architectures or accelerators.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Efficient inference & systems

### 9. [Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?](https://arxiv.org/abs/2612.41441)
- **Abstract:** RetakeBench evaluates camera redirection in real dynamic videos using pseudo-4D references and metrics for camera accuracy and object fidelity, which the authors say better align with human judgments than common video metrics.
- **Authors:** Wei Cao, Hao Zhang, Jiapeng Tang, Yuxuan Xue, Yulun Wu, et al.
- **arXiv:** `2612.41441v1` (published 2026-12-24T18:58:34Z; categories: `cs.CV`)
- **Evidence for ranking:** Collector score 9.790; 15 Hugging Face Papers upvotes and 18 project GitHub stars. Score components: 8.318 (upvotes) and 1.472 (code stars). [Hugging Face Papers](https://huggingface.co/papers/2612.41441); project: https://retakebench.cvmlgroup.web.illinois.edu/.
- **Claimed contribution:** The authors introduce an object-centric benchmark with pseudo-4D ground truth and report that CLIP, FID/FVD, and VBench can favor videos that miss the target trajectory or distort the subject.
- **Caveat:** The evaluation covers 83 cases and seven models, and uses reconstructed/completed pseudo-4D scenes rather than directly captured ground truth at every target viewpoint.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Evaluation & benchmarks; Multimodal & vision-language

### 10. [Nesterov Policy Optimization](https://arxiv.org/abs/2612.41057)
- **Abstract:** Nesterov Policy Optimization uses a slowly averaged, lookahead anchor to stabilize off-policy LLM reinforcement learning under stale rollouts and training/inference mismatch.
- **Authors:** Yuzhong Zhao, Lingjie Jiang, Yilin Jia, Xun Wu, Daixuan Cheng, et al.
- **arXiv:** `2612.41057v1` (published 2026-12-24T14:32:00Z; categories: `cs.LG`, `cs.CL`)
- **Evidence for ranking:** Collector score 9.409; 13 Hugging Face Papers upvotes, 11 project GitHub stars, and one cross-list into a core AI category. Score components: 7.917 (upvotes), 1.242 (code stars), 0.25 (cross-list). [Hugging Face Papers](https://huggingface.co/papers/2612.41057); [code](https://github.com/callsys/NPO).
- **Claimed contribution:** The authors propose a ratio-free mirror-descent objective with a Nesterov-updated anchor and report improved task accuracy while keeping general-text perplexity near the base model on their FP4 asynchronous benchmarks.
- **Caveat:** The reported evaluation is specifically in FP4 asynchronous off-policy training; the abstract does not establish whether the gains transfer to other rollout regimes or model scales.
- **Announcement type:** new submission, 2026-12-25 announcement batch
- **Themes:** Training & adaptation; Agents & reasoning

## Trending Research Themes

- **Harness-level agent improvement is a clear attention cluster.** RSIBench and RSI-Galaxy both shift the optimization target from model weights alone to the surrounding prompts, tools, memory, and control loop. Their methods differ: held-out evaluation of iterative harness revision in RSIBench versus evolution, scale, and trace distillation in RSI-Galaxy.
- **Evaluation is increasingly about preserving constraints across time, not just scoring a final answer.** 3DGameAgentBench tracks requirements through successive builds; RetakeBench tests camera following and subject preservation rather than relying on generic visual similarity. These are distinct domains, but both expose gaps in summary metrics that can hide task-specific failures.
- **Video models are being used as controllable components in embodied systems.** PixRenderer targets low-latency reference-conditioned rendering, MoRA-World uses video generation within a robot simulation/training loop, and WAM tests video pretraining as action-policy supervision. This is an active intersection of generative video, geometry, and control—not evidence yet of a general-purpose world model breakthrough.
- **Efficiency is measured end-to-end in two different ways.** PixRenderer removes an inference-time VAE bottleneck, while The 2KB Token compresses and directly accesses KV state. Both report deployment-relevant metrics, but each is evaluated on a bounded hardware/model set.
- **Category concentration in this selected shortlist:** `cs.CV` and `cs.LG` each account for three of the ten primary categories; `cs.CL`, `cs.SE`, `cs.AI`, and `cs.RO` account for one each. This describes the selected attention-ranked sample, not category-wide arXiv output.
- **Isolated but notable methods:** Looped Weight-Space Programming tests program-written weights against gradient optimization on algorithmic tasks; Nesterov Policy Optimization addresses stale-rollout instability in LLM RL. Each is a single-paper signal in this batch, not a recurring subfield trend.

## Open Problems and Research Directions

- **Open problem (reported by the authors):** Harness improvements do not transfer uniformly across domains or models in RSIBench; RSI-Galaxy's headline gains are tied to tested model/benchmark configurations. **Direction (synthesis):** evaluate harness revisions across more model families and held-out task domains, with repeated seeds and ablations that isolate which harness modules transfer. [RSIBench; RSI-Galaxy]
- **Open problem (reported by the authors):** 3DGameAgentBench finds regressions in earlier still-active requirements despite perfect final-turn tests. **Direction (synthesis):** test requirement-aware regression suites on longer, noisier real development histories and measure the cost of maintaining, revising, and withdrawing requirements. [3DGameAgentBench]
- **Open problem (evaluation boundary):** RetakeBench uses reconstructed pseudo-4D references for 83 cases, while MoRA-World reports policy-learning outcomes on five tasks. **Direction (synthesis):** validate video-derived world state and camera/subject metrics against additional physical captures and larger, independently varied robot task suites. [RetakeBench; MoRA-World]
- **Open problem (evaluation boundary):** the 2KB KV representation and PixRenderer's speedups are reported on limited model/hardware configurations. **Direction (synthesis):** reproduce quality, latency, memory, and energy trade-offs across longer contexts, more architectures, accelerator types, and concurrent workloads. [The 2KB Token; PixRenderer]
- **Open problem (evaluation boundary):** NPO's abstract reports stability in FP4 asynchronous training, and Looped Weight-Space Programming reports strong performance on algorithmic benchmarks, leaving transfer beyond those settings unresolved. **Direction (synthesis):** test policy optimization across rollout staleness and precision regimes, and test written-transformer solutions under controlled distribution shifts and tasks requiring uncertain or non-deterministic actions. [Nesterov Policy Optimization; Looped Weight-Space Programming]

## Takeaway

This batch's strongest attention is around engineering more capable and testable agents: improving their harnesses, evaluating them across changing requirements, and stabilizing the learning processes around them. Alongside that, video-based robotics and targeted inference efficiency have concrete but still bounded demonstrations; broader generalization and independent replication remain open.

## Method and sources

- **Window:** daily; arXiv submission window 2026-12-23 19:00:00 UTC through 2026-12-24 19:00:00 UTC; announcement batch 2026-12-25 at 01:00:00 UTC. This uses the prior batch: the report was prepared 2026-12-27, after the latest listed batch dated 2026-12-25.
- **Snapshot:** 2026-12-27T03:05:33Z.
- **Scope/query:** core AI categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; candidate pool of 522 papers from the supplied signal file. Selected papers were checked against their arXiv abstract pages; first submissions and revisions were distinguished (all ten selected entries are new v1 submissions in this batch).
- **Inference:** ranked by the supplied collector's score and score components, whose configured inputs include Hugging Face Papers upvotes, Hacker News points/comments, Semantic Scholar citations/influential citations, code stars, and cross-listing. Paper-specific evidence above cites the actual available upvotes, stars, cross-lists, and collector score. A zero score or absent signal is not evidence of low importance. This is not a readership/download ranking.
- **Sources:** arXiv abstract pages linked in each heading; attention values from `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-25.signals.json`; Hugging Face Papers pages are linked with each paper's ranking evidence. Semantic Scholar was unavailable for this signal run, so citation and influential-citation evidence could not be used. Full-PDF text extraction for the top three was unavailable in this environment, so their summaries and caveats rely on the verified arXiv abstracts rather than a full-paper limitations review. No prior-window evidence was supplied for a shift comparison.
