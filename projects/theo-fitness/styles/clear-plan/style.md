# Clear Plan

Simple, patient and encouraging, with the next step impossible to miss.

**Why:** serves `one-job-today` and `forgiving-streak`. The market is loud video cards and long lists. Clear Plan is a quiet grid, with the job, the time and the streak in plain type, and a jade accent no competitor uses.

## Layout
A strict grid, with a top bar, then the job, then three choices in a row. Small radii, no shadows, clear dividers. Desktop uses a left sidebar with Today, Move, Progress, and a main column with the week and the session list beside it.

## Type
Schibsted Grotesk display, tight and clear, for headings and the timer. Public Sans body, plain and readable. Mono for labels, times and XP, so numbers line up.

## Colour
Near white background with a hint of green, white cards, jade accent for the Start button and the timer. Done uses blue, so done and accent are never the same thing.

## Components
- **Primary button** (`start-button-says-next`): full width, small radius, jade, white text, in the thumb zone. Label says the session and the time.
  ```html
  <button class="primary">Start Squishy Quest 10</button>
  <p class="terms">10 minutes · 6 moves · 50 XP</p>
  ```
  ```css
  .primary { display:block; width:100%; padding:var(--space-4); border:0; border-radius:var(--radius-md); background:var(--color-accent); color:var(--color-accent-text); font:var(--weight-strong) var(--text-lg) var(--font-body); }
  .terms { margin:var(--space-2) 0 0; font-family:var(--font-mono); font-size:var(--text-xs); color:var(--color-text-muted); }
  ```
- **Job card** (`no-one-job-today`): a plain card with a mono label, Today, the session name, the time and the Start button. No decoration.
  ```html
  <section class="job"><p class="eyebrow">TODAY</p><h2>Squishy Quest</h2><p>10 minutes · 6 moves</p></section>
  ```
  ```css
  .job { padding:var(--space-5); border:1px solid var(--color-border); border-radius:var(--radius-md); background:var(--color-surface); }
  .eyebrow { font-family:var(--font-mono); font-size:var(--text-xs); color:var(--color-text-muted); }
  ```
- **Move card** (`one-move-at-a-time`): one move, with the timer as the largest number, the name beneath it and one plain cue.
  ```html
  <div class="move"><p class="timer">0:32</p><h2>Jumping jacks</h2><p>Arms up, feet out, soft knees.</p></div>
  ```
  ```css
  .move { padding:var(--space-5); border:1px solid var(--color-border); border-radius:var(--radius-md); background:var(--color-surface); }
  .timer { font-family:var(--font-display); font-size:var(--text-4xl); font-weight:var(--weight-display); color:var(--color-accent); }
  ```
- **Streak chip** (`streak-on-home`, `streak-freeze`): a plain line at the top, with the streak, XP and the freeze note in mono type.
  ```html
  <p class="streak">12 day streak · 340 XP · 1 freeze left</p>
  ```
  ```css
  .streak { font-family:var(--font-mono); font-size:var(--text-sm); color:var(--color-text); }
  ```
- **Week strip** (`progress-in-minutes`): seven equal boxes, done days filled in blue, today outlined in jade, rest days plain.
  ```html
  <ol class="week"><li class="done">Mon</li><li>Sun</li></ol>
  ```
  ```css
  .week { display:grid; grid-template-columns:repeat(7, 1fr); gap:var(--space-2); list-style:none; padding:0; }
  .week .done { background:var(--color-positive); color:var(--color-accent-text); border-radius:var(--radius-sm); }
  ```

## Imagery
Simple SVG figures and lines only. No photos, no characters with faces, no emoji.

## Desktop
Left sidebar navigation, main column with the job at the top, three choices in a row, and the week strip and progress beside it.

## Avoid
Rounded blobs, bright colours, baby talk, leaderboards, hearts, scores, decoration that does not help Theo know what to do next.
