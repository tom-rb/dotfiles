---
title: The leverage — reviewers read the approved docs, and the flow installs
state: closed
resolution: done
---

The payoff the whole redesign buys: "does this slice match its spec" becomes
checkable instead of a vibe. Also the slice where the old skill goes away and a
fresh project can install the flow.

## Delivers

- `pi/skills/review-code-design/SKILL.md` — fresh-context subagent review of the
  code design gate doc.
- `pi/skills/review-specs/SKILL.md` rewired to read the approved spec gate doc
  rather than a diff range.
- `claude/skills/implement-loop/SKILL.md` — its reviewer reads the approved spec
  and code design docs. Keeps its rate-limit budgeting and orchestrator shape.
  Owns the real-tests-only rule; it is a loop rule.
- `pi/skills/setup-my-skills/SKILL.md` gains step 2: install
  `gates/` into the target project as `docs/agents/gates/`.
- Delete `pi/skills/ways-of-working/SKILL.md`. Its content is by now
  redistributed. `refine-specs` and `wayfinder` stay untouched, outside the main
  line.
- Install this repo's own `docs/agents/gates/` by running the new step 2 against
  it.

`install_claude.sh` dies when a skill name ships from both `claude/skills` and
`pi/skills`, so check the new names against both directories before writing
them.

## Out of scope

Nothing. This slice closes `i003`.

## Proof

Read the two reviewer skills, the `implement-loop` diff, and step 2 of
`setup-my-skills`. Confirm each cross-cutting rule appears exactly once:
when-to-skip in `capture-intent`, approval and resume and tracker contract in
the gates `README.md`, reviewable diffs in `gates/slices.md`, real tests only in
`implement-loop`. Then confirm `docs/agents/gates/` landed in this repo and that
no file still refers to `ways-of-working` or to `gate:1`..`gate:4`.

## Notes

- 2026-08-24 — built. `pi/skills/review-code-design/SKILL.md` written and
  `pi/skills/review-specs/SKILL.md` rewritten: both dispatch one subagent whose
  prompt is the gate doc refs plus the hunt list and report format verbatim,
  then fold accepted findings into the doc and re-ask the approval.
  `claude/skills/implement-loop/SKILL.md` gained an "approved docs" preamble
  handing the spec and code design refs to every implementer and reviewer, and
  owns real-tests-only. `setup-my-skills` gained step 2 — read what is there,
  check the hand-offs resolve to installed skills, copy `gates/` unchanged,
  carry any `gate:*` rename from step 1. `ways-of-working` deleted;
  `docs/agents/gates/` installed here by running step 2 against this repo.
  `refine-specs` and `wayfinder` untouched. Only `docs/work/` still names
  `ways-of-working` or `gate:1`..`gate:4`, as the history it is.
