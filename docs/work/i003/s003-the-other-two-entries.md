---
title: The other two entries — the UX gate and the fix branch
state: closed
resolution: done
---

Adds the two entry branches that are not the technical-feature default. After
this slice all five branches of the route exist and nothing routes into the old
skill.

## Delivers

- `pi/skills/setup-my-skills/gates/ux.md` — Users & context · Screens ·
  Interactions · Visible states (empty, loading, error) · Out of scope. Leans on
  `prototype` for the mockups. Names both exits: `grill-spec`, or straight to
  `design-code` where the change is pure UI with no new behaviour.
- `pi/skills/grill-ux/SKILL.md` — shim, `disable-model-invocation: true`.
- `pi/skills/setup-my-skills/gates/fix.md` — Symptom · Reproduction · Root cause
  · Blast radius · Fix approach. A fix is untracked until it escalates; on
  escalation it hands to `grill-spec`.
- `pi/skills/diagnose-defect/SKILL.md` — shim, `disable-model-invocation: true`.
- `capture-intent` starts routing to all five branches.

## Out of scope

The reviewers, the `implement-loop` rewire, `setup-my-skills` step 2, and
deleting `ways-of-working`.

## Proof

Read `gates/ux.md`, `gates/fix.md`, the two shims, then `capture-intent` again
for the routing table. Check that the success metric and the announcement blog
post from the old Gate 1 are gone, and that no gate doc restates the
when-to-skip rule that `capture-intent` owns.

## Notes

- 2026-08-24 — built. `pi/skills/setup-my-skills/gates/ux.md` and `gates/fix.md`, plus the `grill-ux` and `diagnose-defect` shims. `capture-intent` now routes all five branches and its description names the defect case. The gates `README.md` file table gained both rows and a line saying the route is decided once, by `capture-intent`. `ux.md` names both exits and points at `/prototype` for the mockups rather than restating them; `fix.md` creates nothing until it escalates, and names `/implement-loop` — the accepted dead end that closes in `i003/s004`. The success metric and the announcement blog post from the old Gate 1 are not carried over.
