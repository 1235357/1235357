# Tony Ye · AI agents

I’m an MS in Computer Science student at Northwestern University (expected June 2028), seeking a **Summer 2027 US engineering internship**. I build runtime gates, retrieval pipelines, and React / TypeScript / WebGL interfaces for AI agents across browsers, team chats, and local machines.

[Portfolio](https://1235357.github.io/) · [3D Project Map](https://1235357.github.io/#universe) · [Engineering Notes](https://1235357.github.io/agent-delivery-handbook/notes/) · [LinkedIn](https://www.linkedin.com/in/tony-zhentong-ye/)

## The tool ran. Why was the bill wrong?

In one of my [Qwen controller tests](https://1235357.github.io/#qwen-tool-call-controller), the model charged a per-item fee once per order. A single-item test case would have passed either way.

[![Qwen2.5-3B passed 0 of 7 original tasks unaided, 7 of the same 7 with tools and a controller, then 7 of 10 new tasks. The three incorrect answers had no tool errors.](assets/qwen-results.svg)](https://1235357.github.io/projects/qwen-tool-call-controller.html)

Keeping `Qwen2.5-3B` frozen and changing the Python tools and controller together raised the original suite from `0/7` to `7/7` (including one required refusal), then `7/10` on held-out tasks. [Task-by-task trace](https://1235357.github.io/projects/qwen-tool-call-controller.html#case-state-2) · [Calculation note](https://1235357.github.io/agent-delivery-handbook/notes/qwen-serving-cutover.html#worked-trace-frozen-qwen25-3b-0-7-7-7)

## Shipped systems & browser replays

[![Nine shipped systems spanning browser and chat surfaces, deterministic evidence and policy gates, and 3D WebGL, video, and heterogeneous GPU serving.](assets/systems-overview.svg)](https://1235357.github.io/)

*Editable diagram: [`assets/systems-overview.drawio`](assets/systems-overview.drawio).*

- **[Agent Continue v6.8.3](https://spartina-technology.github.io/agent-continue/)** · Manifest V3 scheduler (`8` tabs, `3` concurrent slots, `1.2s` same-origin gap) + `26`-tool Windows Bridge with self-healing OpenSSH supervision and L1–L6 diagnostics (`403` stale key vs `423` pause). [Case study](https://1235357.github.io/projects/agent-continue.html) · [Releases](https://github.com/Spartina-Technology/agent-continue/releases)
- **[WeFlow Harness](https://github.com/1235357/weflow-harness)** · Team-chat case handoff with 4-scope RBAC before ranking, pre-send paste-readback checks, and `34` MCP tools (`11` pure-read). [Team console](https://1235357.github.io/weflow-harness/team.html) · [Restart replay](https://1235357.github.io/weflow-harness/reconnect.html)
- **[Financial RAG](https://github.com/1235357/nvidia-financial-rag)** · Python `EvidenceService` + WebGPU PDF inspector matching generated figures to same-row fiscal columns and denominators (`75.84%` GAAP vs `83.69%` non-GAAP). [PDF lab](https://1235357.github.io/browser-rag/inspector.html) · [RAG notebook](https://1235357.github.io/browser-rag/notebook.html)
- **[Northwestern Forge × Zebra v1.2.0](https://1235357.github.io/projects/zebra-techdocs.html)** · `54` forum cases and `9` verified TechDocs findings with our Forge team, paired with my [CS 496 Kleene precondition gate](https://github.com/1235357/cs496-evidence-agent) (`ASK` / `STOP` / `CITE`, `665` stdlib tests).
- **[Spartina Studio](https://1235357.github.io/projects/spartina-studio.html)** · With Yingda Yu and Spartina contributors: Three.js PBR lighting, contact shadows, and camera-rim molds (`PRs #97–#99`), 6-market `BigInt` display pricing (`1,620` tests), and two-way order reconciliation. [Live 3D studio](https://studio.spartina.tech/customize)
- **[OSEF · arXiv v3](https://1235357.github.io/projects/osef-video-evidence.html)** · First-author video temporal grounding study (`arXiv:2607.29401v3`) across `11` benchmarks (`+2.40` to `+6.79` pp via Compatible-Mass pooling; `+2.40` pp under 16-bin rounding vs `−3.10` pp on raw timestamps).
- **More in orbit:** [125B MoE Strata Serving](https://1235357.github.io/projects/heterogeneous-systems.html) (`24 GB` VRAM + `250 GiB` DDR5, `262K` 8-bit KV context) · [Universal Email MCP](https://github.com/Spartina-Technology/universal-email-mcp) · [DebateEngine Lab](https://1235357.github.io/debate-engine/) · [Artisk Internship](https://1235357.github.io/projects/artisk-agent-product.html) · [CPU & Cloud Scheduler Lab](https://1235357.github.io/Interactive-Visual-Scheduler-Simulator/)
