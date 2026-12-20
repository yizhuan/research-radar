# arXiv Giant Watch - Daily - 2026-12-20

## Headline

A single paper qualifies for the daily selection: Cirrus-Search-35B, a self-improving search agent trained on policy-guided synthetic questions, with Google listed only as a probable, best-effort attribution.

## Notable Papers

### 1. Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

- arXiv: `2612.28290`
- Organizations: Google
- Attribution: probable - https://huggingface.co/google
- Problem: Post-training search agents to retain findings across long searches, judge when evidence supports an answer, and choose tools and queries to fill gaps requires repeated, potentially costly searches and questions that stay challenging as the agent improves.
- Method: Cirrus-Search-35B is trained from Qwen3.5-35B-A3B using its own searches to refine the questions it trains on next. A local environment approximates live web search over 645 million documents; evidence graphs from hyperlinked Wikipedia articles supply clues, and local searches gauge question difficulty. Two synthesis loops are proposed: a high-throughput loop that screens drafts in batches, and a verification-guided loop that checks each clue against its source. Easier questions from the first loop support a cold start with SFT, followed by asynchronous RL on harder questions, with an outcome-gated reward that credits only correct answers based on how fully the final report covers graph-derived claims and how well context compression preserves evidence gathered so far.
- Key result: On the internal evaluation set, the first RL round raises accuracy from 46.8% after SFT to 69.6%, and a second RL round after the updated policy guides further synthesis brings it to 73.1%. Cirrus-Search-35B achieves 95.5% on fixed-corpus BrowseComp-Plus, and with live search scores 85.6% on BrowseComp, 55.4% on text-only HLE with tools, and 88.0% on DeepSearchQA; the multi-agent configuration Cirrus-Search-35B-M raises these to 89.1%, 59.4%, and 90.9% respectively.
- Caveat: The headline accuracy progression is measured on the authors' internal evaluation set, not a public benchmark; the organization attribution to Google is probable and based only on a Hugging Face organization link, not confirmed affiliations; and the claim of placing among leading search agents with at most 35B parameters is the authors' own framing.
- Why it matters: It pairs a local, 645-million-document search environment with policy-guided question synthesis and outcome-gated RL, offering a concrete recipe for training search agents on self-generated tasks that scale in difficulty as the policy improves.

## Takeaway

Only one paper in this daily window met the verified-or-probable organization criterion, so the selection is a single-paper portfolio. Cirrus-Search-35B reports strong gains from iterative question synthesis and RL, but its headline progression comes from an internal evaluation set and its Google attribution is probable rather than confirmed.

## Sources and Method

Papers were retrieved from the public arXiv API and related sources. Organization attribution is retained only when supported by arXiv or OpenAlex affiliation evidence, a Hugging Face organization account, or an author-line signal; model mentions alone are excluded. DeepSeek synthesized only the supplied metadata.
