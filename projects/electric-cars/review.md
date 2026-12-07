# Visual review: All In (electric-cars)

Reviewed 2026-12-07, Round 1, from full-size renders at 390×844 and 1440×900 plus full-page captures. Nine questions per screen, scored against the brief and each style's `style.md`. Fixes made after Round 1 are listed under each failing screen and re-scored in Round 2.

## Clear Ledger

### browse
1. First glance: the eye lands on the headline "Every car, priced with everything on it.", then the rust SEARCH 3 CARS button, then the Alder E1 photo. That is what the brief says matters most. **pass**
2. Main action: "SEARCH 3 CARS", full width, rust, directly under the filter chips, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the headline); monthly figures are the next step down; receipt strips are smaller still. **pass**
4. Content: every brief heading, label, name and number present word for word, including all three cars, grant lines, WLTP and winter figures, charging, APR, term, deposit, delivery. **pass**
5. Principles: range with its winter figure on every card; monthly and cash together with APR, term and deposit; grant yes/no on the car; the receipt strip carries the whole price. **pass**
6. Distinct: ruled ledger rows, dotted leaders, torn-edge receipt strip and mono figures read as a ledger, not as the other styles. Signature receipt strip on every screen. **pass**
7. Finish: no placeholders, no cut-off text; the charging value "72 kW peak · 10 to 80% in 28 min" wraps mid-phrase across two lines but stays legible. **pass**
8. Desktop: top nav, left filter panel, three-column cards, right "Your week: 180 miles" panel; the width is used. **pass**
9. Believable: yes, at a glance it reads as a shipped store page. Biggest gap: the Kestrel Air photo is an orange concept car while the copy says slate blue. **pass**

### detail
1. First glance: the eye lands on "Kestrel Air", then the large orange photo, then the £349 a month price row. **pass**
2. Main action: "RESERVE THIS CAR", full width, rust, after the terms receipt; one short scroll below the first viewport, in the order the brief sets. **pass**
3. Hierarchy: one biggest thing (the car name); the price row is next; the receipt strips step down from there. **pass**
4. Content: every brief item present, including the journey sentence, trust terms and the comparison table. **fail**
5. Principles: WLTP and winter in the same size; monthly and cash together; grant line; the receipt strip itemises the whole price. **pass**
6. Distinct: ruled rows and receipt strips throughout; the Signature is on the screen. **pass**
7. Finish: no placeholders, no overflow; the comparison table stays inside its columns. **pass**
8. Desktop: photo left, receipt pinned in a right rail, comparison table below; the width is used. **pass**
9. Believable: yes. Biggest gap: the photo is orange, the copy says slate blue. **pass**

Fixes:
- In the comparison table, write "about 178 miles in winter", "about 245 miles in winter" and "about 300 miles in winter" (the word "miles" was missing after each winter figure).

### reserve
1. First glance: the eye lands on "Reserve the Kestrel Air", then the "STEP 2 OF 4 · FINANCE · 50%" progress bar. **pass**
2. Main action: "RESERVE FOR £3,000", full width, rust, at the end of the form, one scroll down. **pass**
3. Hierarchy: one biggest thing (the heading); the £349 a month figure is next; the deposit field and delivery options step down. **pass**
4. Content: every brief item present, including the itemised price, both delivery options and the terms. **pass**
5. Principles: deposit is editable with its minimum shown; APR, term, deposit and total payable are all on the screen; the receipt strip itemises the whole price. **pass**
6. Distinct: ruled rows, dotted leaders and the receipt strip; the Signature is on the screen. **pass**
7. Finish: the four steps run together as "1Your detailsDone" and "2FinanceYou are here · 50%", with no gap between number, label and note. **fail**
8. Desktop: steps on the left, form in the middle, receipt pinned on the right; the width is used. **pass**
9. Believable: yes. **pass**

Fixes:
- The `.steps` rules were inside the `@media (min-width: 900px)` block, so they never applied on phone. Move the `.steps`, `.steps .step`, `.steps .step .n` and `.steps .step .s-note` rules out of the media query so the steps render as spaced flex rows on phone too.

### listing
1. First glance: the eye lands on the "All In" name and the receipt icon, then the GET button. **pass**
2. Main action: "GET", full width, rust, under the app header, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the app name); the three numbered lines step down; the receipt strip is smaller still. **pass**
4. Content: every brief item present, including the three lines and "Free to browse. No account needed to compare cars." **fail**
5. Principles: the receipt strip shows the whole price on the listing itself; the three lines name range, price and grant. **pass**
6. Distinct: the receipt strip and dotted leaders; the Signature is on the screen. **pass**
7. Finish: the three screenshot minis are static framed copies, no iframes; no placeholders or overflow. **pass**
8. Desktop: header and GET on one row, screenshots in a row of three; the width is used. **pass**
9. Believable: yes. **pass**

Fixes:
- In the detail screenshot mini, write "about 245 miles in winter" (the word "miles" was missing).

## The Long Way

### browse
1. First glance: the eye lands on the headline, then the journey line (London to Cornwall, 1 stop at Exeter), then the Alder E1 photo. **pass**
2. Main action: "SEARCH 3 CARS" is not on this screen; the per-card "See this car" green button is the action, full width on the first card, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the headline); the journey line is next; monthly figures step down. **pass**
4. Content: the winter figures read "about 178 in winter", "about 245 in winter" and "about 300 in winter" with the word "miles" missing. **fail**
5. Principles: the journey line sits under every car; WLTP and winter are the same size with winter in accent green; monthly and cash together. **pass**
6. Distinct: the journey line with its stop dots, green accent and Fraunces display type read differently from every other style. Signature journey line on the screen. **pass**
7. Finish: no placeholders, no cut-off text; the compare bar sits in flow after the cards. **pass**
8. Desktop: top nav, left filter panel, three-column cards, right "Your week: 180 miles" panel; the width is used. **pass**
9. Believable: yes. Biggest gap: the same London to Cornwall line repeats identically under every car, even though the journey sentence belongs to the Kestrel Air. **pass**

Fixes:
- On all three cards, write "about 178 miles in winter", "about 245 miles in winter" and "about 300 miles in winter" (the word "miles" was missing).

### detail
1. First glance: the eye lands on "Kestrel Air", then the large orange photo, then "How far it goes" with 292 miles WLTP and about 245 miles in winter in green. **pass**
2. Main action: "Reserve this car", full width, green, after the trust block, one short scroll down. **pass**
3. Hierarchy: one biggest thing (the car name); the price row is next; the journey block steps down. **pass**
4. Content: the comparison table reads "about 178 in winter", "about 245 in winter" and "about 300 in winter" with the word "miles" missing. **fail**
5. Principles: WLTP and winter in the same size; the journey block names the stop and the full London to Cornwall sentence; monthly and cash together. **pass**
6. Distinct: the journey line, green accent and Fraunces display type; the Signature is on the screen. **pass**
7. Finish: no placeholders, no overflow. **pass**
8. Desktop: photo left, price block pinned in a right rail, comparison table below; the width is used. **pass**
9. Believable: yes. Biggest gap: the photo is orange, the copy says slate blue. **pass**

Fixes:
- In the comparison table, write "about 178 miles in winter", "about 245 miles in winter" and "about 300 miles in winter" (the word "miles" was missing).

### reserve
1. First glance: the eye lands on "Reserve the Kestrel Air", then the four-dot progress with step 2 current, then the delivery journey line. **pass**
2. Main action: "Reserve for £3,000", full width, green, at the end of the form. **pass**
3. Hierarchy: one biggest thing (the heading); the £349 a month figure is next; the itemised price steps down. **pass**
4. Content: every brief item present, including the itemised price, both delivery options and the terms. **pass**
5. Principles: deposit is editable with its minimum shown; APR, term, deposit and total payable are all on the screen; progress is visible as dots and a bar. **pass**
6. Distinct: the journey line, green accent and Fraunces display type; the Signature is on the screen. **pass**
7. Finish: no placeholders, no overflow; the delivery journey line stretches the journey metaphor to delivery but stays coherent. **pass**
8. Desktop: form on the left, summary and itemised price pinned on the right, four steps listed; the width is used. **pass**
9. Believable: yes. **pass**

### listing
1. First glance: the eye lands on the green app icon with the journey-line motif, then "All In", then the GET button. **pass**
2. Main action: "Get", full width, green, under the app header, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the app name); the journey line is next; the three checked lines step down. **pass**
4. Content: every brief item present, including the three lines and "Free to browse. No account needed to compare cars." **pass**
5. Principles: the journey line is on the listing; the three lines name range, price and grant. **pass**
6. Distinct: the journey line, green accent and Fraunces display type; the Signature is on the screen. **pass**
7. Finish: the three screenshot minis are static framed copies, no iframes; no placeholders or overflow. **pass**
8. Desktop: header and GET on one row, screenshots in a row of three; the width is used. **pass**
9. Believable: yes. **pass**

## Showroom

### browse
1. First glance: the eye lands on the headline, then the Alder E1 photo, then the ticket with its red INSPECTED seal. **pass**
2. Main action: "See this car", red, on each ticket, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the headline); the monthly figure is next; the fact rows step down. **pass**
4. Content: every brief heading, label, name and number present word for word, including all three cars, grant lines, WLTP and winter figures, charging, APR, term, deposit, delivery. **pass**
5. Principles: range with its winter figure on every ticket; monthly and cash together with APR, term and deposit; grant yes/no on the ticket; the seal carries the trust terms. **pass**
6. Distinct: the window ticket with its stamped INSPECTED seal, warm paper ground and Newsreader display type read differently from every other style. Signature ticket on the screen. **pass**
7. Finish: no placeholders, no cut-off text; the compare bar sits in flow after the cards. **pass**
8. Desktop: top nav, left filter panel, three-column tickets, right "Your week: 180 miles" panel; the width is used. **pass**
9. Believable: yes. Biggest gap: the Kestrel Air photo is orange, the copy says slate blue. **pass**

### detail
1. First glance: the eye lands on "Kestrel Air", then the large orange photo, then the ticket with its INSPECTED seal. **pass**
2. Main action: "Reserve this car", full width, red, inside the ticket, one short scroll down. **pass**
3. Hierarchy: one biggest thing (the car name); the £349 a month price is next; the range card steps down. **pass**
4. Content: every brief item present, including the journey sentence, trust terms and the delivery line. **pass**
5. Principles: WLTP and winter in the same size; monthly and cash together; grant line; the ticket carries the trust terms and delivery. **pass**
6. Distinct: the window ticket with its stamped seal; the Signature is on the screen. **pass**
7. Finish: no placeholders, no overflow. **pass**
8. Desktop: photo left, ticket pinned in a right rail; the width is used. **pass**
9. Believable: yes. Biggest gap: the photo is orange, the copy says slate blue. **pass**

### reserve
1. First glance: the eye lands on "Reserve the Kestrel Air", then the "Step 2 of 4: finance · 50%" progress bar. **pass**
2. Main action: "Reserve for £3,000", full width, red, at the end of the form. **pass**
3. Hierarchy: one biggest thing (the heading); the £349 a month figure is next; the itemised price steps down. **pass**
4. Content: every brief item present, including the itemised price, both delivery options and the terms. **pass**
5. Principles: deposit is editable with its minimum shown; APR, term, deposit and total payable are all on the screen; the steps list shows where you are. **pass**
6. Distinct: the ticket form and the red seal colour; the Signature is on the screen. **pass**
7. Finish: no placeholders, no overflow. **pass**
8. Desktop: steps on the left, form in the middle, ticket and itemised price pinned on the right; the width is used. **pass**
9. Believable: yes. **pass**

### listing
1. First glance: the eye lands on the red "A" app icon, then "All In", then the GET button. **pass**
2. Main action: "Get", full width, red, under the app header, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the app name); the ticket is next; the three numbered lines step down. **pass**
4. Content: every brief item present, including the three lines and "Free to browse. No account needed to compare cars." **pass**
5. Principles: the ticket shows the whole price on the listing itself; the three lines name range, price and grant. **pass**
6. Distinct: the window ticket with its stamped INSPECTED seal; the Signature is on the screen. **pass**
7. Finish: the three screenshot minis are static framed copies, no iframes; no placeholders or overflow. **pass**
8. Desktop: header and ticket side by side, screenshots in a row of three; the width is used. **pass**
9. Believable: yes. **pass**

## Departures

### browse
1. First glance: the eye lands on "EVERY CAR, PRICED WITH EVERYTHING ON IT." in large Archivo caps, then the board head (ARRIVES / CAR / FROM), then the Alder E1 board row. **pass**
2. Main action: "See this car" on each board row, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the headline); the board rows are next; the timetable facts step down. **pass**
4. Content: every brief heading, label, name and number present word for word, including all three cars, grant lines, WLTP and winter figures, charging, APR, term, deposit, delivery. **pass**
5. Principles: range with its winter figure on every row; monthly and cash together with APR, term and deposit; grant yes/no on the row; the board row carries the arrival date and status. **pass**
6. Distinct: board rows, mono timetable, dark ground and Archivo caps read differently from every other style. Signature board row on the screen. **pass**
7. Finish: the sticky compare bar cut the first card's grant line in half in the first viewport ("Grant: yes, £3,750 off · £20,750 after grant" half hidden behind the bar). **fail**
8. Desktop: the three cars were three narrow columns of about 200px inside the middle column, so "Range, WLTP" wrapped to two lines, values wrapped onto two or three lines, and the finance line was cut at the fold. **fail**
9. Believable: yes, at a glance. Biggest gap: no car photo on browse, by design, so the board has to carry the whole sale. **pass**

Fixes:
- Make the compare bar `position: static` so it sits in flow after the cards instead of sticking over the first card's grant line.
- On desktop, lay the three cars out as full-width board rows in a single column instead of three narrow columns: change `.board` to `display: block` and restore `.dep` as a grid (`grid-template-columns: 90px 1fr auto`) with the card frame, so timetable labels and values each sit on one line.

### detail
1. First glance: the eye lands on "KESTREL AIR" in large Archivo caps, then the small car photo, then the full-width RESERVE THIS CAR button. **pass**
2. Main action: "RESERVE THIS CAR", full width, blue, directly under the photo, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the car name); the price is next; the timetable rows step down. **pass**
4. Content: every brief heading, label, name and number present word for word. The photo is 180px square while the brief says "Car photo, large"; the style's Imagery section says small on detail only, and the style was followed. **pass**
5. Principles: WLTP and winter in the same size; the ONE JOURNEY block names the stop and the full sentence; monthly and cash together in THE PRICE. **pass**
6. Distinct: board row, mono timetable, dark ground and Archivo caps; the Signature is on the screen. **pass**
7. Finish: no placeholders, no overflow. **pass**
8. Desktop: photo and board row left, THE PRICE panel pinned on the right; the width is used. **pass**
9. Believable: yes. Biggest gap: the photo is small and orange, the copy says slate blue. **pass**

### reserve
1. First glance: the eye lands on "RESERVE THE KESTREL AIR" in large Archivo caps, then the "STEP 2 OF 4: FINANCE" bar at 50%. **pass**
2. Main action: "RESERVE FOR £3,000", full width, blue, at the end of the form. **pass**
3. Hierarchy: one biggest thing (the heading); the £349 a month figure is next; the itemised price steps down. **pass**
4. Content: every brief item present, including the itemised price, both delivery options and the terms. **pass**
5. Principles: deposit is editable with its minimum shown; APR, term, deposit and total payable are all on the screen; the board row shows the step as BOARDING. **pass**
6. Distinct: board row, mono timetable, dark ground; the Signature is on the screen. **pass**
7. Finish: no placeholders, no overflow; the "Total payable" label wraps onto two lines but stays legible. **pass**
8. Desktop: form on the left, boarding pass summary pinned on the right, steps listed; the width is used. **pass**
9. Believable: yes. **pass**

### listing
1. First glance: the eye lands on the "AI / ALL IN" app icon, then "ALL IN", then the GET button. **pass**
2. Main action: "Get", full width, blue, under the app header, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the app name); the board row is next; the three numbered lines step down. **pass**
4. Content: every brief item present, including the three lines and "Free to browse. No account needed to compare cars." **pass**
5. Principles: the board row shows the whole price on the listing itself; the three lines name range, price and grant. **pass**
6. Distinct: board row, mono timetable, dark ground; the Signature is on the screen. **pass**
7. Finish: the three screenshot minis are static framed copies, no iframes; no placeholders or overflow. **pass**
8. Desktop: header and GET on one row, screenshots in a row of three; the width is used. **pass**
9. Believable: yes. **pass**

## Market Standard (control)

### browse
1. First glance: the eye lands on the large orange car photo, then "EVERY CAR, PRICED WITH EVERYTHING ON IT." in white on black, then the search field. **pass**
2. Main action: the search field, full width, in the black hero, inside the first 844px; per-card "See this car" buttons follow. **pass**
3. Hierarchy: one biggest thing (the hero headline); the photo is next; monthly figures step down. **pass**
4. Content: the cards omit APR, term and deposit, showing only monthly and cash with a "See this car" button. The brief says the card carries "6.9% APR · 48 months · £3,000 deposit". **fail**
5. Principles: monthly first and cash together, as the market does; the winter figure is on the card but smaller than WLTP, as the market does. **pass**
6. Distinct: dark hero, big car photo, white cards, purple buttons and Trustpilot stars read as the market, not as any direction. No Signature, on purpose. **pass**
7. Finish: the sticky compare bar covered the Alder E1 £289 price in the first viewport, leaving only the top of the figures visible behind the bar. **fail**
8. Desktop: full-width hero photo with the headline over it, filter panel left, three-column cards, right "Your week" panel; the width is used. **pass**
9. Believable: yes, it reads as a real marketplace page. **pass**

Fixes:
- Q4: none. The omission is deliberate control behaviour: the control keeps APR, term and deposit behind a tap, as the market does, and this is recorded in the style notes. No fix.
- Q7: make the compare bar `position: static` so it sits in flow after the cards instead of sticking over the first card's price.

### detail
1. First glance: the eye lands on "Kestrel Air", then the large orange photo, then the "Range and charging" card. **pass**
2. Main action: "Reserve this car", full width, purple, after the price row, one short scroll down. **pass**
3. Hierarchy: one biggest thing (the car name); the price row is next; the range card steps down. **pass**
4. Content: every brief item present, including the journey sentence, trust terms and the delivery line. **pass**
5. Principles: monthly and cash together with APR, term, deposit and total payable under the price; the winter figure is on the card, smaller than WLTP, as the market does. **pass**
6. Distinct: dark hero, big photo, white cards and Trustpilot stars; no Signature, on purpose. **pass**
7. Finish: the "Charging speed" value wraps mid-phrase ("135 kW peak · 10 to 80% in 18" / "minutes") but stays legible; no placeholders or overflow. **pass**
8. Desktop: photo left, price block pinned in a right rail; the width is used. **pass**
9. Believable: yes. Biggest gap: the photo is orange, the copy says slate blue. **pass**

### reserve
1. First glance: the eye lands on "Reserve the Kestrel Air", then the "Step 2 of 4: finance · 50%" progress bar. **pass**
2. Main action: "Reserve for £3,000", full width, purple, at the end of the form. **pass**
3. Hierarchy: one biggest thing (the heading); "The whole price" itemised block is next; the finance form steps down. **pass**
4. Content: every brief item present, including the itemised price, both delivery options and the terms. **pass**
5. Principles: the whole price is itemised first; deposit is editable with its minimum shown; APR, term, deposit and total payable are all on the screen. **pass**
6. Distinct: white cards, purple buttons and Trustpilot stars; no Signature, on purpose. **pass**
7. Finish: no placeholders, no overflow. **pass**
8. Desktop: steps on the left, form in the middle, price pinned on the right; the width is used. **pass**
9. Believable: yes. **pass**

### listing
1. First glance: the eye lands on the car photo app icon, then "All In", then the GET button. **pass**
2. Main action: "Get", full width, purple, under the app header, inside the first 844px. **pass**
3. Hierarchy: one biggest thing (the app name); the hero mini is next; the three numbered lines step down. **pass**
4. Content: every brief item present, including the three lines and "Free to browse. No account needed to compare cars." **pass**
5. Principles: the hero mini shows the whole price on the card; the three lines name range, price and grant. **pass**
6. Distinct: dark hero mini, white cards and purple buttons; no Signature, on purpose. **pass**
7. Finish: the three screenshot minis are static framed copies, no iframes; no placeholders or overflow. **pass**
8. Desktop: header and GET on one row, screenshots in a row of three; the width is used. **pass**
9. Believable: yes. **pass**

## Round 1 scores

- Clear Ledger: browse 9/9, detail 8/9, reserve 8/9, listing 8/9. Fails: detail Q4, reserve Q7, listing Q4.
- The Long Way: browse 8/9, detail 8/9, reserve 9/9, listing 9/9. Fails: browse Q4, detail Q4.
- Showroom: browse 9/9, detail 9/9, reserve 9/9, listing 9/9. No fails.
- Departures: browse 7/9, detail 9/9, reserve 9/9, listing 9/9. Fails: browse Q7, browse Q8.
- Market Standard: browse 7/9, detail 9/9, reserve 9/9, listing 9/9. Fails: browse Q4 (deliberate, no fix), browse Q7.

Round 1 total: 7 fails. Six were fixed and are re-scored in Round 2 below. One (Market Standard browse Q4) is deliberate control behaviour and has no fix.

## Round 2 (2026-12-07)

Re-scored only the questions that failed, from fresh renders at 390×844 and 1440×900 after the fixes.

- Clear Ledger detail Q4: the comparison table now reads "214 miles WLTP · about 178 miles in winter", "292 miles WLTP · about 245 miles in winter" and "355 miles WLTP · about 300 miles in winter". **pass**
- Clear Ledger reserve Q7: the steps now read "1 Your details ... Done", "2 Finance ... You are here · 50%", "3 Delivery", "4 Confirm", spaced as flex rows with the note pushed right. **pass**
- Clear Ledger listing Q4: the detail screenshot mini now reads "about 245 miles in winter". **pass**
- The Long Way browse Q4: all three cards now read "about 178 miles in winter", "about 245 miles in winter" and "about 300 miles in winter". **pass**
- The Long Way detail Q4: the comparison table now reads "about 178 miles in winter", "about 245 miles in winter" and "about 300 miles in winter". **pass**
- Departures browse Q7: the grant line "Grant: yes, £3,750 off · £20,750 after grant" is fully visible in green; the compare bar now sits in flow after the cards. **pass**
- Departures browse Q8: the three cars are full-width board rows; every timetable label and value sits on one line ("Range, WLTP 214 miles", "Charge, 10 to 80% 28 min · 72 kW", "Finance 6.9% APR · 48 months · £3,000 deposit"), with SEE THIS CAR and COMPARE buttons under each row. **pass**
- Market Standard browse Q7: the Alder E1 card's name and £289 price are fully visible; the compare bar now sits in flow after the cards. **pass**

## Round 2 scores

- Clear Ledger: browse 9/9, detail 9/9, reserve 9/9, listing 9/9.
- The Long Way: browse 9/9, detail 9/9, reserve 9/9, listing 9/9.
- Showroom: browse 9/9, detail 9/9, reserve 9/9, listing 9/9.
- Departures: browse 9/9, detail 9/9, reserve 9/9, listing 9/9.
- Market Standard: browse 8/9, detail 9/9, reserve 9/9, listing 9/9.

Round 2 total: 0 fails left. The one remaining noted item is Market Standard browse Q4, deliberate control behaviour with no fix: the control keeps APR, term and deposit behind a tap, as the market does.

Known gaps that are not scored fails: the car photos are openly licensed stand-ins, credited in `assets/README.md`, and the Kestrel Air photo is an orange concept car while the copy says slate blue; the same London to Cornwall journey line repeats identically under every car on The Long Way browse, by that style's design.
