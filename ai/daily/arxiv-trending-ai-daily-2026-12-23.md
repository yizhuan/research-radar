# AI on arXiv — daily announcement, 2026-12-23

Eight notable recent papers from the 2026-12-23 AI announcement batch, led by work on more reliable and efficient agentic systems. The report moves from agent evaluation and safety to robot-policy computation and specialized deployment. The ordering is inferred, not an official arXiv trending chart; the selected signal records show no per-paper social-attention or citation counts, so this is a relevance-led shortlist rather than a robust popularity ranking.

Window: 2026-12-21 19:00 UTC through 2026-12-22 19:00 UTC; announced 2026-12-23 at 01:00 UTC. Snapshot: 2026-12-23 03:05:25 UTC. This uses today's announcement batch, not a prior batch.

## Top papers (ranked)

### 1. [CROWS: A Multilingual Speech Corpus and a Curation Framework for Adversarially Incentivized Crowdsourcing](https://arxiv.org/abs/2612.36307)
- **Abstract:** CROWS releases a 16-language crowdsourced speech corpus and auditing/curation framework that measures incentive-related quality issues, including a 27% usable-yield loss during language verification.
- **Authors:** Yash Vyas
- **arXiv:** `2612.36307v1` (published 2026-12-22T05:20:17Z; categories: `eess.AS`, `cs.AI`, `cs.CL`, `cs.SD`, `cs.SI`)
- **Evidence for ranking:** Highest signal-file score in the candidate pool (1.00), entirely from four cross-lists (0.25 each); cross-list breadth and direct relevance to speech and language data put it first.
- **Claimed contribution:** The authors report an audit-friendly release with provenance and quality metadata, and find that contributor-profile activity predicts human-perceived failures better than utterance-level features alone (arXiv abstract).
- **Caveat:** Language verification removes about 27% of the initial pool before content alignment; the resource reflects incentivized collection in 16 languages, not speech data universally.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Data & synthetic data; Evaluation & benchmarks

### 2. [ARTISAN: Unlocking LLM Kernel Optimization on Hardware Agents Have Yet to Master](https://arxiv.org/abs/2612.36066)
- **Abstract:** ARTISAN uses practice on expert kernels to help LLM agents learn accelerator-specific optimization decisions, reporting verified speedups on unseen Trainium 2 kernels and adaptation to other accelerators.
- **Authors:** Yufan Du, Xuanfei Ren, Shaojie Xiang, Jason Cong
- **arXiv:** `2612.36066v1` (published 2026-12-22T00:56:29Z; categories: `cs.LG`, `cs.AI`, `cs.AR`, `cs.PF`)
- **Evidence for ranking:** Score 0.75 from three cross-lists. Among tied candidates, its direct AI-systems relevance and measured evaluation on unseen kernels put it high.
- **Claimed contribution:** The authors say ARTISAN finds missed optimization decisions by comparing agent and expert kernels, testing their effects on hardware, and validating diagnostic guidance through independent attempts (arXiv abstract).
- **Caveat:** The headline results are based on 40 unseen Trainium 2 kernels and specific accelerator targets; the abstract does not establish equal gains across arbitrary hardware or workloads.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Agents & reasoning; Efficient inference & systems

### 3. [CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks](https://arxiv.org/abs/2612.36128)
- **Abstract:** CK-Red evaluates twelve voice agents using adaptive spoken attacks and reports that all tested agents can be induced to break goals, with data leakage and privacy among the most frequent failures.
- **Authors:** Raaghav Raaj, Shashij Gupta, Dileep Chagam
- **arXiv:** `2612.36128v1` (published 2026-12-22T02:07:33Z; categories: `cs.CL`, `cs.AI`, `cs.CR`, `cs.SD`)
- **Evidence for ranking:** Score 0.75 from three cross-lists; its intersection of language, AI, and security and its concrete multi-turn evaluation place it among the strongest tied candidates.
- **Claimed contribution:** The authors introduce an adaptive spoken red-team harness and report 1,507 attacks across twelve systems, with one attack per goal finding only 57% of the breaks found within five attempts (arXiv abstract).
- **Caveat:** The evaluation uses one airline-support agent setup, 32 held-out goals, and twelve systems; the authors explicitly say this sample does not show a clear safety relationship with architecture or response time.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Safety & alignment; Evaluation & benchmarks

### 4. [CausalCache: Aligning Computation with Action in Diffusion Policies](https://arxiv.org/abs/2612.36088)
- **Abstract:** CausalCache allocates reusable computation in diffusion robot policies according to propagated end-effector errors rather than feature similarity, reporting speedups on simulation and a physical robot.
- **Authors:** Qiang Zhou, Han-Yi Lin, Jianing Deng, Pan Wang, Yunmei Liu, et al.
- **arXiv:** `2612.36088v1` (published 2026-12-22T01:20:16Z; categories: `cs.RO`, `cs.AI`, `cs.CV`, `cs.LG`)
- **Evidence for ranking:** Score 0.75 from three cross-lists; the combination of robotics, vision, and learning plus its task-space evaluation breaks a tie with other three-cross-list papers.
- **Claimed contribution:** The authors compile cache policies from full-network intervention effects measured in end-effector pose, reporting 76.7% block reuse and 3.94x denoising speedup on RoboTwin2 (arXiv abstract).
- **Caveat:** The reported physical-robot evidence is from a SmolVLA model on one SO-101 platform across three manipulation tasks; broad transfer beyond those settings remains to be established.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Robotics & control; Efficient inference & systems

### 5. [Firefly: Multiplier-Free Spiking State-Space Models for Bit-Exact Parallel On-Device Deployment](https://arxiv.org/abs/2612.36394)
- **Abstract:** Firefly implements a multiplier-free spiking state-space model as a bit-exact integer pipeline on a neuromorphic chip, reporting near-int8 accuracy and faster channel-parallel execution.
- **Authors:** Si Yong Lee, Hawon Park, Ryangjin Lee, Yoon Seok Yang
- **arXiv:** `2612.36394v1` (published 2026-12-22T06:39:08Z; categories: `cs.LG`, `cs.AI`, `cs.AR`, `cs.NE`)
- **Evidence for ranking:** Score 0.75 from three cross-lists. Hardware deployment, the `cs.NE` connection, and an AAAI-27 acceptance noted in the arXiv comments were tie-break relevance signals.
- **Claimed contribution:** The authors report a multiplier-free, bit-exact integer deployment without retraining and evaluate it on PTB, ADFTD, and PTB-XL (arXiv abstract).
- **Caveat:** Energy savings are estimated by operation count, while measured deployment evidence is tied to the reported neuromorphic SoC, datasets, and implementation.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Efficient inference & systems; Training & adaptation

### 6. [Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting](https://arxiv.org/abs/2612.36153)
- **Abstract:** Likelihood-Based Visual Prompting turns candidate robot actions into visual prompts and uses a VLA model's conditional token likelihoods to rank them without a separately trained verifier.
- **Authors:** Donghwan Kim, Taewook Kang, Hyeonbeom Choi, Jonghyun Choi, Tae-Kyun Kim
- **arXiv:** `2612.36153v1` (published 2026-12-22T02:39:22Z; categories: `cs.CV`, `cs.AI`, `cs.LG`, `cs.RO`)
- **Evidence for ranking:** Score 0.75 from three cross-lists, including robotics; its verifier-free test-time scaling design gives it strong relevance among the tied candidates.
- **Claimed contribution:** The authors propose action projection into image space, likelihood-based VQA scoring, and attention-guided token pruning, and state that LVP improves autoregressive and diffusion/flow-matching VLA models (arXiv abstract).
- **Caveat:** The abstract says results span diverse simulation and real-world benchmarks but gives no benchmark names or effect sizes, so the magnitude cannot be assessed from the abstract alone.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Robotics & control; Multimodal & vision-language; Evaluation & benchmarks

### 7. [Measure First: The Noise Floor of an Autonomous Research Loop Dominates Its Accept Rule](https://arxiv.org/abs/2612.36359)
- **Abstract:** This study measures variability in repeated LLM optimization runs and argues that an autonomous research loop should estimate its score noise before accepting changes.
- **Authors:** Brian Jalaian, Venkat R. Dasari
- **arXiv:** `2612.36359v1` (published 2026-12-22T06:11:51Z; categories: `cs.LG`, `stat.ME`, `stat.ML`)
- **Evidence for ranking:** Score 0.50 from two cross-lists. It ranks below the three-cross-list group but is a directly relevant evaluation paper with multiple concrete repeated-run analyses.
- **Claimed contribution:** The authors report 480 repeated pipeline runs, inspect 26 systems, compare eleven decision rules, and recommend repeated runs on target hardware before reporting gains (arXiv abstract).
- **Caveat:** The experimental pipeline is one production distillation-and-quantization pipeline plus a separate frozen-weight evaluation; whether the measured noise patterns generalize across other research loops is not established by this study.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 8. [How Much of Agent-Benchmark Progress Is Certifiable?](https://arxiv.org/abs/2612.36344)
- **Abstract:** The paper derives how model selection affects the certifiability of benchmark gains on new tasks and environments, then applies the framework to software-agent and ALFWorld results.
- **Authors:** Ayan Chatterjee
- **arXiv:** `2612.36344v1` (published 2026-12-22T06:03:14Z; categories: `cs.AI`, `cs.LG`, `stat.ML`)
- **Evidence for ranking:** Score 0.50 from two cross-lists. Its explicit connection between agent evaluation and post-selection uncertainty places it in this notable shortlist.
- **Claimed contribution:** The author gives a selection-adjusted certification bound and applies it to SWE-bench Verified, SWE-bench Multilingual, and a preregistered ALFWorld study (arXiv abstract).
- **Caveat:** The paper distinguishes gains on new tasks from gains on new environments; its abstract notes that only twelve repositories in SWE-bench Verified limit how much selection can be charged without additional assumptions.
- **Announcement type:** new submission, 2026-12-23 batch
- **Themes:** Evaluation & benchmarks; Agents & reasoning

## Trending Research Themes

- **Agent reliability is being treated as an evaluation problem, not only a model-capability problem.** CK-Red probes multi-turn spoken attacks; Measure First measures the run-to-run noise that can make an autonomous loop accept false improvements; and How Much of Agent-Benchmark Progress Is Certifiable? quantifies selection effects in reported gains. These are complementary lines of evidence, not a single shared method.
- **Robotics papers are reallocating computation or verification around the action itself.** CausalCache scores cache decisions by downstream end-effector consequences, while LVP turns proposed actions into visual evidence that the VLA can score. Both use test-time mechanisms, but their reported evidence and evaluation detail differ.
- **Deployment constraints are shaping model design.** ARTISAN learns hardware-specific optimization guidance through measurement, while Firefly targets multiplier-free, bit-exact execution on neuromorphic hardware. Both emphasize measured or hardware-constrained execution rather than abstract model size alone.
- **Data quality and safety increasingly include provenance and interaction dynamics.** CROWS audits incentivized multilingual speech acquisition; CK-Red shows that adaptive turn-by-turn attacks expose failures missed by a single attempt. This is a shared concern with very different evidence types (dataset curation versus system red-teaming).

## Open Problems and Research Directions

- **Author-stated open problem — voice-agent coverage:** CK-Red reports that one attack per goal finds only 57% of breaks reached by five attempts, and that its tested sample does not establish a clear architecture/speed relationship. Follow-up: test adaptive attacks across more domains, languages, account configurations, and tool policies, with independent human review and calibrated estimates of uncertainty (CK-Red).
- **Author-stated open problem — noisy agent optimization:** Measure First finds setting-dependent score noise and warns against accepting a gain from one run. Follow-up: preregister repeated-run protocols across several optimization pipelines and hardware targets, then evaluate whether noise-aware acceptance rules improve decision quality without making loops impractically expensive (Measure First).
- **Author-stated open problem — benchmark generalization:** How Much of Agent-Benchmark Progress Is Certifiable? shows that claims about new environments incur greater selection costs than claims about new tasks in familiar environments. Follow-up: design agent benchmarks with more independently sampled environments and report both task-level and environment-level uncertainty, including selection accounting (How Much of Agent-Benchmark Progress Is Certifiable?).
- **Synthesis — physical transfer for efficient robot policies:** CausalCache's physical validation is limited to three tasks on one SO-101 setup, while LVP's abstract does not identify benchmarks or effect sizes. Follow-up: compare both approaches on shared multi-robot tasks, report latency and task-success distributions, and test whether visual action scoring preserves gains under camera and dynamics shifts (CausalCache; LVP).
- **Synthesis — hardware portability and energy accounting:** ARTISAN and Firefly both depend on hardware-aware design, but one learns accelerator-specific optimization guidance and the other uses a specialized neuromorphic integer pipeline. Follow-up: evaluate reproducibility and performance per watt on a common set of workloads across independently maintained hardware, separating measured energy from operation-count estimates (ARTISAN; Firefly).

## Takeaway

Today's selected papers put emphasis on agents that are safer, more reliably evaluated, and cheaper to run in real environments. The clearest common signal in this batch is methodological—measure downstream effects and uncertainty—rather than a demonstrated field-wide breakthrough; with no per-paper external attention values and Semantic Scholar unavailable, these are notable recent papers, not a defensible popularity ranking.

## Method and sources

- **Window:** daily; arXiv announcement batch 2026-12-23, covering submissions/revisions timestamped 2026-12-21T19:00:00Z to 2026-12-22T19:00:00Z. Announcement time: 2026-12-23T01:00:00Z. Snapshot: 2026-12-23T03:05:25Z UTC. All eight selected entries are v1 submissions from 2026-12-22, not revisions.
- **Category query:** `cs.AI OR cs.LG OR stat.ML OR cs.CL OR cs.CV OR cs.RO OR cs.NE OR cs.MA`. The supplied candidate collector reports 365 arXiv listings in the pool and 150 candidate records; 113 of those records have a primary category in the configured core set. The pool is capped and is not exhaustive for very large categories.
- **Inference method:** started from the supplied signals file and ranked candidates by its score and score components, then used relevance and explicit evaluation evidence to order ties. These selected records have scores of 1.00 (four cross-lists), 0.75 (three cross-lists), or 0.50 (two cross-lists); the listed score components are cross-list breadth only. The signal file's top-level `with_attention` value is 1, but none of its 150 candidate objects has per-paper values beyond `cross_lists`, so that count cannot be attributed to a selected paper. Zero/missing signals are not treated as evidence of unimportance. No official arXiv trending chart exists.
- **Source availability:** the collector reports arXiv, Hugging Face, Hacker News, and arXiv lookup collection as available, but the selected candidate records expose no per-paper HF upvotes, HN points/comments, or code stars. Semantic Scholar was unavailable in the supplied run, so no citation totals or citation-velocity evidence are used. This prevents a claim of corroborated popularity.
- **Primary verification:** each selected paper's arXiv abstract page was fetched and checked for title, authors, abstract, ID, v1, and categories. Top-paper source links: [CROWS](https://arxiv.org/abs/2612.36307), [ARTISAN](https://arxiv.org/abs/2612.36066), [CK-Red](https://arxiv.org/abs/2612.36128), [CausalCache](https://arxiv.org/abs/2612.36088), [Firefly](https://arxiv.org/abs/2612.36394), [LVP](https://arxiv.org/abs/2612.36153), [Measure First](https://arxiv.org/abs/2612.36359), and [Agent-Benchmark Progress](https://arxiv.org/abs/2612.36344).
