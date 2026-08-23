---
title: Tracer — a typed request routes to an approved spec gate doc
state: closed
resolution: done
---

The tracer bullet. One branch of the route, wired end to end: an intent is
classified, resumed or created, and carried to a spec gate doc that the user
approves. Every other branch stays absent.

## Delivers

- `pi/skills/capture-intent/SKILL.md` — the only always-loaded description.
  Classifies the intent, runs the resume rule, creates the `feature` effort,
  routes. Owns the when-to-skip-the-gates rule; no other file states it.
- `pi/skills/setup-my-skills/gates/README.md` — the shared protocol: approval,
  resume, tracker contract. Read by every step. The compact-at-every-boundary
  rule is dropped, not carried over.
- `pi/skills/setup-my-skills/gates/spec.md` — the spec gate: Problem ·
  Operational model · Rules & invariants · Acceptance criteria · External
  constraints · Out of scope.
- `pi/skills/grill-spec/SKILL.md` — a thin shim pointing at `gates/spec.md`,
  `disable-model-invocation: true`.
- The label and type tables, in both places that hold them:
  `pi/skills/setup-my-skills/types-and-labels-registry.md` and this repo's
  `docs/agents/work-tracker.md`. All five `gate:*` labels land here at once —
  the vocabulary is closed, and rewriting the table once per slice invites
  drift between the registry and the rendered copy. The `Asked for by` column
  names the new skills.
- `pi/skills/ways-of-working/SKILL.md` gains `disable-model-invocation: true`.
  It stays reachable by hand for the gates not yet migrated, but stops
  competing with `capture-intent` for the same trigger.

## Out of scope

The UX, code design, slices, and fix gates. The reviewers. The
`implement-loop` rewire. Deleting `ways-of-working`.

`grill-spec` ends by naming the next step even though it does not exist yet.
That dead end closes in `i003/s002`.

## Proof

Read, in this order: the gates `README.md`, `gates/spec.md`,
`capture-intent/SKILL.md`, the `grill-spec` shim, then the two tracker tables.
There is no automated check on any of it — `make lint` runs shellcheck over
`*.sh` and never sees these files.

## Notes

- 2026-08-23 — built. `pi/skills/setup-my-skills/gates/README.md` and `gates/spec.md`, `pi/skills/capture-intent/SKILL.md`, `pi/skills/grill-spec/SKILL.md`; the label and type tables in `pi/skills/setup-my-skills/types-and-labels-registry.md` and `docs/agents/work-tracker.md` now read `development workflow` and the five word labels; `ways-of-working` is typed-only. The `Asked for by` column names the flow rather than one skill, because `capture-intent` and the gate skills share the three types — noted in both tables.
