# Zhentong (Tony) Ye

I build AI applications and the interfaces people use to check them. In [Agent Continue](https://1235357.github.io/#agent-continue), you can trace where a command stopped. In my [financial report reader](https://1235357.github.io/#nvidia-rag), you can follow a number back to its row and year.

I study computer science at Northwestern University (MS, June 2028). I'm looking for a **Summer 2027 US internship** in applied AI, full-stack development or forward deployed engineering.

[Visual Résumé](https://1235357.github.io/) · [3D Knowledge Universe](https://1235357.github.io/#universe) · [51-Chapter Engineering Notes](https://1235357.github.io/agent-delivery-handbook/notes/) · [7 Case Labs](https://1235357.github.io/agent-delivery-handbook/cases.html) · [LinkedIn](https://www.linkedin.com/in/tony-zhentong-ye/)

## Selected work

- **[Agent Continue](https://1235357.github.io/projects/agent-continue.html)** · Long browser agent sessions stall mid-task and hide which hop failed. I created and maintain a cross-browser extension for ChatGPT (including OpenAI Your Dot), Gemini, and Claude plus a Windows/Linux SSH and MCP bridge with a six-step health check (`L1–L6`) that separates HTTP `403`, `423`, and SSH errors. [Docs & Overview](https://spartina-technology.github.io/agent-continue/) · [Releases](https://github.com/Spartina-Technology/agent-continue/releases)
- **[WeFlow-Harness](https://1235357.github.io/projects/weflow-harness.html)** · Search over team chat archives can leak private rooms if permissions are checked too late. Built on Apache-2.0 WeFlow by Yingda Yu and Spartina contributors, I added SQLite role-based access filtering before ranking, syntax-tree merge checks for code edits, and a five-stage browser sandbox. [5-Stage Lab](https://1235357.github.io/weflow-harness/)
- **[Spartina Studio](https://1235357.github.io/projects/spartina-studio.html)** · Custom hardware previews need to match the real mold before anyone places an order. Collaborated with Yingda Yu and the Spartina Technology team across PRs `#97`–`#99` on Three.js physically based lighting, soft contact shadows, parametric camera-rim geometry, smooth rotation, empty-state fallbacks, and separated viewer vs. mold checks. [Live 3D Studio](https://studio.spartina.tech/customize)
- **[Financial RAG](https://1235357.github.io/projects/financial-rag.html)** · Summaries of financial filings are hard to audit when a ratio looks off. I built a Python retrieval API and a browser-native WebGPU PDF inspector so every quoted figure links directly back to its page, fiscal column heading, denominator rows (`75.84%` vs `83.69%`), and exact character span. [WebGPU PDF Lab](https://1235357.github.io/browser-rag/inspector.html)
- **[OSEF · arXiv v3](https://1235357.github.io/projects/osef-video-evidence.html)** · Video-QA benchmarks can reward models that guess without finding the right clip. In this first-author preprint (`arXiv:2607.29401v3`), I audited 11 video sources, introduced Compatible-Mass overlap pooling (`+2.40` to `+6.79` percentage points across four cohorts), and showed how 16-bin timestamp rounding gives `+2.40` points while raw timestamps reverse the same predictions to `−3.10`. [arXiv v3](https://arxiv.org/abs/2607.29401v3)
- **[Northwestern Forge × Zebra](https://1235357.github.io/projects/zebra-techdocs.html)** · Support answers fail when an assistant ignores device or OS version limits. With our Forge team (Dec 2026), I reviewed 54 developer forum questions and verified nine TechDocs findings, then independently built a [three-valued precondition gate](https://1235357.github.io/projects/cs496-support-evidence-gate.html) (`ASK`, `STOP`, `CITE`) with offline JSON receipts. [Public Research Archive](https://1235357.github.io/zebra-public-site-archive/)

## Interactive browser labs

Every live lab below runs directly on `github.io` with inspectable inputs and zero backend setup:

- **[Agent Continue](https://spartina-technology.github.io/agent-continue/)** — Cross-browser automation extension, privacy boundary, and 26-tool local bridge guide.
- **[WeFlow-Harness 5-Stage Lab](https://1235357.github.io/weflow-harness/)** — Interactive walkthrough of pre-ranking access control, hybrid search, and syntax-tree merge checks.
- **[WebGPU PDF Evidence Lab](https://1235357.github.io/browser-rag/inspector.html)** — Trace financial numbers to exact PDF cells and spans ([Systems Lab](https://1235357.github.io/browser-rag/systems-lab.html) · [RAG Notebook](https://1235357.github.io/browser-rag/notebook.html)).
- **[Zebra TechDocs Public Archive](https://1235357.github.io/zebra-public-site-archive/)** — Version-checked documentation findings from 54 public developer forum threads.
- **[DebateEngine & ReviewReceipt](https://1235357.github.io/debate-engine/)** — Multi-role structured critique that emits a verifiable review receipt ([Case Study](https://1235357.github.io/projects/debate-engine.html)).
- **[CPU & Cloud Task-Graph Scheduler Simulator](https://1235357.github.io/Interactive-Visual-Scheduler-Simulator/)** — Live side-by-side simulator for CPU schedulers (FCFS, SJF, Round Robin, Priority, MLFQ) and cloud DAG scheduling (HEFT).
- **[7 Engineering Case Labs](https://1235357.github.io/agent-delivery-handbook/cases.html)** & **[51-Chapter Engineering Notes](https://1235357.github.io/agent-delivery-handbook/notes/)** — Walk-throughs of real production bugs, safety gates, and visual delivery receipts.

## More in orbit

- **[Artisk Inc.](https://1235357.github.io/projects/artisk-agent-product.html)** · Summer 2026 Software Engineering Intern. Built four React and TypeScript specialist views that preserve structured case history across handoffs, alongside 41 team architecture and citation checks.
- **[Heterogeneous 125B MoE Serving](https://1235357.github.io/projects/heterogeneous-systems.html)** · With Yingda Yu, placed hot 125B Mixture-of-Experts weights in a 24 GB GPU and cold weights in 250 GiB DDR5 with 8-bit key-value caching, holding a 262K standby context behind a three-tier failover bus and zero-token worktree checks.
- **Additional case studies:** [NewsPulse](https://1235357.github.io/projects/newspulse-cs310.html) · [LLaVA-GI](https://1235357.github.io/projects/llava-gi.html) · [Lead Qualification & Fail-Closed Email Ops](https://1235357.github.io/projects/wku-overseas-lead-qualification.html)
