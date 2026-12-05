# Squishy Quest

Bright, soft and playful, like a game to start, not a workout.

**Why:** serves `one-job-today` and `start-in-one-tap`. The market is loud and young, with bright blue, pink and yellow video cards. Squishy Quest keeps the playfulness, but puts one job, one Start button and one move at a time first, with a vermilion accent no competitor uses.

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
- **Job card** (`no-one-job-today`): the largest card on the home screen, with the guide, the session name, the time and the Start button. The library sits below it.
  ```html
  <section class="job"><p class="eyebrow">Today's job</p><h2>Squishy Quest</h2><p>10 minutes · 6 moves</p></section>
  ```
  ```css
  .job { padding:var(--space-5); border-radius:var(--radius-lg); background:var(--color-surface); box-shadow:var(--shadow-md); }
  .eyebrow { font-family:var(--font-mono); font-size:var(--text-xs); color:var(--color-text-muted); }
  ```
- **Move card** (`one-move-at-a-time`): one move, large, with a simple figure, the name, one plain cue and the timer as the biggest number.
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
Simple SVG figures, a squishy blob guide, and soft shapes. No photos, no emoji in headings.

## Desktop
Side panel on the left with the guide and the week, main column centred, three session cards in a row.

## Avoid
Baby talk, emoji headings, leaderboards, hearts, scores out of 100, dark backgrounds, neon colours.
