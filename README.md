# Tony Ye · I build AI agents.

I'm a computer science master's student at Northwestern, looking for a **Summer 2027 engineering internship in the US**. I work on the parts of an agent that decide what it can read, which tools it can use and how someone can check the result.

[Portfolio](https://1235357.github.io/) · [Project map](https://1235357.github.io/#universe) · [51-Chapter Engineering Notes](https://1235357.github.io/agent-delivery-handbook/notes/) · [Case Labs](https://1235357.github.io/agent-delivery-handbook/cases.html) · [LinkedIn](https://www.linkedin.com/in/tony-zhentong-ye/)

## Python ran without an error. Where did the extra $10 come from?

In one of my Qwen experiments, the model deducted a cost once per row, even when a row represented several items. [Try it with three books](https://1235357.github.io/projects/qwen-tool-call-controller.html#printing-cost). Sell each for $12 and pay $5 to print each copy. The faulty formula shows $31. Counting all three printing charges leaves $21. With one book, the bug disappears.

[![Qwen2.5-3B passed 0 of 7 tasks with prompting alone, 7 of the same 7 with tools and a controller, then 7 of 10 additional tasks.](assets/qwen-results.svg)](https://1235357.github.io/projects/qwen-tool-call-controller.html)

I kept the model fixed and added Python tools and a controller together. One of the original tasks required a refusal. On the new set, every missed case ran without a tool error. [Follow the calculation](https://1235357.github.io/agent-delivery-handbook/notes/qwen-serving-cutover.html#cost-breakdown) · [See the ten-task run](https://1235357.github.io/projects/qwen-tool-call-controller.html#case-state-2)

## Three systems where I'd start debugging

I collaborate on projects in the [Spartina-Technology](https://github.com/Spartina-Technology) GitHub organization. My software engineering internship was at Artisk Inc.

**[Agent Continue v6.8.6](https://spartina-technology.github.io/agent-continue/)** · I built the browser scheduler and Windows bridge with coding agents. If a chat stalls, I check whether the scheduler picked it, then look for the request on Windows. [Inspect the Windows bridge](https://1235357.github.io/projects/agent-continue.html#system-design) · [Compare a rejected key with a pause](https://1235357.github.io/agent-delivery-handbook/notes/agent-continue-blog.html#system-design) · [Verify a file read](https://spartina-technology.github.io/agent-continue/#ac-steps-title)

[![One connected badge, three possible outcomes for the same file request. An old key needs pairing, a pause stays in place, and a successful read returns the expected text.](assets/bridge-read.svg)](https://1235357.github.io/agent-delivery-handbook/notes/agent-continue-blog.html#system-design)

**[WeFlow-Harness](https://github.com/1235357/weflow-harness)** · My public project reproduces selected workflows from Grass, a private deployment. I worked with coding agents on room permissions and reply recovery. If the search ranks every document before checking access, three private memos can fill all three slots. The customer gets an empty list even when the public FAQ has the answer. [See where permissions run](https://1235357.github.io/projects/weflow-harness.html#system-design) · [Change the order of the checks](https://1235357.github.io/agent-delivery-handbook/notes/blog-weflow-harness.html#system-design) · [Reopen a team task](https://1235357.github.io/weflow-harness/team.html)

**[Spartina Studio V28](https://1235357.github.io/projects/spartina-studio.html#sec-compare)** · A visitor can take a painting inspired by a poem and try it on a lock screen or a 3D phone case. The clock and the camera opening cover different parts of the picture. The team also built a virtual museum and a silent cinema. [Try the customizer](https://studio.spartina.tech/customize) · [Inspect the preview and print paths](https://1235357.github.io/projects/spartina-studio.html#system-design)

I worked on the lighting, contact shadows and camera rim. [Move the light without moving the rim](https://1235357.github.io/agent-delivery-handbook/notes/06-evaluation-labels-before-scores.html#camera-rim) to see why a shadow cannot prove the lens clears a desk.

<details>
<summary>My contributions and the playback proposal</summary>

The product is public. The code stays in a private repository. I opened merged PRs #97, #109 and #110 and contributed commits to #98 and #99, which Yingda Yu opened. My open PR #170 (not yet merged) proposes keeping the artwork visible when playback fails, trying once with the sound off and letting the visitor retry. A late response from the previous film must leave the current film alone.

</details>

[![Nine examples. Check data access and source columns, trace the action, then compare the result with an independent record.](assets/systems-overview.svg)](https://1235357.github.io/#universe)

[Editable diagram](assets/systems-overview.drawio) · [Change the memory budget](https://1235357.github.io/browser-rag/systems-lab.html#sl-cell-strata) · [Compare two reviews](https://1235357.github.io/debate-engine/) · [Check a fiscal year](https://1235357.github.io/browser-rag/inspector.html) · [Financial RAG code](https://github.com/1235357/nvidia-financial-rag)

## 51-Chapter Standalone Engineering Notes

Why can a model produce [55 tokens in one second](https://1235357.github.io/agent-delivery-handbook/notes/qwen-serving-cutover.html#system-design) and still leave a reader waiting for half a minute? Follow the question through a busy queue, then free the slot. Each chapter explains the system and the decision behind one failure. [Read the 51 chapters](https://1235357.github.io/agent-delivery-handbook/notes/) · [Try the 7 Case Labs](https://1235357.github.io/agent-delivery-handbook/cases.html)

<details>
<summary>Experience, technical documentation and video research</summary>

- [Artisk Inc. (Summer 2026 SWE Intern)](https://1235357.github.io/projects/artisk-agent-product.html) · I built four React and TypeScript views so each specialist could open the same case history.
- [Northwestern Forge × Zebra v1.2.2](https://1235357.github.io/projects/zebra-techdocs.html) · Our team reviewed 54 forum questions and separately verified nine documentation issues. In a [separate course project](https://github.com/1235357/cs496-evidence-agent), I explored when a support assistant should ask for a missing fact.
- [Universal Email MCP](https://github.com/Spartina-Technology/universal-email-mcp) · Local stdio (9 tools) and cloud HTTP (27 tools) mail engine with RFC 8058 one-click unsubscribe headers on outreach mail, IMAP recovery clearing resolved errors, and rolling 7-day caps.
- [OSEF](https://1235357.github.io/projects/osef-video-evidence.html) ([arXiv v3](https://arxiv.org/abs/2607.29401v3)) · In my first-author video study, I rescored 333 fixed NIV predictions. Pooling gained 2.40 percentage points with 16 time bins and lost 3.10 with exact timestamps.

[Scheduling simulator](https://1235357.github.io/Interactive-Visual-Scheduler-Simulator/) · [RAG notebook](https://1235357.github.io/browser-rag/notebook.html)

</details>
