# Spec review

Hunt for the holes in a spec gate doc while closing one still costs a sentence. The review reads the doc rather than a diff, and the operational model is what makes it mechanical: unspecified behaviour shows up as a missing transition.

## Dispatch

`list` the feature's tasks, find the doc carrying `gate:spec`, and keep its ref. Then spawn **one subagent** whose prompt is that ref plus the two sections below, copied verbatim. Give it nothing else — a summary of the conversation is what the fresh context exists to avoid. It reads `docs/agents/work-tracker.md` and `get`s the doc itself.

## Hunt for

Walk the operational model before anything else: every entity, every state it can hold, and every event that can arrive while it holds that state. Each of those has one of three answers — a transition, an explicit refusal, or a hole you have just found.

 - **HOLE** — a state and an event with no answer between them; an acceptance criterion no rule produces; a term one section leans on and no section defines.
 - **CONTRADICTION** — two rules that cannot both hold, or a rule the operational model contradicts.
 - **UNTESTABLE** — a numbered rule no single test could fail on, because it is unmeasurable or because it is two rules on one line.
 - **UNOBSERVABLE** — an acceptance criterion naming nothing the user could watch happen.
 - **SCOPE** — behaviour a reader will expect here that no rule covers and Out of scope does not claim.
 - **NIT**

The codebase is out of frame. A finding that names a file, a schema, or a call order belongs to the code design gate — note it there and keep going.

## Report

A numbered list, most severe first. Each finding: its severity, the section and rule number it lands on, and one paragraph giving the concrete scenario the doc cannot answer. What you checked and found sound goes in a separate list at the end, one line each.

## After the report

Findings belong in the doc, not in the chat. Walk them with the user: `update` the body for each one they accept, and say plainly why the rest stand.

The doc is still open, so the walk hands back to the protocol in `README.md` beside this file, which carries the gate from here to resolved.

Then the next gate is the user's to open: ask them to run `/design-code`.
