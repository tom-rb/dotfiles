# Code design gate

Decide how the approved behaviour gets built, before any of it is written. Label: `gate:code-design`.

Read `README.md` beside this file first: it holds the tracker contract, the resume rule, and the approval protocol this gate ends on.

## Design against the code that exists

Read the modules this feature touches before writing a line of the doc. A design written against an imagined codebase is a design the first slice contradicts.

`get` the approved spec gate doc and keep it beside you: every numbered rule in it needs a home here, and every entity in its operational model needs a place to live.

Use `/codebase-design` for the vocabulary — module, interface, depth, seam, adapter — and reach for its `DESIGN-IT-TWICE.md` where the shape of an interface is genuinely open. Work the document out with the user through `/grilling`, one round of questions at a time, and use `/research` when a decision waits on a fact from outside the repo.

## The document

```markdown
## Fitting
<the existing modules this touches, and how it sits against them>

## Files
<every file created or changed, one line each on why it lives there>

## Types & signatures
<code blocks defining the types and the signatures — no implementation bodies.
A human reads these in seconds and says "right" or "wrong".>

## Call stack
<for each main flow: what calls what, top to bottom>

## Test plan
<one line per test: its name and what it asserts, with the spec rule it covers>

## Least confident decisions
<numbered list of the calls most worth challenging now, while changing them is free>
```

**Types & signatures** is where the gate earns its keep: it is the interface, and the interface is what a reader can judge before the implementation exists. Keep it small enough to be read at a glance — where it sprawls, the module underneath is the wrong shape.

**Test plan** names the tests at the seams, not the internals. `/tdd` holds what a good test is and how a seam is agreed; cite the spec rule each test covers, by number, so a reviewer can walk the spec and find the holes.

**Least confident decisions** is not a disclaimer. Each line is an invitation for the user to overrule a call, and it is the cheapest such invitation the feature will ever get.

## Done

The gate is done when every rule in the approved spec is covered by a test in the plan, every file in the Files list appears in the call stack or the test plan, and the user has approved the doc through the protocol in `README.md`.

Then hand off: `/review-code-design` for a fresh-context read of the doc, fix what it finds, and `/plan-slices` for the next gate.
