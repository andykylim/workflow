# Visual review: Theo Fitness

Reviewed 2026-12-06 against `brief.md` (Design principles and per-screen Design notes) and each project style's `style.md`. Screens were rendered at 390x844 and 1440x900, plus full-page phone captures, because the stored previews are too small to read. Brief content was also checked word for word against the HTML.

**Scope.** All three project styles: Squishy Quest, Clear Plan and Market Bright (control). Market Bright has no Signature. It is the control, so question 6 for it asks only whether it reads differently from the two directions.

**Round 1 fails: Squishy Quest 12, Clear Plan 11, Market Bright 9, out of 27 answers per style.** The same fails repeat on every screen: question 6 (no Signature, same component forms in different colours), question 7 (Milo is a tiny blob, the move is a stick figure, no session thumbnails), and question 9 (not believable as a shipped product, because of the illustration). Desktop layouts pass everywhere. Brief content is present everywhere.

## Squishy Quest

### home
1. First glance: "Hi Theo" in large type, then the "Squishy Quest" job card with the vermilion Start button. The job comes first, as the brief asks. **pass**
2. Main action: "Start Squishy Quest 10", full width, about 56px tall, in the first 844px. **pass**
3. Hierarchy: "Hi Theo" biggest, "Squishy Quest" a step down, the Start button third. Three levels. **pass**
4. Content: every brief item is present on phone and desktop, word for word. **pass**
5. Principles: one job with time and Start button; streak chip with freeze; three choices; week strip with done, today and rest. **pass**
6. Distinct: same single-column card stack as Clear Plan, same job card, move card, streak chip and session list. Only colour, font and radius differ. No Signature element. **fail**
7. Finish: Milo is a 72px pink SVG blob with two dot eyes. The three "Other sessions" cards have no thumbnail or picture at all. **fail**
8. Desktop: side panel with guide, last session and routines, main column centred, three session cards in a row. Width used. **pass**
9. Believable: no. Biggest thing stopping it: Milo is a tiny blob and the sessions have no pictures.

Fixes:
- Give Squishy Quest a Signature: Milo, large, with a dotted quest path of 6 dots, one per move, on every screen, current step filled.
- Replace the blob with a drawn Milo character in `assets/squishy-quest/milo.svg`, 120px on home, reused on move and progress.
- Give each "Other sessions" card a thumbnail from `assets/squishy-quest/`, 96px, drawn as a scene, not a colour block.

### move
1. First glance: the stick figure first, then "0:32". The brief says the timer is the biggest thing, and it is the biggest text, but the figure draws the eye first. **fail**
2. Main action: "Finish" is a small pill top right. "Pause" and "Skip this move" sit below the fold on phone, after the move list. **fail**
3. Hierarchy: "0:32" is clearly biggest, then "Jumping jacks", then the cue. **pass**
4. Content: every brief item is present, including all six moves with their times and done, now and next states. **pass**
5. Principles: timer is the biggest number; one move at a time; Milo says a line; no hearts, no energy, no score. **pass**
6. Distinct: same move card form as Clear Plan and Market Bright, a centred card with timer, name and cue. Only colour differs. No Signature. **fail**
7. Finish: the move figure is a stick figure, thin lines, circle head, no body. It is the largest thing in the card. **fail**
8. Desktop: left rail, main stage card, move list on the right with done, now and next. Width used. **pass**
9. Believable: no. Biggest thing stopping it: the stick figure.

Fixes:
- Put the timer at the top of the stage card, above the figure, at `--text-4xl`, so the eye lands on it first.
- Replace the stick figure with a drawn figure in `assets/squishy-quest/jumping-jacks.svg`, a solid figure with head, torso, arms and legs in a jumping pose, 160px in a soft disc.
- Move "Pause" and "Skip this move" into a row directly under the stage card, inside the first 844px on phone.
- Add the quest path Signature under the stage card, with move 3 of 6 filled.

### progress
1. First glance: "Your progress", then "12 day streak" in jade. The streak comes first, as the brief asks. **pass**
2. Main action: the brief gives Progress no primary button. The streak and XP are the things it must be read for, and both are in the first viewport. **pass**
3. Hierarchy: "12 day streak", "340 XP" and "5 sessions, 45 minutes moved" are all at the same large size. Three things compete for biggest. **fail**
4. Content: every brief item is present. Levels are "Level 1" with "0 XP" in a separate span, so they read as "Level 1, 0 XP". **pass**
5. Principles: streak with freeze, XP and level, minutes not scores, 7 day strip, no leaderboard. **pass**
6. Distinct: same stacked stat cards as Clear Plan and Market Bright. No Signature. **fail**
7. Finish: plain white cards, no illustration, no Milo, no picture anywhere. **fail**
8. Desktop: two columns, streak and XP on the left, chart and routines on the right. Width used. **pass**
9. Believable: no. Biggest thing stopping it: it is a list of plain stat cards with no character or picture.

Fixes:
- Make the streak the one biggest thing at `--text-2xl`, XP at `--text-xl`, "5 sessions, 45 minutes moved" at `--text-lg`.
- Replace the "Last 7 days" list with the quest path Signature: a winding trail of 7 dots, Mon to Sun, with Milo at Saturday, done days filled in jade, today in vermilion, rest plain.
- Put the drawn Milo, 96px, beside the streak card.

## Clear Plan

### home
1. First glance: "Hi Theo", then the "Squishy Quest" job card with the jade Start button. **pass**
2. Main action: "Start Squishy Quest 10", full width, about 56px tall, in the first 844px. **pass**
3. Hierarchy: "Hi Theo" biggest, "Squishy Quest" second, Start button third. **pass**
4. Content: every brief item is present on phone and desktop, word for word. **pass**
5. Principles: one job, streak with freeze, three choices, week strip. **pass**
6. Distinct: same single-column card stack as Squishy Quest. No Signature. **fail**
7. Finish: Milo is a green outline circle with two dot eyes, about 48px. The "Other sessions" cards have no picture. On phone the fixed tab bar covers the bottom of the "Mario Moves" card, so its "5 minutes, 4 moves" line is cut off in the viewport. **fail**
8. Desktop: left sidebar, main column with job, week and progress beside it. Width used. **pass**
9. Believable: no. Biggest thing stopping it: Milo is an outline circle and the sessions have no pictures.

Fixes:
- Give Clear Plan a Signature: a numbered step rail, "Step 1 of 3: Today", "Step 2 of 3: Move", "Step 3 of 3: Progress", with the next step stated in plain words, on every screen.
- Replace the outline circle with a drawn Milo in `assets/clear-plan/milo.svg`, a calm line figure in jade, 64px, reused on every screen.
- Give each session a plain thumbnail from `assets/clear-plan/`, a line scene in a bordered box.
- Add bottom padding to the phone layout so the last card clears the fixed tab bar.

### move
1. First glance: "0:32" in large jade type, then "Jumping jacks". The timer comes first. **pass**
2. Main action: "Finish" is a small pill top right. "Pause" and "Skip this move" sit below the fold on phone. **fail**
3. Hierarchy: "0:32" is clearly biggest, then the move name, then the cue. **pass**
4. Content: every brief item is present. **pass**
5. Principles: timer biggest, one move at a time, Milo line, no hearts or score. **pass**
6. Distinct: same centred move card as Squishy Quest. No Signature. **fail**
7. Finish: the move figure is a stick figure inside a grey box captioned "Jumping jacks". The grey box is the largest thing in the card. **fail**
8. Desktop: sidebar, main stage, move list beside it. Width used. **pass**
9. Believable: no. Biggest thing stopping it: the grey placeholder box with a stick figure.

Fixes:
- Replace the grey box with a drawn figure in `assets/clear-plan/jumping-jacks.svg`, a line figure with head, torso, arms and legs in a jumping pose, 160px in a bordered box, no caption box.
- Move "Pause" and "Skip this move" into a row directly under the stage card, inside the first 844px on phone.
- Add the numbered step rail Signature at the top: "Step 2 of 3: Move".

### progress
1. First glance: "Your progress", then "12 day streak". **pass**
2. Main action: no primary button in the brief. Streak and XP are in the first viewport. **pass**
3. Hierarchy: "12 day streak", "340 XP" and "5 sessions, 45 minutes moved" are all at the same large size. **fail**
4. Content: every brief item is present. **pass**
5. Principles: streak with freeze, XP, minutes, 7 day strip, no leaderboard. **pass**
6. Distinct: same stacked stat cards as the other styles. No Signature. **fail**
7. Finish: plain bordered cards, no illustration, no Milo. **fail**
8. Desktop: sidebar, two columns, chart and routines on the right. Width used. **pass**
9. Believable: no. Biggest thing stopping it: plain stat cards with no character or picture.

Fixes:
- Make the streak the one biggest thing at `--text-2xl`, XP at `--text-xl`, "5 sessions" at `--text-lg`.
- Replace the "Last 7 days" list with the Signature form: a table of minutes, this week against last, with plain bars, numbered 01 to 07.
- Put the drawn Milo, 64px, beside the streak card.

## Market Bright

### home
1. First glance: "Hi Theo" split across two lines, then the blue "Squishy Quest" hero. The hero is what the brief says matters, but the greeting wraps awkwardly first. **fail**
2. Main action: "Start Squishy Quest 10", white on blue, full width, in the first 844px. **pass**
3. Hierarchy: the hero title "Squishy Quest" is biggest, then "Hi Theo", then the Start button. **pass**
4. Content: every brief item is present. **pass**
5. Principles: one job, streak with freeze, three choices, week strip. **pass**
6. Distinct: blue hero card, loud type, yellow time button, coloured session cards. It reads differently from both directions. The control has no Signature, so it is judged only on difference. **pass**
7. Finish: Milo is a pink blob, about 72px. The streak chip is cut off at the right edge of the phone frame. The date "Saturday 5 December" wraps across three lines. The session cards have no thumbnails. **fail**
8. Desktop: left rail, main column, right panel with guide and routines. Width used. **pass**
9. Believable: no. Biggest thing stopping it: the clipped streak chip and the pink blob.

Fixes:
- Let the header wrap cleanly: put "Hi Theo" on one line, the date on one line, and the streak chip on its own line so nothing is cut off at the edge.
- Replace the pink blob with a drawn Milo in `assets/market-bright/milo.svg`, a bold pink character, 96px, reused on every screen.
- Give each session a video-card thumbnail from `assets/market-bright/`, with a play triangle and a time badge, like the market's video cards.

### move
1. First glance: "0:32" in large white type on blue, then "Jumping jacks". **pass**
2. Main action: "Finish" is a small pill top right. "Pause" and "Skip this move" sit below the fold on phone. **fail**
3. Hierarchy: the timer is biggest, then the move name, then the cue. **pass**
4. Content: every brief item is present. **pass**
5. Principles: timer biggest, one move at a time, Milo line, no hearts or score. **pass**
6. Distinct: a blue stage card with a yellow figure square, clearly different from the directions. **pass**
7. Finish: the move figure is a stick figure on a yellow square. It is the largest thing in the blue card. **fail**
8. Desktop: left rail, blue stage, move list on the right. Width used. **pass**
9. Believable: no. Biggest thing stopping it: the stick figure on the yellow square.

Fixes:
- Replace the stick figure with a drawn figure in `assets/market-bright/jumping-jacks.svg`, a solid figure in a jumping pose on a yellow card, 160px, with the cue under it.
- Move "Pause" and "Skip this move" into a row directly under the stage card, inside the first 844px on phone.

### progress
1. First glance: "Your progress", then "12 day streak" in white on blue. **pass**
2. Main action: no primary button in the brief. Streak and XP are in the first viewport. **pass**
3. Hierarchy: "12 day streak", "340 XP" and "5 sessions, 45 minutes moved" are all at the same large size. **fail**
4. Content: every brief item is present. **pass**
5. Principles: streak with freeze, XP, minutes, 7 day strip, no leaderboard. **pass**
6. Distinct: blue stat cards and a bright grid, different from the directions. **pass**
7. Finish: plain stat cards, no illustration, no Milo. **fail**
8. Desktop: left rail, two columns, chart and routines on the right. Width used. **pass**
9. Believable: no. Biggest thing stopping it: plain stat cards with no character or picture.

Fixes:
- Make the streak the one biggest thing, XP second, "5 sessions" third, at three different sizes.
- Put the drawn Milo, 96px, beside the streak card, and give the "Routines done" rows small thumbnails from `assets/market-bright/`.

## Still weak (not failing)

- Desktop layouts pass everywhere, but the phone tab bar in Clear Plan covers content, which is a phone-only fail, fixed above.
- The move list on desktop is good in all three styles, and was not changed.

## Round 2 (2026-12-06)

Re-scored only the questions that failed in Round 1, after the fixes above, with fresh renders at 390x844 and 1440x900 and full-page phone captures.

### Squishy Quest

- home: 6. Milo with the quest path is on the screen, and the job card, session cards and quest path are a different form from Clear Plan's ledger rows and Market Bright's video cards. **pass** 7. Milo is a drawn character at 120px, the job card has a thumbnail scene, and the three session cards have thumbnails. **pass** 9. Yes, apart from the move screen below. Biggest thing stopping it before was the blob and the blank session cards, both gone. **pass**
- move: 1. The timer sits at the top of the stage card, above the figure, and the eye lands on it first. **pass** 2. "Pause" and "Skip this move" still sit below the fold on phone, after the next-move section. **fail** 6. The stage card with the quest path under it is a different form from Clear Plan's checklist and Market Bright's blue stage. **pass** 7. The figure is a solid drawn person with a shirt, shorts, shoes and hair, 160px in a soft disc, not a stick figure. **pass** 9. Yes, apart from the Pause and Skip buttons being below the fold. **fail** (question 9 follows question 2 here)
- progress: 3. The streak is the one biggest thing, XP second, "5 sessions, 45 minutes moved" third, at three different sizes. **pass** 6. The quest trail of 7 dots with Milo at Saturday is a different form from Clear Plan's minutes table and Market Bright's stat cards. **pass** 7. Milo is drawn at 96px in the streak card, and the quest trail is on the screen. **pass** 9. Yes. **pass**

### Clear Plan

- home: 6. The numbered step rail is on the screen, and the ledger-row job card is a different form from Squishy Quest's quest card and Market Bright's hero. **pass** 7. Milo is a drawn line character at 64px, but the session thumbnails squeezed the session name, time and XP into a narrow column on phone, with "Mario Moves" wrapping vertically and "25 XP" cut off at the right edge. **fail** 9. No, because of the squeezed session cards. **fail**
- move: 2. "Pause" and "Skip this move" still sit below the fold on phone. **fail** 6. The step rail is on the screen, and the checklist move card is a different form from the other two. **pass** 7. The figure is a solid drawn person with a jade shirt, ink shorts and shoes, 160px in a bordered box, not a stick figure in a grey box. **pass** 9. Yes, apart from the Pause and Skip buttons being below the fold. **fail**
- progress: 3. The streak is the one biggest thing, XP second, "5 sessions" third. **pass** 6. The step rail is on the screen, and the minutes table is a different form from the quest trail and the stat cards. **pass** 7. Milo is drawn at 64px in the streak card. **pass** 9. Yes. **pass**

### Market Bright

- home: 1. "Hi Theo" is on one line, the date on one line, and the streak chip wraps onto two lines but is fully visible, nothing cut off. **pass** 7. Milo is a drawn pink character at 96px, the hero has a thumbnail scene with a play triangle, and the session cards have video-card thumbnails. **pass** 9. Yes. **pass**
- move: 2. "Pause" and "Skip this move" still sit below the fold on phone. **fail** 7. The figure is a solid drawn person in a blue shirt on a yellow disc, 160px, not a stick figure on a yellow square. **pass** 9. Yes, apart from the Pause and Skip buttons being below the fold. **fail**
- progress: 3. The streak is the one biggest thing, XP second, "5 sessions" third. **pass** 7. Milo is drawn at 96px in the streak card. **pass** 9. Yes. **pass**

Round 2 fails left: 6. All three move screens on question 2, Clear Plan home on questions 7 and 9, and the question 9s that follow question 2.

Fixes for Round 3:
- All three move screens: move "Pause" and "Skip this move" into a row directly under the stage card, inside the first 844px on phone.
- Clear Plan home: make the session row wrap, with the thumbnail on its own line, so the name, time and XP read in full.

## Round 3 (2026-12-06)

Re-scored only the questions that failed in Round 2, with fresh renders.

### Squishy Quest

- move: 2. "Pause" and "Skip this move" sit directly under the stage card, inside the first 844px on phone. **pass** 9. Yes. **pass**

### Clear Plan

- home: 7. The thumbnail sits on its own line, "Mario Moves, 5 minutes, 4 moves" reads on one line on the left, "25 XP" on the right, nothing cut off. **pass** 9. Yes. **pass**
- move: 2. "Pause" and "Skip this move" sit directly under the stage card, inside the first 844px on phone. **pass** 9. Yes. **pass**

### Market Bright

- move: 2. "Pause" and "Skip this move" sit directly under the stage card, inside the first 844px on phone. **pass** 9. Yes. **pass**

Round 3 fails left: 0. All 81 answers now pass.

## Still weak (not failing)

- The move figures are flat drawn illustrations, not photos or animation. They read as a person in a clear pose, which is what the brief asks for, but a richer character with a face would read better on the move screen.
- Clear Plan's Milo is deliberately minimal, a line circle with a smile. It fits the direction, but it is the least characterful of the three Milos.
- Market Bright's thumbnails reuse the same figure pose as the move figures, so the session cards and the move screen share a look. That is consistent, but a distinct scene per session would read better.
