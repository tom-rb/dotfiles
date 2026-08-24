---
title: Ways-of-working redesign — one flow, one skill per step
state: closed
resolution: done
---

Replace the `ways-of-working` monolith with a routed flow of single-purpose skills: an intent router, three entry branches, four gate docs, two fresh-context reviewers, and an implement loop. This item is the high-level design only — the skill prose is not written yet.

Rendered diagram: `docs/work/i003/assets/m001-flow.html`

## The route

```
intent ─┬─ trivial tweak ................ do it, no gates
        ├─ too big / foggy .............. /wayfinder
        ├─ new user-facing feature ...... /grill-ux ──▸ UX gate doc + mockups ──┬─▸ /grill-spec
        │                                                                       └─▸ /design-code   (pure UI: no new behaviour)
        ├─ new technical feature ........ /grill-spec ─▸ spec gate doc
        └─ defect ....................... /diagnose-defect ─▸ diagnosis ─▸ implement loop
                                                            └─ escalates ─▸ /grill-spec

spec gate doc ─▸ /review-specs ─▸ fix ─▸ /design-code ─▸ code design gate doc
              ─▸ /review-code-design ─▸ fix ─▸ /plan-slices ─▸ slice plan gate doc
              ─▸ /implement-loop  (per slice: write ▸ review ▸ fix ▸ prove ▸ approve)
```

## The skills

| Skill                 | Invocation                 | Role                                                                      |
|-----------------------|----------------------------|---------------------------------------------------------------------------|
| `capture-intent`      | model-invoked              | The only always-loaded description. Classifies the intent, resumes or creates the feature, routes. |
| `grill-ux`            | user-invoked               | UX gate. Mockups plus the UX doc.                                          |
| `grill-spec`          | user-invoked               | Spec gate. Behaviour only.                                                 |
| `review-specs`        | user-invoked               | Fresh-context subagent review of the spec doc.                             |
| `design-code`         | user-invoked               | Code design gate.                                                          |
| `review-code-design`  | user-invoked               | Fresh-context subagent review of the code design doc.                      |
| `plan-slices`         | user-invoked               | Slice plan gate. Creates the slice items in build order.                   |
| `implement-loop`      | user-invoked               | Drives write ▸ review ▸ fix per slice, budget-aware.                       |
| `diagnose-defect`     | user-invoked               | Fix branch. Root cause before code.                                        |

`capture-intent` carries a description; every other skill sets `disable-model-invocation: true` and costs nothing until typed.

Already-model-invoked helpers the steps lean on: `grilling` (every gate), `domain-modeling` (spec gate), `prototype` (UX mockups), `codebase-design` (code design gate), `tdd` (the loop), `research` (any gate needing outside facts).

Deleted: `ways-of-working`. Its content redistributes into the step docs and `docs/agents/gates/`. Kept as-is, outside the main line: `refine-specs`, `wayfinder`.

## Disclosure: docs, not skill-to-skill calls

A skill with `disable-model-invocation: true` cannot be reached by another skill — the harness blocks the call at the tool boundary, and naming it in a body does not change that. So the authoritative text of each step lives in a plain repo file that any agent may read by path:

```
docs/agents/gates/          ← the shared protocol (approval, resume, tracker contract, compact-at-boundary)
  ux.md  spec.md  code-design.md  slices.md  fix.md
```

Each step skill is a thin shim pointing at its file. `capture-intent` points at the file for the branch it picked. One source of truth, zero context load, no accidental entry into the middle of the flow.

`setup-my-skills` gains a step 2 that installs `docs/agents/gates/` into the target project.

## Gate docs

Each is a `gate` task under the feature. Approval is its resolution. One `gate` type; the kind rides on the slug and on a label.

| Gate        | Skill          | Label              | Sections                                                                                     |
|-------------|----------------|--------------------|----------------------------------------------------------------------------------------------|
| UX          | `grill-ux`     | `gate:ux`          | Users & context · Screens · Interactions · Visible states (empty, loading, error) · Out of scope |
| Spec        | `grill-spec`   | `gate:spec`        | Problem · Operational model · Rules & invariants · Acceptance criteria · External constraints · Out of scope |
| Code design | `design-code`  | `gate:code-design` | Fit · Files · Types & signatures · Call stack · Test plan · Least confident decisions          |
| Slices      | `plan-slices`  | `gate:slices`      | One line per slice in build order, slice 1 the tracer bullet                                   |
| Diagnosis   | `diagnose-defect` | `gate:diagnosis` | Symptom · Reproduction · Root cause · Blast radius · Fix approach                              |

**Operational model** — the entities the feature touches, the states each can be in, and what moves them. It is what makes `review-specs` mechanical: an unspecified behaviour shows up as a missing transition. Rules & invariants sit beside it as numbered, independently checkable statements, each mappable to a test. Scenarios are downstream and belong in the code design's test plan.

**Dropped from the old Gate 1:** the success metric and the announcement blog post. A feature with a real business number puts it on the feature item's body.

## Tracker changes

- Labels table: `gate:1` … `gate:4` become `gate:ux`, `gate:spec`, `gate:code-design`, `gate:slices`, `gate:diagnosis`. Word labels also retire the anchored-grep gotcha that `gate:1` vs `gate:10` forced.
- Types table: the `Asked for by` column names the new skills; no new type. A fix is untracked until it escalates.

## Ownership of the cross-cutting rules

Every rule lives where it bites, once.

- **When to skip the gates** — `capture-intent` alone. It is the only place the decision is made; the step docs run after routing and cannot act on it.
- **Approval protocol, resume rule, tracker contract** — `docs/agents/gates/` root, read by every step. Note: compact at every boundary rule is dropped since it's harness specific and have not been proved useful yet.
- **Keep diffs reviewable** — `plan-slices`. It is a slicing rule.
- **Real tests only** — `implement-loop`. It is a loop rule.

## Behaviour of `capture-intent`

- Model-invoked, so it fires on its own when a task smells like a feature or a defect to diagnose.
- Runs the resume rule first: lists unresolved efforts, asks whether this is the same feature, and only then creates a new one.
- Creates the `feature` effort for the branches that need tracking. The fix branch creates nothing until it escalates.
- On an ambiguous intent, asks one classifying question and routes on the answer.

## The loop

`implement-loop` keeps its rate-limit budgeting and its orchestrator shape, with one change: its reviewer reads the approved spec and code design docs, so "does this slice match its spec" is checkable instead of a vibe. That is the leverage the whole flow buys.

## Notes

- 2026-08-23 — designed in a `/grilling` session; frontier closed. Skill prose deliberately not written.
- 2026-08-23 — sliced in a `/grilling` session into `i003/s001`..`i003/s004`, in build order. Decisions the slicing settled, none of them in the body above:
  - The master copy of the gate docs ships as `pi/skills/setup-my-skills/gates/`, beside `backends/` and the registry. `setup-my-skills` step 2 renders it into a project as `docs/agents/gates/`. This repo's own copy is an output of that step, never the source.
  - `ways-of-working` gets `disable-model-invocation: true` in `s001` and is deleted in `s004`. Two live model-invoked routers is the hazard; a typed-only fallback during the gap is not.
  - The five `gate:*` label rows all land in `s001`, in both the registry and this repo's rendered `docs/agents/work-tracker.md`.
  - `s002` (main line) before `s003` (UX and fix branches), because both of `s003`'s branches converge into `s002`'s gates.
  - Proof of a slice is the user's read, listed file by file at the end of each slice. Nothing here is reachable by `make lint`, which is shellcheck over `*.sh`.
- 2026-08-24 — shipped. All four slices closed. The flow is `capture-intent`
  routing into `docs/agents/gates/`, five gate files, three gate skills plus the
  fix branch, two fresh-context reviewers, and `implement-loop` driving the
  slices against the approved docs. `setup-my-skills` installs it into a
  project. `ways-of-working` is gone.
