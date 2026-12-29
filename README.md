# Tony Ye · I build AI agents.

I’m a computer science master’s student at Northwestern, looking for a **Summer 2027 engineering internship in the US**. I work on the parts of an agent that decide what it can read, which tools it can use and how someone can check the result.

[Portfolio](https://1235357.github.io/) · [Project map](https://1235357.github.io/#universe) · [Engineering notes](https://1235357.github.io/agent-delivery-handbook/notes/) · [LinkedIn](https://www.linkedin.com/in/tony-zhentong-ye/)

## Python ran without an error. Where did the extra $10 come from?

In one of my Qwen experiments, the model deducted a cost once per row, even when a row represented several items. [Try it with three books](https://1235357.github.io/projects/qwen-tool-call-controller.html#printing-cost). Sell each for $12 and pay $5 to print each copy. The faulty formula shows $31. Counting all three printing charges leaves $21. With one book, the bug disappears.

[![Qwen2.5-3B passed 0 of 7 tasks with prompting alone, 7 of the same 7 with tools and a controller, then 7 of 10 additional tasks.](assets/qwen-results.svg)](https://1235357.github.io/projects/qwen-tool-call-controller.html)

I kept the model fixed and added Python tools and a controller together. One of the original tasks required a refusal. On the new set, every missed case ran without a tool error. [Follow the calculation](https://1235357.github.io/agent-delivery-handbook/notes/qwen-serving-cutover.html#cost-breakdown) · [See the ten-task run](https://1235357.github.io/projects/qwen-tool-call-controller.html#case-state-2)

## Two places where I’d start debugging

**[Agent Continue](https://spartina-technology.github.io/agent-continue/)** · I built the browser scheduler and Windows bridge with coding agents. If a chat stalls, I check whether the scheduler picked it, then look for the request on Windows. [Trace a command](https://1235357.github.io/projects/agent-continue.html) · [Verify a file read](https://spartina-technology.github.io/agent-continue/#ac-steps-title)

**[WeFlow Harness](https://github.com/1235357/weflow-harness)** · I worked on room permissions and search. When the same question gets two answers, I check which messages each person could retrieve before ranking. [Change the reader](https://1235357.github.io/projects/weflow-harness.html) · [Reopen a team task](https://1235357.github.io/weflow-harness/team.html)

[![Nine examples. Check data access and source columns, trace the action, then compare the result with an independent record.](assets/systems-overview.svg)](https://1235357.github.io/#universe)

[Editable diagram](assets/systems-overview.drawio) · [Change the memory budget](https://1235357.github.io/browser-rag/systems-lab.html#sl-cell-strata) · [Compare two reviews](https://1235357.github.io/debate-engine/) · [Check a fiscal year](https://1235357.github.io/browser-rag/inspector.html)

<details>
<summary>Interfaces, technical documentation and video research</summary>

- [Artisk](https://1235357.github.io/projects/artisk-agent-product.html) · I built four React and TypeScript views so each specialist could open the same case history.
- [Spartina Studio](https://1235357.github.io/projects/spartina-studio.html) · I adjusted the lighting and geometry around a phone case’s camera opening. [Turn the case](https://studio.spartina.tech/customize) to see how the reflection moves.
- [Northwestern Forge × Zebra](https://1235357.github.io/projects/zebra-techdocs.html) · Our team reviewed 54 forum questions and separately verified nine documentation issues. In a [separate course project](https://github.com/1235357/cs496-evidence-agent), I explored when a support assistant should ask for a missing fact.
- [OSEF](https://1235357.github.io/projects/osef-video-evidence.html) · In my first-author video study, I rescored 333 fixed NIV predictions. Pooling gained 2.40 percentage points with 16 time bins and lost 3.10 with exact timestamps.

[Universal Email MCP](https://github.com/Spartina-Technology/universal-email-mcp) · [Scheduling simulator](https://1235357.github.io/Interactive-Visual-Scheduler-Simulator/) · [RAG notebook](https://1235357.github.io/browser-rag/notebook.html)

</details>
