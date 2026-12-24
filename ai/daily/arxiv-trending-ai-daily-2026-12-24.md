# arXiv Trending AI — 2026-12-24 announcement batch

Headline: Core AI corpus, 11 notable new papers from the 2026-12-24 arXiv announcement. The clearest recurring pattern is agent behavior under constraints—sampling cost, multi-agent value, and decision evidence—with spatial and streaming multimodal systems as another cluster. In this report: what is changing in agent design, how these papers evaluate it, and which limits remain. Global caveat: arXiv publishes no official trending chart, so this ordering is inferred from sparse attention signals; citation evidence is limited for these very recent papers.

## Top papers (ranked)

### 1. [Imagining: Text-Only Training for Streaming Omni-Modal Interaction](https://arxiv.org/abs/2612.38500)
- **Abstract:** Imagining trains an omni-modal model to decide when to reply during streaming audio/video by learning from text-described chunks paired with replies or silence markers.
- **Authors:** Haolin He, Zheqi Dai, Yuan Feng, Kexin Huang, Yudi Shi et al.
- **arXiv:** `2612.38500v1` (published 2026-12-23T07:39:44Z; categories: `cs.AI`, `eess.AS`, `eess.IV`)
- **Evidence for ranking:** Highest collector score (2.579; components: HF-upvote signal 2.079 and cross-list component 0.500); the HF Papers record showed 1 upvote, 1 comment, and featured-on date 2026-12-24, plus two cross-lists. The collector recorded no HN activity for this paper.
- **Claimed contribution:** The authors report that fine-tuning Qwen3-Omni on 36,000 text-only dialogues beats four open-source streaming omni models on five of six benchmarks.
- **Caveat:** The authors report that their model ranked third, not first, on OVBench (51.57 versus 56.46 for the leading baseline).
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Multimodal & vision-language; Training & adaptation

### 2. [Regret Lower Bounds for Best-of-Both-Worlds Bandits under Self-Bounding Constraints](https://arxiv.org/abs/2612.38682)
- **Abstract:** The paper derives minimax regret lower bounds for best-of-both-worlds bandits under self-bounding constraints, including adaptive and oblivious losses, contextual bandits, and partial monitoring.
- **Authors:** Masahiro Kato, Kei Nakagawa
- **arXiv:** `2612.38682v1` (published 2026-12-23T09:21:41Z; categories: `cs.LG`, `cs.AI`, `econ.EM`, `math.ST`, `stat.ML`)
- **Evidence for ranking:** Second-highest collector score (1.000), entirely from four cross-lists (component 1.000); no per-paper HF or HN attention value was recorded.
- **Claimed contribution:** The authors prove an adaptive-loss lower bound of order √(CS log(TΔ/C)) in an intermediate corruption range, matching a leading Tsallis-INF upper-bound term up to constants and improving a prior lower-bound term by a logarithmic factor.
- **Caveat:** The stated rates depend on the loss model and parameter regime; for losses fixed before play, the corruption-dependent term is only shown to be order √(CS) for fixed K and Δ.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Learning theory

### 3. [Memor: Scaling Flexible Memory Decoding for Spatial Intelligence](https://arxiv.org/abs/2612.38632)
- **Abstract:** Memor builds a shared latent scene memory from images and exposes it to task-specific queries for geometry, tracking, language grounding, navigation, and view synthesis, offline or online.
- **Authors:** Nikhil Keetha, Yuchen Zhang, Johannes Schönberger, Duncan Zauss, Manuel Lopez-Antequera et al.
- **arXiv:** `2612.38632v1` (published 2026-12-23T09:01:44Z; categories: `cs.CV`, `cs.AI`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** Collector score 0.750 from three cross-lists (component 0.750); no per-paper HF or HN attention value was recorded. It is ordered ahead of same-score later-window candidates by newer submission time.
- **Claimed contribution:** The authors report a 6B model that rivals or exceeds specialized methods on reconstruction and four frozen-memory downstream tasks, with task results improving as pretraining scales.
- **Caveat:** The authors explicitly leave open whether the memory can support every spatial task; the reported task coverage is limited to the evaluated set.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Multimodal & vision-language; Robotics & control

### 4. [How Many Samples Does an LLM Agent Need to Play a Mixed Equilibrium?](https://arxiv.org/abs/2612.38412)
- **Abstract:** For two-player zero-sum games, the paper characterizes exploitability and reachable mixed strategies as an LLM agent aggregates multiple sampled actions, deriving sample budgets and opponent-dependent aggregation rules.
- **Authors:** Kumar Sanatan, Ayush Kumar Singh, Satendra Kumar, Sarmistha Das, Sriparna Saha
- **arXiv:** `2612.38412v1` (published 2026-12-23T06:19:00Z; categories: `cs.GT`, `cs.AI`, `cs.CL`, `cs.MA`)
- **Evidence for ranking:** Collector score 0.750 from three cross-lists (component 0.750); no per-paper HF or HN attention value was recorded. Same-score position follows submission recency.
- **Claimed contribution:** The authors derive an exact sample-budget characterization and report that a random-ranking rule reduced exploitability to 0.008 versus 0.5 for voting in a fixed GPT-4o-mini Matching Pennies test at 15 samples.
- **Caveat:** The authors say the evidence covers three small known zero-sum games, with a limited-power retrospective analysis and only a narrow fixed-in-advance follow-up; larger or repeated games remain untested.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 5. [DynAI: Coupled Dynamic Behavior Synthesis for Frontier LLM System Simulation](https://arxiv.org/abs/2612.38243)
- **Abstract:** DynAI extracts and synthesizes coupled LLM runtime behaviors—including MoE routing, KV reuse, sparse-attention selection, and speculative decoding—for hardware-independent simulation.
- **Authors:** Zhuoyuan Yang, Zengshi Wang, Wenbin Liao, Jun Han
- **arXiv:** `2612.38243v1` (published 2026-12-23T03:26:28Z; categories: `cs.AR`, `cs.DC`, `cs.LG`, `cs.PF`)
- **Evidence for ranking:** Collector score 0.750 from three cross-lists (component 0.750); no per-paper HF or HN attention value was recorded. Same-score position follows submission recency.
- **Claimed contribution:** The authors report reducing P99 step-latency error to -2.3% versus -44.2% for uniform and -11.9% for decoupled-histogram baselines across four MoE models, while retaining 100% hardware-configuration ranking fidelity in their tested HBM/HBF design space.
- **Caveat:** Those results are reported for four evaluated MoE models and the paper's specified HBM/HBF simulation settings; transfer to other workloads and hardware remains to be established.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Efficient inference & systems

### 6. [Testing High-Dimensional Forecasts against Autoregressive Benchmarks](https://arxiv.org/abs/2612.38230)
- **Abstract:** The paper corrects forecast-encompassing tests for estimation-noise miscentring in autoregressive benchmarks and derives asymptotic properties under a GARCH-t model class.
- **Authors:** Hasan Fallahgoul
- **arXiv:** `2612.38230v1` (published 2026-12-23T03:17:59Z; categories: `econ.EM`, `math.ST`, `stat.ME`, `stat.ML`)
- **Evidence for ranking:** Collector score 0.750 from three cross-lists (component 0.750), including `stat.ML`; no per-paper HF or HN attention value was recorded. Same-score position follows submission recency.
- **Claimed contribution:** The author derives a corrected statistic with conditional mean zero under the null and reports that, for daily S&P 500 ETF realized variance, implied-volatility forecasts carry incremental information despite worse forecast error than the HAR benchmark.
- **Caveat:** The author notes that when forecast-weight overlap across windows is large, the corrected squared-error comparison's local power can fall to test size.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Evaluation & benchmarks; Learning theory

### 7. [Learning Gaussian Mixture Models using PSD Density Fitting](https://arxiv.org/abs/2612.38154)
- **Abstract:** The paper uses a positive-semidefinite density-fitting program to learn and sample from general Gaussian mixtures with unknown means and covariances, without component-separation assumptions.
- **Authors:** Sitan Chen, Alkis Kalavasis
- **arXiv:** `2612.38154v1` (published 2026-12-23T01:52:33Z; categories: `cs.LG`, `cs.DS`, `math.ST`, `stat.ML`)
- **Evidence for ranking:** Collector score 0.750 from three cross-lists (component 0.750); no per-paper HF or HN attention value was recorded. Same-score position follows submission recency.
- **Claimed contribution:** The authors give a density evaluator with runtime d^poly(1/λ_min) log(1/ε) and an efficiently samplable estimate, claiming an improvement over prior general-mixture sampling work.
- **Caveat:** The stated runtime depends polynomially (with exponent depending on 1/λ_min) on the inverse minimum component weight, which can make rare-component mixtures costly.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Learning theory; Training & adaptation

### 8. [Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics](https://arxiv.org/abs/2612.38051)
- **Abstract:** MAS-Babel compares multi-agent architectures with single models on theoretical-physics and competition-mathematics benchmarks, including their performance and cost.
- **Authors:** Andrius Tamošiūnas
- **arXiv:** `2612.38051v1` (published 2026-12-22T23:25:11Z; categories: `cs.AI`, `astro-ph.CO`, `astro-ph.IM`, `hep-th`)
- **Evidence for ranking:** Collector score 0.750 from three cross-lists (component 0.750); no per-paper HF or HN attention value was recorded. Same-score position follows submission recency.
- **Claimed contribution:** The author reports that multi-agent systems often outperform single models in the tested settings but at significant cost, while an agreement cascade reaches comparable performance to the best tested single model at 33–61% of its cost.
- **Caveat:** Evaluation is confined to the reported theoretical-physics and mathematics benchmarks, and the paper itself notes significant cost for many multi-agent configurations.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 9. [DreamJEPA: Scaling Observation Fidelity from Traffic Maps to Cameras](https://arxiv.org/abs/2612.37926)
- **Abstract:** DreamJEPA replaces DreamerV3's pixel decoder with a JEPA objective and regularization to learn representations for world models across map and camera observations.
- **Authors:** Mats Ole Kurz, Raphael Schwinger, Sven Tomforde
- **arXiv:** `2612.37926v1` (published 2026-12-22T21:04:04Z; categories: `cs.LG`, `cs.AI`, `cs.CV`, `cs.RO`)
- **Evidence for ranking:** Collector score 0.750 from three cross-lists (component 0.750); no per-paper HF or HN attention value was recorded. Same-score position follows submission recency.
- **Claimed contribution:** The authors report 68.7% versus 47.3% interquartile-mean success on 15 camera-observation CarDreamer tasks, while also evaluating Atari 100k.
- **Caveat:** The authors report the approach falls behind DreamerV3 on simpler bird's-eye-view maps (77.3% versus 88.5%).
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Robotics & control; Training & adaptation

### 10. [SHARP: Structured Hierarchical Agentic Reasoning for Corporate Bond Pricing](https://arxiv.org/abs/2612.37911)
- **Abstract:** SHARP routes bond-pricing requests across liquidity-sensitive agent hierarchies and adapts lookback and decay choices to trade density and market conditions.
- **Authors:** Ni Ma, Chen-Tse Tsai, Yeu-Chern Harn, Chirag Gupta, Prabhanjan Kambadur et al.
- **arXiv:** `2612.37911v1` (published 2026-12-22T20:48:27Z; categories: `cs.AI`, `cs.MA`, `q-fin.CP`, `q-fin.PR`)
- **Evidence for ranking:** Collector score 0.750 from three cross-lists (component 0.750); no per-paper HF or HN attention value was recorded. Same-score position follows submission recency.
- **Claimed contribution:** The authors report that SHARP generally outperforms LightGBM, Chronos-2, a single-agent chain-of-thought model, and last-trade pricing across their tested liquidity tiers and market regimes.
- **Caveat:** Evaluation uses TRACE trades from February–May 2026; results beyond that market period and dataset are not established by the reported experiment.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 11. [A Tell Is Not a Cartel: When Informative Prices Look Like Algorithmic Collusion](https://arxiv.org/abs/2612.37828)
- **Abstract:** The authors study whether informative prices from deep-reinforcement-learning firms indicate collusion, using a continuous-time logit duopoly and non-colluding zero-patience controls.
- **Authors:** Rohan Pandey, Shree Murthy
- **arXiv:** `2612.37828v1` (published 2026-12-22T19:10:26Z; categories: `cs.LG`, `cs.GT`, `cs.MA`, `econ.GN`)
- **Evidence for ranking:** Collector score 0.750 from three cross-lists (component 0.750); no per-paper HF or HN attention value was recorded. It is the oldest submission among the eleven selected candidates and ranks last among the three-cross-list tie group by recency.
- **Claimed contribution:** The authors show in their model that short-sighted non-colluding learners can leave price-information patterns resembling signaling, and argue informative prices alone do not establish collusion.
- **Caveat:** The results come from a simulated logit duopoly; the authors also report that a one-sided-information profit advantage weakens substantially on a fresh-seed repeat.
- **Announcement type:** new submission, 2026-12-24 announcement batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

## Trending Research Themes

- Agent designs are increasingly being tested against explicit costs, observability, and failure modes rather than capability alone: [How Many Samples Does an LLM Agent Need…](https://arxiv.org/abs/2612.38412) quantifies sample budgets and exploitability; [Are Multiple AI Agents Smarter than One?](https://arxiv.org/abs/2612.38051) compares gains against token cost; [SHARP](https://arxiv.org/abs/2612.37911) uses structured evidence and adaptive routing; and [A Tell Is Not a Cartel](https://arxiv.org/abs/2612.37828) tests whether price information is mistaken for collusion. This is a recurring evaluation pattern, not evidence that agent systems are uniformly superior.
- Spatial and multimodal systems form a second visible cluster: [Imagining](https://arxiv.org/abs/2612.38500) learns streaming turn-taking from textualized observations, [Memor](https://arxiv.org/abs/2612.38632) makes one geometric scene memory serve several tasks, and [DreamJEPA](https://arxiv.org/abs/2612.37926) tests predictive representations across map and camera inputs. The methodological contrast is text-only interaction training versus geometry- and prediction-centered world models.
- A smaller but concrete systems thread focuses on measuring what actually runs: [DynAI](https://arxiv.org/abs/2612.38243) models coupled inference dynamics, while [Regret Lower Bounds…](https://arxiv.org/abs/2612.38682) and [Learning Gaussian Mixture Models…](https://arxiv.org/abs/2612.38154) contribute formal bounds and algorithms rather than new foundation-model systems. This is an isolated connection in the selected set, not a broad corpus shift.
- The selected set is category-mixed: 7 papers cross-list to `cs.AI`, 6 to `cs.LG`, 3 to `stat.ML`, 2 each to `cs.CV` and `cs.RO`, 3 to `cs.MA`, and 1 to `cs.CL` (categories overlap). That count reflects these 11 selected candidates, not the full announcement batch.

## Open Problems and Research Directions

- Author-stated: [Memor](https://arxiv.org/abs/2612.38632) says it remains open whether one memory can serve every spatial task. A useful follow-up would test held-out task families and environments, and report where memory/query transfer fails, alongside the current four downstream tasks.
- Author-stated: [How Many Samples…](https://arxiv.org/abs/2612.38412) notes that evidence is limited to small known games and that larger/repeated games remain untested. A follow-up could preregister tests on larger games where the model must discover actions, vary decoding temperature, and report parse failures separately from decision quality.
- Author-stated: [Imagining](https://arxiv.org/abs/2612.38500) leads on five of six benchmarks but not OVBench. A follow-up could test whether the gap comes from streaming turn-taking, perception, or benchmark-specific protocol, using matched ablations and new long-horizon sessions.
- Author-stated: [DreamJEPA](https://arxiv.org/abs/2612.37926) improves camera-observation results but trails on simpler map inputs. A direct follow-up is to isolate whether the gap comes from the JEPA objective, representation regularization, or input difficulty, with the same compute and across more environments.
- Synthesis: [DynAI](https://arxiv.org/abs/2612.38243) reports accurate simulation for four MoE models in specified hardware settings. Testing transfer to non-MoE models, additional memory tiers, and independently measured traces would establish how robustly its synthesized behavior supports architecture decisions.

Takeaway: The clearest shared message is that the value of additional agent structure or computation must be measured against cost, uncertainty, and the specific task—not inferred from capability claims alone. Meanwhile, spatial and streaming multimodal work is exploring reusable representations and text-mediated training, but the evidence remains benchmark-bound and these are first-version preprints.

Method and sources: Daily window 2026-12-22 19:00:00Z through 2026-12-23 19:00:00Z; arXiv announcement batch 2026-12-24 at 01:00:00Z (the previous day's submission window). Snapshot: 2026-12-24T03:05:02Z. Core categories queried: `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, `cs.MA`. The supplied signal file reports 350 arXiv results and contains 150 candidate records; the eleven highest-scored records were selected. Collector scores and components were used as primary ranking evidence, with recency breaking same-score ties. The file weights HF upvotes, HN points/comments, citations, influential citations, code stars, and cross-list breadth; only the first candidate had an external attention signal recorded (HF Papers: 1 upvote and 1 comment). The HN source was available, but no HN signal was recorded for the selected entries. Semantic Scholar citation data was unavailable in this collection (collector recorded HTTPError 400), so no citation totals are reported. arXiv abstract pages for all eleven selected records were checked; full HTML papers were also checked for the top three. No prior-window evidence was supplied for a shift comparison.

Sources: [arXiv announcement batch date](https://arxiv.org/list/cs.AI/recent) and individual arXiv abstract pages linked above; supplied signals: `/home/yizhuan/.research/ai/daily/arxiv-trending-ai-daily-2026-12-24.signals.json`; HF Papers record for the lead paper: https://huggingface.co/papers/2612.38500.
