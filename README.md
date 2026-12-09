# Portfolio — Basel Roby

Copywriting portfolio, live at <https://baselcafka.github.io/portfolio/>

`index.html` is the whole site. The CSS, the JavaScript, the 3D scene and the
fonts are all inline, so there is no build step and no other file to load.

## What it does

- The room starts dark, with a hanging bulb. Drag the cord down and the light
  comes on.
- A cursor walks to the monitor and clicks it. The screen wakes with a greeting
  and a TAP button.
- TAP opens four tiles: CV, Brand, Projects, Strengths. Each one opens its own
  page inside the monitor, with a way back.
- The switch at the top toggles English and Arabic, and the choice is
  remembered on the next visit.

## Editing the words

All the copy lives in one block near the top of the script inside
`index.html` (search for `window.SITE`). Each language has its own `strings`
object, and the four tiles sit under `tiles`, each with a label, a caption and
its own `items`. Placeholder lines are the ones in square brackets.

## Status

The copy is real, not placeholder. The only numbers on the page are the
TikTok follower and like counts, dated 9 December 2026. No clients,
customers, orders or testimonials are claimed anywhere.
