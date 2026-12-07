# Departures

Brisk, precise and moving: the whole site as a departures board, one line per car, status in a column.

**Why:** serves `progress-you-can-see` and `filters-that-stay-put`. The market hides how much is left (`configurator-progress` fails in half the flows) and buries sort in menus (`search-filters-buried`). A departures board never hides either: every row carries its status, and the next one is first.

**Signature:** the board row. Every car is one flip-board row with columns: arrives, car, status, from. The status column reads ON TIME, 3 IN STOCK, or DELAYED in positive green or negative red. The row is on every screen: browse lists the cars as departures, detail is one departure opened up, reserve is the boarding pass.

**Borrowed from:** airport and rail departure boards: rows that flip, a status column, one line per departure, the next one first.

**Icons:** Phosphor, bold weight: thick strokes that read from across the room, like a board.

**Colour from:** `departures-palette` and `departures-97ce6246` on the Departures board: board white, steel grey and the dark board blue-green of a flip departures board (accent `#184860`).

## Layout

- Dark board, bright rows. The background is near-black; rows are separated by hairline rules; the header is caps in mono.
- Columns line up: arrives on the left, the car in the middle, the price right-aligned, the status in its own column.
- Phone: board header (brand in caps, the time), the board head row, then the departures. Primary action is a full-width board button.
- Everything a buyer needs to decide is on the row: date, car, monthly, status. Nothing hides behind a tap.

## Type

- **Display:** Archivo (`departures-type-archivo`): titles and car names in caps, bold, like a board you read from across the room.
- **Body:** Inter (`departures-type-inter`): fact labels, delivery lines.
- **Mono:** JetBrains Mono: dates, times, status, figures. Status in caps.

## Colour

- Near-black `--color-bg`, dark `--color-surface` for rows.
- Dark board blue-green `--color-accent` for: the primary button, the current step, the active filter chip, the board header rule.
- Positive green for ON TIME and grant yes; negative red for DELAYED and grant no.
- No shadows, small radii, hairline rules.

## Components

- **Board row** (Signature; `progress-you-can-see`, `filters-that-stay-put`): one departure per car, with a status column.
  ```html
  <div class="dep">
    <div class="date">16 Dec<span>Tue · 9 days</span></div>
    <div class="car"><h2>Kestrel Air</h2><p>292 miles WLTP · 135 kW · Grant: yes, £3,750 off</p></div>
    <div class="price"><b>£349 / mo</b><span>£31,900</span></div>
    <div class="status ok">On time</div>
  </div>
  ```
  ```css
  .dep { display: grid; grid-template-columns: 64px 1fr auto; gap: var(--space-2); padding: var(--space-4) 0; border-bottom: var(--border-width) solid var(--color-border); align-items: start; }
  .date { font: 500 var(--text-sm)/1.3 var(--font-mono); }
  .date span { display: block; font-weight: var(--weight-body); color: var(--color-text-muted); font-size: var(--text-xs); }
  .dep h2 { font: var(--weight-display) var(--text-md)/1.2 var(--font-display); text-transform: var(--case-display); letter-spacing: var(--tracking-display); }
  .dep p { font-size: var(--text-xs); color: var(--color-text-muted); margin-top: 2px; line-height: 1.4; }
  .price { text-align: right; }
  .price b { display: block; font: var(--weight-display) var(--text-md)/1.2 var(--font-display); }
  .price span { font-size: var(--text-xs); color: var(--color-text-muted); }
  .status { grid-column: 2 / 4; font: 600 var(--text-xs)/1.4 var(--font-mono); text-transform: uppercase; }
  .status.ok { color: var(--color-positive); }
  .status.late { color: var(--color-negative); }
  ```
- **Board header** (`filters-that-stay-put`): the board's column headings in mono caps, with the filter chips below as board tabs.
  ```html
  <div class="board-head"><span>Arrives</span><span>Car</span><span>From</span></div>
  <div class="filters"><span class="chip on">All departures</span><span class="chip">Before 25 Dec</span><span class="chip">Grant applies</span></div>
  ```
  ```css
  .board-head { display: grid; grid-template-columns: 64px 1fr auto; gap: var(--space-2); padding-bottom: var(--space-2); border-bottom: 2px solid var(--color-text); font: 500 var(--text-xs)/1.4 var(--font-mono); color: var(--color-text-muted); text-transform: uppercase; }
  .filters { display: flex; gap: var(--space-2); flex-wrap: wrap; margin-top: var(--space-3); }
  .chip { border: var(--border-width) solid var(--color-border); border-radius: var(--radius-sm); padding: 6px 10px; font: 500 var(--text-xs)/1.4 var(--font-mono); text-transform: uppercase; background: var(--color-surface); }
  .chip.on { background: var(--color-accent); color: var(--color-accent-text); border-color: var(--color-accent); }
  ```
- **Primary button** (`finance-apr-invisible`): full width on phone, square-cut, board blue, caps in mono, the label states the sum ("Reserve for £3,000").
  ```html
  <button class="primary">Reserve for £3,000</button>
  <p class="terms">6.9% APR · 48 months · £3,000 deposit · £19,752 total payable</p>
  ```
  ```css
  .primary { display: block; width: 100%; min-height: 56px; border: 0; border-radius: var(--radius-sm);
    background: var(--color-accent); color: var(--color-accent-text);
    font: 700 var(--text-sm)/1.2 var(--font-mono); text-transform: uppercase; letter-spacing: 0.05em; }
  .terms { margin: var(--space-2) 0 0; text-align: center; font-size: var(--text-xs); color: var(--color-text-muted); }
  ```
- **Progress** (`configurator-progress`): the flow as a departures board of its own: four steps as rows, the current one marked BOARDING.
  ```html
  <div class="steps">
    <p><span>1 · Your details</span><b>Done</b></p>
    <p><span>2 · Finance</span><b class="now">Boarding</b></p>
    <p><span>3 · Delivery</span><b>—</b></p>
    <p><span>4 · Confirm</span><b>—</b></p>
  </div>
  ```
  ```css
  .steps p { display: flex; justify-content: space-between; padding: var(--space-2) 0; border-bottom: var(--border-width) solid var(--color-border); font: 500 var(--text-sm)/1.4 var(--font-mono); }
  .steps b { text-transform: uppercase; font-size: var(--text-xs); color: var(--color-text-muted); }
  .steps b.now { color: var(--color-positive); }
  ```
- **Range as a timetable** (`range-with-its-basis`): the range block reads like a timetable: WLTP and winter as two departures, the charging stop as a connection.
  ```html
  <div class="timetable">
    <p><span>Range, WLTP</span><b>292 miles</b></p>
    <p><span>Range, winter</span><b>about 245 miles</b></p>
    <p><span>Charge, 10 to 80%</span><b>18 min · 135 kW</b></p>
  </div>
  ```
  ```css
  .timetable p { display: flex; justify-content: space-between; padding: var(--space-2) 0; border-bottom: var(--border-width) solid var(--color-border); font-size: var(--text-sm); }
  .timetable b { font-family: var(--font-mono); font-weight: 600; }
  ```

## Imagery

Car photos from the mood board, copied into `assets/departures/` and credited in `assets/README.md`: `alder-e1.jpg` (blue electric taxi, Mic V. CC BY 2.0), `kestrel-air.jpg` (orange concept car, smaedli CC BY 2.0), `fernway-grand.jpg` (cars in a green bay, jurvetson CC BY 2.0). Shown small on the detail screen only, in a square frame: the board is the picture on browse.

## Desktop

Top board header with the time; the departures in one wide table with all columns visible; on detail, the board row stays at the top as the car's header while the timetable scrolls below.

## Avoid

- Soft cards, rounded corners, warm paper, serif type.
- A status hidden in small print: status is its own column.
- A monthly figure without its APR, deposit and total on the same screen.
- The word "easy", "simple" or "effortless" anywhere.
