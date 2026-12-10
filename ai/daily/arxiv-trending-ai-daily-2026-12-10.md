# arXiv Trending AI — daily, 10 December 2026

The latest AI-category announcement batch contains six notable papers in this evidence-ranked selection, led by work on safer and more auditable agents. The agenda: runtime safeguards, intent monitoring, reliable evaluation, and deployment efficiency. This ordering is inferred—not an official arXiv trending chart—and attention evidence is limited: no selected candidate had a positive Hugging Face or Hacker News signal, and citation evidence was unavailable, so this is a relevance-ranked snapshot rather than a claim about popularity.

## Top papers (ranked)

### 1. [Safety Gates for Vision Language Agents That Act on Screenshots](https://arxiv.org/abs/2612.14401)
- **Abstract:** The authors propose a calibrated two-stage visual gate that either executes screenshot-agent clicks or holds them for confirmation, using a fast crop encoder and a verifier for uncertain cases.
- **Authors:** Orkhan Javadli, Anni Zimina, Javad Javadov
- **arXiv:** `2612.14401v1` (published 2026-12-09T06:02:10Z; categories: `cs.LG`, `cs.AI`, `cs.CR`, `cs.CV`)
- **Evidence for ranking:** The signal file gives score 0.75, entirely from three cross-lists (component 0.75); it has direct relevance to AI agents and safety. No positive candidate-level HF/HN or citation signal was recorded.
- **Claimed contribution:** The authors report that Learn-then-Test calibration bounds the rate of executed unintended clicks on ScreenSpot-v2 while skipping many verifier calls; their cascade outperforms the compared calibration baselines in repeated calibration draws.
- **Caveat:** The authors distinguish unintended clicks from labeled harms; the guarantee breaks under dense-web and task-echoing-pop-up shift, and pop-up recalibration restores it only by holding nearly every click.
- **Announcement type:** new submission, announcement-batch date 2026-12-10
- **Themes:** Safety & alignment; Evaluation & benchmarks; Multimodal & vision-language

### 2. [GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests](https://arxiv.org/abs/2612.14080)
- **Abstract:** GAIT uses a goal-conditioned predictive world model and an anytime-valid likelihood-ratio test to flag when an agent's observed conduct is better explained by an objective outside its declared intent.
- **Authors:** Daniele Comi
- **arXiv:** `2612.14080v1` (published 2026-12-08T23:20:11Z; categories: `cs.CR`, `cs.AI`, `cs.LG`, `cs.MA`)
- **Evidence for ranking:** The signal file gives score 0.75 from three cross-lists (component 0.75); the paper directly spans AI, learning, and multiagent systems. No positive candidate-level HF/HN or citation signal was recorded.
- **Claimed contribution:** The authors report an anytime-valid monitor that compares behavior with declared goals and, in simulated tool-using agents, catches several forms of misuse while maintaining a 0.3% false-alarm rate.
- **Caveat:** Evaluation is in simulated agents and negotiation; the paper reports mid-session hijacks as its weakest case, detected at 43%.
- **Announcement type:** new submission, announcement-batch date 2026-12-10
- **Themes:** Agents & reasoning; Safety & alignment; Evaluation & benchmarks

### 3. [Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild](https://arxiv.org/abs/2612.14408)
- **Abstract:** Transformal is an LLM agent with compiler-derived program analysis that searches for replayable counterexamples to test whether formal repository translations preserve meaning.
- **Authors:** Hantao Lou, Zhe Ye, Hao Wang, Dawn Song
- **arXiv:** `2612.14408v1` (published 2026-12-09T06:08:05Z; categories: `cs.LG`, `cs.AI`, `cs.PL`, `cs.SE`)
- **Evidence for ranking:** The signal file gives score 0.75 from three cross-lists (component 0.75); AI, programming languages, and software engineering cross-listing signals broad relevance. No positive candidate-level HF/HN or citation signal was recorded.
- **Claimed contribution:** The authors introduce counterexample-based faithfulness and report 94.92% accuracy on their 297-pair benchmark with GPT-5.6 Sol; using the judge's feedback raises that model's translation pass rate from 80.25% to 92.48% on their translation benchmark.
- **Caveat:** The benchmark covers Coq and Isabelle repositories translated into Lean; the authors explicitly note that finding no counterexample is a search outcome, not proof of faithfulness.
- **Announcement type:** new submission, announcement-batch date 2026-12-10
- **Themes:** Agents & reasoning; Evaluation & benchmarks

### 4. [GazeMem: Gaze-Guided Object Memory for Long Egocentric Video Question Answering](https://arxiv.org/abs/2612.14510)
- **Abstract:** GazeMem records detailed evidence for objects a wearer looks at, tracks them around moments of attention, and retrieves those records to supplement long-video question answering.
- **Authors:** Seungjoo Lee, Ashee B. Bansaal, Mayank Goel, Justin Chan
- **arXiv:** `2612.14510v1` (published 2026-12-09T07:50:11Z; categories: `cs.CV`, `cs.AI`, `cs.CL`, `cs.LG`)
- **Evidence for ranking:** The signal file gives score 0.75 from three cross-lists (component 0.75), spanning computer vision, AI, language, and machine learning. No positive candidate-level HF/HN or citation signal was recorded.
- **Claimed contribution:** On two egocentric-video QA benchmarks, the authors report 4.8–16.4 percentage-point gains on object questions when adding GazeMem to two memory-based QA systems, with 42% fewer object records than exhaustive selection.
- **Caveat:** GazeMem supplements existing QA systems without changing their retrieval or answering models; the reported evaluation is on two benchmarks.
- **Announcement type:** new submission, announcement-batch date 2026-12-10
- **Themes:** Multimodal & vision-language; Retrieval & knowledge

### 5. [ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum](https://arxiv.org/abs/2612.13901)
- **Abstract:** ELIAS adaptively places edge draft models and tunes speculative-decoding length so a cloud target can verify candidate tokens across changing edge-cloud conditions.
- **Authors:** Songyuan Li, Ahmed M. Abdelmoniem
- **arXiv:** `2612.13901v1` (published 2026-12-08T19:25:51Z; categories: `cs.AI`, `cs.DC`, `cs.NI`, `cs.PF`)
- **Evidence for ranking:** The signal file gives score 0.75 from three cross-lists (component 0.75), with AI and systems-related categories. No positive candidate-level HF/HN or citation signal was recorded.
- **Claimed contribution:** The authors report adaptive edge-cloud speculative decoding and a maximum 1.48× throughput improvement over key baselines in their experiments.
- **Caveat:** The abstract establishes throughput gains in the evaluated scenarios; it does not establish broader real-world deployment performance or quantify all quality, energy, and latency trade-offs.
- **Announcement type:** new submission, announcement-batch date 2026-12-10
- **Themes:** Efficient inference & systems

### 6. [The Shelf Life of LLM Findings](https://arxiv.org/abs/2612.14811)
- **Abstract:** The authors re-evaluate 50 published empirical LLM findings across 20 later models to measure whether reported effects persist, weaken, expire, or strengthen.
- **Authors:** Owen Queen, James Zou
- **arXiv:** `2612.14811v1` (published 2026-12-09T11:30:56Z; categories: `cs.AI`, `cs.CL`, `cs.SE`)
- **Evidence for ranking:** The signal file gives score 0.50 from two cross-lists (component 0.50); the paper is directly about evaluating the durability of AI findings. No positive candidate-level HF/HN or citation signal was recorded.
- **Claimed contribution:** The authors report that 22 of 50 findings expired, 17 weakened, eight persisted, and three strengthened across the models studied; all nine reasoning findings expired or weakened in their sample.
- **Caveat:** The results concern 50 findings and 20 models released between July 2024 and September 2026; they are not a census of empirical LLM claims.
- **Announcement type:** new submission, announcement-batch date 2026-12-10
- **Themes:** Evaluation & benchmarks

## Trending Research Themes

- **Agent reliability is being treated as a runtime property, not just a model score.** Safety Gates puts a calibrated action check between a screenshot agent and execution; GAIT tests a sequence of actions against a declared goal. Both target failure modes that ordinary task accuracy or per-call permissions can miss.
- **Evaluation itself is under scrutiny.** The Shelf Life of LLM Findings measures how quickly empirical claims change across model generations, while Transformal tests semantic faithfulness through counterexamples rather than relying only on a model's verdict. This is a shared emphasis on validating what an evaluation actually establishes, not evidence of a field-wide methodological break.
- **Two distinct deployment directions appear as individual signals, not recurring themes in this small selection.** GazeMem uses attention-guided object records for long-video retrieval; ELIAS adapts speculative decoding across edge and cloud. Each is represented by one selected paper.

## Open Problems and Research Directions

- **Author-stated — robustness under distribution shift:** Safety Gates reports that its risk guarantee breaks on dense pages and task-echoing pop-ups, while recalibration can stop autonomous execution. A useful next test would measure risk and autonomy together across diverse live interfaces and adversarial visual shifts, including outcome severity rather than click-box mismatch alone. [Safety Gates](https://arxiv.org/abs/2612.14401)
- **Author-stated — mid-session intent changes:** GAIT reports 43% detection for its weakest case, mid-session hijacks, and tests simulated agents. Follow-up work could test longitudinal tool-use traces with realistic benign goal changes, varied declaration quality, and independently constructed attacks. [GAIT](https://arxiv.org/abs/2612.14080)
- **Author-stated — counterexample search is not a proof:** Transformal treats a found counterexample as evidence of unfaithfulness, but no counterexample found does not prove a translation faithful. Proposed direction: quantify false acceptance as search budgets vary, and extend evaluation beyond Coq/Isabelle-to-Lean translations. [Transformal](https://arxiv.org/abs/2612.14408)
- **Synthesis — empirical claims need continuing maintenance:** The Shelf Life study finds many tested effects weakened or expired on later models. A prospective, periodically repeated version of its protocol could track which claims remain reproducible as systems change, while broadening the tested claim and model populations. [The Shelf Life of LLM Findings](https://arxiv.org/abs/2612.14811)

## Takeaway

The strongest common thread is a move from one-shot capability scores toward monitoring and validating behavior over time: runtime action checks, intent-conduct consistency, and re-testing claims as models evolve. The attention-based ranking is weakly evidenced—cross-list breadth is the only positive candidate-level signal here—so these are notable papers from today's batch, not a defensible popularity leaderboard.

## Method and sources

- **Window:** Daily announcement batch from 2026-12-08 19:00:00 UTC through 2026-12-09 19:00:00 UTC; announced 2026-12-10 at 01:00 UTC. This is today's batch, not a prior-batch substitution.
- **Snapshot:** 2026-12-10T03:06:16Z.
- **Scope/query:** Core AI categories `cs.AI`, `cs.LG`, `stat.ML`, `cs.CL`, `cs.CV`, `cs.RO`, `cs.NE`, and `cs.MA`; candidates were selected from the supplied daily signal file and checked against their arXiv abstract pages. arXiv reported 376 results for the configured category pool; the signal file contained 150 candidates.
- **Inference:** arXiv supplies no official trending chart. The signal-file scores and components were used as primary evidence. All six selected papers had three cross-lists (score 0.75) except The Shelf Life of LLM Findings (two; score 0.50). There were zero candidates with positive external-attention signals in the collector's pool; HF and HN collectors were available, but no matched positive candidate-level signal was recorded. A zero score is not evidence of unimportance. Semantic Scholar citation and influential-citation evidence was unavailable because the collector returned HTTP 429; no citation momentum is claimed. Equal cross-list scores were ordered by direct relevance to AI/agent reliability, with topic coverage as a tie-break, not by a fabricated trend metric.
- **Sources:** [arXiv daily recent](https://arxiv.org/list/cs.AI/recent), [arXiv API category query](https://export.arxiv.org/api/query?search_query=cat:cs.AI%20OR%20cat:cs.LG%20OR%20cat:stat.ML%20OR%20cat:cs.CL%20OR%20cat:cs.CV%20OR%20cat:cs.RO%20OR%20cat:cs.NE%20OR%20cat:cs.MA&sortBy=submittedDate&sortOrder=descending&start=0&max_results=200), and the six linked arXiv abstract pages above. Selected papers' abstracts, versions, timestamps, and categories were verified on their primary arXiv pages; full HTML text was also checked for the first three papers.
