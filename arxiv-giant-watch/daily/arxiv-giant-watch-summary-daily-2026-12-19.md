# arXiv Giant Watch - Daily - 2026-12-19

## Headline

A single paper is eligible for selection: Cirrus-Search-35B, a self-improving search agent trained via policy-guided task synthesis, with Google attribution only probable from a Hugging Face organization match.

## Notable Papers

### 1. Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

- arXiv: `2612.28290`
- Organizations: Google
- Attribution: probable - https://huggingface.co/google
- Problem: Post-training search agents to retain findings over long searches, judge when evidence supports an answer, and choose tools and queries to fill gaps requires repeated, potentially costly searches and questions that stay challenging as the agent improves.
- Method: The authors train Cirrus-Search-35B from Qwen3.5-35B-A3B, using the agent's own searches to refine the questions it trains on next. A local environment approximating live web search over 645 million documents reduces cost, and evidence graphs from hyperlinked Wikipedia articles supply clues for question synthesis. Two synthesis loops are proposed: a high-throughput loop that screens drafts in batches, and a verification-guided loop that checks each clue against its source. Easier questions from the first loop support a cold start with SFT, followed by asynchronous RL on harder questions, with an outcome-gated reward that credits only correct answers based on how fully the final report covers graph-derived claims and how well context compression preserves evidence gathered so far.
- Key result: On the authors' internal evaluation set, the first RL round raises accuracy from 46.8% after SFT to 69.6%, and a second RL round after the updated policy guides further synthesis brings it to 73.1%. Cirrus-Search-35B achieves 95.5% on fixed-corpus BrowseComp-Plus, and with live search scores 85.6% on BrowseComp, 55.4% on text-only HLE with tools, and 88.0% on DeepSearchQA. The multi-agent configuration Cirrus-Search-35B-M raises these live-search scores to 89.1%, 59.4%, and 90.9%, respectively.
- Caveat: The 46.8% to 69.6% to 73.1% progression is reported on an internal evaluation set, not a public benchmark. The organization attribution to Google is probable only, resting on a Hugging Face organization match rather than confirmed author affiliations, and the supplied affiliations and institutions lists are empty.
- Why it matters: The paper pairs self-generated, difficulty-calibrated question synthesis with a local search environment and outcome-gated RL, offering a concrete recipe for training search agents at the capability frontier while controlling search cost; it is the only eligible paper in this batch, so its significance is assessed without comparison to other selected work.

## Research Themes

- Self-improving search agents that refine their own training questions
- Cost-controlled training via a local search environment approximating live web search
- Outcome-gated reinforcement learning rewards tied to evidence coverage and context compression

## Takeaway

Only one paper in this batch has a verified or probable organization match, so the selection is limited to Cirrus-Search-35B. It reports substantial gains from policy-guided task synthesis and two RL rounds, reaching 73.1% on an internal evaluation set and strong live-search scores across BrowseComp, text-only HLE with tools, and DeepSearchQA. Its Google attribution remains probable rather than confirmed, based solely on a Hugging Face organization match.

## Sources and Method

Papers were retrieved from the public arXiv API. Organization attribution is retained only when supported by an arXiv affiliation or author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
