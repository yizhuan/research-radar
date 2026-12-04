# arXiv AI daily: 4 December 2026 — 9 notable papers on agents, grounding, and evaluation

Today’s verified batch points to a recurring emphasis on agents that keep actions grounded in evidence, environment state, or task progress, alongside papers testing whether reasoning and retrieval actually improve multimodal performance. This report looks at embodied control, video understanding, world memory, pretraining, and model governance. The ordering is inferred: arXiv has no official trending chart, and this batch has no recorded external-attention hits; very recent papers also have limited citation evidence.

## Top papers (ranked)

### 1. [Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies](https://arxiv.org/abs/2612.05317)
- **Abstract:** Pass-Critic classifies proposed VLA action chunks by task phase and reuses online and offline experience to decide whether to execute, defer, skip, or resample them.
- **Authors:** Jianheng Hu, Yunpeng Zhang, Dongfang Xu, Dalong Du, Shuai Shen, Yang Li
- **arXiv:** `2612.05317v1` (published 2026-12-03 09:19:27 UTC; categories: `cs.CV`, `cs.AI`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** The supplied signal file assigns 0.75, entirely from three core-category cross-lists (0.25 each; `cross_lists=3`). It records no Hugging Face, Hacker News, or citation attention for this candidate; cross-list breadth is relevance, not popularity.
- **Claimed contribution:** The authors report up to a 15.0 percentage-point success-rate gain for the π0.5 policy across four manipulation benchmarks; their dual memory raises a strong controller’s success from 59.0% to 61.1%.
- **Caveat:** The authors state that the controller cannot recover when the frozen policy produces no successful proposal; frontier estimation is imperfect (86.3% exact match), quantitative evaluation is simulated, hardware evidence is qualitative, and Dual Memory is limited to repeated deployments of the same task.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Robotics & control; Agents & reasoning; Evaluation & benchmarks

### 2. [From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](https://arxiv.org/abs/2612.05163)
- **Abstract:** EviPilot trains a vision-language model to use tools, inspect execution feedback, and revise computations through supervised fine-tuning and agentic reinforcement learning.
- **Authors:** Zhe Hu, Rui Jiang, Ying Chen, Zhifeng Gu, Chunyu Sun et al.
- **arXiv:** `2612.05163v1` (published 2026-12-03 07:41:55 UTC; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Signal-file score 0.75 from three core-category cross-lists (`cross_lists=3`); no candidate-level external attention is recorded. The selection also reflects its direct fit to the day’s agent-and-grounding cluster, not a measured popularity lead.
- **Claimed contribution:** The authors report improvement over the base VLM across 12 visual benchmarks and closed-loop embodied evaluations, with transfer to VIGIL and EmbodiedBench without simulator rollouts during post-training.
- **Caveat:** Visual inputs remain fixed during EviPilot’s training; the reported transfer is to the tested benchmarks and embodied evaluations, not evidence of broad physical-robot deployment.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Robotics & control; Agents & reasoning; Multimodal & vision-language

### 3. [Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759)
- **Abstract:** Nostos adds a view-aligned projective memory to streaming video diffusion models so revisited scenes retain static layout while foreground entities continue moving.
- **Authors:** Guoxi Huang
- **arXiv:** `2612.04759v1` (published 2026-12-03 00:20:18 UTC; categories: `cs.CV`, `cs.AI`, `cs.GR`, `cs.RO`)
- **Evidence for ranking:** Signal-file score 0.75 from three core-category cross-lists (`cross_lists=3`); no recorded candidate-level HF/HN/citation attention. The placement reflects cross-field relevance and the concrete world-memory result, not observed readership.
- **Claimed contribution:** The authors report improved revisit-background PSNR over native Hy-Nomas on game-loop and CARLA tests, and better held-out endpoint PSNR; their module adds 0.115% trainable parameters.
- **Caveat:** The authors report a single streaming backbone and scripted command trajectories over up to eight segments; full 288-frame rollouts take 1.48× the baseline wall-clock time and 17.4 GB more peak GPU memory, and do not run at interactive frame rates on one GPU.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Multimodal & vision-language; Robotics & control; Efficient inference & systems

### 4. [The Illusion of Test-Time Reasoning in Multimodal Retrieval](https://arxiv.org/abs/2612.04601)
- **Abstract:** An analysis of five reasoning embedders finds their retrieval gains small and concentrated, often diminished by mean-centering, while short text prompts outperform their own reasoning traces at lower inference cost.
- **Authors:** Jianrui Zhang, Anirudh Sundara Rajan, Brandon Han, Soochahn Lee, Sukanta Ganguly, Yong Jae Lee
- **arXiv:** `2612.04601v1` (published 2026-12-02 20:28:41 UTC; categories: `cs.IR`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Signal-file score 0.75 from three core-category cross-lists (`cross_lists=3`). No external-attention values are recorded for this candidate; placement reflects its unusually clear controlled comparison and relevance to the reasoning-evaluation theme.
- **Claimed contribution:** The authors compare each of five open reasoning embedders with and without reasoning across MMEB-V2 and report that the gains are statistically significant for only three models before centering and two after.
- **Caveat:** Findings are scoped to five open models and the tested MMEB-V2 retrieval tasks; they do not settle the value of test-time reasoning for other tasks or model families.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Evaluation & benchmarks; Multimodal & vision-language; Efficient inference & systems

### 5. [WikiVideoQA: Linking Videos to Encyclopedic Knowledge](https://arxiv.org/abs/2612.04507)
- **Abstract:** WikiVideoQA pairs video questions with controlled Wikipedia corpora to evaluate visual-entity localization and long-tail knowledge retrieval in video question answering.
- **Authors:** Marco Morini, Tobia Poppi, Sara Sarto, Florian Schiffers, Rita Cucchiara et al.
- **arXiv:** `2612.04507v1` (published 2026-12-02 19:00:05 UTC; categories: `cs.CV`, `cs.AI`, `cs.CL`, `cs.MM`)
- **Evidence for ranking:** Signal-file score 0.75 from three core-category cross-lists (`cross_lists=3`), with no candidate-level external-attention values recorded. Its dataset and controlled retrieval setup support its inclusion as a notable benchmark contribution, not as an attention leader.
- **Claimed contribution:** The authors introduce a dataset with 108.5k question-answer pairs over 15.5k video-entity pairs and report that retrieval enables a 9B model to outperform open models up to 40 times larger.
- **Caveat:** The authors note that current retrievers remain well below an oracle supplied with the reference page, and retrieval effectiveness on dynamic videos depends strongly on frame selection.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Retrieval & knowledge; Multimodal & vision-language; Evaluation & benchmarks

### 6. [Thoughtful Prediction for Data-Efficient Pretraining](https://arxiv.org/abs/2612.05253)
- **Abstract:** TRIP alternates reasoning reinforcement learning with continued pretraining, using a reward model first warm-started on next-token prediction, to improve learning from limited text.
- **Authors:** Jack Hsieh, Neil Band, Tengyu Ma, Tatsunori Hashimoto
- **arXiv:** `2612.05253v1` (published 2026-12-03 08:40:48 UTC; categories: `cs.LG`, `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Signal-file score 0.50 from two core-category cross-lists (`cross_lists=2`); no candidate-level HF/HN/citation attention is recorded. It is included for the reported data-efficiency comparison and thematic coverage, not claimed popularity.
- **Claimed contribution:** The authors report matching the standard continued-pretraining comparison point with 1.94× fewer tokens; at 8B parameters, they report a 3× unique-token efficiency advantage over standard continued pretraining.
- **Caveat:** The authors state TRIP incurs extra test-time compute, uses a fixed-interval heuristic for deciding when to think, and leaves downstream transfer to future study; the principal data-constrained corpus is machine-learning papers.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Training & adaptation; Agents & reasoning

### 7. [Continual Concept Erasure and Restoration of Diffusion Models](https://arxiv.org/abs/2612.05275)
- **Abstract:** The paper proposes CORE-Bench and a constrained counter-edit formulation for evaluating repeated concept removal and selective restoration in text-to-image diffusion models.
- **Authors:** Shrikrishna Lolla, Vemuluri Karthikeya, Korada Sri Vardhana, Soma Biswas
- **arXiv:** `2612.05275v1` (published 2026-12-03 08:57:13 UTC; categories: `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Signal-file score 0.50 from two core-category cross-lists (`cross_lists=2`); no candidate-level attention is recorded. Inclusion reflects the governance problem and benchmark contribution, rather than popularity evidence.
- **Claimed contribution:** The authors formally define selective restoration and report that attention-based closed-form editors outperform training-based alternatives on their open-source diffusion-model benchmarks, with minimal leakage.
- **Caveat:** The evidence is benchmarked on open-source diffusion models and the paper itself identifies the lack of a standardized protocol as the motivating gap; performance outside the tested setting is not established here.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Safety & alignment; Evaluation & benchmarks; Training & adaptation

### 8. [Does Inference-Time Reasoning Really Improve Video Understanding?](https://arxiv.org/abs/2612.04859)
- **Abstract:** By controlling frame sampling and requiring temporal localization, the study finds that reasoning gains on existing video benchmarks cluster on shortcut questions and are small or mixed under sparse sampling.
- **Authors:** Zhuohao Yu, Yu Zhou, Zhecan Wang, Rui Sun, Kai-Wei Chang, Nanyun Peng
- **arXiv:** `2612.04859v1` (published 2026-12-03 02:42:37 UTC; categories: `cs.CV`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal-file score 0.50 from two core-category cross-lists (`cross_lists=2`); no candidate-level external-attention values are recorded. Ranked among the lower tied-score group; included for its direct benchmark evidence on multimodal reasoning.
- **Claimed contribution:** The authors identify shortcut behavior in three existing benchmarks and introduce TGVMME, a 1,500-question benchmark requiring both correct answers and temporal localization.
- **Caveat:** Results depend on the tested benchmarks, models, and frame-sampling rates; the reported comparison does not imply a universal effect of inference-time reasoning.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Evaluation & benchmarks; Multimodal & vision-language; Agents & reasoning

### 9. [Perdura: The Model Decides, the Runtime Keeps State](https://arxiv.org/abs/2612.05288)
- **Abstract:** Perdura is a CodeAct agent harness that keeps task state in its runtime and exposes a projection of that state to the model, rather than relying on the model to reconstruct state from a transcript.
- **Authors:** Haoyu Wang, Zhen Wang, Zhiyu Yang, Hanqing Wang, Kaichen Huang et al.
- **arXiv:** `2612.05288v1` (published 2026-12-03 09:05:52 UTC; categories: `cs.CL`, `cs.AI`, `cs.SE`)
- **Evidence for ranking:** Signal-file score 0.50 from two core-category cross-lists (`cross_lists=2`); no candidate-level external-attention values are recorded. It rounds out the tied lower-score group with an agent-systems contribution; no popularity claim is implied.
- **Claimed contribution:** The authors report a score-cost Pareto frontier in seven of eight model-benchmark settings against four harnesses, and 11–38% higher cost without the state mechanisms at similar scores.
- **Caveat:** The proposed division of labor is framed for tasks whose actions are code; the reported results cover the evaluated CodeAct harnesses and benchmarks.
- **Announcement type:** new submission, 2026-12-04 batch
- **Themes:** Agents & reasoning; Efficient inference & systems; Evaluation & benchmarks

## Trending Research Themes

- **Grounded, stateful agents:** Pass-Critic uses task-phase judgments and experience reuse; EviPilot learns to inspect tools and execution feedback; Perdura moves state persistence into the runtime. Together these are concrete examples of work focusing on action reliability and state management, not evidence that one agent architecture has won.
- **Testing reasoning rather than assuming its value:** The Illusion of Test-Time Reasoning finds limited retrieval gains from reasoning traces, while Does Inference-Time Reasoning reports video reasoning gains concentrate on shortcut cases and vary with frame density. Both motivate evaluations that control inputs and measure grounding.
- **Retrieval and memory as complements to model scale:** WikiVideoQA reports retrieval can help a smaller model compete with much larger open models, though an oracle gap remains. Nostos instead retrieves and reprojects past views to preserve spatial consistency in generated worlds.
- **Data- and policy-efficient adaptation:** TRIP tests reasoning as a way to extract more learning from limited pretraining text; CORE-Bench extends evaluation from one-off erasure to repeated removal and selective restoration. These are distinct problems, but both place emphasis on the process and constraints of continued model change.

## Open Problems and Research Directions

- **Open problem (reported by Pass-Critic):** VLA action chunks can be premature, redundant, or infeasible, and the authors test their critic on four manipulation benchmarks. **Research direction (synthesis):** evaluate whether phase labels and stored experience remain reliable over longer tasks, unseen manipulation routines, and distribution shifts; report recovery failures as well as task success.
- **Open problem (reported by Does Inference-Time Reasoning):** answer accuracy can be achieved without locating temporal evidence, and measured reasoning gains vary with frame density. **Research direction (synthesis):** test temporal-grounding metrics under matched frame budgets across more model families, and separate gains from increased visual evidence versus longer reasoning.
- **Open problem (reported by WikiVideoQA):** current retrievers leave a substantial gap to an oracle and dynamic-video performance depends on frame selection. **Research direction (synthesis):** jointly evaluate entity localization, retrieval recall, and frame selection under controlled occlusion and viewpoint changes.
- **Open problem (reported by Nostos):** monocular warping can introduce texture errors while moving foreground objects must remain coherent. **Research direction (synthesis):** measure long-horizon revisit fidelity separately for static geometry and dynamic entities under camera trajectories not used in training.
- **Open problem (reported by TRIP):** The authors note that generating thoughts adds test-time compute, use a fixed-interval heuristic for where to think, and leave downstream transfer uncharacterized; the main data-constrained corpus is machine-learning papers. **Research direction (synthesis):** replicate on distinct text domains while controlling compute and unique-token counts, and compare adaptive thought placement or distillation against the fixed-interval method.
- **Open problem (reported by CORE-Bench):** repeated erasure and selective restoration lack a common evaluation protocol, motivating the authors’ benchmark. **Research direction (synthesis):** test longer, varied erase/restore sequences and quantify collateral changes to both restored and still-restricted concepts.

## Takeaway

The strongest cross-cutting idea in this batch is disciplined grounding: systems should track task state, cite evidence in perception, or prove that reasoning improves a controlled task rather than merely a benchmark score. The supplied attention signals do not establish what was most popular today, so these are notable recent papers selected from a broad candidate pool; their empirical claims remain preprint results with scope-specific limits.

## Method and sources

- **Window:** Daily arXiv announcement batch covering first submissions/revisions from 2026-12-02 19:00:00 UTC through 2026-12-03 19:00:00 UTC; announced 2026-12-04 01:00 UTC. This is today’s batch, not a prior-batch substitution.
- **Snapshot:** 2026-12-04 03:05:41 UTC. Signal file generated at 2026-12-04 03:05:02 UTC.
- **Scope/query:** Core AI categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; candidate pool collected across the configured categories, including relevant cross-lists. The supplied collector returned 413 arXiv candidates.
- **Inference method:** The signal file shows 0 candidates with recorded attention and the selected papers’ scores are solely cross-list components: 0.75 for three core cross-lists or 0.50 for two. It reports no attention values for selected entries; a zero score is not evidence of unimportance. Semantic Scholar was unavailable in the supplied run, so citation counts could not corroborate recency momentum. The ordering within tied scores is an editorial relevance-and-coverage choice, not an arXiv popularity ranking. Therefore this is a “notable recent papers” list rather than a demonstrated hotness ranking.
- **Primary verification:** The selected papers’ arXiv abstract pages were checked: [2612.05317](https://arxiv.org/abs/2612.05317), [2612.05163](https://arxiv.org/abs/2612.05163), [2612.04759](https://arxiv.org/abs/2612.04759), [2612.04601](https://arxiv.org/abs/2612.04601), [2612.04507](https://arxiv.org/abs/2612.04507), [2612.05253](https://arxiv.org/abs/2612.05253), [2612.05275](https://arxiv.org/abs/2612.05275), [2612.04859](https://arxiv.org/abs/2612.04859), and [2612.05288](https://arxiv.org/abs/2612.05288). The announcement histories identify each as v1 and provide UTC submission timestamps and categories; full arXiv HTML introductions, results, and limitations were reviewed for the top three.
- **Unavailable/omitted sources:** Semantic Scholar citation signals were unavailable in the supplied signal run. The candidate record for `2612.05412` did not resolve to an arXiv abstract page, so it was excluded. No selected-paper claims rely on it. Hugging Face and Hacker News collectors were available, but the pool recorded no attention-bearing candidates (`with_attention=0`).
- **Signal source:** `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-04.signals.json`.
