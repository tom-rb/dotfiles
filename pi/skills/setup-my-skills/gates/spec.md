# Spec gate

Pin down what the system does, before anyone decides how to build it. Label: `gate:spec`.

Read `README.md` beside this file first: it holds the tracker contract, the resume rule, and the approval protocol this gate ends on.

## Behaviour only

The spec is written in the vocabulary of the domain: the things the user has, the states they can be in, and the rules that hold over them. Files, schemas, endpoints, and call order are the code design gate's material — where one surfaces, note it for that gate and carry on.

Work the document out with the user through `/grilling`, one round of questions at a time. Reach for `/domain-modeling` when a term is doing too much work and needs pinning down, and for `/research` when a decision waits on a fact from outside the repo.

## The document

```markdown
## Problem
<what breaks today and for whom, in the words of whoever has the problem>

## Operational model
<the entities this feature touches, the states each one can be in, and the events that move it between them>

## Rules & invariants
<numbered statements that hold at all times, each independently checkable>

## Acceptance criteria
<what the user can observe once this works, one line each>

## External constraints
<third-party APIs, rate limits, regulations — or "none">

## Out of scope
<behaviour a reader would reasonably expect here and will not get>
```

**Operational model** is what makes the review mechanical: unspecified behaviour shows up as a missing transition. Walk every entity, every state it can hold, and every event that can arrive while it holds that state — the answer to one of those is a transition, an explicit refusal, or a hole you have just found.

**Rules & invariants** sit beside it as numbered lines, each one mappable to a single test. Numbered, because the code design's test plan and every later review may cite them by number.

A **scenario** — this input, that outcome — is downstream of the model and belongs to the code design's test plan. Here, write the rule the scenario would exercise.

## Done

The gate is agreed when every state in the operational model has every arriving event accounted for, every rule is numbered and testable, and the user has said yes through the protocol in `README.md`.

That yes authorizes the review, not the resolution. Read `spec-review.md` beside this file and follow it: the doc gets a fresh-context read while it is still open, what it finds is fixed in place, and the review file ends by resolving the gate.
