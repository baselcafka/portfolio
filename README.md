# Basel Roby — portfolio shell

A draft. Every word on the page is a placeholder: nothing here names a client,
a number or a result, because none of that has been written yet.

## What it is

One page built as a laptop. Closed, you see a shut machine. Open it and the
screen carries a photo slot, today's date, a live Cairo clock and a "hello"
with a Tap button. Tap splits the screen into four squares, CV, Brand,
Projects and Strengths, and each one opens a panel.

English opens first, Arabic is one tap away, and the choice survives a reload.
`?lang=ar` opens straight into Arabic.

## Files

- `index.html` — the markup for the machine and the screen
- `styles.css` — all styling, with the fonts embedded so nothing loads from a CDN
- `site.js` — three.js, the copy, the 3D scene and the app logic in one file
- `README.md` — this

## Editing the copy

Every string on the page lives in one object at the top of `site.js` (`content`),
keyed by language. Adding a project is a data change; the markup does not move.

## Placeholders

Bracketed and deliberately empty. Replace them when the real copy arrives.

## Local preview

Open `index.html` directly, or run `python3 -m http.server` in this folder.

## Known gaps

- The "hello" is set in Caveat, which stands in for the iOS Hello letterforms.
  Apple's own script is not available to license.
- The photo is a placeholder ring.
- The keyboard deck under the screen is a hint, not a detailed model.
