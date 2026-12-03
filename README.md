# ASOP Overlay tabs (Events, Loot, Trades, Jobs): evidence pack

Screenshots, manifests, audits and test logs for the in-game overlay tabs on branch `tabs/overlay` at `3eb88a4` (Harvey-Ryan/smart-citizen-asop), against `main` `e7bae8f`. The same pack, without anything over 50 MB, is on the orphan branch `tabs/evidence` of that repository. Everything here can be regenerated with the commands below. Nothing here is code the app runs.

## What was measured, and what was not

Measured (Linux, Qt offscreen platform, Inter standing in for Segoe UI):

- **Every tab in every reachable state** (54: Events 11, Loot 17, Trades 9, Jobs 17; `tools/ui_audit/tab_fixtures.py`), in the real `BlueprintDrawer`, Dark and Light, over the three game backdrops (hangar, snow, space), at 1080p (100 %), 1440p (125 %) and 4K (150 %). 1440p and 4K keep Light over snow only (its worst backdrop). Plus the new Overlay tabs box in Tools > Overlay, both themes.
- **Accessibility** (the redesign's axe-core substitute): names, focus (the drawer never takes focus, #523), focus order in reading order, status never by colour alone (a new rule, `status-colour`), target and text size. Tab pages: **0 findings** at every profile.
- **Rendered contrast** of every text, badge and glyph, WCAG AA (4.5:1 body, 3:1 large): tab pages **0 below** at every profile, theme and backdrop, lowest 4.53:1, after one fix (`c33035d`, see below).
- **Reflow**: every row fits the 320 px drawer in English in every state; other languages measured too (`reports/reflow-languages.txt`).
- **Screenshot regression**: `tests/test_tabs_visual.py`, 140 baselines (6.0 MB) in `tests/fixtures/visual/overlay_tabs/`.
- **Permission matrix**: 288 cases (6 tiers × 4 tabs × 3 module states × 2 scope states × 2 flag states), all pass.
- **Contract tests both sides**: the app's `tests/test_tabs_contract.py` (73 pass) and ASOP_Terminal's CI on `master` and on PR #139 (`desktopTabs.test.ts`, `desktopWrites.test.ts`, all pass).
- **Full suite** on this branch and on `origin/main`: the same 277 failed and 700 errors (Windows-only tests), none new; 1132 more passing tests.

**Not measured:**

- **Frame time over a running game.** There is no Windows machine or Star Citizen here. `docs/tools/frametime/measure.ps1` (PresentMon) is ready for Ryan; how to run it is below. Until it runs, the overlay's cost in game is unknown.
- **Game.log samples**: none were available, so nothing here reads a real Game.log.
- **Windows text rendering**: the captures and baselines are Linux-rendered. The `ui-evidence` workflow now also runs the tabs capture on pull requests (Linux job).
- **The in-game task script** (`docs/task-script.md`) has not been run with players.
- **ASOP_Terminal's API tests were not run here** (they need Postgres); their results are read from GitHub Actions logs (`reports/tests/server/`).

## Fixes made during this pass (all inside the design system's tokens)

| Commit | What |
|---|---|
| `1340475` | Loot: a pick refused as `not_enabled` drops Pick until the next `/me` read (600 s) or a new sign-in, with the quiet line "Picking from the overlay is switched off on ASOP" (11 languages), not "Sign in again". |
| `1d1a614` | Compact rows with two or more badges fold their meta into the secondary line, so Loot, Trades and Jobs rows fit the drawer (they were up to 87 px wider). Events keeps its countdown. |
| `c33035d` | The result line (Picked, Taken, refusals, Sending, the Jobs scope line) and the quiet "Open on ASOP" link sit outside the panels on the see-through drawer; they now take the panel surface and border. Before: Light theme 1.05–2.39:1, Dark accent over snow 3.47:1 (114 failures at 1080p). After: 0. |
| `68c258f`, `bfb7292` | The a11y test over every state (`tests/test_tabs_a11y.py`), a contrast test over every state, theme and backdrop, and the visual regression. The a11y helper had been closing the drawer on every other state (`open_section` toggles); fixed before the numbers here were taken. |

## Open findings for Ryan (not changed, recorded in spec §10)

1. **Tab cannot leave a hotkey box** (WCAG 2.1.2). `HotkeyEdit` (shared with the drawer hotkey since #523) takes a bare Tab as a key. A bare Tab is never a valid hotkey, but letting it move focus changes #523's behaviour, so it is a strict xfail (`test_a_bare_tab_leaves_a_tab_hotkey_box`).
2. **Some translations are wider than the drawer** in some states: Russian up to 47 px, Turkish 36, German 33, French/Italian/Spanish/Japanese/Korean 3–8 px. English, Chinese and Portuguese fit. Needs shorter strings or a wider drawer (`reports/reflow-languages.txt`).
3. **The Overlay tabs box keeps the Tools tabs' style** (23 px controls, 12 px text), under the redesign's 24/32 px targets, like the drawer hotkey box beside it. Names, Tab reach and reading order pass.
4. The contrast tool reports the Light theme's `Set` / `Export usage summary` buttons in Tools at 2.8:1: an artefact of how it picks the background on gradient buttons (the border wins); the text is about 10:1 (`reports/SUMMARY.md`).

## Layout

| Path | What |
|---|---|
| `after/1080p/` | 326 captures: every state × Dark and Light × hangar, snow, space; the Tools box in both themes; `manifest.json` (every widget: class, name, accessible name and role, geometry, font, focus policy; the Tab order) |
| `after/1440p/`, `after/4k/` | 218 and 218 captures at 125 % and 150 %: Dark over every backdrop, Light over snow |
| `reports/SUMMARY.md` | The a11y and contrast tables by area (tab pages, the Tools box, pre-existing) |
| `reports/a11y/` | a11y per profile (`.txt` summary under the redesign tool's headings, `.json` every finding) |
| `reports/contrast/` | Rendered contrast per text widget per profile, and every design-token pair (`contrast-tokens.txt`: 50 pairs, 0 below) |
| `reports/reflow-languages.txt` | Content width against the drawer, every language, every state |
| `reports/tests/permission-matrix.txt` | `tests/test_tabs_permission_matrix.py -v`: 288 matrix cases + 6 checks |
| `reports/tests/contract-app.txt` | `tests/test_tabs_contract.py -v` (app side) |
| `reports/tests/server/` | ASOP_Terminal CI logs (ANSI stripped): `master` `22a4cb4` (PRs #137 and #138 merged) and PR #139 head `baa6d92` |
| `reports/tests/tabs-a11y-visual.txt` | `tests/test_tabs_a11y.py` and `tests/test_tabs_visual.py -v` |
| `reports/tests/full-suite-*.txt`, `full-suite-comparison.md` | The whole suite on both branches and the comparison |
| `docs/` | `spec.md` (with the §10 review log), `task-script.md`, `desktop-tabs.json` (the pinned contract), `tools/frametime/measure.ps1` |

## Contract tests, both sides

- **App**: `tests/test_tabs_contract.py` validates every example in `tests/fixtures/asop/tabs/` against `docs/overlay-tabs/desktop-tabs.json` and feeds ASOP's own examples (copied byte for byte to `tests/fixtures/asop/tabs/server/`) to the app's parsers: 73 passed.
- **Server**, from GitHub Actions (`checks` job): `master` `22a4cb4`: `desktopTabs.test.ts` 14 passed, `desktopWrites.test.ts` 18 passed, API 383 passed / 15 skipped, shared 288 of 289 (1 skip). PR #139 head `baa6d92`: `desktopTabs.test.ts` 14, `desktopWrites.test.ts` 22, API 387 passed / 15 skipped, shared 288 of 289. `desktopTabs.test.ts` validates every response and every example against `packages/shared/openapi/desktop-tabs.json` with Ajv.
- **Same examples**: ASOP's four example files are byte-identical on `master`, PR #139 and the app's copy. The app pins PR #139's `desktop-tabs.json` (byte-identical); `master`'s differs from it only by PR #139's wording and the added `400` responses on the three write routes.

## Every capture

Names: `tab-<tab>-<case>-<theme>-<backdrop>.png` (the drawer open on that tab) and `settings-overlay-tabs-<theme>.png`. Links below are 1080p; the same names are in `after/1440p/` and `after/4k/` for Dark over hangar, snow and space and Light over snow.

| Tab | State | What it shows | Dark / space | Light / snow |
|---|---|---|---|---|
| Events | `ready` | Answered: the rows, newest answer | [png](after/1080p/tab-events-ready-dark-space.png) | [png](after/1080p/tab-events-ready-light-snow.png) |
| Events | `empty` | Answered, nothing to show (the tab's own empty line) | [png](after/1080p/tab-events-empty-dark-space.png) | [png](after/1080p/tab-events-empty-light-snow.png) |
| Events | `loading` | First read under way (skeleton rows) | [png](after/1080p/tab-events-loading-dark-space.png) | [png](after/1080p/tab-events-loading-light-snow.png) |
| Events | `error` | The first read failed; nothing cached | [png](after/1080p/tab-events-error-dark-space.png) | [png](after/1080p/tab-events-error-light-snow.png) |
| Events | `stale` | Answer older than the tab's stale limit (Refresh offered) | [png](after/1080p/tab-events-stale-dark-space.png) | [png](after/1080p/tab-events-stale-light-snow.png) |
| Events | `offline` | Last read failed, cached answer shown (Offline: showing …) | [png](after/1080p/tab-events-offline-dark-space.png) | [png](after/1080p/tab-events-offline-light-snow.png) |
| Events | `expired` | ASOP answered 401: the session ended | [png](after/1080p/tab-events-expired-dark-space.png) | [png](after/1080p/tab-events-expired-light-snow.png) |
| Events | `needs-scope` | The sign-in lacks the tab's read scope | [png](after/1080p/tab-events-needs-scope-dark-space.png) | [png](after/1080p/tab-events-needs-scope-light-snow.png) |
| Events | `signed-out` | Not signed in | [png](after/1080p/tab-events-signed-out-dark-space.png) | [png](after/1080p/tab-events-signed-out-light-snow.png) |
| Events | `locked` | T2 member: no viewer role anywhere (names the role that unlocks it) | [png](after/1080p/tab-events-locked-dark-space.png) | [png](after/1080p/tab-events-locked-light-snow.png) |
| Events | `locked-outsider` | T1: none of the player's servers use ASOP | [png](after/1080p/tab-events-locked-outsider-dark-space.png) | [png](after/1080p/tab-events-locked-outsider-light-snow.png) |
| Loot | `ready` | Answered: the rows, newest answer | [png](after/1080p/tab-loot-ready-dark-space.png) | [png](after/1080p/tab-loot-ready-light-snow.png) |
| Loot | `empty` | Answered, nothing to show (the tab's own empty line) | [png](after/1080p/tab-loot-empty-dark-space.png) | [png](after/1080p/tab-loot-empty-light-snow.png) |
| Loot | `loading` | First read under way (skeleton rows) | [png](after/1080p/tab-loot-loading-dark-space.png) | [png](after/1080p/tab-loot-loading-light-snow.png) |
| Loot | `error` | The first read failed; nothing cached | [png](after/1080p/tab-loot-error-dark-space.png) | [png](after/1080p/tab-loot-error-light-snow.png) |
| Loot | `stale` | Answer older than the tab's stale limit (Refresh offered) | [png](after/1080p/tab-loot-stale-dark-space.png) | [png](after/1080p/tab-loot-stale-light-snow.png) |
| Loot | `offline` | Last read failed, cached answer shown (Offline: showing …) | [png](after/1080p/tab-loot-offline-dark-space.png) | [png](after/1080p/tab-loot-offline-light-snow.png) |
| Loot | `expired` | ASOP answered 401: the session ended | [png](after/1080p/tab-loot-expired-dark-space.png) | [png](after/1080p/tab-loot-expired-light-snow.png) |
| Loot | `needs-scope` | The sign-in lacks the tab's read scope | [png](after/1080p/tab-loot-needs-scope-dark-space.png) | [png](after/1080p/tab-loot-needs-scope-light-snow.png) |
| Loot | `signed-out` | Not signed in | [png](after/1080p/tab-loot-signed-out-dark-space.png) | [png](after/1080p/tab-loot-signed-out-light-snow.png) |
| Loot | `locked` | T2 member: no viewer role anywhere (names the role that unlocks it) | [png](after/1080p/tab-loot-locked-dark-space.png) | [png](after/1080p/tab-loot-locked-light-snow.png) |
| Loot | `locked-outsider` | T1: none of the player's servers use ASOP | [png](after/1080p/tab-loot-locked-outsider-dark-space.png) | [png](after/1080p/tab-loot-locked-outsider-light-snow.png) |
| Loot | `waiting` | A draft open, picks before me (no Pick yet) | [png](after/1080p/tab-loot-waiting-dark-space.png) | [png](after/1080p/tab-loot-waiting-light-snow.png) |
| Loot | `confirm` | Pick pressed: the confirm row names the item | [png](after/1080p/tab-loot-confirm-dark-space.png) | [png](after/1080p/tab-loot-confirm-light-snow.png) |
| Loot | `picked` | Pick confirmed: Picked. Ref … | [png](after/1080p/tab-loot-picked-dark-space.png) | [png](after/1080p/tab-loot-picked-light-snow.png) |
| Loot | `refused` | Pick refused: ASOP's reason in words | [png](after/1080p/tab-loot-refused-dark-space.png) | [png](after/1080p/tab-loot-refused-light-snow.png) |
| Loot | `writes-off` | ASOP refused a pick as not_enabled: Pick dropped, quiet line | [png](after/1080p/tab-loot-writes-off-dark-space.png) | [png](after/1080p/tab-loot-writes-off-light-snow.png) |
| Loot | `no-write-scope` | Sign-in without loot:write: Sign in again line | [png](after/1080p/tab-loot-no-write-scope-dark-space.png) | [png](after/1080p/tab-loot-no-write-scope-light-snow.png) |
| Trades | `ready` | Answered: the rows, newest answer | [png](after/1080p/tab-trades-ready-dark-space.png) | [png](after/1080p/tab-trades-ready-light-snow.png) |
| Trades | `empty` | Answered, nothing to show (the tab's own empty line) | [png](after/1080p/tab-trades-empty-dark-space.png) | [png](after/1080p/tab-trades-empty-light-snow.png) |
| Trades | `loading` | First read under way (skeleton rows) | [png](after/1080p/tab-trades-loading-dark-space.png) | [png](after/1080p/tab-trades-loading-light-snow.png) |
| Trades | `error` | The first read failed; nothing cached | [png](after/1080p/tab-trades-error-dark-space.png) | [png](after/1080p/tab-trades-error-light-snow.png) |
| Trades | `stale` | Answer older than the tab's stale limit (Refresh offered) | [png](after/1080p/tab-trades-stale-dark-space.png) | [png](after/1080p/tab-trades-stale-light-snow.png) |
| Trades | `offline` | Last read failed, cached answer shown (Offline: showing …) | [png](after/1080p/tab-trades-offline-dark-space.png) | [png](after/1080p/tab-trades-offline-light-snow.png) |
| Trades | `expired` | ASOP answered 401: the session ended | [png](after/1080p/tab-trades-expired-dark-space.png) | [png](after/1080p/tab-trades-expired-light-snow.png) |
| Trades | `needs-scope` | The sign-in lacks the tab's read scope | [png](after/1080p/tab-trades-needs-scope-dark-space.png) | [png](after/1080p/tab-trades-needs-scope-light-snow.png) |
| Trades | `signed-out` | Not signed in | [png](after/1080p/tab-trades-signed-out-dark-space.png) | [png](after/1080p/tab-trades-signed-out-light-snow.png) |
| Jobs | `ready` | Answered: the rows, newest answer | [png](after/1080p/tab-jobs-ready-dark-space.png) | [png](after/1080p/tab-jobs-ready-light-snow.png) |
| Jobs | `empty` | Answered, nothing to show (the tab's own empty line) | [png](after/1080p/tab-jobs-empty-dark-space.png) | [png](after/1080p/tab-jobs-empty-light-snow.png) |
| Jobs | `loading` | First read under way (skeleton rows) | [png](after/1080p/tab-jobs-loading-dark-space.png) | [png](after/1080p/tab-jobs-loading-light-snow.png) |
| Jobs | `error` | The first read failed; nothing cached | [png](after/1080p/tab-jobs-error-dark-space.png) | [png](after/1080p/tab-jobs-error-light-snow.png) |
| Jobs | `stale` | Answer older than the tab's stale limit (Refresh offered) | [png](after/1080p/tab-jobs-stale-dark-space.png) | [png](after/1080p/tab-jobs-stale-light-snow.png) |
| Jobs | `offline` | Last read failed, cached answer shown (Offline: showing …) | [png](after/1080p/tab-jobs-offline-dark-space.png) | [png](after/1080p/tab-jobs-offline-light-snow.png) |
| Jobs | `expired` | ASOP answered 401: the session ended | [png](after/1080p/tab-jobs-expired-dark-space.png) | [png](after/1080p/tab-jobs-expired-light-snow.png) |
| Jobs | `needs-scope` | The sign-in lacks the tab's read scope | [png](after/1080p/tab-jobs-needs-scope-dark-space.png) | [png](after/1080p/tab-jobs-needs-scope-light-snow.png) |
| Jobs | `signed-out` | Not signed in | [png](after/1080p/tab-jobs-signed-out-dark-space.png) | [png](after/1080p/tab-jobs-signed-out-light-snow.png) |
| Jobs | `locked` | T2 member: no viewer role anywhere (names the role that unlocks it) | [png](after/1080p/tab-jobs-locked-dark-space.png) | [png](after/1080p/tab-jobs-locked-light-snow.png) |
| Jobs | `locked-outsider` | T1: none of the player's servers use ASOP | [png](after/1080p/tab-jobs-locked-outsider-dark-space.png) | [png](after/1080p/tab-jobs-locked-outsider-light-snow.png) |
| Jobs | `confirm` | Take pressed: the confirm row names the job and server | [png](after/1080p/tab-jobs-confirm-dark-space.png) | [png](after/1080p/tab-jobs-confirm-light-snow.png) |
| Jobs | `taken` | Take confirmed: Taken. Ref … | [png](after/1080p/tab-jobs-taken-dark-space.png) | [png](after/1080p/tab-jobs-taken-light-snow.png) |
| Jobs | `refused` | Take refused: That job is full | [png](after/1080p/tab-jobs-refused-dark-space.png) | [png](after/1080p/tab-jobs-refused-light-snow.png) |
| Jobs | `writes-off` | ASOP refused a write as not_enabled: Take/Leave dropped | [png](after/1080p/tab-jobs-writes-off-dark-space.png) | [png](after/1080p/tab-jobs-writes-off-light-snow.png) |
| Jobs | `no-write-scope` | Sign-in without jobs:write: Sign in again line | [png](after/1080p/tab-jobs-no-write-scope-dark-space.png) | [png](after/1080p/tab-jobs-no-write-scope-light-snow.png) |
| Jobs | `module-off` | Job Board switched off in the only server (hidden note) | [png](after/1080p/tab-jobs-module-off-dark-space.png) | [png](after/1080p/tab-jobs-module-off-light-snow.png) |
| Tools > Overlay | `settings` | The Overlay tabs box (tab hotkeys, usage switch, Export usage summary) | [png](after/1080p/settings-overlay-tabs-dark.png) | [png](after/1080p/settings-overlay-tabs-light.png) |

## How to regenerate

From a checkout of `tabs/overlay`, on Linux (`PYTHONPATH` puts in the winreg shim):

```
export PYTHONPATH=tools/ui_audit/shims QT_QPA_PLATFORM=offscreen
python tools/ui_audit/run_capture.py <out>/after capture_tabs.py 1080p,1440p,4k
python tools/ui_audit/a11y_audit.py <out>/after <out>/reports/a11y --label after
python tools/ui_audit/contrast_audit.py <out>/after <out>/reports/contrast --label after
python -m pytest -v tests/test_tabs_a11y.py tests/test_tabs_visual.py tests/test_tabs_permission_matrix.py tests/test_tabs_contract.py
UPDATE_UI_BASELINES=1 python -m pytest tests/test_tabs_visual.py   # new baselines, only after a reviewed change
python -m pytest -q -n auto tests/                                  # full suite
```

## Frame time (for Ryan, on Windows with the game running)

`docs/tools/frametime/measure.ps1` (also `tools/frametime/measure.ps1` in the repo) records Star Citizen's frame times with Intel PresentMon in seven states: overlay off, overlay on with the drawer closed, the drawer open on each of the four tabs, and overlay off again (a drift check), 60 s each, plus the overlay's CPU time.

1. Download PresentMon (x64) from https://github.com/GameTechDev/PresentMon/releases.
2. Sign in to ASOP in the app (Overlay tab, ASOP Terminal); keep Events, Loot, Trades and Jobs ticked under Drawer. Start Star Citizen and stand still in one spot (a hangar works well).
3. In an elevated PowerShell (or as a member of Performance Log Users): `.\measure.ps1 -PresentMon C:\Tools\PresentMon-<version>-x64.exe` (`-Seconds 60` by default).
4. Before each state it says what to set up; go back to the game, set it, come back and press Enter (recording starts 10 s later), or type `s` to skip a tab ASOP has switched off.
5. It writes the raw CSVs, `summary.csv` and `summary.md` (frames, mean, p50 and p99 frame time, average FPS, 1 % low FPS, the change against overlay off, and the overlay's CPU %) to `frametime-<date>` in the folder it ran from. The folder holds no personal data; add it to this pack.

