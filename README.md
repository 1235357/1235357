# Tony Ye · AI agents

I’m a computer science master’s student at Northwestern, looking for a **Summer 2027 engineering internship in the US**. I build tools for agents that work across browsers, team chats and local computers.

[Project map](https://1235357.github.io/) · [Engineering Notes](https://1235357.github.io/agent-delivery-handbook/notes/) · [LinkedIn](https://www.linkedin.com/in/tony-zhentong-ye/)

## The tool ran. Why was the bill wrong?

In one of my [Qwen controller tests](https://1235357.github.io/#qwen-tool-call-controller), the model charged a fee once per order. The fee applied to every item. A one-item order would have passed either way.

[![Qwen2.5-3B passed 0 of 7 original tasks unaided, 7 of the same 7 with tools and a controller, then 7 of 10 new tasks. The three incorrect answers had no tool errors.](assets/qwen-results.svg)](https://1235357.github.io/projects/qwen-tool-call-controller.html)

I kept the model fixed and changed the Python tools and controller together. One pass was a correct refusal. [See the task-by-task results](https://1235357.github.io/projects/qwen-tool-call-controller.html#case-state-2) · [Read the calculation](https://1235357.github.io/agent-delivery-handbook/notes/qwen-serving-cutover.html#worked-trace-frozen-qwen25-3b-0-7-7-7)

## Two experiments you can try in a browser

**[Agent Continue](https://spartina-technology.github.io/agent-continue/)** · The browser says “connected,” but Linux has no result. [Trace the command](https://1235357.github.io/#agent-continue). I started the project and worked with coding agents on the Windows bridge and [multi-chat scheduler](https://github.com/Spartina-Technology/agent-continue/blob/main/tests/task-pool-tests.mjs).

**[WeFlow Harness](https://github.com/1235357/weflow-harness)** · The newest file is v3. The team reviewed v2. [Find the reviewed file](https://1235357.github.io/weflow-harness/team.html) or [rebuild a brief after a disconnect](https://1235357.github.io/weflow-harness/reconnect.html). I worked with coding agents on chat permissions and reply recovery. The demos use sample records.

I also co-developed [DebateEngine](https://1235357.github.io/debate-engine/). During my [Artisk internship](https://1235357.github.io/projects/artisk-agent-product.html), I built four React and TypeScript views around one case history.
