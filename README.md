# Tony Ye · I build AI agents.

I'm a computer science master's student at Northwestern, looking for a **Summer 2027 engineering internship in the US**. I work on the parts of an agent that decide what it can read, which tools it can use and how someone can check the result.

[Portfolio](https://1235357.github.io/) · [Project map](https://1235357.github.io/#universe) · [51-Chapter Engineering Notes](https://1235357.github.io/agent-delivery-handbook/notes/) · [Case Labs](https://1235357.github.io/agent-delivery-handbook/cases.html) · [LinkedIn](https://www.linkedin.com/in/tony-zhentong-ye/)

## Python ran without an error. Where did the extra $10 come from?

In one of my Qwen experiments, the model deducted a cost once per row, even when a row represented several items. [Try it with three books](https://1235357.github.io/projects/qwen-tool-call-controller.html#printing-cost). Sell each for $12 and pay $5 to print each copy. The faulty formula shows $31. Counting all three printing charges leaves $21. With one book, the bug disappears.

[![Qwen2.5-3B passed 0 of 7 tasks with prompting alone, 7 of the same 7 with tools and a controller, then 7 of 10 additional tasks.](assets/qwen-results.svg)](https://1235357.github.io/projects/qwen-tool-call-controller.html)

I kept the model fixed and added Python tools and a controller together. One of the original tasks required a refusal. On the new set, every missed case ran without a tool error. [Follow the calculation](https://1235357.github.io/agent-delivery-handbook/notes/qwen-serving-cutover.html#cost-breakdown) · [See the ten-task run](https://1235357.github.io/projects/qwen-tool-call-controller.html#case-state-2)

## Three systems where I'd start debugging

*Note: Agent Continue v6.8.6, WeFlow-Harness, Spartina Studio V28, and Universal Email MCP are open-source and collaborative projects under the [`Spartina-Technology`](https://github.com/Spartina-Technology) GitHub organization (project contributions, not employment).*

**[Agent Continue v6.8.6](https://spartina-technology.github.io/agent-continue/)** · Open-source project under the `Spartina-Technology` GitHub organization (project contribution, not employment). I built the browser scheduler and Windows bridge with coding agents (`v6.8.5` pre-write unknown guard, `v6.8.6` no-composer TDZ fix and zero-PII telemetry, Gemini approval deadlock fix, and final MCP rejection code after one retry). If a chat stalls, I check whether the scheduler picked it, then look for the request on Windows. [Trace a command](https://1235357.github.io/projects/agent-continue.html) · [Verify a file read](https://spartina-technology.github.io/agent-continue/#ac-steps-title)

**[WeFlow-Harness (Grass R42)](https://github.com/1235357/weflow-harness)** · Open-source and collaborative project under the `Spartina-Technology` GitHub organization (project contribution, not employment). I worked on room permissions, operator guards, the append-only DAG + SQLite FTS5 memory ledger with `PreparedContext` compaction, and the Grass R42 open-source resilience port in `asset_router_cb.py` (fail-closed `0600` owner-only byte-copy asset routing, 3-state local vision circuit breaker, single-retry MCP `404` discovery, and bounded poller backoff). With collaborators in the `Spartina-Technology` GitHub organization, Forge R42 also shipped visual-first console de-noising (`-80%` text noise), `0` raw ports behind a same-origin `/api/wb/` proxy, and `493` frontend plus `1,521` backend tests. When the same question gets two answers, I check which messages each person could retrieve before ranking. [Change the reader](https://1235357.github.io/projects/weflow-harness.html) · [Reopen a team task](https://1235357.github.io/weflow-harness/team.html)

**[Spartina Studio V28](https://1235357.github.io/projects/spartina-studio.html)** · Collaborative open-source project under the `Spartina-Technology` GitHub organization (project contribution, not employment). Maintainers and contributors in the `Spartina-Technology` organization run the live cross-disciplinary V28 platform: a 21-model 3D Customizer with live 2D/3D camera-cutout avoidance, poetry art-to-product depth lockscreens, a 20-room Virtual Museum, and 48fps Silent Cinema. My verified contributions are PRs #97, #109-#110, commits in #98-#99, and open PR #170 (not yet merged): merged work spans Three.js PBR lighting, contact shadows, camera-rim geometry, GEO/SEO E2E, and 2-shard Playwright CI, while open PR #170 proposes an R26 silent-cinema playback state machine that holds key art on rejection, tries one muted fallback, exposes explicit retry, and discards stale async completions. [Live V28 Studio](https://studio.spartina.tech/) · [Turn the 3D case](https://studio.spartina.tech/customize)

[![Nine examples. Check data access and source columns, trace the action, then compare the result with an independent record.](assets/systems-overview.svg)](https://1235357.github.io/#universe)

[Editable diagram](assets/systems-overview.drawio) · [Change the memory budget](https://1235357.github.io/browser-rag/systems-lab.html#sl-cell-strata) · [Compare two reviews](https://1235357.github.io/debate-engine/) · [Check a fiscal year](https://1235357.github.io/browser-rag/inspector.html) · [Financial RAG code](https://github.com/1235357/nvidia-financial-rag)

## 51-Chapter Standalone Engineering Notes

Every chapter in my engineering notes follows a `ChapterBrief` contract so a reader can open any page cold. Each chapter starts with plain-English context, a visual flow, a short glossary, and the design trade-offs before showing the trace or code. [Read the 51 chapters](https://1235357.github.io/agent-delivery-handbook/notes/) · [Try the 7 Case Labs](https://1235357.github.io/agent-delivery-handbook/cases.html)

<details>
<summary>Experience, technical documentation and video research</summary>

- [Artisk Inc. (Summer 2026 SWE Intern)](https://1235357.github.io/projects/artisk-agent-product.html) · I built four React and TypeScript views so each specialist could open the same case history.
- [Northwestern Forge × Zebra v1.2.2](https://1235357.github.io/projects/zebra-techdocs.html) · Our team reviewed 54 forum questions and separately verified nine documentation issues. In a [separate course project](https://github.com/1235357/cs496-evidence-agent), I explored when a support assistant should ask for a missing fact.
- [Universal Email MCP](https://github.com/Spartina-Technology/universal-email-mcp) · Open-source collaborative project under the `Spartina-Technology` GitHub organization (project contribution, not employment). Local stdio (9 tools) and cloud HTTP (27 tools) mail engine with RFC 8058 one-click unsubscribe headers on outreach mail, IMAP recovery clearing resolved errors, and rolling 7-day caps.
- [OSEF](https://1235357.github.io/projects/osef-video-evidence.html) ([arXiv v3](https://arxiv.org/abs/2607.29401v3)) · In my first-author video study, I rescored 333 fixed NIV predictions. Pooling gained 2.40 percentage points with 16 time bins and lost 3.10 with exact timestamps.

[Scheduling simulator](https://1235357.github.io/Interactive-Visual-Scheduler-Simulator/) · [RAG notebook](https://1235357.github.io/browser-rag/notebook.html)

</details>
