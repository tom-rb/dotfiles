# Fix branch

Prove the root cause before writing the fix. Label: `gate:diagnosis`.

Read `README.md` beside this file first: it holds the approval protocol this branch ends on. Its tracker rules apply only on escalation.

## Untracked until it escalates

A defect is not a feature. Most fixes are a diagnosis, a change, and a test, and none of that is worth a work item — so this branch creates nothing on the tracker. The diagnosis is written into the chat, and the user approves it there.

It escalates when the repair turns out to be a feature: the root cause is behaviour nobody ever specified, or the fix changes what the system does rather than restoring what it was meant to do. Then, and only then, `create` the feature per `README.md`, `create` the diagnosis as a task under it carrying `gate:diagnosis` with the body already written, resolve it as approved, and hand off to `/grill-spec`.

## Reproduce, then explain

A symptom you can make appear and disappear on demand is a root cause found. A symptom you reasoned your way to is a hypothesis. Get the reproduction down to something short and repeatable first, and let it stay the thing that judges the fix.

Then explain the whole symptom, not the part that is easy to explain. Where the explanation covers four of the five things the user reported, the cause is still upstream of what you found.

## The document

```markdown
## Symptom
<what the user saw, in their words, and what they expected instead>

## Reproduction
<the shortest sequence that triggers it, and how reliably>

## Root cause
<the line, or the decision, that produces the symptom — and why it does>

## Blast radius
<everything else the same cause reaches, found by searching for it>

## Fix approach
<what changes, and the test that is red now and green after>
```

**Blast radius** is searched, never guessed. A cause that produced one visible symptom has rarely produced only one — grep the codebase for the same pattern and list what comes back, including the hits you decide to leave alone so the user can question them.

**Fix approach** names the test first. `/tdd` holds what makes that test real; the bar here is that it fails against today's code for the reason in Root cause.

## Done

The branch is done when the reproduction is a sequence someone else can run, the root cause accounts for every part of the symptom, the blast radius has been searched, and the user has approved the diagnosis through the protocol in `README.md`.

Then hand off: `/implement-loop` builds the fix, starting from the failing test.
