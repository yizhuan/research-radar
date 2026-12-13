# arXiv Trending AI — Daily (2026-12-11)

Snapshot: 2026-12-13 03:05 UTC. This report covers the latest supplied announcement batch, announced 2026-12-11 (submission window 2026-12-09 19:00–2026-12-10 19:00 UTC); the current date is Sunday, so this uses the prior weekday batch. Ten papers are ranked. The strongest visible pattern is high-attention computer-vision work using explicit structure or agentic control, alongside robotics and coding-agent evaluation. In this brief, I’ll cover the ranked papers, recurring methods, and the open tests they leave behind. arXiv has no official trending chart: this ordering is inferred from observed attention signals; citation evidence is limited for these very recent papers.

## Top papers (ranked)

### 1. [Understanding and Harnessing Latent Knowledge in Large Foundation Models](https://arxiv.org/abs/2612.17246)
- **Abstract:** The paper surveys and frames how learned information in foundation models can remain inaccessible or unused under particular prompts and tasks, and reviews behavioral, probing, and intervention methods for studying its expression and reuse.
- **Authors:** Fei Shen, Linrui Xu, Chuancheng Shi, Chenhang Cui, Yixin Xiang, et al.
- **arXiv:** `2612.17246v1` (published 2026-12-10T18:25:25Z; categories: `cs.CV`)
- **Evidence for ranking:** Composite signal score 15.000; Hugging Face Papers 87 upvotes and 2 comments; linked code repository 22 stars. Highest collected score in the candidate pool. The score weights and signal sources are disclosed in Method.
- **Claimed contribution:** The authors define latent knowledge in terms of task and access conditions and synthesize methods for testing whether information is elicited, newly learned, or supplied by an external source (arXiv abstract).
- **Caveat:** The paper itself identifies unresolved measurement problems: validating non-verbal perceptual/action knowledge and separating elicitation from new learning.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Evaluation & benchmarks; Interpretability; Training & adaptation

### 2. [Code as Pixels: Language Model Programs for Better Image Diffusion](https://arxiv.org/abs/2612.17346)
- **Abstract:** Code as Pixels uses a coding agent to make explicit pixel-space edits to intermediate diffusion outputs, then re-encodes and denoises modified regions for controlled image generation and editing.
- **Authors:** Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui, et al.
- **arXiv:** `2612.17346v1` (published 2026-12-10T18:59:58Z; categories: `cs.CV`)
- **Evidence for ranking:** Composite signal score 13.594; Hugging Face Papers 36 upvotes and 3 comments; linked code repository 249 stars. Its code-star component is among the largest in this day's candidate set.
- **Claimed contribution:** The authors report open-source state-of-the-art results on six of seven single-round generation benchmarks and improved multi-turn editing within three refinement rounds, without fine-tuning (arXiv abstract).
- **Caveat:** The abstract's evidence is bounded to the reported seven benchmarks and up to three refinement rounds; it does not establish general performance across image-generation systems or tasks.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Multimodal & vision-language; Agents & reasoning; Evaluation & benchmarks

### 3. [MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](https://arxiv.org/abs/2612.16918)
- **Abstract:** MiDiVLA learns multiscale latent actions from unlabeled internet video to pretrain vision-language-action models, then adapts them using limited robot data.
- **Authors:** Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang, et al.
- **arXiv:** `2612.16918v1` (published 2026-12-10T15:22:19Z; categories: `cs.CV`, `cs.RO`)
- **Evidence for ranking:** Composite signal score 12.767; Hugging Face Papers 36 upvotes and 2 comments; linked code repository 28 stars; one cross-list. The combination of attention and cross-category relevance supports its placement.
- **Claimed contribution:** The authors report average success increasing from 52.1% to 64.6% on SimplerEnv and from 38.7% to 61.7% across four real-world Franka tasks with EgoDex pretraining (arXiv abstract).
- **Caveat:** The reported real-robot evaluation covers four Franka manipulation tasks; transfer to other robots and broader task families is not established by the abstract.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Robotics & control; Training & adaptation; Data & synthetic data

### 4. [Can Coding Agents Build Search Engines?](https://arxiv.org/abs/2612.16984)
- **Abstract:** Search-Engine Bench evaluates coding agents on 47 search-development tasks and reports that agents often produce executable solutions but still struggle with task adaptation, quality-latency-resource trade-offs, validation feedback, and held-out-query generalization.
- **Authors:** Jianlyu Chen, Bingyu Yan, Haoran Jin, Niklas Muennighoff, Jianjin Zhang, et al.
- **arXiv:** `2612.16984v1` (published 2026-12-10T15:59:56Z; categories: `cs.IR`, `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Composite signal score 12.702; Hugging Face Papers 31 upvotes and 5 comments; linked code repository 36 stars; two cross-lists into core AI categories.
- **Claimed contribution:** The authors introduce a 47-task benchmark with public interactive validation and private held-out queries, and release its data and evaluation toolkit (arXiv abstract).
- **Caveat:** The paper evaluates representative LLMs and agent harnesses on its defined task suite; benchmark performance alone does not settle performance on every production search stack.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks; Retrieval & knowledge

### 5. [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)
- **Abstract:** PyRUA-Coder combines executable code for robot actions with residual contextual annotations, and the authors report simulation-benchmark gains, lower token use, and zero-shot operation on an unseen physical dual-arm robot.
- **Authors:** Ruiyang Si, Guodong Lv, Jiayu Huang, Haoqing Wang, Xiaoyi Zhang, et al.
- **arXiv:** `2612.17172v1` (published 2026-12-10T17:37:58Z; categories: `cs.RO`)
- **Evidence for ranking:** Composite signal score 11.911; Hugging Face Papers 52 upvotes and 3 comments. The pool's fifth-highest score is driven by strong HF attention; no repository stars were recorded.
- **Claimed contribution:** The authors report 18–45× lower token consumption than an equally sized reasoning agent across five simulation benchmarks and 57.1% success on RoboTwin 2.0 (arXiv abstract).
- **Caveat:** Training is exclusively in simulation; the abstract reports physical-robot zero-shot operation but gives limited evidence across hardware and deployment conditions.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Robotics & control; Agents & reasoning; Efficient inference & systems

### 6. [Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval](https://arxiv.org/abs/2612.17335)
- **Abstract:** ReMemSplat uses spatial Gaussian and token memories to avoid reconstructing already-covered regions and to refine previously generated scene tokens as new image chunks arrive.
- **Authors:** Honggyu An, Mungyeom Kim, Minkyeong Jeon, Jisang Han, Jaewoo Jung, et al.
- **arXiv:** `2612.17335v1` (published 2026-12-10T18:59:32Z; categories: `cs.CV`)
- **Evidence for ranking:** Composite signal score 11.606; Hugging Face Papers 27 upvotes and 3 comments; linked code repository 24 stars.
- **Claimed contribution:** The authors report better results than offline and streaming baselines on five datasets, including sequence lengths that exceed offline methods' memory limits (arXiv abstract).
- **Caveat:** The evidence described in the abstract is reconstruction on five datasets; robustness and scaling beyond those datasets remain unestablished here.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Multimodal & vision-language; Efficient inference & systems

### 7. [Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336)
- **Abstract:** A coding agent converts text-described motion changes into point-track targets, which condition a video-to-video model while unchanged tracks aim to preserve the rest of the scene.
- **Authors:** Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, et al.
- **arXiv:** `2612.17336v1` (published 2026-12-10T18:59:33Z; categories: `cs.CV`, `cs.AI`)
- **Evidence for ranking:** Composite signal score 11.573; Hugging Face Papers 24 upvotes and 2 comments; linked code repository 27 stars; one cross-list into `cs.AI`.
- **Claimed contribution:** The authors report improved edit accuracy and preservation against open video editors and commercial video generation models for edits involving actions, interactions, and physical events (arXiv abstract).
- **Caveat:** The abstract does not specify the size or diversity of the motion-edit evaluation set, limiting assessment of generalization from the reported experiments.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Agents & reasoning; Multimodal & vision-language; Evaluation & benchmarks

### 8. [StruC: Structured SVG Generation via Contour Latent Flow](https://arxiv.org/abs/2612.15910)
- **Abstract:** StruC represents SVGs as ordered contour layers and local fragments, then uses structured latent flow to recover editable vector graphics from raster images.
- **Authors:** Mingrui Zhao, Pengkai Zhu, Sunil Hadap, Seungbae Bang
- **arXiv:** `2612.15910v1` (published 2026-12-09T23:44:46Z; categories: `cs.CV`, `cs.GR`)
- **Evidence for ranking:** Composite signal score 11.391; Hugging Face Papers 40 upvotes and 3 comments; one cross-list. The attention component, rather than repository activity, drives its score.
- **Claimed contribution:** The authors report improved structural recovery and editability over evaluated baselines on SVG-Stack, while maintaining raster fidelity and efficient inference (arXiv abstract).
- **Caveat:** The reported comparison is on SVG-Stack; the abstract does not establish the same recovery quality across other vector-graphics distributions.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Multimodal & vision-language; Data & synthetic data

### 9. [Casual Exo2Ego: From Third-Person Recordings to First-Person Videos](https://arxiv.org/abs/2612.16424)
- **Abstract:** Casual Exo2Ego conditions a pretrained video generator on scene geometry, human motion, and camera cues to turn a single third-person monocular recording into an egocentric video.
- **Authors:** Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu, Brian Curless
- **arXiv:** `2612.16424v1` (published 2026-12-10T09:32:09Z; categories: `cs.CV`)
- **Evidence for ranking:** Composite signal score 11.213; Hugging Face Papers 20 upvotes and 2 comments; linked code repository 63 stars.
- **Claimed contribution:** The authors report quantitative improvements on Ego-Exo4D and Nymeria and qualitative results on DAVIS (arXiv abstract).
- **Caveat:** Evidence described includes quantitative evaluation on two named datasets and qualitative in-the-wild results; broad robustness to unconstrained camera motion is not established by the abstract.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Multimodal & vision-language; Data & synthetic data

### 10. [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132)
- **Abstract:** WM4VLA forecasts the observation expected when an action chunk finishes, so a vision-language-action policy can plan from a predicted execution-time view rather than a stale image.
- **Authors:** Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui, et al.
- **arXiv:** `2612.17132v1` (published 2026-12-10T17:13:33Z; categories: `cs.RO`, `cs.AI`, `cs.CV`)
- **Evidence for ranking:** Composite signal score 11.132; Hugging Face Papers 20 upvotes and 2 comments; linked code repository 19 stars; two cross-lists.
- **Claimed contribution:** The authors report reducing world-model latency from 4.18 seconds to 31.3 milliseconds on an RTX 4090 and better results than asynchronous VLA baselines in simulation and a real-world conveyor-picking task (arXiv abstract).
- **Caveat:** The abstract describes simulation plus one real-world dynamic picking task; broader robot, scene, and latency regimes remain to be tested.
- **Announcement type:** new submission, 2026-12-11 batch
- **Themes:** Robotics & control; Efficient inference & systems; Multimodal & vision-language

## Trending Research Themes

- **Explicit structure as a control interface for generative vision.** Code as Pixels makes targeted pixel edits; Agentic Video Motion Editing specifies point-track changes; StruC reconstructs editable contours and layers. Across these papers, structured intermediates are intended to improve controllability beyond free-form prompts, though their evaluation settings differ.
- **Robotics is balancing broad pretraining with execution-time constraints.** MiDiVLA uses internet video for latent-action pretraining; PyRUA-Coder compresses action and reasoning into executable code plus context; WM4VLA forecasts the view available at execution time. Together they address data scale, inference cost, and observation staleness, not one shared method.
- **Agents are being tested against operational work, not just producing plausible outputs.** Search-Engine Bench measures held-out search performance and resource trade-offs; PyRUA-Coder reports task success and latency; the video editor uses a review-and-revise loop. Evaluation remains task-specific.
- **Visual memory and geometry appear in distinct reconstruction tasks.** ReMemSplat carries scene/token memory across image chunks, while Casual Exo2Ego uses geometry and motion cues to change viewpoint. Both exploit explicit scene information, but they target different outputs.
- **Corpus concentration:** seven of these ten high-signal papers are primarily `cs.CV`, two `cs.RO`, and one `cs.IR` (cross-listed to `cs.AI` and `cs.CL`). This is a concentration among selected high-attention candidates, not a claim that the full daily AI corpus is dominated by vision.

## Open Problems and Research Directions

- **Open problem — distinguish recovery from acquisition:** Shen et al. explicitly identify the difficulty of separating elicited knowledge from new learning and validating non-verbal perceptual/action knowledge. **Research direction (synthesis):** test the same information with controlled prompts, internal interventions, and held-out transfer tasks, while tracking capability retention after any distillation or adaptation. [2612.17246](https://arxiv.org/abs/2612.17246)
- **Open problem — agentic search trade-offs and generalization:** Search-Engine Bench reports gaps in task-specific adaptation, latency/resource balance, use of validation feedback, and generalization to unseen queries. **Research direction (synthesis):** extend the benchmark with cost-controlled multi-stage tasks and test whether improvements on public validation transfer to private query distributions. [2612.16984](https://arxiv.org/abs/2612.16984)
- **Open problem — robot transfer across data and execution conditions:** MiDiVLA reports results on four Franka tasks, PyRUA-Coder reports simulation training plus zero-shot physical operation, and WM4VLA's real-world test is a dynamic conveyor task. **Research direction (synthesis):** evaluate these approaches on shared multi-robot suites with varied hardware, task horizons, camera motion, and controlled latency/forecast-error perturbations. [2612.16918](https://arxiv.org/abs/2612.16918), [2612.17172](https://arxiv.org/abs/2612.17172), [2612.17132](https://arxiv.org/abs/2612.17132)
- **Open problem — generalization of structured editing and reconstruction:** The abstracts report results on named benchmarks or task sets, but provide limited information about performance under distribution shifts. **Research direction (synthesis):** stress-test Code as Pixels, Agentic Video Motion Editing, ReMemSplat, and StruC on unseen compositions, long videos, occlusion, and editing constraints, with separate measures for fidelity and preservation. [2612.17346](https://arxiv.org/abs/2612.17346), [2612.17336](https://arxiv.org/abs/2612.17336), [2612.17335](https://arxiv.org/abs/2612.17335), [2612.15910](https://arxiv.org/abs/2612.15910)

## Takeaway

Today’s strongest attention signal clusters around computer-vision systems that introduce explicit intermediate structure—pixels, tracks, contours, memory—or use agents to manipulate it. Robotics papers connect that control-oriented trend to execution latency and data scaling, while the search benchmark puts concrete limits on coding-agent autonomy. These are author-reported preprint results on bounded evaluations; cross-task generalization and independent replication remain open.

## Method and sources

- **Window:** latest supplied daily announcement batch, 2026-12-11; arXiv submission window 2026-12-09 19:00–2026-12-10 19:00 UTC. Snapshot: 2026-12-13 03:05 UTC. This is a prior batch because the snapshot was Sunday. Daily corpus categories: `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, `cs.MA`.
- **Candidate pool:** `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-11.signals.json`; collector reported 622 arXiv candidates and 29 with attention. Selected candidates were verified against their individual arXiv abstract pages; metadata and abstracts above link directly to those pages.
- **Ranking:** inferred, using the supplied composite scores and observed signals, not arXiv ordering. The supplied weights were HF upvotes 3.0, HN points 1.5, HN comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. The selected papers' disclosed scores ranged from 15.000 to 11.132; individual HF upvotes, comments, repository stars, and cross-list counts are reported per paper. HN yielded no selected-paper signal in the candidate records. A zero or missing individual signal is not evidence of unimportance.
- **Unavailable source:** Semantic Scholar collection was unavailable (collector reported HTTP 429), so citation and influential-citation signals could not be used. No citation total is presented as a period gain.
- **Verification and limits:** Ten selected arXiv pages were fetched and checked for title, authors, date, abstract, and categories; all are version 1, new submissions in this batch. PDF downloads succeeded for the first three, but local PDF text extraction was unavailable (`pdftotext` and Python PDF libraries were not installed), so paper-specific summaries and caveats rely on the verified abstracts rather than introduction/results sections. The ranking is inferred and based primarily on HF and repository signals; it is not a comprehensive measure of research quality or readership.
- **Signal sources:** arXiv abstract pages listed above; Hugging Face Papers entries `https://huggingface.co/papers/2612.17246`, `https://huggingface.co/papers/2612.17346`, `https://huggingface.co/papers/2612.16918`, `https://huggingface.co/papers/2612.16984`, `https://huggingface.co/papers/2612.17172`, `https://huggingface.co/papers/2612.17335`, `https://huggingface.co/papers/2612.17336`, `https://huggingface.co/papers/2612.15910`, `https://huggingface.co/papers/2612.16424`, `https://huggingface.co/papers/2612.17132`.
