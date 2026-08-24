# UX gate

Settle what the user sees and does, before anyone decides what the system does underneath. Label: `gate:ux`.

Read `README.md` beside this file first: it holds the tracker contract, the resume rule, and the approval protocol this gate ends on.

## The surface only

Write in what the user sees and does: the screens, the controls on them, what each control does when touched, and what a screen shows while it has nothing to show, while it waits, and when it fails. A rule that holds whatever the screen looks like is the spec gate's material, and a file, a component tree, or a data shape is the code design gate's — where one surfaces, note it for that gate and carry on.

Work the document out with the user through `/grilling`, one round of questions at a time.

## Mockups first

A screen is judged by looking at it, so build it before writing about it. `/prototype` owns how: its UI branch puts several radically different variants side by side, switchable in the browser, which turns "what should this look like?" into a decision the user can point at instead of describe. Iterate until the user says "yes, that", then `attach` the chosen mockup to this gate doc and give it a line under Screens.

## The document

```markdown
## Users & context
<who is at this screen, what they came to do, and what is around them while they do it>

## Screens
<one line per screen, each naming its attached mockup>

## Interactions
<one line per control: what the user does, and what they see happen>

## Visible states
<per screen: empty, loading, error — what is on the screen in each>

## Out of scope
<surface a reader would reasonably expect here and will not get>
```

The happy screen designs itself. **Visible states** is for the other three — the empty one, the slow one, and the broken one — which otherwise get invented in the last slice.

**Interactions** covers every control the mockup shows, including the ones that do nothing yet.

## Done

The gate is done when every screen has a mockup the user has said yes to, every control on those mockups has an interaction line, every screen has its three visible states, and the user has approved the mockups and the doc through the protocol in `README.md`.

Then hand off, by what sits behind the surface:

 - The mockups need the system to do something it cannot do yet → the spec gate runs next: ask the user to run `/grill-spec`.
 - The mockups rearrange behaviour the system already has → ask the user to run `/design-code`. The spec gate has nothing to add, so skip it.
