# Market Standard

The control: what the product would look like if it copied the market. A dark hero, a big car photo, white cards, the monthly figure first.

**Why:** the control copies the market's own measured palettes and fonts, so each direction can be judged against it. The market's sites open with a dark hero and a big car photo over white cards (`visual-sameness`), lead with Trustpilot stars (`trust-stars-not-proof`), and show the monthly figure first with the terms elsewhere (`finance-apr-invisible`).

**Signature:** none. The control has no Signature: it is the market's shape, on purpose.

**Icons:** Phosphor, regular weight.

**Colour from:** the market itself: white ground, black type, cinch's purple (`#481890`) as the accent, Montserrat as the display font, the most common palette and type in the competitors' measured brands.

## Layout

- Dark hero with a big car photo and a headline, then white cards below, exactly as the market does it.
- Cards with a photo on top, the monthly figure biggest, the cash price beneath, a "Get a quote" button.
- Trustpilot stars under the hero.

## Type

- **Display:** Montserrat: the market's geometric sans.
- **Body:** Inter.
- **Mono:** Roboto Mono: figures and dates.

## Colour

- White `--color-bg`, white cards, black text, purple `--color-accent` for buttons and links.

## Components

- **Hero** (`visual-sameness`): dark panel, car photo, headline "MAKE THE EV CHOICE" style, search bar.
  ```html
  <div class="hero">
    <img src="../assets/market-standard/kestrel-air.jpg" alt="Kestrel Air, slate blue">
    <h1>Make the EV choice</h1>
    <p>Save up to £3,750 with the EV grant. Shop EV deals now.</p>
  </div>
  ```
  ```css
  .hero { background: var(--color-text); color: var(--color-bg); border-radius: var(--radius-lg); overflow: hidden; }
  .hero img { width: 100%; height: 180px; object-fit: cover; }
  .hero h1 { padding: var(--space-4) var(--space-4) 0; font: var(--weight-display) var(--text-2xl)/1.1 var(--font-display); text-transform: uppercase; }
  .hero p { padding: var(--space-2) var(--space-4) var(--space-4); font-size: var(--text-sm); color: var(--color-text-muted); }
  ```
- **Car card** (`monthly-price-first`): photo, monthly figure biggest, cash beneath, stars, button.
  ```html
  <div class="car">
    <img src="../assets/market-standard/kestrel-air.jpg" alt="Kestrel Air, slate blue">
    <div class="car-body">
      <h2>Kestrel Air</h2>
      <p class="monthly">£349 <span>/ month</span></p>
      <p class="cash">£31,900 cash</p>
      <p class="stars">★★★★★ Rated Excellent · Trustpilot</p>
      <button class="primary">Get a quote</button>
    </div>
  </div>
  ```
  ```css
  .car { border-radius: var(--radius-lg); background: var(--color-surface); box-shadow: var(--shadow-md); overflow: hidden; margin-top: var(--space-4); }
  .car img { width: 100%; height: 160px; object-fit: cover; }
  .car-body { padding: var(--space-4); }
  .monthly { margin-top: var(--space-2); font: var(--weight-display) var(--text-xl)/1.2 var(--font-display); }
  .monthly span { font: var(--weight-body) var(--text-sm)/1.4 var(--font-body); color: var(--color-text-muted); }
  .cash { font-size: var(--text-sm); color: var(--color-text-muted); }
  .stars { margin-top: var(--space-2); font-size: var(--text-xs); }
  .primary { display: block; width: 100%; min-height: 48px; margin-top: var(--space-3); border: 0; border-radius: var(--radius-md);
    background: var(--color-accent); color: var(--color-accent-text); font: 600 var(--text-md)/1.2 var(--font-body); }
  ```
- **Primary button**: purple, rounded, "Get a quote" or "Reserve".
- **Progress**: a simple bar with a percent, as the market does it where it does it at all.

## Imagery

Car photos from the mood board, copied into `assets/market-standard/` and credited in `assets/README.md`: `alder-e1.jpg` (blue electric taxi, Mic V. CC BY 2.0), `kestrel-air.jpg` (orange concept car, smaedli CC BY 2.0), `fernway-grand.jpg` (cars in a green bay, jurvetson CC BY 2.0). Shown large, full-bleed, as the market shows them.

## Desktop

Dark hero across the top, search bar in the middle, cards in three columns below, Trustpilot strip under the hero.

## Avoid

- Anything that makes this look like a direction: no Signature, no receipt, no journey line, no ticket, no board.
- Showing the APR, deposit and total on the card: the control keeps them where the market keeps them, behind a tap.
