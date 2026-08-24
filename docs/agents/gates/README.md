# The gates

A **gate** is a decision made before implementation code exists, where changing it costs a sentence instead of a rewrite. Each gate produces one document and stops for the user's approval. Every gate closes before the next opens, and implementation code starts after the last one.

The files beside this one are the gates. Read this file first, then the one you are running.

| File             | Gate                            | Label              |
|------------------|---------------------------------|--------------------|
| `ux.md`          | UX — the surface                | `gate:ux`          |
| `spec.md`        | Spec — the behaviour            | `gate:spec`        |
| `code-design.md` | Code design — how it gets built | `gate:code-design` |
| `slices.md`      | Slices — the build order        | `gate:slices`      |
| `fix.md`         | Diagnosis — a defect's cause    | `gate:diagnosis`   |

Which of them a piece of work runs, and in what order, is decided once by `capture-intent`. Each file names its own exits at the end.

## The tracker

Everything the development workflow produces is a work item. A **feature** is an effort. Each gate doc and each slice is a task under it, a gate doc carrying its gate's label. A gate is the one task nobody executes: its body *is* the deliverable, and the user's approval *is* its resolution. Mockups, diagrams, and other artifacts that cannot be a body are `attach`ed to the item they belong to.

How this project's tracker names those types, what its states are, how to claim an item, and how to invoke each verb are described in `docs/agents/work-tracker.md` — read it before the first operation. If that file is missing, this project has no tracker yet: stop and ask the user to run `/setup-my-skills`.

## The feature

Before touching anything, find out whether a feature already exists for what is being discussed. `list` the unresolved features and read their titles — the tracker has no text search, so this is a read and a judgement, not a query. If one matches, confirm with the user that it is the same feature before touching it. Then `get` it, `list` its tasks, `get` every resolved gate doc, and continue from the first unresolved gate or the first unresolved slice. An approved gate is redone only when the user asks for it or a later gate invalidates it.

Where none matches, `create` the feature, titled with the feature's name. Its body is two or three sentences: what is being built and for whom. That is all — the gates hold the thinking, and the feature is what they hang off. Confirm the work is on a feature branch, or ask the user whether the trunk is fine.

Anything decided in chat that a fresh session must know, and that is not in code, in its comments, or in a gate doc, goes on the feature with `add_note`.

## The approval protocol

Every gate ends here.

1. `create` the gate doc as a task under the feature, titled `<gate name>: <feature name>`, carrying the gate's label, with its body written in full. The title carries the name, so the body starts at the first section — no heading above it.
2. Present a summary to the user: at most 5–8 bullet decisions, plus the item's ref. The doc itself stays on the tracker rather than in chat.
3. Ask exactly: **"Approve the <gate name> gate, or what should change?"**
4. Approval is the user clearly saying yes / approve / continue. Anything else is an answer to fold into the body with `update`, then re-ask.
5. On approval, resolve the gate doc, commit, and name the next step.
6. **Backtracking:** where a later gate reveals an approved decision is wrong, stop, `update` that gate doc, **reopen** it — a non-resolved state, `resolution` cleared — and get re-approval before continuing.

## Decisions that outlive the feature

A gate doc is a work item because it is waiting on an approval. A decision that still binds long after the feature ships is documentation, and belongs in the codebase: offer to record it with `domain-modeling`, which owns the project's ADRs and its vocabulary.
