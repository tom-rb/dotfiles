---
name: review-code-design
description: Review an approved code design gate doc against the spec it implements, from a fresh context.
disable-model-invocation: true
---

Count the coverage between the two approved docs while the design is still prose. Every numbered rule in the spec has to land somewhere in the code design, and this review is where that gets counted rather than assumed.

## Dispatch

`list` the feature's tasks and keep two refs: the doc carrying `gate:spec` and the doc carrying `gate:code-design`. Then spawn **one subagent** whose prompt is those two refs plus the two sections below, copied verbatim. Give it nothing else — a summary of the conversation is what the fresh context exists to avoid. It reads `docs/agents/work-tracker.md`, `get`s both docs, and reads the modules the Files section names, because a design is judged against the code that exists.

## Hunt for

Walk the spec's numbered rules in order and find each one's test in the test plan. A rule with nowhere to land is the finding this review exists for.

 - **UNCOVERED** — a numbered spec rule no test in the test plan cites; an entity in the operational model with no type to live in.
 - **MISFIT** — the design contradicts the code that is there: a function called with a shape it does not have, a module assumed deeper than it is, a file placed where this codebase puts something else.
 - **LEAK** — an interface exposing what its callers should not have to know: a signature carrying the callee's internals, a type whose fields only one branch ever reads. `/codebase-design` holds the vocabulary for judging this.
 - **ORPHAN** — a file in Files that no call stack and no test reaches; a test in the plan asserting against internals instead of a seam.
 - **UNDERSTATED** — a call worth the user's challenge that Least confident decisions does not list.
 - **NIT**

## Report

A numbered list, most severe first. Each finding: its severity, the section and the spec rule number it lands on, and one paragraph giving the concrete case — the rule that reaches no test, the call that will not compile, the caller that has to know too much. What you checked and found sound goes in a separate list at the end, one line each.

## After the report

Findings belong in the doc, not in the chat. Walk them with the user: `update` the body for each one they accept, and say plainly why the rest stand. Where a finding lands on the spec instead of the design, that gate reopens — the backtracking rule in `docs/agents/gates/README.md` says how. The design doc was approved, so once its body changes, re-run the approval ask there before moving on.

Then hand off: `/plan-slices` for the next gate.
