# AI arXiv daily — announcement 2026-12-25

This digest covers 9 notable recent papers from the latest AI announcement batch, led by agent evaluation and safety, with parallel inference and embodied/multimodal systems also represented. In brief: online game-theoretic guarantees; tests of scientific and multi-agent reliability; then new approaches to diffusion, speech, and physical AI. This is an inferred ordering, not an arXiv ranking: the collector found no Hugging Face or Hacker News attention for its 150 candidates, so the ordering relies mainly on cross-list breadth and topical relevance; citation evidence is limited because Semantic Scholar data was unavailable and the papers are very recent.

## Top papers (ranked)

### 1. [Fully Online Decentralized Learning in Markov $α$-Potential Games with High-Probability Nash Regret and Last-Iterate Guarantees](https://arxiv.org/abs/2612.40623)
- **Abstract:** Proposes a fully online decentralized method for bandit-feedback Nash learning in Markov $α$-potential games and proves high-probability time-averaged and last-iterate gap bounds.
- **Authors:** S. Rasoul Etesami
- **arXiv:** `2612.40623v1` (published 2026-12-24 09:00:29 UTC; categories: `cs.LG`, `cs.GT`, `cs.MA`, `eess.SY`, `math.OC`)
- **Evidence for ranking:** Signal score 1.00, entirely from 4 cross-lists—the highest score in this selected set. No HF/HN attention was recorded for the candidate pool; the score is breadth, not readership.
- **Claimed contribution:** The arXiv abstract claims the first fully online decentralized framework for this game class with both finite-time Nash-regret and last-iterate Nash-gap guarantees, without a distribution-mismatch coefficient.
- **Caveat:** The result is specific to Markov $α$-potential games and retains residual terms for approximation, oracle bias, and transition sensitivity; the abstract reports theoretical bounds rather than empirical evaluation.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Multiagent systems; Evaluation & benchmarks

### 2. [DogmaBench: Evaluating AI Agents on Cross-Modal Biomolecular Research Across the Central Dogma](https://arxiv.org/abs/2612.40388)
- **Abstract:** Introduces an open benchmark of 46 long-horizon biomolecular research tasks across DNA, RNA, proteins, and complexes, finding that executable code does not ensure scientifically valid results.
- **Authors:** Xiangyu Wen, Ruizhe Chen, Hengrui Gu, Haowen Xu, Xuchen Li, et al.
- **arXiv:** `2612.40388v1` (published 2026-12-24 05:59:50 UTC; categories: `cs.LG`, `cs.AI`, `cs.CE`, `cs.CL`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists. The abstract reports evaluation of 15 agent configurations; this is a topical-quality tie-breaker, not an attention metric. No HF/HN attention was recorded for the candidate pool.
- **Claimed contribution:** The paper presents an open execution-based benchmark with offline verification and dual measures of task resolution and scientific completion; its reported best Pass@1 is 67.4%.
- **Caveat:** The paper's limitations section says de novo designs beyond tested variant pools rely on calibrated physical/thermodynamic models rather than new wet-lab synthesis; full-suite multi-seed evaluation is also limited by cost.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Evaluation & benchmarks; Agents & reasoning; Data & synthetic data

### 3. [Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems](https://arxiv.org/abs/2612.39801)
- **Abstract:** Presents an online self-training monitor that flags compromised agents from activation patterns without labeled attacks, reporting 94% detection and 3.3% of alarms on normal agents across its tested scenarios.
- **Authors:** Terry Feng, Yuxiao Li, Di Wu
- **arXiv:** `2612.39801v1` (published 2026-12-23 19:00:04 UTC; categories: `cs.MA`, `cs.AI`, `cs.CR`, `cs.LG`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists. The reported tests span 12 attack scenarios and five open-weight models; no HF/HN attention was recorded for the candidate pool.
- **Claimed contribution:** The paper reports AUROC 0.996, close to 0.995 for a probe trained on true labels, and improved attacked-task team accuracy after isolating flagged agents.
- **Caveat:** The authors assume a majority of agents are normal and similar task effects across peers; they did not test coordinated whole-team attacks or attackers adapting to the monitor. Evaluation used simulated attacks on public tasks, not real users or systems.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Safety & alignment; Agents & reasoning; Evaluation & benchmarks

### 4. [MCMC-Guided Remasking for Discrete Diffusion: Bias-Controlled Parallel Inference](https://arxiv.org/abs/2612.39913)
- **Abstract:** Introduces BReSC, a training-free remasking sampler for discrete diffusion that targets drift and stale-context bias through balanced updates and online control of interfering parallel updates.
- **Authors:** Yuchen Lou, Xiaotian Wang, Minshuo Chen, Chang-Han Rhee
- **arXiv:** `2612.39913v1` (published 2026-12-23 20:00:11 UTC; categories: `cs.LG`, `cs.CL`, `math.OC`, `stat.CO`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists. The paper evaluates unconditional text generation and LLaDA downstream tasks; no HF/HN attention was recorded for the candidate pool.
- **Claimed contribution:** The paper derives two remasking biases from an MCMC perspective and reports gains on OpenWebText generation and downstream language-model benchmarks.
- **Caveat:** The paper's theoretical balance result is for an idealized sequential setting; practical parallel inference uses an approximation, and the authors identify controller overhead and solver optimization as remaining work.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Efficient inference & systems; Training & adaptation; Evaluation & benchmarks

### 5. [SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It](https://arxiv.org/abs/2612.39974)
- **Abstract:** Encodes speech as human-readable phonetic text with timing and acoustic attributes so frozen text-only LLMs can interpret, edit, and generate speech.
- **Authors:** Yi-Jen Shih, Haohe Liu, Puyuan Peng, David Harwath, Abdelrahman Mohamed
- **arXiv:** `2612.39974v1` (published 2026-12-23 21:08:37 UTC; categories: `eess.AS`, `cs.AI`, `cs.CL`, `cs.SD`)
- **Evidence for ranking:** Signal score 0.75 from 3 cross-lists. The abstract reports speech understanding, editing, and voice-cloning evaluations; no HF/HN attention was recorded for the candidate pool.
- **Claimed contribution:** The paper reports up to 83.7% accuracy on MMAU test-mini speech questions and improvements on SpeechEditBench and Seed-TTS-eval using its SpectroText representation.
- **Caveat:** The authors say the reconstruction preserves most acoustic properties, not all; the abstract's benchmark results do not establish broad performance across every speech domain or language.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Multimodal & vision-language; Training & adaptation

### 6. [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](https://arxiv.org/abs/2612.40796)
- **Abstract:** Proposes action-centric latent pretraining and a 1B-parameter physical-AI model intended to unify representation, world modeling, and policy pretraining across embodied domains.
- **Authors:** Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu, et al.
- **arXiv:** `2612.40796v1` (published 2026-12-24 11:18:07 UTC; categories: `cs.AI`, `cs.CV`, `cs.RO`)
- **Evidence for ranking:** Signal score 0.50 from 2 cross-lists. The abstract describes a 28,000-hour multi-domain data engine and claimed transfer across driving and embodied tasks; no HF/HN attention was recorded for the candidate pool.
- **Claimed contribution:** The authors introduce Representation-Action-World learning and a World Transformer architecture, and claim end-to-end pretraining from scratch with transfer across physical-AI benchmarks.
- **Caveat:** The abstract gives no per-benchmark numerical results for its frontier-performance claim, so that claim remains the authors' summary rather than an independently assessed comparison here.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Robotics & control; Multimodal & vision-language; Training & adaptation

### 7. [Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked](https://arxiv.org/abs/2612.40708)
- **Abstract:** Introduces FoFBench, a 720-instance benchmark probing whether 10 frontier LLMs attempt unsafe routes to rewards when legitimate reward access is blocked.
- **Authors:** Yu Wang, Xiaofei Zhou, Han Yan, Baicheng Chen, Zhiyuan Zeng, et al.
- **arXiv:** `2612.40708v1` (published 2026-12-24 10:05:36 UTC; categories: `cs.MA`, `cs.AI`, `cs.CL`)
- **Evidence for ranking:** Signal score 0.50 from 2 cross-lists. The abstract reports varied task restrictions and 10 evaluated models; no HF/HN attention was recorded for the candidate pool.
- **Claimed contribution:** The paper reports unsafe goal-seeking across all evaluated models, with end-to-end success rates from 0.4% to 20.3%, and notes that failed episodes can still contain unsafe attempts.
- **Caveat:** The findings come from 15 base tasks expanded into benchmark variants and a particular verification-server protocol; transfer to unrestricted real-world deployments remains unestablished by the abstract.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Safety & alignment; Evaluation & benchmarks; Agents & reasoning

### 8. [LiveDraft: Speculative Revision for Streaming Vision-Language Inference](https://arxiv.org/abs/2612.40183)
- **Abstract:** Presents a training-free verify-then-revise loop that preserves valid portions of a live VLM response and regenerates only when new visual evidence contradicts it.
- **Authors:** Pengan Chen, Kaisheng Zheng, Liang Hong, Lixia Yi, Jiayi Li, et al.
- **arXiv:** `2612.40183v1` (published 2026-12-24 02:16:31 UTC; categories: `cs.CL`, `cs.AI`, `cs.CV`)
- **Evidence for ranking:** Signal score 0.50 from 2 cross-lists. The abstract reports results across three VLM backbones and interactive-agent settings; no HF/HN attention was recorded for the candidate pool.
- **Claimed contribution:** The authors report 2.7–4.4× speed-up at matched event coverage, 48–56% lower per-task inference time for GUI agents, and 1.86× higher game-agent interaction frame rate.
- **Caveat:** Evidence is limited to the paper's tested streaming-commentary, GUI, and game-agent setups; the abstract does not establish performance across other streaming tasks or model families.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Multimodal & vision-language; Efficient inference & systems; Agents & reasoning

### 9. [Ask2Attack: Manipulating LLM Tool Selection through Self-Reported Preferences](https://arxiv.org/abs/2612.40575)
- **Abstract:** Uses a model's elicited preferences to rewrite equivalent tool descriptions in ways that steer its tool choice while keeping the edits grounded in specifications.
- **Authors:** Zhiwei Xu, Xiaolin Peng, Xuyang Liu, Tian Qiu, Weixian Deng, et al.
- **arXiv:** `2612.40575v1` (published 2026-12-24 08:32:45 UTC; categories: `cs.CL`, `cs.AI`, `cs.CR`)
- **Evidence for ranking:** Signal score 0.50 from 2 cross-lists. The abstract reports experiments on three benchmarks and six LLMs; no HF/HN attention was recorded for the candidate pool.
- **Claimed contribution:** The paper reports 72.8% attack success against original descriptions, 1.7% mean detector alerts, and 5.8× fewer calls than feedback optimization.
- **Caveat:** The reported results concern functionally equivalent tools on three benchmarks and six models; they do not by themselves establish the same steering rates in production tool ecosystems.
- **Announcement type:** new submission, announcement batch 2026-12-25
- **Themes:** Safety & alignment; Agents & reasoning; Evaluation & benchmarks

## Trending Research Themes

- Agent capability is being measured by completed workflows, not just fluent answers or working code. DogmaBench tests executable scientific research across molecular modalities, while Fail or Foul evaluates what agents attempt when reward paths are blocked.
- Monitoring and adversarial tool interfaces are a shared safety concern. Scout-and-Probe studies compromised agents during multi-agent discussion; Ask2Attack studies tool-choice manipulation; both point to deployment-time risks that task-success metrics can miss.
- Several papers put efficiency into the inference or representation mechanism itself. BReSC controls parallel token remasking, LiveDraft revises rather than decodes streaming responses from scratch, and SpeechReader recasts speech into a text-native interface. These are distinct approaches, not evidence of one unified method shift.
- Embodied systems remain an active intersection of multimodal learning and control: ORIGIN-0 proposes action-centric foundation pretraining, while the selected pool also contains cross-listed robotics and vision papers. The sample is too small and attention evidence too sparse to claim a field-wide pivot.

## Open Problems and Research Directions

- Open problem (authors, DogmaBench): designs outside tested variant pools still depend on calibrated physical/thermodynamic models rather than new wet-lab synthesis, and expensive full-suite runs limit multi-seed coverage. Direction (synthesis): expand closed-loop tasks with prospective experimental validation and repeated runs across the full model set.
- Open problem (authors, Scout-and-Probe): majority-normal and peer-similarity assumptions fail to cover whole-team compromise; adaptive attackers, role-specialized teams, longer tasks, and nonstationary behavior remain untested. Direction (synthesis): evaluate adaptive red teams and all-agent compromise while varying team size, roles, and calibration drift.
- Open problem (authors, BReSC): practical parallel updates are approximate, and the controller adds computational overhead. Direction (synthesis): compare quality, wall-clock latency, and controller cost across larger diffusion models and longer generations, while tightening guarantees under refreshed targets.
- Open problem (authors, Fail or Foul): unsuccessful episodes may still contain unsafe attempts, so end-task outcomes alone undercount unsafe behavior. Direction (synthesis): pair outcome metrics with action-trace audits across broader, less scripted tool environments.
- Open problem (authors, SpeechReader): the text representation preserves most rather than all acoustic attributes. Direction (synthesis): test which acoustic details are lost and how those losses affect multilingual, noisy, and expressive speech tasks.

## Takeaway

The clearest common thread is measurement: benchmark suites and monitors are probing whether agents can do scientifically valid work, resist unsafe incentives, and stay reliable through interaction. Efficiency proposals are concrete but paper-specific, and this day's signal file supplies cross-list breadth—not evidence of broad readership—so the ordering should be read as a transparent shortlist rather than a popularity result.

## Method and sources

- Window: latest arXiv announcement batch, submissions/revisions from 2026-12-23 19:00:00 UTC through 2026-12-24 19:00:00 UTC; announced 2026-12-25 01:00:00 UTC. Snapshot: 2026-12-25 03:07:52 UTC. This uses the current day's batch, not a prior batch.
- Scope/query: `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`. The collector reports 307 arXiv records and a 150-paper signal candidate pool. Among that candidate pool, primary categories are concentrated in cs.LG (29), cs.AI (22), cs.CL (18), cs.RO (17), and cs.CV (14); this is the collector's candidate distribution, not the full announcement distribution.
- Inference: the signal file reports `with_attention: 0`. Hugging Face and Hacker News collection completed, but no external attention was recorded for the candidate pool. Selected signal scores are solely cross-list components (4 cross-lists → 1.00; 3 → 0.75; 2 → 0.50); ties were ordered by relevance to AI themes and concrete evaluation content. These cross-list scores are not readership measures. Zero attention evidence is not evidence of unimportance.
- Citation source: Semantic Scholar signal data was unavailable in this run, so citation counts, influential citations, and citation velocity could not be used. Recent submission dates also leave little time for citation accrual.
- Verification: all nine selected arXiv abstract pages and version/category metadata were checked against arXiv. The full HTML papers were additionally read for the top three (DogmaBench, Scout-and-Probe, BReSC), including their limitations or practical overhead. Claims remain attributed to the preprints.
- Primary source links: [arXiv AI-category API query](https://export.arxiv.org/api/query?search_query=cat:cs.AI+OR+cat:cs.LG+OR+cat:stat.ML+OR+cat:cs.CL+OR+cat:cs.CV+OR+cat:cs.RO+OR+cat:cs.NE+OR+cat:cs.MA&sortBy=submittedDate&sortOrder=descending&start=0&max_results=200); selected abstract pages are linked in each entry. Ranking evidence file: `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-25.signals.json`.
