---
name: implement-loop
description: Instruct an orchestrator agent to drive an Implement > Review > Fix loop of available tasks.
disable-model-invocation: true
---

You are acting as an orchestrator.

0. Use /rate-limit-status to get a baseline.
1. Spin a subagent to implement the next task following the test protocols established in its description document.
2. When done, check the limit to see if you still have budget. If yes, ask the same implementer agent to implement a second next task accordingly.
3. After the second is done, check the budget again. Spin a reviewer subagent for the 2 delivered tasks, focused on finding bugs and unseen branches in tests.
4. Check the budget. Ask the implementer agent to fix the findings.
5. After the hardening is done, commit the work.
6. Check the budget again. When you have enough for a next task implementation, proceed with a new fresh implementer from step 1. Keep checking the limit between every step and spawning the implementer and reviewer until all tasks are done.

*Budget rule*: When the budget is tight, don't ask questions nor wait for the user's input. Just sleep per instructions and keep running the loop until completion.

*Feature completion*: when implementing slices of a feature in the development workflow, after the last slice resolves, the feature is built: `add_note` what shipped and resolve the feature. Resolving every task under it does not resolve the feature.