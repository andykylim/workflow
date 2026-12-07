# The Long Way

Open, bright and unhurried: range as a journey with stops, the road as the measure of the car.

**Why:** serves `range-with-its-basis` and `progress-you-can-see`. The market shows range as a bare number with no label and no winter figure (`range-wltp-only`), and hides charging speed and 10 to 80% time (`charging-speed-hidden`). The Long Way makes the journey the unit: every car is a line on a map with its charge stops on it, and the winter range is the same size as the WLTP figure.

**Signature:** the journey line. A horizontal route line with the start, the charge stops and the destination as dots sits under every car on every screen: on browse, the line for "London to Cornwall, 280 miles" with one stop at 18 minutes; on detail, the same line with the stop named; on reserve, the line for the delivery journey. The line is drawn in accent green, the stops as filled dots.

**Icons:** Phosphor, regular weight: friendly, rounded strokes that match the open road and never feel technical.

**Colour from:** `long-way-palette` and `long-way-a8b62815` on the Long Way board: field green and pale sky, the green of a straight road through green fields (accent `#138626`).

## Layout

- Open and airy: one idea per screenful, big type, generous space, soft corners.
- The journey line is the spine: title, then the line, then the facts in two soft columns.
- Phone: page header (serif title, the pitch), the journey line, then the cars as soft cards with a photo on top. Primary action at the bottom of each card.
- The winter figure is never smaller than the WLTP figure; the charge stop is never a footnote.

## Type

- **Display:** Fraunces (`long-way-type-fraunces`): titles and the big journey numbers, warm and open.
- **Body:** Figtree (`long-way-type-figtree`): car names, fact labels, delivery lines.
- **Mono:** DM Mono: distances, minutes, kW, dates. Small text (`--text-xs`) only for the working: "at Exeter services".

## Colour

- Pale field-green `--color-bg`, white `--color-surface` for cards.
- Green `--color-accent` only for: the journey line and its stops, the primary button, the winter range figure, the active filter chip, the current step.
- Muted green-grey for the working; the grant line in positive green, the "no grant" line in muted.
- Soft radii (8 to 16px) and gentle shadows.

## Components

- **Journey line** (Signature; `range-with-its-basis`, `charging-speed-hidden`): a route with stops, under every car.
  ```html
  <div class="journey">
    <p class="j-from">London <span>· 280 miles to Cornwall</span></p>
    <div class="j-line"><i class="j-start"></i><i class="j-stop" style="left: 64%"></i><i class="j-end"></i></div>
    <p class="j-stops">1 stop · Exeter services · 18 min · £12.40</p>
  </div>
  ```
  ```css
  .journey { margin-top: var(--space-3); }
  .j-from { font-size: var(--text-sm); }
  .j-from span { color: var(--color-text-muted); }
  .j-line { position: relative; height: 2px; margin: var(--space-3) 0 var(--space-2); background: var(--color-border); }
  .j-line i { position: absolute; top: 50%; width: 12px; height: 12px; border-radius: 50%; transform: translate(-50%, -50%); background: var(--color-accent); }
  .j-line .j-start { left: 0; background: var(--color-text); }
  .j-line .j-end { left: 100%; background: var(--color-text); }
  .j-stops { font-size: var(--text-xs); color: var(--color-text-muted); }
  ```
- **Car card** (`range-with-its-basis`, `price-with-everything-on-it`): a soft card with the photo on top, the name in serif, monthly and cash together, then the range as two big figures side by side (WLTP and winter, same size), then charging, then the journey line, then delivery.
  ```html
  <div class="car">
    <img src="../assets/long-way/kestrel-air.jpg" alt="Kestrel Air, slate blue">
    <div class="car-body">
      <h2>Kestrel Air</h2>
      <p class="price">£349 <span>/ month · £31,900 cash</span></p>
      <p class="range"><b>292 miles WLTP</b><b>about 245 in winter</b></p>
    </div>
  </div>
  ```
  ```css
  .car { border-radius: var(--radius-lg); background: var(--color-surface); box-shadow: var(--shadow-md); overflow: hidden; margin-top: var(--space-4); }
  .car img { width: 100%; height: 170px; object-fit: cover; }
  .car-body { padding: var(--space-4); }
  .price { margin-top: var(--space-2); font: var(--weight-display) var(--text-xl)/1.2 var(--font-display); }
  .price span { font: var(--weight-body) var(--text-sm)/1.4 var(--font-body); color: var(--color-text-muted); }
  .range { display: flex; gap: var(--space-4); margin-top: var(--space-3); font-size: var(--text-sm); }
  .range b { font-weight: var(--weight-strong); }
  ```
- **Primary button** (`finance-apr-invisible`): full width on phone, soft pill, green, the label states the sum ("Reserve for £3,000").
  ```html
  <button class="primary">Reserve for £3,000</button>
  <p class="terms">6.9% APR · 48 months · £3,000 deposit · £19,752 total payable</p>
  ```
  ```css
  .primary { display: block; width: 100%; min-height: 52px; border: 0; border-radius: var(--radius-pill);
    background: var(--color-accent); color: var(--color-accent-text);
    font: 600 var(--text-md)/1.2 var(--font-body); }
  .terms { margin: var(--space-2) 0 0; text-align: center; font-size: var(--text-xs); color: var(--color-text-muted); }
  ```
- **Filter chips** (`filters-that-stay-put`): soft pills, one tap to change, the active one filled in accent green.
  ```html
  <div class="filters"><span class="chip on">All cars</span><span class="chip">Under £30k</span><span class="chip">Grant applies</span></div>
  ```
  ```css
  .filters { display: flex; gap: var(--space-2); flex-wrap: wrap; margin-top: var(--space-4); }
  .chip { border: var(--border-width) solid var(--color-border); border-radius: 999px; padding: 8px 14px; font-size: var(--text-sm); background: var(--color-surface); }
  .chip.on { background: var(--color-accent); color: var(--color-accent-text); border-color: var(--color-accent); }
  ```
- **Progress** (`configurator-progress`): a journey line for the flow itself: four dots, the current one filled, "Step 2 of 4 · Finance".
  ```html
  <div class="steps"><i class="done"></i><i class="now"></i><i></i><i></i></div>
  <p class="progress">Step 2 of 4 · Finance</p>
  ```
  ```css
  .steps { display: flex; gap: var(--space-3); margin-top: var(--space-3); }
  .steps i { width: 10px; height: 10px; border-radius: 50%; background: var(--color-border); }
  .steps i.done { background: var(--color-accent); }
  .steps i.now { background: var(--color-accent); box-shadow: 0 0 0 4px var(--color-accent-soft); }
  .progress { margin-top: var(--space-2); font-size: var(--text-xs); color: var(--color-text-muted); }
  ```

## Imagery

Car photos from the mood board, copied into `assets/long-way/` and credited in `assets/README.md`: `alder-e1.jpg` (blue electric taxi, Mic V. CC BY 2.0), `kestrel-air.jpg` (orange concept car, smaedli CC BY 2.0), `fernway-grand.jpg` (cars in a green bay, jurvetson CC BY 2.0). Shown large on top of each card, full width, softly rounded. The road photo `shared-5efd8dee` (empty road under a wide sky, Nicholas_T CC BY 2.0) may lead the browse screen as a wide banner.

## Desktop

Top navigation; the journey line stretches across the page; the cars in three columns; on detail, the journey line runs down the left rail with the stops listed beside it.

## Avoid

- Ruled paper, dotted leaders, mono tables, dark backgrounds.
- A range figure without its winter figure beside it, in the same size.
- Charging speed or 10 to 80% time hidden below the fold.
- The word "easy", "simple" or "effortless" anywhere.
