---
name: implement-loop
description: Instruct an orchestrator agent to drive an Implement > Review > Fix loop of available tasks.
disable-model-invocation: true
---

You are acting as an orchestrator.

## The approved docs

Before the first task, collect what the work was planned against and keep the refs beside you. Where the tasks are slices of a feature, that is its approved spec gate doc and its approved code design gate doc — `list` the feature's tasks and `get` both. Where it is a single fix, it is the diagnosis the user approved in the chat.

Every implementer and every reviewer you spawn is given those refs, and that is the leverage the whole flow buys: "does this slice match its spec" becomes a question with an answer, checked against numbered rules and agreed signatures instead of a vibe.

## How many tasks one implementer takes

An implementer keeps its context across every task you send it, so the question at the end of each one is whether it still has room for another.

Assess, on the `<subagent_tokens>` in the implementer's completion notification — that reading is its context window usage:

 - Start every implementer with **one** task.
 - Under **100k** when that task finishes → send it a second.
 - Under **160k** when the second finishes → send it a third.
 - Anything else retires it, and the next task goes to a fresh implementer.

Three tasks is the ceiling, whatever the reading says.

Spawn implementers **in the background**: the usage footer rides on the completion notification, and a foreground agent's never reaches you. Send a retained implementer its next task with `SendMessage`, so it keeps the context it just built.


## The loop

0. Use /rate-limit-status to get a baseline.
1. Spin a background subagent to implement the next task, giving it the task's body, the refs above, and the test protocols established in its description document.
2. When it finishes, check the limit for budget and the notification for room. With both, send the same implementer its next task. With the room missing, retire it.
3. Once 2 tasks are implemented, check for the budget again then spin a reviewer subagent for the tasks delivered, giving it the same refs. It checks each task against the spec rules that task claimed and against the code design's signatures and test plan, and hunts bugs and unseen branches in tests.
4. Check the budget. Give the findings to an implementer — the one that delivered them where the reading still leaves it room, a fresh one otherwise.
5. After the hardening is done, commit the work.
6. Check the budget again. With enough limit, proceed with a new task implementation from step 1, using a fresh implementer if the last one was retired. Keep checking the limit between every step, spawning/giving tasks/retiring the implementer and spawning a fresh reviewer every 2 completed tasks until all tasks are done.

*Budget rule*: When the budget is tight, don't ask questions nor wait for the user's input. Just sleep per instructions and keep running the loop until completion.

*Real tests only*: every test this loop keeps fails against the pre-change code for the reason it names. A red test goes green by changing the code under it — a test edited, skipped, or weakened into passing tests nothing, and the loop reports it as still red.

*Feature completion*: when implementing slices of a feature in the development workflow, after the last slice resolves, the feature is built: `add_note` what shipped and resolve the feature. Resolving every task under it does not resolve the feature.

## Final report

Include a table with the implementers used, the number of tokens each task took and how long. Include also a list of the reviewers and their used tokens and time.
