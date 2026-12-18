---
name: rogo-design
description: Lakshman's calm finance-workspace design system (from the /rogo prototype on lakzh7.art) - warm greys, one deep green, Libre Baskerville for voice and Inter for work, smooth shadow rings instead of borders, frosted glass agent orbs, Felix the lead-agent orb with a beret, flat pixel loading bars, and quiet motion. Use when building or restyling a dashboard, inbox, agent/AI-ops screen, or any product UI that should look and move like Rogo, or when the user says "Rogo style", "make it look like the Rogo page", "use my design system", or mentions Felix or agent orbs.
---

# Rogo design system

A quiet, editorial workspace look for dense product UI: a white canvas, warm greys, and one deep green that only signals state. Motion explains change and never shows off.

Before writing any UI, read `references/tokens.css` (paste it in, then build on its classes) and `references/patterns.md` (the recipes for each screen type). For an agents or AI-ops screen, also use `references/Felix.jsx`.

## The rules

1. **Quiet by default.** White `#fff` canvas, warm greys, one accent: green `#2f5d50`. Amber `#a8742a` means "needs you". Colour appears only to show state. Selection is not a state to paint green: show it with a lift, a white halo, or ink text.
2. **Serif for voice, sans for work.** Page titles, section titles and big numbers use Libre Baskerville at weight 400. Everything you read or act on uses Inter. Use sentence case everywhere. Numbers that change get `font-variant-numeric: tabular-nums`.
3. **Short copy.** One line of explanation at most. No eyebrows, no marketing lines, no exclamation marks. Use labels like "Runs today", not "Total Executions".
4. **Rings, not borders.** A raised surface is `border: 0` plus an `--ssr-*` shadow, and every shadow ends in a 1px `rgba(0,0,0,.06)` ring. Never put a border and a shadow on the same element. Flat panels (KPI tiles, inset boxes) get a `--rg-line` border and no shadow.
5. **Motion explains change, and calmly.**
   - Opening content fades in (200ms, opacity only). Never use a card that grows out of the row, a scale pop, or a ghost element.
   - Moving between levels (menu → submenu) glides: the chosen row slides into place and the rest rides along. Nothing fades out and back in.
   - Entrances rise 10px over 450ms with `cubic-bezier(.2,.8,.2,1)`. Popovers spring with `cubic-bezier(.3,1.35,.5,1)`.
   - Nothing loops unless it is live, and every loop stops under `prefers-reduced-motion`.
6. **Flat, not 3D.** Progress bars and loaders are flat: no bevels, inner shadows, gloss or liquid fills. The only glassy objects are the agent orbs and Felix.
7. **Status is never colour alone.** Every pill has a dot *and* a label.
8. **Fictional data.** Demo firms, people and numbers are invented. Never use real company or person names as sample data.

## Workflow

1. Paste the tokens and base classes from `references/tokens.css` and scope them under one root class (the original uses `.rg-app`).
2. Pick the matching recipe in `references/patterns.md`: dashboard home, inbox and detail, agents ecosystem, menus, charts, pixel loading bar, mobile.
3. Build with the scale in this file: spacing 4/8/12/16/24, radii 8 (buttons, rows), 12 (cards), 14 (menus), 99 (pills).
4. Check it at 1440px and 390px. On phones:
   - add a bottom tab bar;
   - turn menus into bottom sheets mounted at the app root;
   - set inputs to 16px so iOS doesn't zoom;
   - make sure nothing scrolls sideways.
5. Before you call it done, run the checklist below.

## Type scale

| Use | Font | Size / line |
|---|---|---|
| Page title | Serif 400 | 37 / 48 |
| Detail title | Serif 400 | 35 / 44 |
| Section title | Serif 400 | 23 / 32 |
| Card title, dialog | Serif 400 | 21 / 29 |
| KPI number | Serif 400, tabular | 24 / 33 |
| Row / card name | Sans 600 | 14 / 20 |
| Body | Sans 400, `#626262` | 13–14 / 18–20 |
| Meta, labels | Sans 400/500/600 | 12 / 17 |
| Pills, badges | Sans 500 | 11 / 16 |

## Checklist

- [ ] Only one accent colour on screen, and it means something (live, progress, success, selected).
- [ ] No element has both a border and a shadow.
- [ ] Card headers line up: the label on the left and the meta on the right share one height and one type style. Don't drop a big serif number into one header and not the one next to it.
- [ ] Opening, switching and navigating use fade or glide, never pop or scale.
- [ ] Live things (dots, orbs, pulses) animate; idle things are still; reduced motion stops every loop.
- [ ] Copy is one line, sentence case, plain words.
- [ ] Works at 390px with nothing hidden behind the tab bar.
- [ ] All sample data is fictional.
