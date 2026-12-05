# Calico Cup Café UI/UX Enhancement Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the game look, feel and read better without changing how it plays.

**Architecture:** All work is in `index.html` (CSS, DOM, canvas drawing, a little glue JS). New behaviour is display-only: it reads game state and never writes prices, tips, patience, timers, stock or spawn values. UI preferences live in their own localStorage key.

**Tech Stack:** Plain HTML/CSS/JS, Canvas 2D, Web Audio, Web Animations API. No dependencies, no build step, no test runner — verification is a scripted play-through in the browser.

**Spec:** `docs/superpowers/specs/2026-12-04-ui-ux-enhancement-design.md`

> **Note:** a second, declutter round followed this plan (see "Round two" in the spec). It replaced the two-row top bar, checklist card, footer and floating "E" described in Tasks 1, 2 and 4.
>
> A third round followed (see "Round three" in the spec): the action prompt became a tooltip on the object, and the scene art in Task 4's area was redrawn in a 3/4 view.

## Global Constraints

- No change to prices, tips, patience drain, timings, recipes, stock use, customer spawning, collisions, movement speed.
- Save format and key `calico_cup_cafe_v1` unchanged; an existing save must load.
- UI preferences go in `calico_cup_cafe_ui` (`{ music, sound, checklistCollapsed }`).
- Single file, zero dependencies; opening `index.html` directly must still work.
- Honour `prefers-reduced-motion` for CSS animations.
- No commits — the owner has not asked for any.

## Review Focus

- Existing save from before this change → loads, same coins/day/stock.
- Window 375px wide → pop-ups fully reachable, top bar usable, tickets do not push the game off screen.
- Click on a spot the cat cannot reach (inside a counter, under a table) → cat walks to the nearest reachable spot and still auto-interacts if in range; never freezes or jitters.
- Space / Esc / number keys during the pour-result flash → no second drink, no extra stock used, Esc closes cleanly.
- Preferences loaded before any click → no AudioContext created at load; sound off stays off after reload.

---

### Task 1: Window layout and pop-ups

**Files:** Modify `index.html` (CSS `#stage-wrap`, `#canvas-frame`, `.modal-backdrop`, `#toast-area`; canvas sizing JS)

**Produces:** `resizeCanvas()` — sets canvas backing size from its CSS size × devicePixelRatio and a transform so drawing code keeps using 960×600 units; CSS var `--frame-w` on `#app`.

- [ ] `.modal-backdrop` → `position: fixed; inset: 0`; cards scroll inside the viewport.
- [ ] `#toast-area` z-index above the backdrop; cap at 3 visible; fade out.
- [ ] `#stage-wrap` is a size container; frame width `min(100cqw, 100cqh * 1.6)`; remove the 960px caps; top bar and footer take `--frame-w` (never narrower than `min(100%, 720px)`).
- [ ] Drop `image-rendering: pixelated`; call `resizeCanvas()` from a `ResizeObserver`; pointer maths keeps mapping to 960×600.
- [ ] Verify: screenshots at 375, 800 and 1600 wide; welcome button visible in each; a toast fired from the shop is readable.

### Task 2: Top bar information

**Files:** Modify `index.html` (HUD markup/CSS, `updateHUD`, `finishPour` copy)

**Produces:** `renderTickets()` called from `updateHUD`; `uiPrefs` object with `loadUIPrefs()` / `saveUIPrefs()`.

- [ ] Craving becomes a compact pill in a second HUD row (`#hud-rail`); remove the in-canvas banner.
- [ ] Rail shows order tickets: front guest expanded (name, item, recipe steps as icons, patience bar), others as chips; "No guests in line" otherwise. Rebuild DOM only when its content string changes.
- [ ] Phase pill gets a thin day-progress bar (`dayTime` %).
- [ ] Checklist: header button collapses it (remembered); title is "Morning Prep" in prep and "First Day Tips" when open.
- [ ] Footer hint follows the phase. Pour copy: replace "+30% tip" with "a much bigger tip" in the hint and the toast.
- [ ] Verify: tickets match the bubbles above the queue; progress bar moves; collapse survives reload.

### Task 3: Click-to-walk routing

**Files:** Modify `index.html` (pointer handler, `updatePlayer`)

**Produces:** `findPath(sx, sy, tx, ty) -> [{x,y}]` (20px grid A* over `isBlocked`, no corner cutting, line-of-sight smoothing, nearest reachable cell when the target is blocked); `walkTarget.path`.

- [ ] Pointer handler stores `path` on `walkTarget`; `updatePlayer` steers to `path[0]`, shifts within 6px, arrives when the path is empty.
- [ ] Keyboard movement, speed and the stuck-clears-target rule unchanged.
- [ ] Verify: from behind the counter click a table, the door sign, the merch corner, a mess under a table; the cat arrives each time.

### Task 4: Scene feel and interact highlight

**Files:** Modify `index.html` (sections 6, 8, 14, 15)

**Produces:** candidate field `anchor` (`{x,y,w,h}` or `{x,y,r}`) on every `findNearestInteraction` result; player render-only fields `popTimer`, `hopTimer`; customer `hopTimer`.

- [ ] Draw a pulsing outline on `nearTarget.anchor` with a floating "E" keycap.
- [ ] Squash on pick-up/stock/sweep, hop on serve; customer hop when served; bubble wobble under 25% patience.
- [ ] Particles are round with gravity; popups scale in.
- [ ] Sky colour interpolates between the four existing key colours; lamp glows fade in after 65% of the day.
- [ ] Verify: mechanics untouched — diff shows no edits to economy/timer lines.

### Task 5: Brew bar

**Files:** Modify `index.html` (brew modal markup/CSS, `finishPour`, `renderBrewModal`, key handler, loop)

**Produces:** `brewState.result` (`null | 'perfect' | 'good'`), `brewState.resultTimer`.

- [ ] `finishPour` sets the held drink exactly as today, then shows a result stamp for 0.7s with the needle frozen; world updates are skipped while `result` is set; the modal closes when the timer ends. Re-entry and ingredient keys are ignored while `result` is set.
- [ ] Newest cup layer animates in; steam shows when a recipe matches.
- [ ] Ingredients unused by every learned recipe get `.unused` (dimmed, still enabled); the order's next step gets `.next`.
- [ ] Tip box notes that Reset Cup does not return used ingredients.
- [ ] Verify: Review Focus keys case; stock counts before/after one brew equal today's behaviour.

### Task 6: Coins, sound, preferences, reset dialog

**Files:** Modify `index.html` (SoundFX, CozyMusic, HUD, settings tab, wiring)

**Produces:** `flyCoins(x, y, count)`; `SoundFX.step()`, `.click()`, `.lowPatience()`, `.setEnabled(bool)`; `CozyMusic.setEnabled(bool)` (flag only, creates no AudioContext); `openConfirm(message, onYes)`.

- [ ] Displayed coins tween toward `state.coins`; pill bumps; coins fly from the guest to the pill on serve/checkout.
- [ ] Footsteps on walk cycle, click on `.btn`/`.tab-btn`, one soft cue per guest when patience first drops under 25%.
- [ ] Music/sound toggles load from and save to `uiPrefs`.
- [ ] Reset uses `openConfirm` instead of `confirm()`.
- [ ] Verify: Review Focus preferences case.

### Task 7: Ledger

**Files:** Modify `index.html` (`openLedgerModal`, ledger CSS)

- [ ] Rows reveal one by one with numbers counting up, once per day (no replay when returning from Recipes/Upgrades).
- [ ] "Next goal" line: cheapest unowned upgrade or unlearned recipe, with "$N to go" or "you can afford this".
- [ ] Verify: totals equal `revenue + tips + tidyBonus`.

### Task 8: Full play-through

- [ ] Day 1 start to Day 2 morning in the browser, console free of errors, old-save case from Review Focus.
