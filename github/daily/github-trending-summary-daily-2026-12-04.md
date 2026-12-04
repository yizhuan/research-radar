# GitHub Trending Summary - Daily - 2026-12-04

## Snapshot

| Field | Value |
| --- | --- |
| Snapshot time (UTC) | 2026-12-04 13:25 UTC |
| Scope | Daily |
| Date range | 2026-12-04 through 2026-12-04 |
| Ranking basis | GitHub Trending daily star gains, corroborated by a same-day recapture; snapshot deltas unavailable |

## Headline

The daily board is led by agent-development tooling: mattpocock/skills gained 743 stars, followed by OpenWorker (+291), Cursor plugins (+279), and OpenUI (+222). A direct recapture of GitHub Trending reproduced the same 10 repositories, source ranks, and window gains; only one repository overlaps yesterday’s signal.

## Top Repositories

1. **[mattpocock/skills](https://github.com/mattpocock/skills) - Composable, cross-agent skills for practical engineering workflows, including requirement discovery and project documentation.**

  **Language:** Shell | **Stars gained in window:** +743 | **Total stars:** 339,016 | **GitHub rank:** #1 | **Why notable:** Skills gained the most stars in today’s view, putting adaptable agent workflow packages ahead of the rest of the field.

2. **[andrewyng/openworker](https://github.com/andrewyng/openworker) - An open-source desktop AI coworker and harness SDK for research and work across local files and connected tools.**

  **Language:** Python | **Stars gained in window:** +291 | **Total stars:** 20,203 | **GitHub rank:** #4 | **Why notable:** Its 291-star daily gain is second on the gain-ranked list; its approval-gated actions and local/cloud model options show a move toward controllable desktop agents.

  **Caveat:** The README describes the desktop app as open beta; Windows builds are not yet code-signed.

3. **[cursor/plugins](https://github.com/cursor/plugins) - Cursor’s official catalogue of standalone plugins for developer tools, productivity apps, and integrations.**

  **Language:** TypeScript | **Stars gained in window:** +279 | **Total stars:** 21,527 | **GitHub rank:** #8 | **Why notable:** The 279-star daily figure ranks third by gain; it has appeared on the project’s Trending snapshots on 14 of the last 30 days, indicating persistence rather than a one-day spike.

4. **[thesysdev/openui](https://github.com/thesysdev/openui) - An open, framework-agnostic generative UI framework built around a compact streaming language and component-driven rendering.**

  **Language:** TypeScript | **Stars gained in window:** +222 | **Total stars:** 16,779 | **GitHub rank:** #3 | **Why notable:** Its 222-star gain places streaming, model-generated interfaces among the day’s leading themes; its README documents runtimes for React, Vue, Svelte, and Angular.

5. **[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) - An agentic finance-research application that routes questions through specialist equity, macro, quantitative, and risk workflows.**

  **Language:** TypeScript | **Stars gained in window:** +212 | **Total stars:** 124,778 | **GitHub rank:** #10 | **Why notable:** The 212-star gain is a domain-specific counterpoint to general coding-agent infrastructure; the README emphasizes specialist agents and sourced figures.

6. **[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) - An MCP server and CLI that let coding agents inspect and automate Chrome, including debugging, network inspection, and performance tracing.**

  **Language:** TypeScript | **Stars gained in window:** +156 | **Total stars:** 60,462 | **GitHub rank:** #9 | **Why notable:** Its 156-star gain and 14 Trending days in the last 30 place browser control and debugging among sustained agent-tooling interests.

  **Caveat:** The project warns that MCP clients can inspect and modify browser data; avoid exposing sensitive browser sessions.

7. **[ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) - A lightweight container runtime for running Linux distributions natively on Android and Linux.**

  **Language:** Kotlin | **Stars gained in window:** +134 | **Total stars:** 2,907 | **GitHub rank:** #6 | **Why notable:** Its 134-star gain supplies a systems-level counterpoint to the agent-heavy leaders: developer attention also reached mobile/Linux runtime tooling.

8. **[Infisical/infisical](https://github.com/Infisical/infisical) - An open-source platform for secrets, certificates, access management, and AI-agent security.**

  **Language:** TypeScript | **Stars gained in window:** +102 | **Total stars:** 31,119 | **GitHub rank:** #7 | **Why notable:** The 102-star gain points to security and access controls as supporting infrastructure for software and AI-agent workflows.

9. **[bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) - The official Bitcoin Core integration and staging tree.**

  **Language:** C++ | **Stars gained in window:** +47 | **Total stars:** 90,887 | **GitHub rank:** #2 | **Why notable:** The repository ranked #2 on GitHub’s displayed daily list despite a comparatively modest 47-star gain; this is a mature core-infrastructure counterpoint, not a sudden growth leader.

## Trending Technologies and Themes

- **Reusable agent skills and plugin ecosystems:** Reusable skills and installable plugins are gaining attention as a practical way to package agent workflows across tools; mattpocock/skills leads by daily stars gained, while Cursor’s official plugin catalogue is a sustained entry.
- **Controllable agents and tool access:** OpenWorker combines desktop execution with approvals and model choice; Chrome DevTools MCP connects agents to a live browser; Infisical addresses secrets and access. Together they point to operational controls and tool access around agents, not just model prompting.
- **Generative interfaces:** OpenUI’s streaming component language and Cursor’s plugin ecosystem show interest in interfaces and integrations that let agent outputs become usable product workflows.
- **Specialist agent applications:** TradingAgents is a concrete finance-research application, with specialist equity, macro, quantitative, and risk roles rather than a general-purpose coding assistant.
- **Systems and mature core software remain visible:** Droidspaces and Bitcoin Core show that the list is not purely about AI: a mobile/Linux runtime and a mature core infrastructure repository also drew attention.
- **Languages:** TypeScript 5/9; Shell, Python, Kotlin, and C++ 1/9 each among the nine reported repositories.

## Notable Shifts

Compared with the 2026-12-03 daily signal (16 entries), today has 10 entries: one repeat, cursor/plugins, and nine entrants; 15 previous entries are absent. cursor/plugins moved from GitHub source rank #5 to #8, while its displayed daily-gain figure rose from 232 to 279 (+47 between observations). That difference is not an independently measured daily growth rate. The roster changed substantially; cursor/plugins appeared in 14 of the last 30 daily snapshots, which does not imply consecutive presence.

## Takeaway

Attention is strongest around packaging agent capabilities into reusable skills, plugins, desktop harnesses, and browser integrations. OpenUI adds a clear generative-interface signal, while finance research and systems projects provide domain and infrastructure counterpoints. Treat stars as attention rather than a measure of quality; the available evidence does not include independent 1/7/30-day star deltas.

## Sources and Method

- **Primary source:** GitHub Trending daily: https://github.com/trending?since=daily (same-day direct recapture matched all 10 repositories, source ranks, and gains).
- **Corroboration:** Current default-branch commits checked via public Git smart-protocol HEAD refs. GitHub Search/REST unavailable (HTTP 403 unauthenticated rate limit); `gh` lacked valid credentials.
- **Method note:** Window gains are from GitHub’s “stars today” values; current totals are from the direct recapture. Local 1/7/30-day star deltas were unavailable because GitHub CLI authentication failed. Comparison figures are changes between the 2026-12-03 and 2026-12-04 signal observations, not independently measured daily gains. One course/curriculum-style Trending entry was excluded.
