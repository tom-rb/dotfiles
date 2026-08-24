# Slice plan gate

Cut the approved design into vertical slices, each one a thing that runs. Label: `gate:slices`.

Read `README.md` beside this file first: it holds the tracker contract, the resume rule, and the approval protocol this gate ends on.

## Vertical slices

A slice is a **tracer bullet**: it crosses every layer the feature touches and ends in something the user can run and watch work.

 - **Slice 1** proves the path exists — a hardcoded response, a stubbed screen, wired end to end. It does almost nothing, and it runs.
 - **Slice 2** replaces the stubs with the real logic for the single happy path.
 - **Slice 3 onward** adds one capability each — a rule from the spec, an error case, an edge case, polish — every one ending in a working, testable state.

Build in this shape and every wrong assumption surfaces right when it is made. Build horizontally instead — all of the schema, then all of the services, then all of the API, then the screen — and nothing is testable until the last slice, when they all arrive at once.

`get` the approved spec and code design gate docs and cut against them: every numbered rule and every test in the test plan lands in exactly one slice, and the plan says which.

## Keep diffs reviewable

Size each slice by what a human will actually sit down and read. Where a slice is growing past that, cut it in two — this gate is the last moment that cut is free.

## The document

The body is the plan: one line per slice, in build order, each naming what runs once it lands.

```markdown
1. Tracer — <what runs end to end, however hardcoded>
2. <slice title> — <what runs once it lands>
3. ...
```

## Creating the slices

Only after approval, `create` the slices under the feature, **one after another in plan order**. Creation order is build order, because `list` returns it — so the next slice to build is the first unresolved slice `list` gives back, and nothing has to cross-reference the plan.

Each slice's body says what it delivers, what it deliberately leaves out, and how the user will see it work.

## Done

The gate is done when every rule and every test in the approved docs lands in a slice and the user has approved the plan through the protocol in `README.md`.

Hand off: planning is done. Ask the user to invoke `/implement-loop` in a fresh session.

