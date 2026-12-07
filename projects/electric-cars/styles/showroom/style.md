# Showroom

Warm, personal and patient: a high-street showroom in print, the price on the window ticket, time to look around.

**Why:** serves `trust-as-terms-not-stars` and `price-with-everything-on-it`. The market shows trust as Trustpilot stars (`trust-stars-not-proof`) and never shows delivery or collection (`delivery-collection-absent`), while the cars are sold like objects on a dark screen. Showroom slows down: each car gets a window ticket with its terms stamped on it, and the person is invited in rather than hurried to a button.

**Signature:** the window ticket. A bordered ticket with a stamped red seal sits on every car on every screen: the car's name in serif, its price, and three stamped terms (warranty, money-back, inspected) in a row beneath. The seal is a red circle with "INSPECTED" in it, drawn in CSS.

**Icons:** Phosphor, light weight: gentle strokes that match the warm paper and never feel hard or technical.

**Colour from:** `showroom-palette` and `showroom-ee36ede7` on the Showroom board: warm paper, wood and the red of a sofa in a warm room (accent `#c00000`).

## Layout

- Warm and unhurried: one car per screenful on phone, generous space, serif headings, a ticket per car.
- The window ticket is the unit: photo, then the ticket with the name, the price, the grant line and the stamped terms.
- Phone: page header (serif title, the invitation), then the tickets one after another. Primary action at the bottom of each ticket.
- The terms are stamped, not listed in small print: warranty, money-back and inspected are visible without scrolling.

## Type

- **Display:** Newsreader (`showroom-type-newsreader`): titles, car names, the monthly figure, literate and unhurried.
- **Body:** Instrument Sans (`showroom-type-instrument`): fact labels, delivery lines, the terms.
- **Mono:** IBM Plex Mono: dates, kW, minutes, the stamp.

## Colour

- Warm paper `--color-bg`, cream `--color-surface` for tickets.
- Red `--color-accent` only for: the stamp seal, the grant line, the primary button, the active filter chip, the current step.
- Warm brown muted ink for the working; the "no grant" line in muted.
- Soft radii (4 to 10px) and gentle shadows, like paper on a desk.

## Components

- **Window ticket** (Signature; `trust-as-terms-not-stars`, `delivery-collection-absent`): a bordered ticket with a stamped seal and three terms.
  ```html
  <div class="ticket">
    <div class="seal">Inspected</div>
    <h2>Kestrel Air</h2>
    <p class="price">£349 <span>/ month · £31,900 cash</span></p>
    <p class="grant">Grant: yes, £3,750 off · £28,150 after grant</p>
    <p class="terms">3-year warranty · 14-day money back · inspected</p>
    <p class="deliver">Delivered to your door in 9 days · free</p>
  </div>
  ```
  ```css
  .ticket { position: relative; border: var(--border-width) solid var(--color-border); border-radius: var(--radius-lg);
    background: var(--color-surface); box-shadow: var(--shadow-md); padding: var(--space-5); margin-top: var(--space-4); }
  .seal { position: absolute; top: var(--space-4); right: var(--space-4); width: 64px; height: 64px; border-radius: 50%;
    border: 2px solid var(--color-accent); color: var(--color-accent); display: flex; align-items: center; justify-content: center;
    font: 600 var(--text-xs)/1.2 var(--font-mono); text-transform: uppercase; text-align: center; transform: rotate(8deg); }
  .price { margin-top: var(--space-2); font: var(--weight-display) var(--text-xl)/1.2 var(--font-display); }
  .price span { font: var(--weight-body) var(--text-sm)/1.4 var(--font-body); color: var(--color-text-muted); }
  .grant { margin-top: 2px; font-size: var(--text-sm); font-weight: var(--weight-strong); color: var(--color-positive); }
  .terms { margin-top: var(--space-3); padding-top: var(--space-3); border-top: var(--border-width) solid var(--color-border); font-size: var(--text-sm); }
  .deliver { margin-top: var(--space-2); font-size: var(--text-sm); color: var(--color-text-muted); }
  ```
- **Car photo** (`range-with-its-basis`): the photo sits above the ticket in a warm frame, like a car in the window.
  ```html
  <div class="window"><img src="../assets/showroom/kestrel-air.jpg" alt="Kestrel Air, slate blue"></div>
  ```
  ```css
  .window { border: var(--border-width) solid var(--color-border); border-radius: var(--radius-lg); overflow: hidden; box-shadow: var(--shadow-md); }
  .window img { display: block; width: 100%; height: 180px; object-fit: cover; }
  ```
- **Primary button** (`finance-apr-invisible`): full width on phone, gently rounded, red, the label states the sum ("Reserve for £3,000").
  ```html
  <button class="primary">Reserve for £3,000</button>
  <p class="terms">6.9% APR · 48 months · £3,000 deposit · £19,752 total payable</p>
  ```
  ```css
  .primary { display: block; width: 100%; min-height: 52px; border: 0; border-radius: var(--radius-md);
    background: var(--color-accent); color: var(--color-accent-text);
    font: 600 var(--text-md)/1.2 var(--font-body); }
  .terms { margin: var(--space-2) 0 0; text-align: center; font-size: var(--text-xs); color: var(--color-text-muted); }
  ```
- **Filter chips** (`filters-that-stay-put`): warm pills, one tap to change, the active one filled in red.
  ```html
  <div class="filters"><span class="chip on">All cars</span><span class="chip">Under £30k</span><span class="chip">Grant applies</span></div>
  ```
  ```css
  .filters { display: flex; gap: var(--space-2); flex-wrap: wrap; margin-top: var(--space-4); }
  .chip { border: var(--border-width) solid var(--color-border); border-radius: 999px; padding: 8px 14px; font-size: var(--text-sm); background: var(--color-surface); }
  .chip.on { background: var(--color-accent); color: var(--color-accent-text); border-color: var(--color-accent); }
  ```
- **Progress** (`configurator-progress`): a serif step line, "Step 2 of 4 · Finance", with a thin red rule that fills to half.
  ```html
  <p class="progress">Step 2 of 4 · Finance</p>
  <div class="bar"><i style="--value: 50"></i></div>
  ```
  ```css
  .progress { font: var(--weight-display) var(--text-sm)/1.4 var(--font-display); }
  .bar { height: 3px; margin-top: var(--space-2); background: var(--color-border); }
  .bar i { display: block; height: 100%; width: calc(var(--value) * 1%); background: var(--color-accent); }
  ```

## Imagery

Car photos from the mood board, copied into `assets/showroom/` and credited in `assets/README.md`: `alder-e1.jpg` (blue electric taxi, Mic V. CC BY 2.0), `kestrel-air.jpg` (orange concept car, smaedli CC BY 2.0), `fernway-grand.jpg` (cars in a green bay, jurvetson CC BY 2.0). Shown in a warm frame like a car in the window, never full-bleed.

## Desktop

Top navigation in serif; the tickets in three columns; on detail, the ticket pinned on the right while the story of the car scrolls on the left; a "Visit the showroom" panel with opening hours.

## Avoid

- Dark heroes, neon accents, Trustpilot stars as the trust signal.
- Terms in small print or behind a link.
- A monthly figure without its APR, deposit and total on the same screen.
- The word "easy", "simple" or "effortless" anywhere.
