# arXiv Trending AI — 2026-12-11 announcement batch

Ten papers from the configured AI corpus, led by strong Hugging Face attention for a latent-knowledge review and a programming-based image-diffusion method; robotics and coding-agent evaluation also stand out. Spoken agenda: knowledge access, controllable generation, embodied learning, and what today’s benchmarks still fail to settle. This ordering is inferred—arXiv has no official trending chart—and citation evidence is limited for papers this recent; zero citations do not imply low importance.

## Top papers (ranked)

### 1. [Understanding and Harnessing Latent Knowledge in Large Foundation Models](https://arxiv.org/abs/2612.17246)
- **Abstract:** The paper defines latent knowledge as learned information that may not be reliably expressed or used, reviews how to identify, elicit, transfer, and evaluate it, and outlines unresolved questions for models and agents.
- **Authors:** Fei Shen, Linrui Xu, Chuancheng Shi, Chenhang Cui, Yixin Xiang, et al.
- **arXiv:** `2612.17246v1` (published 2026-12-10T18:25:25Z; categories: `cs.CV`)
- **Evidence for ranking:** Supplied collector score 14.838 (components: HF upvotes 13.292; code stars 1.546); Hugging Face Papers showed 83 upvotes and the linked repository had 21 stars. Cross-lists: 0; Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors propose an access-condition framing for latent knowledge and synthesize behavioral, probing, causal-intervention, transfer, and evaluation evidence; source: arXiv abstract and full-text sections 1–7.
- **Caveat:** The review emphasizes that answer changes alone cannot establish knowledge access: prompts, learned readouts, and donor-model clues can confound attribution; validating perceptual and action knowledge is also unresolved.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Interpretability, Retrieval & knowledge, Agents & reasoning

### 2. [Code as Pixels: Language Model Programs for Better Image Diffusion](https://arxiv.org/abs/2612.17346)
- **Abstract:** Code as Pixels uses a coding agent to edit decoded intermediate pixels and denoises only changed regions, aiming to make frozen image-diffusion models more controllable for text, layout, and iterative edits.
- **Authors:** Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui, et al.
- **arXiv:** `2612.17346v1` (published 2026-12-10T18:59:58Z; categories: `cs.CV`)
- **Evidence for ranking:** Supplied collector score 13.061 (HF upvotes 10.397; code stars 2.664); Hugging Face Papers showed 31 upvotes and the linked repository had 205 stars. Cross-lists: 0; Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors report open-source state-of-the-art results on six of seven text-to-image benchmarks and multi-turn editing with frozen models; their paper evaluates four generator backbones across 1,414 benchmarks.
- **Caveat:** The authors state that multi-round calls to an external vision-language agent add latency, edit quality depends on its visual grounding, and the current pipeline handles static 2D images rather than video or 3D scenes.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Multimodal & vision-language, Agents & reasoning

### 3. [MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos](https://arxiv.org/abs/2612.16918)
- **Abstract:** MiDiVLA learns multi-scale latent actions from unlabeled internet video and uses them as pseudo-labels for vision-language-action pretraining, reporting gains in simulation and on four real-world Franka manipulation tasks.
- **Authors:** Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang, et al.
- **arXiv:** `2612.16918v1` (published 2026-12-10T15:22:19Z; categories: `cs.CV`, `cs.RO`)
- **Evidence for ranking:** Supplied collector score 12.630 (HF upvotes 10.751; code stars 1.629; cross-list component 0.250); Hugging Face Papers showed 35 upvotes, the linked repository had 25 stars, and the paper is cross-listed in `cs.RO`. Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors report that their coarsest-scale degeneration constraint and temporal-composition branch improve downstream manipulation; with EgoDex pretraining, average success rises from 52.1% to 64.6% in SimplerEnv and from 38.7% to 61.7% on the evaluated Franka tasks.
- **Caveat:** The authors bound the evidence to a fixed quantized hierarchy and a finite set of embodiments and tasks; their conclusion calls for broader video distributions and robot platforms.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Robotics & control, Training & adaptation

### 4. [Can Coding Agents Build Search Engines?](https://arxiv.org/abs/2612.16984)
- **Abstract:** Search-Engine Bench tests coding agents on 47 realistic search-stack tasks with private held-out queries, and finds persistent difficulty adapting to task requirements, balancing quality and cost, using feedback, and generalizing.
- **Authors:** Jianlyu Chen, Bingyu Yan, Haoran Jin, Niklas Muennighoff, Jianjin Zhang, et al.
- **arXiv:** `2612.16984v1` (published 2026-12-10T15:59:56Z; categories: `cs.IR`, `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Supplied collector score 12.467 (HF upvotes 10.204; code stars 1.763; cross-list component 0.500); Hugging Face Papers showed 29 upvotes, the linked repository had 33 stars, and the paper is cross-listed in two configured AI categories. Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors introduce a 47-task benchmark spanning search pipelines, backbone training, and retrieval-augmented generation, with public validation and isolated private-query evaluation; source: arXiv abstract.
- **Caveat:** The reported evidence is benchmark-based and does not establish coding-agent reliability across all production search stacks or operating constraints.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Agents & reasoning, Evaluation & benchmarks, Retrieval & knowledge

### 5. [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)
- **Abstract:** PyRUA-Coder represents robot actions as executable code with residual contextual annotations, and the authors report lower token use and real-time performance across simulation benchmarks plus zero-shot transfer to a physical dual-arm robot.
- **Authors:** Ruiyang Si, Guodong Lv, Jiayu Huang, Haoqing Wang, Xiaoyi Zhang, et al.
- **arXiv:** `2612.17172v1` (published 2026-12-10T17:37:58Z; categories: `cs.RO`)
- **Evidence for ranking:** Supplied collector score 11.736, entirely from the HF-upvote component; Hugging Face Papers showed 49 upvotes. Code stars: 0; cross-lists: 0; Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors report 18–45× lower token consumption than an equally sized reasoning agent across five simulation benchmarks and 57.1% success on RoboTwin 2.0, then describe zero-shot real-time operation on an unseen physical dual-arm robot; source: arXiv abstract.
- **Caveat:** Training is exclusively in simulation; physical transfer is demonstrated on one robot, so broader real-world generalization remains unestablished.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Robotics & control, Agents & reasoning, Efficient inference & systems

### 6. [Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval](https://arxiv.org/abs/2612.17335)
- **Abstract:** ReMemSplat retrieves prior Gaussian and token memories while processing image chunks, aiming to reduce redundant 3D reconstruction and prevent new observations from degrading previously reconstructed regions.
- **Authors:** Honggyu An, Mungyeom Kim, Minkyeong Jeon, Jisang Han, Jaewoo Jung, et al.
- **arXiv:** `2612.17335v1` (published 2026-12-10T18:59:32Z; categories: `cs.CV`)
- **Evidence for ranking:** Supplied collector score 11.442 (HF upvotes 9.997; code stars 1.445); Hugging Face Papers showed 27 upvotes and the linked repository had 17 stars. Cross-lists: 0; Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors report that the two-memory retrieval and streaming token refinement outperform offline and streaming baselines across five datasets, scale to sequences that exhaust offline methods’ memory, and support continual scene updates; source: arXiv abstract.
- **Caveat:** The reported evaluation covers five datasets and the paper’s streaming reconstruction settings; broader scene and sensor conditions are not established by the abstract.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Efficient inference & systems, Multimodal & vision-language

### 7. [Agentic Video Motion Editing with Point Tracks](https://arxiv.org/abs/2612.17336)
- **Abstract:** A coding agent converts a text-requested event change into target point tracks, a track-conditioned video model renders the edit, and a fresh agent session reviews the result while preserving unchanged tracks.
- **Authors:** Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, et al.
- **arXiv:** `2612.17336v1` (published 2026-12-10T18:59:33Z; categories: `cs.CV`, `cs.AI`)
- **Evidence for ranking:** Supplied collector score 11.413 (HF upvotes 9.534; code stars 1.629; cross-list component 0.250); Hugging Face Papers showed 23 upvotes, the linked repository had 25 stars, and the paper is cross-listed in `cs.AI`. Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors report improved edit accuracy and preservation over open and commercial video editors on edits to actions, interactions, and physical events; source: arXiv abstract.
- **Caveat:** The paper’s evidence is limited to the reported event-edit experiments; the workflow also relies on track measurement and a user-approved revision loop rather than establishing autonomous general-purpose video editing.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Multimodal & vision-language, Agents & reasoning

### 8. [StruC: Structured SVG Generation via Contour Latent Flow](https://arxiv.org/abs/2612.15910)
- **Abstract:** StruC represents vector graphics with ordered contour occupancy and local geometry/appearance fragments, then generates editable SVGs using structured latent flow.
- **Authors:** Mingrui Zhao, Pengkai Zhu, Sunil Hadap, Seungbae Bang
- **arXiv:** `2612.15910v1` (published 2026-12-09T23:44:46Z; categories: `cs.CV`, `cs.GR`)
- **Evidence for ranking:** Supplied collector score 11.001 (HF upvotes 10.751; cross-list component 0.250); Hugging Face Papers showed 35 upvotes and the paper is cross-listed in `cs.GR`. Code stars: 0; Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors report better structural recovery and editability than evaluated baselines on SVG-Stack while maintaining raster fidelity and efficient inference; source: arXiv abstract.
- **Caveat:** The abstract reports evaluation on SVG-Stack; performance across other vector-graphics datasets and authoring conventions remains unestablished.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Multimodal & vision-language, Training & adaptation

### 9. [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132)
- **Abstract:** WM4VLA forecasts the visual observation expected when a robot finishes executing its current action chunk, then plans the next chunk from that forecast to reduce stale-observation errors.
- **Authors:** Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui, et al.
- **arXiv:** `2612.17132v1` (published 2026-12-10T17:13:33Z; categories: `cs.RO`, `cs.AI`, `cs.CV`)
- **Evidence for ranking:** Supplied collector score 10.932 (HF upvotes 8.987; code stars 1.445; cross-list component 0.500); Hugging Face Papers showed 19 upvotes, the linked repository had 17 stars, and the paper is cross-listed in two configured AI categories. Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors report reducing world-model latency from 4.18 seconds to 31.3 milliseconds on an RTX 4090 and outperforming asynchronous VLA baselines in simulation and a real conveyor-picking task; source: arXiv abstract.
- **Caveat:** Real-world evaluation is described for one dynamic conveyor-picking task; results do not yet establish generalization across robot platforms and operating environments.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Robotics & control, Efficient inference & systems

### 10. [JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models](https://arxiv.org/abs/2612.16321)
- **Abstract:** JoyAI-Retail-VL is a family of retail-focused multimodal models in 4B, 27B, and 35B-A3B configurations, trained with domain data and deployment-oriented methods for capability, latency, and cost trade-offs.
- **Authors:** Sule Bai, Ximan Liu, Shi-Yu Tian, Guoqing Yang, Yong Liu, et al.
- **arXiv:** `2612.16321v1` (published 2026-12-10T08:14:58Z; categories: `cs.CV`)
- **Evidence for ranking:** Supplied collector score 10.397, entirely from the HF-upvote component; Hugging Face Papers showed 31 upvotes. Code stars: 0; cross-lists: 0; Semantic Scholar citations: 0 at the signal snapshot.
- **Claimed contribution:** The authors report that the 27B model ranks first on their 11-category, 59-test-set, 13,109-question in-house benchmark and that all three sizes outperform size-matched open-weight baselines on general and retail tasks; source: arXiv abstract.
- **Caveat:** The headline benchmark is developed in-house and the paper reports deployment within the authors’ organization; independent evaluation is not provided in the abstract.
- **Announcement type:** new submission, 2026-12-11 announcement batch
- **Themes:** Multimodal & vision-language, Training & adaptation, Efficient inference & systems

## Trending Research Themes

- **Agents are shifting from free-form instructions toward structured interfaces.** Code as Pixels edits explicit pixel regions, PyRUA-Coder uses executable action programs, and Agentic Video Motion Editing manipulates point tracks. These papers share a representational strategy, but do not establish a single general agent method.
- **Grounding and state alignment are recurring robotics problems.** MiDiVLA extracts action-relevant transitions from internet video; WM4VLA forecasts observations at execution time; PyRUA-Coder represents control and task context in code. Each addresses a different failure point between perception, representation, and action.
- **Memory and localized updates recur across visual generation and reconstruction.** Code as Pixels denoises only modified image regions, while ReMemSplat retrieves prior scene content and refines affected tokens. This is a concrete computational pattern in this batch, not evidence of a field-wide breakthrough.
- **Computer vision dominates this selected slice:** 7 of 10 papers have primary category `cs.CV`; the other three are two `cs.RO` and one `cs.IR` cross-listed into `cs.AI` and `cs.CL`. The broader candidate pool spans all eight configured categories, so this concentration reflects this attention-ranked sample, not the full arXiv AI corpus.
- **Methodological shift vs recurring topic:** papers use code/track structures and world-model forecasts to add explicit control or temporal alignment. Image generation, visual memory, and robot manipulation are recurring topics; their appearance together does not demonstrate a shared breakthrough.

## Open Problems and Research Directions

- **Open problem (authors’ stated):** Latent-knowledge tests can confuse retrieval of prior information with effects from prompts, readouts, or donor models, and perceptual/action knowledge is hard to validate. **Research direction (synthesis):** design tests with matched evidence access, novel inputs, independent outcome checks, and explicit accounting for what information each intervention introduces. [Understanding and Harnessing Latent Knowledge](https://arxiv.org/abs/2612.17246)
- **Open problem (authors’ stated):** Search-engine coding agents still struggle with task adaptation, quality–latency–resource trade-offs, feedback use, and unseen-query generalization. **Research direction (synthesis):** evaluate agents on changing indexes and query distributions under fixed compute/latency budgets, separating public feedback use from private-query generalization. [Can Coding Agents Build Search Engines?](https://arxiv.org/abs/2612.16984)
- **Open problem (authors’ stated):** MiDiVLA’s evidence is limited to a fixed quantized hierarchy and finite tasks/embodiments; WM4VLA’s real-world test is a conveyor-picking task. **Research direction (synthesis):** test both methods across new robot morphologies, cameras, object distributions, and contact-rich tasks, reporting transfer and failure recovery. [MiDiVLA](https://arxiv.org/abs/2612.16918); [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132)
- **Open problem (authors’ stated):** Code as Pixels adds external-agent latency and depends on visual grounding, while its current pipeline is limited to static 2D images. **Research direction (synthesis):** measure end-to-end latency and grounding failures under clutter, then test whether region-level edits extend to temporally consistent video or 3D scenes. [Code as Pixels](https://arxiv.org/abs/2612.17346)

## Takeaway

The strongest visible attention clusters around controllable visual generation and embodied-agent systems, with explicit representations—pixels, code, tracks, latent actions, and predicted observations—doing much of the work. The results are promising but remain preprints with benchmark- or task-bounded evidence; broader independent replication and transfer tests are still needed.

## Method and sources

- **Window:** 2026-12-09 19:00:00 UTC through 2026-12-10 19:00:00 UTC. Announcement batch: 2026-12-11 01:00:00 UTC, dated 2026-12-11; this is the latest batch, not a prior-batch fallback. Snapshot time: 2026-12-12 03:05:33 UTC.
- **Corpus:** core categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`. The supplied candidate pool contains 622 papers; 35 had nonzero external attention in the collector. The top ten supplied scores were selected, with cross-listed AI papers retained when they meet the configured core-corpus rule.
- **Ranking inference:** arXiv publishes no official trending chart. The supplied collector score and its reported components are the primary ranking evidence; configured weights are HF upvotes 3.0, HN points 1.5, HN comments 1.0, Semantic Scholar citations 2.0, influential citations 1.0, code stars 0.5, and cross-lists 0.25. The per-paper evidence above gives the reported score and observed signal values. All ten papers had zero Semantic Scholar citations in the supplied snapshot; that is not treated as proof of unimportance. Recency is a tie-breaker, not a popularity measure.
- **Collector source status:** arXiv (622), Hugging Face (174), Hacker News (20), arXiv lookup (165), and Semantic Scholar (621) were marked `ok` in the supplied signals file. The selected ten all had HF upvote observations; no top-ten candidate had an HN signal.
- **Primary-page verification:** all ten arXiv abstract pages were fetched and checked directly. Full arXiv HTML text was also checked for the top three papers to support contributions and limitations. The configured `web_extract` backend was unavailable in this environment, so direct page retrieval was used instead; this retrieval issue does not alter the supplied ranking evidence.
- **Signal file:** `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-11.signals.json`.
- **Corroborating attention pages:** [2612.17246](https://huggingface.co/papers/2612.17246), [2612.17346](https://huggingface.co/papers/2612.17346), [2612.16918](https://huggingface.co/papers/2612.16918), [2612.16984](https://huggingface.co/papers/2612.16984), [2612.17172](https://huggingface.co/papers/2612.17172), [2612.17335](https://huggingface.co/papers/2612.17335), [2612.17336](https://huggingface.co/papers/2612.17336), [2612.15910](https://huggingface.co/papers/2612.15910), [2612.17132](https://huggingface.co/papers/2612.17132), [2612.16321](https://huggingface.co/papers/2612.16321).
