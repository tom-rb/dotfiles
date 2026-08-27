# The gates

A **gate** is a decision made before implementation code exists, where changing it costs a sentence instead of a rewrite. Each gate produces one document and stops for the user's approval. Every gate closes before the next opens, and implementation code starts after the last one.

The gates are the files listed below. Read this file first, then the one you are running.

| File             | Gate                            | Label              |
|------------------|---------------------------------|--------------------|
| `ux.md`          | UX — the surface                | `gate:ux`          |
| `spec.md`        | Spec — the behaviour            | `gate:spec`        |
| `code-design.md` | Code design — how it gets built | `gate:code-design` |
| `slices.md`      | Slices — the build order        | `gate:slices`      |
| `fix.md`         | Diagnosis — a defect's cause    | `gate:diagnosis`   |

Which of them a piece of work runs, and in what order, is decided once by `capture-intent`. Each file names its own exits at the end.

## The tracker

Everything the development workflow produces is a work item. A **feature** is an effort. Each gate doc and each slice is a task under it, a gate doc carrying its gate's label. A gate is the one task nobody executes: its body *is* the deliverable, and the user's approval is what carries it to resolved. Mockups, diagrams, and other artifacts that cannot be a body are `attach`ed to the item they belong to.

How this project's tracker names those types, what its states are, how to claim an item, and how to invoke each verb are described in `docs/agents/work-tracker.md` — read it before the first operation. If that file is missing, this project has no tracker yet: stop and ask the user to run `/setup-my-skills`.

## The feature

Before touching anything, find out whether a feature already exists for what is being discussed. `list` the unresolved features and read their titles — the tracker has no text search, so this is a read and a judgement, not a query. If one matches, confirm with the user that it is the same feature before touching it. Then `get` it, `list` its tasks, `get` every resolved gate doc, and continue from the first unresolved gate or the first unresolved slice. Read that gate doc's notes before writing anything: one saying the user agreed means the doc is mid-review, not unwritten — pick up where the notes stop instead of writing it again. An approved gate is redone only when the user asks for it or a later gate invalidates it.

Where none matches, `create` the feature, titled with the feature's name. Its body is two or three sentences: what is being built and for whom. That is all — the gates hold the thinking. Confirm the work is on a feature branch, or ask the user whether the trunk is fine.

Anything decided in chat that a fresh session must know, and that is not in code, in its comments, or in a gate doc, goes on the feature with `add_note`.

## The approval protocol

Every gate ends here. In gates that have a review step, the user's yes authorizes the review, and the doc resolves on the acceptance of the review fixes.

1. `create` the gate doc as a task under the feature, titled `<gate name>: <feature name>`, carrying the gate's label, with its body written in full. The title carries the name, so the body starts at the first section — no heading above it.
2. Present a summary to the user: at most 5–8 bullet decisions, plus the item's ref. The doc itself stays on the tracker rather than in chat.
3. Ask exactly: **"Approve the <gate name> gate, or what should change?"**
4. Agreement is the user clearly saying yes / approve / continue. Anything else is an answer to fold into the body with `update`, then re-ask.
5. On agreement, `add_note` **"Agreed by the user. <gate name> review owed."** and run the review the gate's own file names at its end. Where that gate has no review, the note is **"Agreed by the user."** alone and the doc resolves here — that note is its resolution note.
6. Once the review is walked and its findings are folded in, ask exactly: **"Approve the <gate name> gate with these changes, or what should change?"** Anything but a yes loops as in step 4, re-asked in this wording — the review is spent, so no second one is owed.
7. On that yes, `add_note` **"<gate name> review complete."**, resolve the gate doc, commit, and name the next step. That note is the resolution note, so resolving stays the one `add_note` and the one `update` the tracker asks for.
8. **Backtracking:** where a later gate reveals an approved decision is wrong, stop, `update` that gate doc, **reopen** it — a non-resolved state, `resolution` cleared — and get re-approval before continuing.

## Decisions that outlive the feature

A gate doc is a work item because it is waiting on an approval. A decision that still binds long after the feature ships is documentation, and belongs in the codebase: offer to record it with `domain-modeling`, which owns the project's ADRs and its vocabulary.
