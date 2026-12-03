# GitHub Trending Summary - Daily - 2026-12-03

## Snapshot

| Field | Value |
| --- | --- |
| Snapshot time (UTC) | 2026-12-03 03:17 UTC |
| Scope | Daily |
| Date range | 2026-12-03 through 2026-12-03 (UTC) |
| Ranking basis | GitHub Trending daily star gains; signal attention scores and 30-day trending persistence are cited as secondary context |

## Headline

The strongest daily pull is toward agent-ready workflows: Claude-BugHunter and Superpowers lead the star-gain list, while Firecrawl and several specialized skills extend agents into web research, design, media, and software operations. The signal file gives these top candidates scores of 13.875, 13.381, and 13.233 respectively, each with 13 trending days in the last 30; the score is a persistence-aware attention signal, not a measure of project quality.

## Top Repositories

1. **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) - A portable agent-skill bundle for authorized bug hunting and external red-team work, with vulnerability playbooks, engagement scaffolding, and reporting hygiene.**

  **Language:** Python | **Stars gained in window:** +1,595 | **Total stars:** 33,302 | **Why notable:** Daily Trending rank #1; signal score 13.875 and 13/30 trending days show both the largest reported daily gain and sustained visibility. Its README describes skills for scoped testing and says the knowledge layer supports several agent harnesses.

2. **[obra/superpowers](https://github.com/obra/superpowers) - A coding-agent development methodology built from composable skills, specification, planning, TDD, and reviewed subagent work.**

  **Language:** Shell | **Stars gained in window:** +973 | **Total stars:** 331,542 | **Why notable:** Daily Trending rank #2; signal score 13.381 and 13/30 trending days. The README's workflow emphasizes design approval, implementation plans, red/green TDD, and task-level agent review.

3. **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) - Web-search, scraping, and interaction infrastructure for agents, with local, cloud, and self-hosted options.**

  **Language:** TypeScript | **Stars gained in window:** +839 | **Total stars:** 215,531 | **Why notable:** Daily Trending rank #6; signal score 13.233 and 13/30 trending days. Its README presents a unified path from web pages and external data sources to clean Markdown or structured results for agents.

4. **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) - An agent skill that creates brand-matched diagrams as self-contained HTML and SVG, covering 54 diagram types.**

  **Language:** HTML | **Stars gained in window:** +809 | **Total stars:** 77,964 | **Why notable:** Daily Trending rank #9; signal score 13.197 and 13/30 trending days. Its README describes an installable cross-agent skill and a one-file output workflow rather than a hosted diagram service.

5. **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) - A local-first AI video clipping desktop app with captions, reframing, publishing assets, and MCP support.**

  **Language:** Python | **Stars gained in window:** +790 | **Total stars:** 21,067 | **Why notable:** Daily Trending rank #16; signal score 13.173 and 13/30 trending days. The README says cutting and rendering run locally and describes offline model options, positioning it as a creator workflow rather than another cloud-only agent API.

6. **[XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) - A general-purpose open-source downloader.**

  **Language:** Python | **Stars gained in window:** +771 | **Total stars:** 23,645 | **Why notable:** Daily Trending rank #15; signal score 13.149 and 13/30 trending days. Its daily gain places it sixth among the selected repositories, a sizeable non-agent utility counterpoint in an agent-heavy snapshot.

7. **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) - An agent skill for researching topics across social, video, community, and prediction-market sources.**

  **Language:** Python | **Stars gained in window:** +693 | **Total stars:** 79,662 | **Why notable:** Daily Trending rank #10; signal score 13.042 and 13/30 trending days. It represents the move from coding assistance to multi-source research workflows; supported services are stated in the repository description.

8. **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) - A project aimed at making software usable through agent-native command-line interfaces.**

  **Language:** Python | **Stars gained in window:** +577 | **Total stars:** 70,052 | **Why notable:** Daily Trending rank #3; signal score 12.860 and 13/30 trending days. Its position high in the Trending list supports the theme of turning existing software into tools that agents can operate.

9. **[jingyaogong/minimind](https://github.com/jingyaogong/minimind) - A hands-on project for training a 64M-parameter language model from scratch in about two hours.**

  **Language:** Python | **Stars gained in window:** +557 | **Total stars:** 74,899 | **Why notable:** Daily Trending rank #4; signal score 12.824 and 13/30 trending days. It is a learning-oriented, model-building counterpoint to the larger cluster of agent frameworks and application skills.

10. **[toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) - An open-source, privacy-first workspace combining knowledge management, planning, and visual creation.**

  **Language:** TypeScript | **Stars gained in window:** +463 | **Total stars:** 81,804 | **Why notable:** Daily Trending rank #14; signal score 12.640 and 13/30 trending days. It shows continued interest in integrated end-user knowledge and creation tools alongside agent infrastructure.

## Trending Technologies and Themes

- **Agent workflows are becoming reusable products:** Claude-BugHunter and Superpowers package repeatable methods as skills; CLI-Anything targets agent-operable software; last30days-skill packages broad research workflows.
- **Agents are moving beyond code generation:** Firecrawl supplies web/data access, Diagram Design turns prompts into portable visual artifacts, and AutoClip applies AI to a local media-production workflow.
- **Local and accessible AI remains visible:** AutoClip emphasizes local processing and offline options, while MiniMind makes small-model training an approachable project.
- **Languages:** Python accounts for 6 of these 10 repositories; TypeScript for 2; Shell and HTML for 1 each. This is a count of the selected Trending entries, not all GitHub activity.

## Takeaway

Today's list is led by tools that make agents more capable through explicit workflows, external data access, and specialized outputs—not by a single model release. The broad spread into security testing, design, media, and research suggests that the practical agent stack is expanding from coding assistants into task-specific products. Trending stars indicate attention, not adoption or quality; the snapshot deltas needed to assess longer-run star growth were unavailable.

## Sources and Method

- **Primary source:** [GitHub Trending - daily](https://github.com/trending?since=daily); the supplied signal file `/home/yizhuan/.research/github/daily/github-trending-summary-daily-2026-12-03.signals.json` records the matching daily view's ranks, star gains, total stars, descriptions, languages, and attention scores.
- **Corroboration:** GitHub REST Search API queries for each `name in:name user:owner` returned an exact match for all 10 selected repositories. GitHub REST repository metadata and default-branch commit endpoints confirmed each repository's current language, default branch, and commit; current READMEs were also fetched for the five leading/theme-representative projects (Claude-BugHunter, Superpowers, Firecrawl, Diagram Design, and AutoClip). The configured HTML extraction backend was unavailable, so direct HTML extraction was not used.
- **Method note:** Entries are ordered by the supplied daily Trending `stars_gained` values; the listed rank and score are also from that signal file. All selected entries had `days_trending_30d: 13`; scores combine period gain and persistence, and are not used to replace star-gain ranking. Snapshot `delta_1d`, `delta_7d`, and `delta_30d` values were all null because the star-snapshot source failed (`gh auth login`/`GH_TOKEN` required); no null is treated as zero. GitHub's current REST star count was one higher than the Trending total for `obra/superpowers` and `mvanhorn/last30days-skill`; the report retains the matching-view totals. No prior-window comparison was available, so no Notable Shifts section is claimed.
