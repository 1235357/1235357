# Zhentong (Tony) Ye

I build AI applications and the interfaces people use to check them. In [Agent Continue](https://1235357.github.io/#agent-continue), you can trace where a command stopped. In my [financial report reader](https://1235357.github.io/#nvidia-rag), you can follow a number back to its row and year.

I study computer science at Northwestern University (MS, June 2028). I'm looking for a **Summer 2027 US internship** in applied AI, full-stack development or forward deployed engineering.

[Visual Résumé](https://1235357.github.io/) · [3D Knowledge Universe](https://1235357.github.io/#universe) · [51-Chapter Engineering Notes](https://1235357.github.io/agent-delivery-handbook/notes/) · [7 Case Labs](https://1235357.github.io/agent-delivery-handbook/cases.html) · [LinkedIn](https://www.linkedin.com/in/tony-zhentong-ye/)

## Selected work

- **[Agent Continue](https://1235357.github.io/projects/agent-continue.html)** · I started the browser extension and worked with coding agents on the Windows bridge to trace where commands stop across 26 MCP tools. Yingda Yu built the [v6.3.0](https://github.com/Spartina-Technology/agent-continue/tree/v6.3.0) multi-chat scheduler (up to eight chats per profile, three concurrent dispatches, 1.2s per-origin spacing); shipped through [v6.6.1](https://github.com/Spartina-Technology/agent-continue/releases/tag/v6.6.1) with the opt-in Browser Resource Governor across Bridge/CLI/MCP/Logs UI, unattended onboarding, and a fail-closed CLI pause guard. [Trace a pause](https://spartina-technology.github.io/agent-continue/)
- **[WeFlow-Harness](https://1235357.github.io/projects/weflow-harness.html)** · A private training date can displace a public shipping estimate in search. Building on WeFlow by Yingda Yu and Spartina contributors, I added role checks before combining results. [Switch roles in the browser lab](https://1235357.github.io/weflow-harness/).
- **[Spartina Studio](https://1235357.github.io/projects/spartina-studio.html)** · Custom hardware previews need to match the real mold before anyone places an order. Collaborated with Yingda Yu and the Spartina Technology team across PRs `#97`–`#99` on Three.js physically based lighting, soft contact shadows, parametric camera-rim geometry, smooth rotation, empty-state fallbacks, and separated viewer vs. mold checks. [Live 3D Studio](https://studio.spartina.tech/customize)
- **[Financial RAG](https://1235357.github.io/projects/financial-rag.html)** · Summaries of financial filings are hard to audit when a ratio looks off. I built a Python retrieval API and a browser-native WebGPU PDF inspector so every quoted figure links directly back to its page, fiscal column heading, denominator rows (`75.84%` vs `83.69%`), and exact character span. [WebGPU PDF Lab](https://1235357.github.io/browser-rag/inspector.html)
- **[OSEF · arXiv v3](https://1235357.github.io/projects/osef-video-evidence.html)** · Video-QA benchmarks can reward models that guess without finding the right clip. In this first-author preprint (`arXiv:2607.29401v3`), I audited 11 video sources, introduced Compatible-Mass overlap pooling (`+2.40` to `+6.79` percentage points across four cohorts), and showed how 16-bin timestamp rounding gives `+2.40` points while raw timestamps reverse the same predictions to `−3.10`. [arXiv v3](https://arxiv.org/abs/2607.29401v3)
- **[Northwestern Forge × Zebra](https://1235357.github.io/projects/zebra-techdocs.html)** · Our Forge team reviewed 54 curated forum cases (+ three historical references) and verified nine separate findings against Zebra TechDocs, then scaled the `v1.0.1` [public archive & harness](https://1235357.github.io/zebra-public-site-archive/) (Chrome extension pending store review, Firefox package) to a 682-thread developer-forum census and 102 live TechDocs merge conflicts. I built a [separate CS 496 prototype](https://1235357.github.io/projects/cs496-support-evidence-gate.html) to ask for a missing device version before suggesting a fix.

## Interactive browser labs

Every live lab below runs directly on `github.io` with inspectable inputs and zero backend setup:

- **[Agent Continue](https://spartina-technology.github.io/agent-continue/)** — Cross-browser automation extension (`v6.6.1`), Browser Resource Governor, privacy boundary, and 26-tool local bridge guide.
- **[WeFlow-Harness 5-Stage Lab](https://1235357.github.io/weflow-harness/)** — Follow a sample request from room selection to approval.
- **[WebGPU PDF Evidence Lab](https://1235357.github.io/browser-rag/inspector.html)** — Trace financial numbers to exact PDF cells and spans ([Systems Lab](https://1235357.github.io/browser-rag/systems-lab.html) · [RAG Notebook](https://1235357.github.io/browser-rag/notebook.html)).
- **[Zebra TechDocs Public Archive](https://1235357.github.io/zebra-public-site-archive/)** — Version-checked documentation archive (`v1.0.1`: 682-thread census, 102 live merge conflicts, 54 curated Forge cases, and 9 separately verified findings).
- **[DebateEngine & ReviewReceipt](https://1235357.github.io/debate-engine/)** — The web demo runs one round of critique. ReviewReceipt separately compares votes when the answer order changes ([Case Study](https://1235357.github.io/projects/debate-engine.html)).
- **[CPU & Cloud Task-Graph Scheduler Simulator](https://1235357.github.io/Interactive-Visual-Scheduler-Simulator/)** — Live side-by-side simulator for CPU schedulers (FCFS, SJF, Round Robin, Priority, MLFQ) and cloud DAG scheduling (HEFT).
- **[7 Engineering Case Labs](https://1235357.github.io/agent-delivery-handbook/cases.html)** & **[51-Chapter Engineering Notes](https://1235357.github.io/agent-delivery-handbook/notes/)** — Engineering observations, reproducible examples and interactive simulations.

## More in orbit

- **[Artisk Inc.](https://1235357.github.io/projects/artisk-agent-product.html)** · Summer 2026 Software Engineering Intern. Built four React and TypeScript specialist views that preserve structured case history across handoffs, alongside 41 team architecture and citation checks.
- **[Heterogeneous 125B MoE Serving](https://1235357.github.io/projects/heterogeneous-systems.html)** · With Yingda Yu, placed hot 125B Mixture-of-Experts weights in a 24 GB GPU and cold weights in 250 GiB DDR5 with 8-bit key-value caching, holding a 262K standby context behind a three-tier failover bus and zero-token worktree checks.
- **Additional case studies:** [NewsPulse](https://1235357.github.io/projects/newspulse-cs310.html) · [LLaVA-GI](https://1235357.github.io/projects/llava-gi.html) · [Lead Qualification & Fail-Closed Email Ops](https://1235357.github.io/projects/wku-overseas-lead-qualification.html)
