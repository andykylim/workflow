# Clear Ledger

Exact, calm and honest: the price as a printed receipt, every figure itemised on ruled paper, nothing on another page.

**Why:** serves `price-with-everything-on-it` and `filters-that-stay-put`. The market shows a monthly figure with no APR, deposit or total (`finance-apr-invisible`), hides the monthly figure behind a tap (`monthly-behind-a-tap`) and buries sort in menus within menus (`search-filters-buried`). Ledger drops the hero photo and lets the numbers, rules and totals carry the screen: one receipt per car, its figures summed, and the count of cars on the search button.

**Signature:** the receipt strip. A receipt-style itemised block in mono with dotted leaders sits under every price on every screen: on browse "MONTHLY £289 · APR 6.9% · DEPOSIT £3,000 · TOTAL £19,752 · GRANT −£3,750", on detail the same block with delivery added, on reserve the full itemised price. The strip has a torn bottom edge (CSS only).

**Icons:** Phosphor, thin weight: hairline strokes that match the dotted rules and never outweigh the numbers.

**Colour from:** `ledger-palette` and `ledger-386f93df` on the Ledger board: receipt paper ground and the red-brown stamp ink of a 1918 receipt (accent `#bb5928`).

## Layout

- A ledger, not cards. Rows separated by hairline or dotted rules; a solid 1px rule in `--color-text` opens each table or section.
- Columns line up: the thing on the left, numbers right-aligned in mono. Dotted leaders join a name to its number.
- Phone: page header (display title, the pitch in muted), the filter chips as a ruled row, then the ledger of cars. Primary action at the bottom of each receipt.
- Everything the person needs to check the sum is on the row (monthly, APR, deposit, total, grant, delivery). Nothing hides behind a tap that a receipt would print.

## Type

- **Display:** Space Grotesk (`ledger-type-space`): titles, monthly figures, totals. Bold for the number that matters.
- **Body:** IBM Plex Sans (`ledger-type-plex`): car names, fact labels, delivery lines.
- **Mono:** IBM Plex Mono: every figure, the receipt strip, counts, dates, the progress step. Small text (`--text-xs`) only for the working: "48 months · £3,000 deposit".

## Colour

- Receipt-paper `--color-bg`, white `--color-surface` for the receipt and panels.
- Red-brown `--color-accent` only for: the primary button, the grant line, the totals that are going down, the active filter chip, the current step. One accent, no second colour.
- Muted ink for the working; the grant line in accent, the "no grant" line in muted.
- No shadows anywhere. Radii 2 to 4px.

## Components

- **Receipt strip** (Signature; `finance-apr-invisible`, `monthly-price-first`): itemised block with dotted leaders and a torn bottom edge, under every price.
  ```html
  <div class="receipt">
    <p class="r-line"><span>Monthly</span><i></i><b>£289</b></p>
    <p class="r-line"><span>APR · 48 months</span><i></i><b>6.9%</b></p>
    <p class="r-line"><span>Deposit</span><i></i><b>£3,000</b></p>
    <p class="r-line"><span>Grant</span><i></i><b class="acc">−£3,750</b></p>
    <p class="r-line total"><span>Total payable</span><i></i><b>£19,752</b></p>
  </div>
  ```
  ```css
  .receipt { position: relative; margin: var(--space-3) 0 0; padding: var(--space-3) var(--space-4) var(--space-2);
    background: var(--color-surface); border-top: var(--border-width) solid var(--color-border);
    font: 500 var(--text-sm)/1.7 var(--font-mono); }
  .receipt::after { content: ""; position: absolute; left: 0; right: 0; top: 100%; height: 7px;
    background: conic-gradient(from -45deg at 50% 100%, var(--color-surface) 90deg, transparent 0) 0 0 / 14px 7px repeat-x; }
  .r-line { display: flex; align-items: baseline; gap: var(--space-2); }
  .r-line i { flex: 1 1 auto; min-width: var(--space-4); border-bottom: 2px dotted var(--color-border); transform: translateY(-0.3em); }
  .r-line.total { border-top: var(--border-width) solid var(--color-text); margin-top: var(--space-2); padding-top: var(--space-2); }
  .r-line .acc { color: var(--color-accent-ink); }
  ```
- **Car row** (`range-with-its-basis`, `price-with-everything-on-it`): a ledger row, not a card. Name and monthly left, cash right, then the four facts as two columns of mono figures, then the receipt strip, then the delivery line. The car photo sits above the row, small, in a thin ruled frame.
  ```html
  <div class="car">
    <img src="../assets/ledger/alder-e1.jpg" alt="Alder E1, glacier white">
    <div class="car-head"><h2>Alder E1</h2><span class="cash">£24,500 cash</span></div>
    <p class="monthly">£289 <span>/ month</span></p>
    <p class="grant">Grant: yes, £3,750 off · £20,750 after grant</p>
  </div>
  ```
  ```css
  .car { border-top: 2px solid var(--color-text); padding-top: var(--space-4); margin-top: var(--space-5); }
  .car img { width: 100%; height: 150px; object-fit: cover; border: var(--border-width) solid var(--color-border); }
  .car-head { display: flex; justify-content: space-between; align-items: baseline; margin-top: var(--space-3); }
  .monthly { font: var(--weight-display) var(--text-xl)/1.2 var(--font-display); margin-top: var(--space-2); }
  .monthly span { font: var(--weight-body) var(--text-sm)/1.4 var(--font-body); color: var(--color-text-muted); }
  .grant { margin-top: 2px; font-size: var(--text-xs); font-weight: var(--weight-strong); color: var(--color-positive); }
  ```
- **Primary button** (`finance-apr-invisible`): full width on phone, square-cut (`--radius-sm`), red-brown, mono caps, the label states the sum it acts on ("Reserve for £3,000"). Never a pill.
  ```html
  <button class="primary">Reserve for £3,000</button>
  <p class="terms">6.9% APR · 48 months · £3,000 deposit · £19,752 total payable</p>
  ```
  ```css
  .primary { display: block; width: 100%; min-height: 56px; border: 0; border-radius: var(--radius-sm);
    background: var(--color-accent); color: var(--color-accent-text);
    font: 600 var(--text-sm)/1.2 var(--font-mono); text-transform: uppercase; letter-spacing: 0.05em; }
  .terms { margin: var(--space-2) 0 0; text-align: center; font-size: var(--text-xs); color: var(--color-text-muted); }
  ```
- **Filter chips** (`search-filters-buried`, `filter-count-feedback`): a ruled row of chips, one tap to change, the active one filled in text colour. The search button carries the live count in mono ("Search 3 cars").
  ```html
  <div class="filters"><span class="chip on">All cars</span><span class="chip">Under £30k</span><span class="chip">Grant applies</span></div>
  <button class="primary">Search 3 cars</button>
  ```
  ```css
  .filters { display: flex; gap: var(--space-2); flex-wrap: wrap; padding: var(--space-3) 0; border-top: var(--border-width) solid var(--color-border); border-bottom: var(--border-width) solid var(--color-border); }
  .chip { border: var(--border-width) solid var(--color-border); border-radius: 999px; padding: 6px 12px; font-size: var(--text-xs); background: var(--color-surface); }
  .chip.on { background: var(--color-text); color: var(--color-bg); border-color: var(--color-text); }
  ```
- **Progress** (`configurator-progress`): a mono step line with a dotted rule and a filled segment: "STEP 2 OF 4 · FINANCE · 50%".
  ```html
  <p class="progress">Step 2 of 4 · Finance · 50%</p>
  <div class="bar"><i style="--value: 50"></i></div>
  ```
  ```css
  .progress { font: 500 var(--text-xs)/1.4 var(--font-mono); text-transform: uppercase; letter-spacing: 0.05em; }
  .bar { height: 4px; margin-top: var(--space-2); background: var(--color-border); }
  .bar i { display: block; height: 100%; width: calc(var(--value) * 1%); background: var(--color-accent); }
  ```

## Imagery

Car photos from the mood board, copied into `assets/ledger/` and credited in `assets/README.md`: `alder-e1.jpg` (blue electric taxi, Mic V. CC BY 2.0), `kestrel-air.jpg` (orange concept car, smaedli CC BY 2.0), `fernway-grand.jpg` (cars in a green bay, jurvetson CC BY 2.0). Shown small in a thin ruled frame, never full-bleed: the numbers are the picture.

## Desktop

Left rail with the filters as a ruled list and the live count; the ledger of cars in one column, the receipt strip full width under each price; on detail, the price block pinned on the right as a receipt.

## Avoid

- Hero photos, gradients, pills, shadows, rounded cards.
- A monthly figure without its APR, deposit and total on the same screen.
- Filters nested inside another menu.
- The word "easy", "simple" or "effortless" anywhere.
