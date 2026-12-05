# Calico Cup Café — UI/UX enhancement (short design)

**Approved:** 2026-12-04, "All three passes".

## Intent
Make the game feel and read better without changing how it plays.

## Constraint — mechanism stays as it is
No change to prices, tips, patience drain, timings, recipes, stock use,
customer spawning, collisions, movement speed, or the save format
(`calico_cup_cafe_v1`). UI preferences go in a separate key
(`calico_cup_cafe_ui`).

One exception, asked for by the owner in round four: the pour meter's green
zone is random per drink (see there).

## Approaches
1. **Edit `index.html` in place (picked).** The game is one dependency-free
   file; the changes are CSS, DOM and canvas drawing that sit next to the
   code they affect.
2. Split into separate CSS/JS files first. Cleaner long-term, but a refactor
   nobody asked for, and it would bury the UI changes in a huge diff.
3. Add an animation/UI library. Breaks the zero-dependency, open-the-file
   setup for effects that are a few lines each.

## Fix pass
- Pop-ups cover the whole window instead of being clipped by the game frame.
- Toasts show above pop-ups (today they are hidden behind the dimmed backdrop).
- Craving moves off the chalkboard into the top bar; checklist is collapsible
  and its title follows the phase.
- Footer hint follows the phase; pour copy no longer claims "+30%".
- Game frame grows to fill the window and renders sharp at any size; top bar
  and footer match its width.
- Click-to-walk routes around counters and tables (same speed, same
  collisions; keyboard movement untouched). **My call** — easy to revert.
  Clicking the door sign walks the cat to it but does not flip it: before
  routing the cat could never reach the sign by click, so opening the day or
  closing early still needs E / Space / the top-bar button. Clicking a mess
  under a table now sweeps it on arrival (it used to stop short).
- Closing Recipes / Shop with the Close button from the end-of-day ledger
  returns to the ledger (it used to leave the day stuck until Esc was used).

## Feel pass (cosmetic only)
- Pour result flash ("Purrfect!" / "Nice pour") before the brew bar closes;
  the world is frozen during the flash so it costs no game time.
- Coin counter counts up and bumps; coins fly from the customer to the top bar.
- Squash/hop on pick-up, stocking and serving; soft round particles; popup
  text pops in.
- Cup layers pour in; steam when the drink is ready.
- Sky blends smoothly through the day; lamp glow at dusk.
- Footsteps, button clicks, a gentle low-patience cue.

## Clarity pass
- Order tickets in the top bar: front guest's drink name and steps, the rest
  of the queue as small chips.
- Nearest interactable is outlined in the scene with a floating "E".
- Brew bar: ingredients no learned recipe uses are dimmed (still clickable);
  the next step of the order is highlighted; note that Reset does not refund.
- Day progress bar in the clock pill.
- Ledger rows tally one by one, plus a "next goal" line.
- In-theme reset dialog; music and sound toggles are remembered.

## Round two — declutter (2026-12-04, owner feedback: "very cluttered")
The first round added information faster than it removed any. Round two keeps
the same mechanics and the same information, but shows each thing once, in
the place it is needed. Where this section disagrees with the passes above,
this section wins.

- **One HUD line, no box.** Light text on the dark page instead of a boxed
  two-row toolbar. Left: day, clock, wallet. Middle: the one thing to
  do now. Right: Recipes, Shop, one sound button (mutes music and effects together;
  owner's call), and the day's main action.
- **Daily tasks button.** In the morning a "Daily tasks" button stands where
  "Open café" used to be, with a done count. It drops a small dark list below
  it, like a tooltip: the original checklist's jobs (crates, tidy, pastries)
  with ticks, ending in the "Open café" button. It opens and closes on the
  button only; it starts open for a brand-new café on wide screens and folded
  otherwise. Once the café is open the spot holds the quiet "Close early".
  (Owner's call after two earlier tries: four unlabelled dots, then labelled
  steps in the HUD line.) The middle of the HUD is empty in the morning.
  Open: order tickets — front guest by name of drink, the rest as icons;
  recipe steps are in the tooltip and in the brew bar, not the HUD.
- **Craving is back on the chalkboard**, in the scene, instead of a HUD pill.
- **Footer removed.** Controls are on the welcome screen and in Shop ›
  Settings; the phase hint is the clock's tooltip.
- **One prompt.** The glow stays on the object; the floating "E" is gone
  because the pill at the bottom already says what E does. Prompt labels are
  shortened ("Brew a drink", "Ring up Butter Croissant · +$7").
- **Held item** shows only for drinks. "Paws: Empty" is gone.
- **Rating** is not in the HUD (owner's call, later the same day): it changes
  nothing during play, so it is shown only on the end-of-day report.
- **"Close early" is a quiet button**; only "Open café" is a chunky green one.
- **Pop-ups share one look**: short titles, round ✕, wallet in the header,
  two wide cards per row, one button style, less copy. Shop tabs are a
  segmented control; music / sound toggles are also in Settings so small
  windows can drop them from the HUD. The ledger shows three count tiles and
  three money rows instead of seven rows.
- **Type and colour**: rounded system font (also for text drawn in the café),
  one palette and spacing scale as CSS variables.
- **Layout**: HUD and café are centred in the window as one group.
- Preferences are now `{ music, sound }`; an old `checklistCollapsed` value is
  ignored.

## Round three — tooltip on the object, richer scene art (2026-12-04)
Owner feedback: the action prompt is too far from what it acts on, and the
café should look more real while staying a calm 2D pixel game. Where this
section disagrees with the ones above, this section wins.

- **Action tooltip sits on the object.** The pill at the bottom of the café is
  gone. A small dark label with a tail ("E · Brew a drink") appears just above
  the machine, till, case, crate, mess or sign it acts on. It stays put while
  the cat is merely nearby. Only when the cat stands right under it (the cat's
  middle within the label's own width) does it slide clear over the cat's head,
  and it slides back when the cat steps aside (owner's call: the first version
  jumped whenever the two touched and looked off; never moving hid the cat).
  Its background is 10% see-through. It hangs underneath when there is no room above (phones, things
  on the back wall). It is still a button, so it can be tapped. Toasts moved
  down into the space the pill used.
- **3/4 view.** Furniture has a top you look down on and a front facing you.
  Everything standing on the floor is drawn back to front, so the cat is partly
  hidden behind the counter and guests queue in front of it.
- **Counter and machine.** Walnut worktop on a panelled cabinet. Espresso
  machine with cup warmer, group heads, gauge, drip tray and steam (brass when
  the upgrade is owned); grinder whose hopper shows the beans left; milk jug,
  syrup bottles, hand-off tray, bell, till showing the wallet, tip jar.
- **Pastry case and merch.** Glass case with pastries drawn per item on lined
  trays and count tags on the front; merch table with the four products on
  risers, or taped boxes and a card until it is unlocked.
- **Room.** Oak boards with grain, tiled barista zone, panelled wainscot,
  delivery door, shelf, framed chalkboard, portrait, wall clock that follows
  the day, windows with drifting clouds over rolling green hills that take on
  the colour of the sky (the houses first drawn there were replaced on the
  owner's request).
- **Shopfront and street** (the bottom strip). Glazed front wall seen from
  above, open doors, welcome mat, standing Open/Closed board, stone pavement,
  planters, bench, chalk sign, kerb and road. (The street tree, street lamp,
  fallen leaves and the broom by the delivery door were removed on the owner's
  request: they read as random.)
- **Unchanged.** Collision boxes, station and table positions, queue spots and
  every number in the game. The art only reads state (stock, phase, time,
  upgrades). The static backdrop is painted once and reused each frame.

## Round four — owner's follow-ups (2026-12-04)
Small requests after the first push. Where this section disagrees with the
ones above, this section wins.

- **Bigger icons.** Guest order bubbles and carried items in the café, order
  tickets in the HUD, ingredient buttons / order ticket / step chips in the
  brew bar, item icons in the Shop and Recipe Book, and the stock counters.
- **Arrow keys choose in pop-ups.** With a pop-up open, the arrow keys move a
  highlight between its buttons (same row or column first) and Enter picks;
  the highlight stays put when the pop-up redraws after a choice. Mouse and
  number keys work as before; outside pop-ups the arrows still walk the cat.
  In the Shop and Recipe Book the whole card is the choice: the ring and a
  warm tint go round the card, the arrows step card to card, and the button
  Enter would press turns a darker green (or darker orange for Buy / Learn).
  Tabs only step sideways along their own row.
- **Tooltips say what E does.** "Buy supplies and upgrades" at the laptop;
  "Order more pastries / merch · N in stock" at the case and merch corner
  (E there has always opened the Shop; guests take pastries themselves and
  pay at the till).
- **Touch.** No tap highlight or long-press menu.
- **Keys look like keys.** Every key hint (the tooltip's E, the brew bar's
  1-7, Space on the Pour button, the controls lists) uses one keycap: light
  top, darker skirt, typewriter legend, one cap per key. The brew bar's
  numbers used to be a flat badge that read as a quantity. (Owner's call:
  a raised-face cap, a chunky cartoon cap and pixel-art caps were tried
  afterwards and all rejected in favour of this first one.)
- **No step numbers on the brew bar's order ticket.** "1 Espresso Shot,
  2 Hot Water" read as quantities; the steps are listed top to bottom in
  order and a step gets a tick once it is in the cup.
- **The day report says why the rating is what it is.** A "Café rating ★ x.x
  of 5" line under the money rows unfolds (click, or arrows + Enter) into a
  small receipt; it is folded by default and folds again for each new day's
  report (owner's call). The receipt: starting café 1.00, recipes learned (+0.25 each), upgrades
  bought (+0.35 each) and "cozy café" (grows with serving, selling and
  sweeping, up to +1.50), adding up to the ★ figure (top is 5.0). The formula
  is unchanged; the report only lists its parts. The rating moved out of the
  report's sub-line into this box.
- **The pour meter's green zone is random (owner's call, the one change to
  how the game plays).** It used to be a fixed 26% of the bar in the middle
  (38% with the Brass Espresso Upgrade). Now each drink rolls a width within
  8 points either side of that, so it averages the same, and a random place
  along the needle's sweep. Needle speed, tips and prices are unchanged.
- **Brew bar arrows start among the ingredients.** The first arrow press
  lands on the order's next step, or on the first ingredient when no order is
  waiting (it used to land on "Reset cup").
- **Carrying a crate lights up only where it goes.** The brew bar for a
  barista crate, the pastry case for food, the merch corner for merch: a
  glowing outline, a soft wash and a bobbing arrow (the arrow gives way to the
  tooltip once the cat is in reach). While a crate is carried nothing else is
  highlighted: no glow on other nearby objects and no pulse on the door sign.
  Tooltips still appear, and everything can still be used as before.
  The glow, wash and arrow are a first-time hint (owner's call): they show
  until one crate of that kind has been delivered, counted separately for
  barista, food and merch crates. After that the destination gets only the
  usual soft outline while the crate is carried. This is remembered in the UI
  preferences (`delivered`), not in the save, and "Start over" brings the
  hints back.

## Left to the builder
Exact timings, colours and easing; how tickets collapse on narrow screens.

## Verification
Play a full day in the browser: prep, open, brew, serve, ring up, tidy,
close, ledger, next morning; check narrow and wide windows; confirm an old
save still loads.
