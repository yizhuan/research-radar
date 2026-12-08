# arXiv Trending AI — Daily | 8 December 2026

Today's configured AI corpus yields eight notable papers, led by agentic systems and more explicit evaluation of their reasoning, coordination, and safety. This is an inferred ranking, not an official arXiv trending chart; arXiv publishes no official trending chart, the attention collector found no candidate-level Hugging Face or Hacker News activity, and citation evidence is limited for these recent papers. We'll start with self-evolving research agents, then move through embodied teams and model safety, before ending on reasoning and adaptation.

## Top papers (ranked)

### 1. [A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization](https://arxiv.org/abs/2612.08441)
- **Abstract:** The paper presents NOVA, an agent-centric swarm that evolves agent policies and shared knowledge to optimize tasks with well-defined evaluation metrics, reporting benchmark, competition, and two human-approved online deployment results.
- **Authors:** Jiawei Sun, Ruijie Ye, Zhennan Pang, Yihao Song, Zijun Chen et al.
- **arXiv:** `2612.08441v1` (published 2026-12-05T00:16:47Z; categories: `cs.AI`, `cs.IR`, `cs.LG`, `cs.MA`)
- **Evidence for ranking:** Signal score 0.75, entirely from three cross-list categories (0.75 component); no candidate-level HF/HN attention was recorded. Placed first among this tie for its direct fit to the day's agentic-optimization focus and reported evaluation across four task settings, a competition, and two A/B tests.
- **Claimed contribution:** The arXiv abstract describes shared experimental state, evolving agent roles, budget-mediated selection, and a literature/evidence knowledge loop; it reports first place among 630 teams in a preliminary competition round, fourth among 20 finalists, and GMV lifts of 2.2% and 1.3% in two human-approved A/B tests.
- **Caveat:** Its stated scope is optimization tasks with well-defined evaluation metrics and human-defined objectives and boundaries; these results do not establish general open-ended research capability.
- **Announcement type:** new submission, announcement-batch date 2026-12-08
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 2. [SwarmEQA: Multi-UAV Embodied Question Answering](https://arxiv.org/abs/2612.08833)
- **Abstract:** The paper introduces an outdoor simulated multi-UAV question-answering benchmark and SurveyCorps, a centralized baseline for coordinating evidence gathering and answers across teams of one to six UAVs.
- **Authors:** Maojia Wu, Bairong Zhang, Hangzheng Yu, Qingle Wu, Wei Suo et al.
- **arXiv:** `2612.08833v1` (published 2026-12-05T12:26:17Z; categories: `cs.CV`, `cs.AI`, `cs.MA`, `cs.RO`)
- **Evidence for ranking:** Signal score 0.75, from three cross-list categories (0.75 component); no candidate-level HF/HN attention was recorded. Its controlled multi-agent benchmark and breadth across vision, AI, multiagent systems, and robotics make it a strong representative of embodied agent research in the pool.
- **Claimed contribution:** The abstract reports 2,192 annotated tasks in 47 AirSim scenes and 13,152 episodes, matched team-size comparisons, and a SurveyCorps baseline that beats the strongest training-free active baseline in answer accuracy while reducing maximum individual trajectory length as teams scale to six.
- **Caveat:** The benchmark is simulation-based; the abstract does not report validation with physical UAV teams.
- **Announcement type:** new submission, announcement-batch date 2026-12-08
- **Themes:** Robotics & control; Multimodal & vision-language; Evaluation & benchmarks

### 3. [HalluFDB: Benchmarking Hallucinations and Interactive Behavior in Full-Duplex Models](https://arxiv.org/abs/2612.08536)
- **Abstract:** HalluFDB is an English-Chinese benchmark for hallucination, acoustic perception, interaction behavior, and safety in full-duplex spoken-dialogue models, evaluated on ten models.
- **Authors:** Zhisheng Zhang, Qinglin Zhang, Chong Deng, Shengbo Cai, Zewen Zhan et al.
- **arXiv:** `2612.08536v1` (published 2026-12-05T04:05:50Z; categories: `eess.AS`, `cs.AI`, `cs.CL`, `cs.SD`)
- **Evidence for ranking:** Signal score 0.75, from three cross-list categories (0.75 component); no candidate-level HF/HN attention was recorded. Selected for its cross-cutting AI/language/audio scope and direct measurement of interactive failure modes, not for demonstrated popularity.
- **Claimed contribution:** The abstract reports 2,000 samples across 16 subcategories and finds high hallucination rates, including 73.33% in English acoustic-perception scenarios and 68.10% in Chinese semantic scenarios; it also reports only 1.33% average silence accuracy in multi-speaker interaction.
- **Caveat:** The reported benchmark covers two languages and ten evaluated models; the paper's reported rates should not be generalized to all full-duplex systems or deployment settings.
- **Announcement type:** new submission, announcement-batch date 2026-12-08
- **Themes:** Evaluation & benchmarks; Safety & alignment; Multimodal & vision-language

### 4. [A Probabilistic Framework for Multimodal Open-Set Test-Time Adaptation](https://arxiv.org/abs/2612.08759)
- **Abstract:** PANDA anchors source-free multimodal test-time adaptation with a source-posterior approximation, reporting gains on several long-horizon adaptation tests while results vary by objective, seed, and adaptation horizon.
- **Authors:** Dhanajit Brahma, Hongye Liu, Ricardo Henao
- **arXiv:** `2612.08759v1` (published 2026-12-05T10:36:00Z; categories: `cs.CV`, `cs.AI`, `cs.LG`, `stat.ML`)
- **Evidence for ranking:** Signal score 0.75, from three cross-list categories (0.75 component); no candidate-level HF/HN attention was recorded. Its four-category overlap and concrete test-time-adaptation evidence place it among the strongest cross-field candidates in this pool.
- **Claimed contribution:** The abstract proposes a diagonal-Laplace source-posterior anchor (plus an isotropic alternative) and reports H-score improvements over matched controls in three of four HAC modality settings and a rise from 11.52 to 14.24 on Kinetics-100-C when adding the anchor to Tent.
- **Caveat:** The abstract explicitly says rankings depend on seeds, adaptation objective, and adaptation horizon; the source-posterior option also assumes source precision estimates are available.
- **Announcement type:** new submission, announcement-batch date 2026-12-08
- **Themes:** Training & adaptation; Multimodal & vision-language

### 5. [From Refined Skills to Better Agents: Rewarding Skill Adherence](https://arxiv.org/abs/2612.08883)
- **Abstract:** This paper measures adherence to supplied agent skills with rubric-based LLM scoring, refines skills and rubrics using multiple agents, and adds adherence to the reinforcement-learning reward.
- **Authors:** Jianxin Huang, Fengyuan Lu, Weinong Wang, Haotian Xu, Jingyi Peng et al.
- **arXiv:** `2612.08883v1` (published 2026-12-05T13:29:18Z; categories: `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.50, from two cross-list categories (0.50 component); no candidate-level HF/HN attention was recorded. Within the score tie, included for its direct relevance to agent training and explicit measurement beyond task success.
- **Claimed contribution:** The abstract reports gains over standard GRPO of 9.4% on ALFWorld and 10.0% on EB-ALFRED, with 44.3% fewer average training steps on ALFWorld.
- **Caveat:** The reported results are on ALFWorld and EB-ALFRED, and the adherence measure depends on LLM-scored rubrics; broader task transfer and rubric reliability remain unestablished by the abstract.
- **Announcement type:** new submission, announcement-batch date 2026-12-08
- **Themes:** Agents & reasoning; Training & adaptation; Evaluation & benchmarks

### 6. [DETOX: Runtime Defense for Vision-Language-Action Models under Attack](https://arxiv.org/abs/2612.08621)
- **Abstract:** DETOX monitors a robot's physical telemetry and holds a VLA-controlled robot when signals suggest an imminent harmful action, without needing attack data for fitting or calibration.
- **Authors:** Sangho Yun, Minsoo Kim, Hwanjo Yu
- **arXiv:** `2612.08621v1` (published 2026-12-05T06:37:50Z; categories: `cs.RO`, `cs.CR`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.50, from two cross-list categories (0.50 component); no candidate-level HF/HN attention was recorded. Included for a concrete runtime safety mechanism and robotics/security overlap, not external popularity.
- **Claimed contribution:** The abstract reports that in simulation DETOX alarmed before 99% of 391 abrupt harm events and its hold prevented 93%; on a UR5e arm it prevented the grasp from opening in 9 of 10 backdoor-triggered commands.
- **Caveat:** The physical demonstration is a single UR5e setup and one attack type; the abstract also reports alarms in 19.8% of all clean episodes, mostly when objects moved at initialization.
- **Announcement type:** new submission, announcement-batch date 2026-12-08
- **Themes:** Safety & alignment; Robotics & control

### 7. [Commit Then Explore: Early Answer Decodability and Reduced Late-Chain Causal Influence in Reasoning Models](https://arxiv.org/abs/2612.09047)
- **Abstract:** The study reports that reasoning-model answers often become internally stable and decodable early in the chain, with later reasoning having less causal influence, and tests a monitor for reducing generated tokens.
- **Authors:** Ben Jenkins, Mihaela Cardei
- **arXiv:** `2612.09047v1` (published 2026-12-05T17:14:45Z; categories: `cs.LG`, `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Signal score 0.50, from two cross-list categories (0.50 component); no candidate-level HF/HN attention was recorded. Its reported cross-family analysis and causal interventions make it a distinctive reasoning/evaluation contribution within the score tie.
- **Claimed contribution:** The abstract reports answer decodability by 18% of the reasoning chain, larger effects from disrupting early than late features, and a monitor that cuts tokens by 26–34% while retaining at least 92% of baseline accuracy.
- **Caveat:** The proposed adaptive monitor does not beat a simpler baseline in net computation, as the abstract acknowledges.
- **Announcement type:** new submission, announcement-batch date 2026-12-08
- **Themes:** Interpretability; Evaluation & benchmarks; Efficient inference & systems

### 8. [The Idea Gap: Why Open LLM Agents Fail New Environments](https://arxiv.org/abs/2612.08999)
- **Abstract:** In controlled replays of ARC-AGI-3 failures, the authors measure how much supplying a missing task idea changes an open agent's success, finding mechanics-correct but idea-missing failures in 22 of 35 attempts.
- **Authors:** Satyam Dwivedi, Nishi Kumari, Diwakar Mishra, Avinash Pandey, Anurag Purushottam et al.
- **arXiv:** `2612.08999v1` (published 2026-12-05T16:00:07Z; categories: `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.50, from two cross-list categories (0.50 component); no candidate-level HF/HN attention was recorded. Included for its unusually diagnostic failure analysis and the released evaluation protocol, rather than any measured audience trend.
- **Claimed contribution:** The abstract reports that supplying key ideas raises clears to 116 of 157 public levels versus 90 for the baseline, while agent-generated ideas lower clears to 76; an engine-copy simulator helps on some of the idea-missing cases.
- **Caveat:** The core replay analysis covers 35 failed attempts from one open agent on ARC-AGI-3, so transfer to other agents and task families is not established.
- **Announcement type:** new submission, announcement-batch date 2026-12-08
- **Themes:** Agents & reasoning; Evaluation & benchmarks

## Trending Research Themes

- Agentic systems are being evaluated through more explicit mechanisms than final task score alone: NOVA evolves teams under budget and shared state, Skill Adherence rewards compliance with supplied procedures, and The Idea Gap decomposes unseen-task failures into missing ideas versus other interventions. These are related but distinct approaches, not evidence of one settled agent architecture.
- Multi-agent coordination appears in both software research teams and embodied teams: NOVA uses evolving AI researchers for optimization, while SwarmEQA tests cross-UAV evidence gathering and team-size tradeoffs. The shared issue is coordination under finite context, budget, and communication, but only SwarmEQA directly evaluates embodied team scaling.
- Evaluation design is a recurring contribution: HalluFDB scores timing, silence, and evidence-grounded speech; SwarmEQA matches tasks across team sizes; Skill Adherence distinguishes trajectories with equal outcomes; and Commit Then Explore probes causal influence inside reasoning traces. This points to a methodological emphasis on diagnosing how systems fail, not merely adding another task score.
- Safety and robustness are studied at different layers: HalluFDB tests adversarial spoken interaction, DETOX uses physical telemetry to intervene during robot execution, and PANDA anchors adaptation under distribution shift. These are complementary problem settings, not a single unified safety method.

## Open Problems and Research Directions

- **Open problem (paper-reported):** SwarmEQA leaves cross-agent evidence integration and coordinated exploration as questions for study; its current benchmark is simulated. **Research direction (synthesis):** test whether matched-task gains persist with real UAVs, communication loss, sensor disagreement, and larger teams. [SwarmEQA](https://arxiv.org/abs/2612.08833)
- **Open problem (paper-reported):** HalluFDB reports very low average silence accuracy in multi-speaker interaction and high attack hallucination rates. **Research direction (synthesis):** evaluate calibrated speak/stop behavior on unseen speakers, languages, and acoustic conditions, with independently annotated evidence timelines. [HalluFDB](https://arxiv.org/abs/2612.08536)
- **Open problem (paper-reported):** DETOX's all-clean alarm rate is 19.8%, with alarms concentrated around initialization motion, despite a 0.56% alarm rate on valid harm-free episodes. **Research direction (synthesis):** test context-specific calibration and false-stop costs across robot platforms and previously unseen fault and attack distributions. [DETOX](https://arxiv.org/abs/2612.08621)
- **Open problem (paper-reported):** Commit Then Explore's token-saving monitor does not improve net computation over a simpler baseline. **Research direction (synthesis):** compare causal early-stop policies under equal compute budgets across larger models and task families, measuring both answer quality and total inference cost. [Commit Then Explore](https://arxiv.org/abs/2612.09047)
- **Open problem (paper-reported):** The Idea Gap analysis centers on 35 failures from one open agent and one benchmark family. **Research direction (synthesis):** replicate the controlled replay protocol across agent architectures and non-game environments, separating idea availability from simulator, memory, and exploration effects. [The Idea Gap](https://arxiv.org/abs/2612.08999)

## Takeaway

This batch's most coherent signal is methodological: agent papers are increasingly trying to measure coordination, procedural adherence, causal reasoning, or failure sources instead of relying only on end-task success. The attention and citation data do not support a confident popularity ranking, and several promising results remain bounded by simulation, narrow benchmarks, or evaluation assumptions.

## Method and sources

- **Window:** daily arXiv announcement batch covering submissions/updates from 2026-12-04T19:00:00Z through 2026-12-07T19:00:00Z; announced 2026-12-08T01:00:00Z. Snapshot time: 2026-12-08T03:05:01Z (UTC). This uses today's batch, not a prior batch.
- **Corpus:** 428 candidates from `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; selected papers were each checked against their arXiv abstract page. All eight are v1 new submissions announced in the 2026-12-08 batch.
- **Inference:** arXiv has no official trending chart. The supplied signal file reports zero candidate-level external-attention matches (`with_attention: 0`); Hugging Face and Hacker News collections completed, but neither contributed a nonzero candidate signal. The selected candidates therefore have score components only for cross-list breadth: scores 0.75 for three cross-lists and 0.50 for two. The ordering among equal scores is an editorial relevance tie-break, not a popularity estimate. Zero attention is not evidence of low research value.
- **Unavailable signal:** Semantic Scholar citation and influential-citation data were unavailable in the collector, so citation totals and citation velocity are not used. This limits any momentum claim.
- **Primary sources:** [NOVA](https://arxiv.org/abs/2612.08441); [SwarmEQA](https://arxiv.org/abs/2612.08833); [HalluFDB](https://arxiv.org/abs/2612.08536); [PANDA](https://arxiv.org/abs/2612.08759); [Skill Adherence](https://arxiv.org/abs/2612.08883); [DETOX](https://arxiv.org/abs/2612.08621); [Commit Then Explore](https://arxiv.org/abs/2612.09047); [The Idea Gap](https://arxiv.org/abs/2612.08999).
- **Signal source:** `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-08.signals.json` (generated 2026-12-08T03:05:01Z).
