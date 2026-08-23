---
title: The main line — code design and slice plan gates
state: closed
resolution: done
---

Completes the default path. After this slice a technical feature runs intent ▸
spec ▸ code design ▸ slice plan without touching the old skill.

## Delivers

- `pi/skills/setup-my-skills/gates/code-design.md` — Fit · Files · Types &
  signatures · Call stack · Test plan · Least confident decisions.
- `pi/skills/design-code/SKILL.md` — shim, `disable-model-invocation: true`.
- `pi/skills/setup-my-skills/gates/slices.md` — one line per slice in build
  order, slice 1 the tracer bullet. Owns the keep-diffs-reviewable rule; it is
  a slicing rule and lives nowhere else.
- `pi/skills/plan-slices/SKILL.md` — shim, `disable-model-invocation: true`.

Built before the UX and fix branches because both converge into these gates —
building them first would mean building two paths that dead-end.

## Out of scope

The UX and fix branches. The reviewers, including the `review-specs` rewire.

## Proof

Read `gates/code-design.md`, `gates/slices.md`, then the two shims. Check that
`gates/slices.md` states the reviewable-diff rule and that no other gate doc
repeats it.

## Notes

- 2026-08-23 — built. `pi/skills/setup-my-skills/gates/code-design.md` and `gates/slices.md`, plus the `design-code` and `plan-slices` shims. The gates `README.md` file table gained both rows. `gates/slices.md` owns the keep-diffs-reviewable rule; no other gate doc mentions it. `code-design.md` ends by naming `/review-code-design`, which does not exist until `i003/s004` — the same accepted dead end `s001` left on `grill-spec`.
