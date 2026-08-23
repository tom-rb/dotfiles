---
name: capture-intent
description: Classify an incoming request and route it into the development workflow — a feature, a foggy idea, or a trivial edit — resuming any task already on the work tracker. Use before starting work that adds behaviour or touches several files.
---

Every request that adds behaviour goes through the development workflow. This skill decides whether this one does, which branch it enters, and whether it belongs to a feature that already exists.

## 1. Skip, or run the workflow?

Do the task and stop reading when any of these hold:

 - Trivial edit: a rename, a typo, a copy change, a style tweak, a small config edit.
 - The user asks for the fast version — "just vibe it", "quick and dirty", "no process".
 - The user says the code is throwaway or pure prototyping.

Everything else runs the workflow: it creates or changes several files, adds an endpoint, a table, or a screen, or produces a diff the user would hate to review all at once (roughly 100+ lines).

On the fence, ask once: "This looks big enough for a proper development workflow — run it, or do you want the fast version?" Respect the answer.
## 2. Classify

| The request is                                         | Branch                                            |
|--------------------------------------------------------|---------------------------------------------------|
| a foggy idea, too big for one session to hold          | Tell the user to run `/wayfinder`, and stop here. |
| a feature — new behaviour the user will be able to see | The spec gate: `docs/agents/gates/spec.md`.       |

Where the request reads as more than one of these, ask one classifying question and route on the answer.

## 3. Enter the branch

Read `docs/agents/gates/README.md`, run its resume rule to find or `create` the feature, then read the gate file the table named and follow it.

If `docs/agents/gates/` is missing, this project has not installed the flow: stop and ask the user to run `/setup-my-skills`.
