# Wisp design

The rules behind the main window. The notch (`src/mini.css`) and the iPhone app (`ios/`) still have
their own styles; when they change, they move towards this file. The values themselves live in
`:root` of `src/styles.css`, which is the source of truth.

## Idea

Wisp answers one question first: does anybody need me? The characters are the decoration, everything
around them stays quiet.

## Hierarchy

- **Lead cards**: whoever failed (`bad`), waits for Erik (`you`, `new`) or works (`run`), in that
  order. Large character, tinted surface when it failed or waits.
- **Quiet rows**: everyone else. Small character, name, one line, state. No surface until hover.
- **Inspector**: the selected item, on the right from 1020 px up, a drawer at the bottom below that.
  It never covers the list. One primary button; the log fills the height that is left.

`LEAD` in `src/main.ts` decides who is a lead. The order is the DOM order, never CSS `order`, so
reading order and what is on screen agree.

## Colour

- Surfaces are near-black with a slight violet tint: `--side` (frame, inspector), `--bg` (content),
  `--panel` (cards), `--panel-2` (selected, buttons), `--field` (inputs), `--well` (logs).
- `--accent` means "act here" or "selected". Never decoration.
- `--ok`, `--warn`, `--bad` and the `.s-*` text colours belong to states only.
  `--bad-surface` and `--warn-surface` are for lead cards.
- No new hex values in rules: add a token or use one. Characters and engine tags are the exception.

## Type

The system font. 12 px for details, 13 for body and controls, 15 for section titles, 16 for lead
names, 18 for the inspector's title. Sentence case, no upper-case labels with letter spacing. Numbers
that change use `tabular-nums`.

## Shape and spacing

- Radii: `--r-s` (8) controls, `--r-m` (12) rows and panels, `--r-l` (16) lead cards.
- Separate with space and surface first, with a border only where something is edited or scrolls.
- States are coloured text, not filled pills.

## Motion

Only the characters move on their own. Everything else changes colour in 150 ms at most.
`prefers-reduced-motion` turns the hop off.

## Copy

Czech, the way people talk, no dashes as punctuation. An error says what happened, and what to do when
there is something to do.
