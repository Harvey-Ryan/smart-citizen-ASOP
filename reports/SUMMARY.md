# Overlay tabs: a11y and contrast summary

Computed from `a11y/a11y-after-<profile>.json` and `contrast/contrast-after-<profile>.json` (the tools' own `.txt` summaries group areas under the redesign's headings: there, "Overlay drawer, Home section" is the tab pages and "New screens" is the Tools > Overlay tabs box).

Areas: **tab pages** = the Events, Loot, Trades and Jobs pages inside the drawer (every state, both themes, every backdrop); **tabs box** = the new Overlay tabs box in Tools > Overlay (tab hotkeys, usage switch, Export usage summary); **pre-existing** = the drawer's own chrome and the rest of the Tools window around the box.

## a11y (axe-core substitute, tools/ui_audit/a11y_audit.py)

| Profile | Captures | Area | Serious | Moderate | Minor | Serious by rule |
|---|---|---|---|---|---|---|
| 1080p | 326 | tab pages | 0 | 0 | 0 | none |
| 1080p | 326 | tabs box | 20 | 36 | 0 | target-size 20 |
| 1080p | 326 | pre-existing | 48 | 116 | 6 | focus-order 2, name 4, target-size 42 |
| 1440p | 218 | tab pages | 0 | 0 | 0 | none |
| 1440p | 218 | tabs box | 20 | 36 | 0 | target-size 20 |
| 1440p | 218 | pre-existing | 46 | 116 | 6 | name 4, target-size 42 |
| 4k | 218 | tab pages | 0 | 0 | 0 | none |
| 4k | 218 | tabs box | 20 | 36 | 0 | target-size 20 |
| 4k | 218 | pre-existing | 46 | 116 | 6 | name 4, target-size 42 |

Tabs box serious findings are all `target-size` (23 px controls, under 24) and come with `text-size` (12 px): the box keeps the Tools tabs' existing style, like the drawer hotkey box beside it (spec §10). Names, Tab reach and focus order have no finding; `tests/test_tabs_a11y.py` asserts that.

## Rendered contrast (tools/ui_audit/contrast_audit.py)

| Profile | Area | Text widgets measured | Below 4.5:1 (3:1 large) | Lowest |
|---|---|---|---|---|
| 1080p | tab pages | 5832 | 0 | 4.53 |
| 1080p | tabs box | 26 | 5 | 2.81 |
| 1080p | pre-existing | 74 | 7 | 2.85 |
| 1440p | tab pages | 3936 | 0 | 5.04 |
| 1440p | tabs box | 26 | 2 | 2.76 |
| 1440p | pre-existing | 78 | 2 | 2.41 |
| 4k | tab pages | 3968 | 0 | 5.04 |
| 4k | tabs box | 26 | 3 | 2.79 |
| 4k | pre-existing | 88 | 1 | 3.43 |

Tab pages: no failure at any profile, theme or backdrop. Before the fix in `c33035d` (result line and Open on ASOP on the panel surface) the 1080p run had 114: Light theme result lines at 1.05–2.39:1, the quiet Open on ASOP link at 1.28–3.2:1, and the Dark accent over snow at 3.47:1.

Tabs box: the failures are the Light theme's `Set` and `Export usage summary` buttons, reported as `#efefef on #8f8f8f`. That is a measurement artefact: the tool takes the commonest colour in the box as the background, and on these 80x23 px Fusion buttons with a gradient fill the 1 px border (`#8f8f8f`) is the commonest single colour. In the picture the text is about `#353535` on `#e0e0e0`-`#e9e9e9` (about 10:1). Not changed.
