# Squishy Quest

Bright, soft and playful, like a game to start, not a workout.

**Why:** serves `one-job-today` and `start-in-one-tap`. The market is loud and young, with bright blue, pink and yellow video cards. Squishy Quest keeps the playfulness, but puts one job, one Start button and one move at a time first, with a vermilion accent no competitor uses.

**Signature:** Milo, large, with a dotted quest path of 6 dots, one per move, on every screen. Home: Milo beside the job card, path under it. Move: Milo cheering under the stage card, path showing move 3 of 6. Progress: Milo at the end of a 7 day quest trail, Mon to Sun.

## Layout
One column on phone, with the guide at the top, the job card next, and three choices below. Large rounded cards, generous space, nothing crowded. Desktop adds a side panel with the guide, the streak and the week, and the main column stays narrow and centred.

## Type
Nunito display, heavy and round, for headings and the timer. DM Sans body, plain and easy to read. Numbers in the timer use the display font, large and bold. No uppercase headings, no jargon.

## Colour
Soft pink paper background, white cards, vermilion accent for the Start button and the timer. XP and the streak use jade green, so done and accent are never the same thing.

## Components
- **Primary button** (`start-button-says-next`): full width, pill shaped, vermilion, white text, in the thumb zone. Label says the session and the time, for example Start Squishy Quest 10.
  ```html
  <button class="primary">Start Squishy Quest 10</button>
  <p class="terms">10 minutes · 6 moves · 50 XP</p>
  ```
  ```css
  .primary { display:block; width:100%; padding:var(--space-4); border:0; border-radius:var(--radius-pill); background:var(--color-accent); color:var(--color-accent-text); font:var(--weight-strong) var(--text-lg) var(--font-body); }
  .terms { margin:var(--space-2) 0 0; text-align:center; font-size:var(--text-sm); color:var(--color-text-muted); }
  ```
- **Job card** (`no-one-job-today`): a quest card, the largest card on the home screen. Milo sits beside it at 120px, the session name, the time and the Start button are inside it, and the dotted quest path runs under it. The library sits below it, each session with a thumbnail.
  ```html
  <section class="job"><p class="eyebrow">Today's job</p><h2>Squishy Quest</h2><p>10 minutes · 6 moves</p></section>
  ```
  ```css
  .job { padding:var(--space-5); border-radius:var(--radius-lg); background:var(--color-surface); box-shadow:var(--shadow-md); }
  .eyebrow { font-family:var(--font-mono); font-size:var(--text-xs); color:var(--color-text-muted); }
  ```
- **Move card** (`one-move-at-a-time`): a stage card. The timer sits at the top at `--text-4xl`, the drawn figure sits below it at 160px in a soft pink disc, then the name and one plain cue. Milo cheers under the stage card, with the quest path showing which move this is.
  ```html
  <div class="move"><p class="timer">0:32</p><h2>Jumping jacks</h2><p>Arms up, feet out, soft knees.</p></div>
  ```
  ```css
  .move { padding:var(--space-5); border-radius:var(--radius-lg); background:var(--color-surface); text-align:center; }
  .timer { font-family:var(--font-display); font-size:var(--text-4xl); font-weight:var(--weight-display); color:var(--color-accent); }
  ```
- **Streak chip** (`streak-on-home`, `streak-freeze`): a soft pill at the top, with the streak, XP and a freeze note. Never a rank.
  ```html
  <p class="streak">12 day streak · 340 XP · 1 freeze left</p>
  ```
  ```css
  .streak { display:inline-block; padding:var(--space-2) var(--space-3); border-radius:var(--radius-pill); background:var(--color-accent-soft); color:var(--color-text); font-size:var(--text-sm); }
  ```
- **Week strip** (`progress-in-minutes`): seven dots, done days filled in jade, today in vermilion, rest days plain.
  ```html
  <ol class="week"><li class="done">Mon</li><li>Sun</li></ol>
  ```
  ```css
  .week { display:flex; gap:var(--space-2); list-style:none; padding:0; }
  .week .done { background:var(--color-positive); color:var(--color-accent-text); border-radius:var(--radius-pill); }
  ```

## Imagery
Drawn SVG in `assets/squishy-quest/`, made for this project and reused across screens so Milo and the figures look the same everywhere. `milo.svg` is a pink squishy blob with a face, arms and feet, 120px on home, 96px on progress, 72px beside Milo's words on move. `jumping-jacks.svg` and the other five move figures are solid figures with a shirt, shorts, shoes and hair, in a soft pink disc, 160px on the move screen. `thumb-squishy-quest.svg`, `thumb-mario-moves.svg`, `thumb-pokemon-walk.svg` and `thumb-calm-stretch.svg` are session scenes, 96px in the session cards. No photos, no emoji in headings, no competitors' art.

## Desktop
Side panel on the left with the guide and the week, main column centred, three session cards in a row.

## Avoid
Baby talk, emoji headings, leaderboards, hearts, scores out of 100, dark backgrounds, neon colours.
