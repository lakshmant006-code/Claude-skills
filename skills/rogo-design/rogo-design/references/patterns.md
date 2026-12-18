# Rogo patterns

Recipes for each kind of screen. Class names come from `tokens.css`.

## App shell

- Sidebar on the left: 240px, `--rg-stone` background, serif wordmark, a full-width "New task" button, then nav rows. Nav rows are 36px tall with an icon, a label and a count badge on the right; the active row gets a white fill and `--ssr-xs`.
- Main pane is white. Page content has a max-width of about 920px for reading views (wider for dashboards), 40px padding, and a 24px gap between blocks.
- Page header: serif `.rg-h37` title. Put the primary action on the right in the same row.
- ≤ 1180px: the sidebar collapses to a 64px icon rail.

## Dashboard home

1. **Hero card** (18px radius, at least 300px tall): a calm photo as a `cover` background, with a dark green shade on the text side (`rgba(12,28,10,.66)` → transparent). On it:
   - a small date, a serif greeting that follows the clock, and one line of status;
   - a white pill button and a frosted glass pill button.
   - Optional: a glass stat card (`backdrop-filter: blur(20px) saturate(1.5)`, 1px inner white ring).
2. **KPI row**: four flat tiles, each a serif number over a 12px label. Each tile is clickable and goes to its list.
3. **Grid of cards**: "Needs you", "Agents running", a throughput column chart, and live activity. Every card header uses `.rg-card-h`.

## Inbox and detail

- **List rows**: firm monogram (a muted tone square with white initials), title, one line of meta, and a status pill. A new row slides in from the left over 0.7s with a pale green flash.
- **Opening a row**: the detail fades in over 200ms, opacity only. Remount the content (`key={id}`) so the CSS fade replays. Don't animate a ghost card from the row, and don't run a JS animation on top of the CSS fade (the two stack and flicker).
- **Detail**: serif `.rg-h35` title, owner line, then the steps. The next action is pinned at the bottom.

## Menus (⋯)

- A popover springs from its anchor (`rg-pop-in`, 320ms spring). It has a 14px radius, `--ssr-lg`, and 36px items with a 22ms stagger on first open only.
- **Submenus glide, never fade.** When a row with children is tapped:
  - record its `offsetTop` and the menu's height;
  - swap to the child list with a "← Parent" back row at the top;
  - in a layout effect, animate the body from `translateY(oldRowTop - backRowTop)` to `none`, and animate the menu height from old to new, both over 340ms with `--ease-out`;
  - Back runs the same glide in reverse;
  - turn off the item fade-ins once the user has paged.
- Destructive items (Archive, Remove) are amber-red `#c2410c` and sit after a separator.
- **Phones**: the menu becomes a bottom sheet with a title and 50px rows, portaled to the app root so no animated ancestor traps it. Tapping the scrim closes it.

## Charts

- **Horizontal bars**: a label, then a 6px track (`#f0f0ef`) with a sage gradient fill (`#c3d6cd` → `#6f9a88`), then the value on the right. The top or selected row is solid `--rg-green` and its label is bold.
- **Columns**: rounded 4px bars in a pale track; today or the best bar is solid green. Bars grow from 4% on mount, with a 45ms stagger.
- Card headers over charts: the label on the left (`.rg-t12m`) and the meta on the right (`.rg-t12`, tabular). Both sides use the same height and style, so put a count in as text ("214 found"), not a big serif number.

## Pixel loading bar (progress for a pilot or batch run)

- A flat, light-grey track (`#f3f3f2`, 10px radius) with the percentage on the right.
- Inside it: 4 rows of 7px square cells with a 2px gap, unlit cells `#e6e6e4`.
- Lit cells are flat green at a range of brightness (0.82–1.24). The front edge is ragged: each cell has a little lag. About 14% of cells near the edge flicker ("glitch") and rows slip sideways a pixel now and then.
- Ease the front with requestAnimationFrame. At 100%, overshoot the target by a few columns so the last columns light.
- Flagged items show as pale gold cells (`#dcbb76`).
- No bevel, no inner shadow, no liquid. Glitch loops stop under reduced motion.

## Agents ecosystem (Felix)

Felix (`Felix.jsx`) is the lead agent who oversees every other agent. He's a green glass orb (no rim, no white stroke) with a small black beret slanted about 32° over the top-right. Use him for oversight; ordinary agents use `.rg-orb`.

1. **Hero card**, in two columns:
   - **Left**: Felix (64px) with his name and "Lead agent · oversees N agents". Below that, a pale green note in Felix's voice ("4 of 6 agents are running. Covenant watcher is waiting on a data connection, so I'm holding it."), then four KPIs: runs today, clean runs %, average run, need you (amber when above 0).
   - **Right**: a map. Felix (88px) sits in the centre and the agents sit on a ring around him: 36px orbs with a small pill label. Draw the links in an SVG with `viewBox="0 0 100 100" preserveAspectRatio="none"` and `vector-effect: non-scaling-stroke`, and place the nodes as HTML at the same % coordinates.
     - Links to live agents are dashed and flow (`stroke-dashoffset` loop). Links to paused agents are dotted and pale.
     - When an agent finishes a run, a dot travels from it into Felix by animating `left`/`top` from the agent's % to 50%. The dot is green when the run is clean and amber when it was flagged or retried.
     - Centre each **orb** on its point (the node is just the orb; the label hangs below it with `position: absolute; top: 100%`), so every link ends exactly in the middle of its orb.
     - Clicking a node selects that agent. Selection stays quiet: no green fill and no green ring. The orb scales to 1.12 inside a soft white halo, its label turns ink on a white pill, and its link goes a slightly darker grey.
2. **Fleet card**: one row per agent with:
   - its orb, name, and the step it is on *right now* (fade in each new step);
   - a 3px progress line, the runs count, the state pill, and a ⋯ menu (Run now, Pause/Resume, Remove).
3. **Report card** for the selected agent (sticky on desktop):
   - a summary in Felix's voice, in a pale green box with a 26px Felix and no beret;
   - three stats, a runs-this-week column chart, and recent runs with Clean / Retried / Flagged chips.
4. **Felix's log**: one line per checked run, e.g. "**Felix** checked Coverage digest. Clean in 41s." Flagged lines have an amber name.
5. A "Run all live" button in the page header.

## Toasts

Bottom right; under the header on phones. 12px radius, `--ssr-md`, a title and one line of detail, gone after about 4.6s.

## Mobile (≤ 760px)

- **Header**: the wordmark on the left and a "New task" pill on the right.
- **Bottom tab bar** with an icon and a label per tab. The active tab gets a soft green pill that springs in; badges are green. The bar is frosted and pads for the home-indicator safe area. Put fixed buttons *outside* any element with `backdrop-filter`: that element becomes the containing block and traps them.
- Opening a detail hides the tab bar, shows "← Back", and pins the next action at the bottom.
- Everything is a single column. Give grid children `min-width: 0` so nothing scrolls sideways.
- Dialogs and sheets rise from the bottom with rounded top corners. Inputs are 16px.
