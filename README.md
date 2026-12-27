# Tony Ye · AI agents

I build AI agents that work across browsers, team chats and local tools. I’m a computer science master’s student at Northwestern, looking for a **Summer 2027 engineering internship in the US**.

[Explore my projects](https://1235357.github.io/) · [Engineering notes](https://1235357.github.io/agent-delivery-handbook/notes/) · [LinkedIn](https://www.linkedin.com/in/tony-zhentong-ye/)

## Follow an agent at work

**[Agent Continue](https://1235357.github.io/projects/agent-continue.html) · Run a tool across machines**

A browser says it’s connected. The command never reaches Linux. I started Agent Continue and worked with coding agents on its Windows bridge and [multi-chat scheduler](https://github.com/Spartina-Technology/agent-continue/blob/v6.3.0/tests/task-pool-tests.mjs). [See where a command stopped](https://spartina-technology.github.io/agent-continue/).

**[WeFlow Harness](https://1235357.github.io/projects/weflow-harness.html) · A self-hosted AI assistant for team documents**

I worked on what an agent can read and how to recover a reply after a disconnect. [Run it on one Linux server](https://github.com/1235357/weflow-harness/releases/tag/self-host-v1.0.0). When a pickup notice changes from Thursday to Friday, you can [retrieve the old answer or ask for the latest date](https://github.com/1235357/weflow-harness/blob/main/docs/LOCAL-INBOX.md).

Grass uses this design in private team chats. If the connection drops, would a second attempt send the same message twice? [Compare three receipts](https://1235357.github.io/projects/weflow-harness.html#deployment-replay) using sample data.

**[Qwen Tool Controller](https://1235357.github.io/projects/qwen-tool-call-controller.html) · Check the model’s choice**

I built a Python controller to catch invalid calls before a tool runs. With the model held fixed, the controller passed all seven original tasks. Three of ten new tasks still failed.

**[DebateEngine](https://1235357.github.io/debate-engine/) · Keep the objection**

I co-developed a review system that preserves a dissenting agent’s reasoning alongside the verdict. I built [ReviewReceipt](https://1235357.github.io/projects/debate-engine.html#reviewreceipt-blind) to see whether two reviewers still prefer the same answer when it changes places.

## From a user’s question to a working product

At [Artisk](https://1235357.github.io/projects/artisk-agent-product.html), I built four React and TypeScript views that share one case history. When a specialist takes over, the customer can pick up where they left off.

[Trace a financial answer to its source](https://1235357.github.io/projects/financial-rag.html) · [See why a support agent asks for a software version](https://1235357.github.io/projects/cs496-support-evidence-gate.html)
