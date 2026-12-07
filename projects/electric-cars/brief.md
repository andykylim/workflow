# All In

**Idea:** Every car, priced with everything on it. A site for selling electric cars in the UK: browse, compare real range, charging and finance, and reserve a car online.
**Audience:** People buying an electric car online in the UK: browsing, comparing, checking real range, charging and finance, and reserving. They shop by monthly budget, they want to know what a car costs them in winter, and they do not want to assemble the price from three screens.

## The cars

Three cars, the same in every style. All prices are the site's own, for the mockups.

| Car | Cash | Grant | After grant | Monthly | APR | Deposit | Term | WLTP | Winter | Charging | Full charge at home | Delivery |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Alder E1, hatchback, glacier white | £24,500 | Yes, £3,750 off | £20,750 | £289 | 6.9% | £3,000 | 48 months | 214 miles | about 178 miles | 72 kW peak, 10 to 80% in 28 min | £9.40, 5p a mile | 12 days, free |
| Kestrel Air, saloon, slate blue | £31,900 | Yes, £3,750 off | £28,150 | £349 | 6.9% | £3,000 | 48 months | 292 miles | about 245 miles | 135 kW peak, 10 to 80% in 18 min | £11.20, 5p a mile | 9 days, free |
| Fernway Grand, SUV, forest green | £42,500 | No, above the £37,000 cap | £42,500 | £459 | 6.9% | £3,000 | 48 months | 355 miles | about 300 miles | 150 kW peak, 10 to 80% in 22 min | £13.80, 5p a mile | 14 days, free |

Every car: 3-year warranty, 14-day money-back guarantee, inspected, delivered to your door. Total payable: Alder E1 £16,872 over 48 months plus £3,000 deposit; Kestrel Air £19,752 plus £3,000 deposit; Fernway Grand £25,032 plus £3,000 deposit. (Monthly × 48 + deposit + the £3,750 grant already taken off the cash price where it applies.)

## Screens

### Browse cars (`browse`)
Purpose: Monday 7 Dec, 8:10 pm. A buyer on the sofa compares the three cars and wants the real monthly cost, the winter range and whether the grant applies, without scrolling or tapping into each one.
Content:
- Title "Every car, priced with everything on it." Subtitle "Range in winter, charging time, monthly and cash, grant, delivery. No second screen."
- Filters as visible chips: "All cars", "Under £30k", "300+ miles", "Grant applies", "Monthly". Sort line: "3 cars match · sorted by monthly cost, low first".
- The three cars as cards, in monthly order: Alder E1, Kestrel Air, Fernway Grand. Each card: car photo, name, monthly figure and cash price together, grant line ("Grant: yes, £3,750 off · £20,750 after grant" or "Grant: no, this car is above the £37,000 cap"), four facts (WLTP with winter figure, charging kW and 10 to 80% minutes, full-charge cost at home and pence per mile, APR with term and deposit), delivery line ("Delivered to your door in 12 days · free · 3-year warranty · 14-day money back"), buttons "See this car" and "Compare".
- A "Compare" bar appears when two cars are chosen: "Compare 2 cars".
- Desktop also shows: top navigation (Browse, Compare, How it works, Charging, Help); a left filter panel (price, monthly budget, range, make, grant, delivery by date) with the live count "3 cars match" inside the search button; the cards in three columns; a right panel "Your week: 180 miles" showing the weekly charging cost for each car.

Design notes:
- Every range figure carries its basis and its real-world figure, in the same size (`range-with-its-basis`).
- Monthly and cash together, grant yes or no under the price (`price-with-everything-on-it`).
- Filters visible at the top, never nested in another menu; the search button carries the live count (`filters-that-stay-put`, `filter-count-feedback`).
- Warranty, money-back and inspection on every card (`trust-as-terms-not-stars`).

### Car detail (`detail`)
Purpose: The buyer has tapped "See this car" on the Kestrel Air and wants the whole picture before reserving: what it costs, how far it goes in winter, how it charges, and what happens if they change their mind.
Content:
- Title "Kestrel Air", subtitle "Saloon · slate blue · 5 seats · 4 doors".
- Car photo, large.
- Price block: "£349 a month" and "£31,900 cash" on one row; grant line "Grant: yes, £3,750 off · £28,150 after grant"; finance line "6.9% APR · 48 months · £3,000 deposit · £19,752 total payable".
- Range block: "292 miles WLTP" and "about 245 miles in winter" in the same size; "135 kW peak · 10 to 80% in 18 minutes"; "£11.20 a full charge at home · 5p a mile".
- Journey block: "London to Cornwall, 280 miles: 1 stop, 18 minutes at Exeter services, £12.40 charging on the way. You arrive with 85 miles left."
- Trust block: "3-year warranty · 14-day money back · inspected · delivered to your door in 9 days, free".
- Actions: "Reserve this car" (primary), "Compare with Alder E1", "Save for later".
- Desktop also shows: the price block pinned on the right while the detail scrolls; a comparison table against the Alder E1 and Fernway Grand (price, monthly, range, charging, warranty, delivery) in columns; a "Charging near you" panel listing three chargers with kW and distance.

Design notes:
- One cash price row and one monthly price row, never the same figure twice (`monthly-behind-a-tap`).
- Range with its basis and winter figure, charging speed and cost beside it (`range-with-its-basis`, `charging-cost-absent`).
- Delivery with date and cost before the buyer commits (`delivery-collection-absent`).
- Trust as terms, not stars (`trust-as-terms-not-stars`).

### Reserve and finance (`reserve`)
Purpose: The buyer has chosen the Kestrel Air and is reserving it: deposit, finance terms, delivery, and the moment they commit.
Content:
- Header: "Reserve the Kestrel Air", progress "Step 2 of 4: finance", progress bar 50%.
- The car summary: "Kestrel Air · slate blue · £31,900 · £28,150 after grant".
- Finance form: deposit as an editable field "£3,000" with "minimum £1,000" beside it; monthly figure that updates with the deposit, "£349 a month"; term "48 months"; APR "6.9% APR"; total payable "£19,752 over 48 months, plus £3,000 deposit".
- Delivery: "Delivered to your door by 16 December · free" or "Collect from London, 9 December".
- The whole price, itemised: cash £31,900; grant −£3,750; after grant £28,150; deposit £3,000; 48 × £349 = £16,752; total payable £19,752.
- Terms in plain text under the price: "3-year warranty · 14-day money back · inspected · cancel free until delivery".
- Button "Reserve for £3,000" (primary), link "Back to the car".
- Desktop also shows: the car summary and the itemised price pinned on the right; the four steps listed (1 Your details, 2 Finance, 3 Delivery, 4 Confirm) with step 2 current.

Design notes:
- APR, deposit, term and total payable on the same screen as the monthly figure and the Reserve button (`finance-apr-invisible`).
- The deposit is an editable field that updates the monthly figure live (`deposit-control`).
- Progress with a percent and a step label, visible on every step (`configurator-progress`, `progress-you-can-see`).
- Delivery with date and cost beside the button (`delivery-collection-absent`).

### Store listing (`listing`)
Purpose: what someone sees before installing, in the store.
Content:
- App icon, name "All In", subtitle "Every car, priced with everything on it.", "Shopping · Free".
- Button "Get".
- Three lines:
  1. "Range with its winter figure, charging speed and 10 to 80% time on every card."
  2. "Monthly and cash together, with APR, deposit and total before you tap Buy."
  3. "Grant yes or no on the car, and delivery with date and cost."
- Price line: "Free to browse. No account needed to compare cars."
- Three store screenshots, captioned "The whole price on one card", "The winter range, not just WLTP", "Finance with its terms on show", each a framed copy of the top of the browse, detail and reserve screens.
- Desktop shows it as the store's web page: the same content, screenshots in a row.

Design notes:
- Outcome in the buyer's words, never "easy", "simple" or "effortless".
- The price stated once, plainly.

## Design principles

From `research.json` → `direction.principles`:

1. **Every range figure carries its basis and its real-world figure** (`range-with-its-basis`). WLTP and a real-world figure in the same size, with charging speed, 10 to 80% time and the cost of a full charge beside them.
2. **The price on the card is the whole price** (`price-with-everything-on-it`). Monthly and cash together, grant yes or no with the grant-adjusted price as the headline where it applies, APR, deposit, term and total payable under the monthly figure before the Buy button.
3. **Filters stay applied and say how many cars they leave** (`filters-that-stay-put`). Sort and the five most-used filters visible at the top, active filters as removable chips, live count in the search button.
4. **Trust is stated as terms, not stars** (`trust-as-terms-not-stars`). Warranty, money-back and inspection on every card, delivery with date and cost before committing, a Compare button that opens one table.
5. **Ownership opens on the number that matters and never locks the owner out** (`ownership-that-stays-signed-in`). Charge and range the largest text, the owner stays signed in.
6. **Every multi-step flow shows how much is left** (`progress-you-can-see`). A progress bar with a percent and a step label on every reserve and finance flow.

## From research

- `browse` answers `range-never-labelled`, `finance-without-apr`, `grant-not-on-the-car` and `monthly-and-cash-together`.
- `detail` answers `range-never-labelled`, `finance-without-apr` and `grant-not-on-the-car`.
- `reserve` answers `finance-without-apr` and `grant-not-on-the-car`.
- `listing` answers `monthly-and-cash-together`.
