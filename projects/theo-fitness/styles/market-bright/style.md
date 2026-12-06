# Market Bright

What Theo's app would look like if it looked like the market: bright blue, yellow and pink video cards.

**Why:** a control, built from GoNoodle's blue, Cosmic Kids' pink and Duolingo's green, with loud type. It shows what the two directions are standing apart from.

## Layout
Video cards in a grid, like GoNoodle and Cosmic Kids, with a large hero card at the top. Desktop shows the cards in three columns.

## Type
Archivo display, heavy and loud, for headings. Inter body. Mono for times.

## Colour
Light blue background, white cards, bright blue accent, yellow and pink as chart colours, green for done.

## Components

Market Bright is the control, so it has no Signature. Its form is the market's form: video cards.
- **Primary button** (`start-button-says-next`): full width, bright blue, white text.
  ```html
  <button class="primary">Start Squishy Quest 10</button>
  ```
  ```css
  .primary { display:block; width:100%; padding:var(--space-4); border:0; border-radius:var(--radius-md); background:var(--color-accent); color:var(--color-accent-text); font:var(--weight-strong) var(--text-lg) var(--font-body); }
  ```
- **Job card** (`no-one-job-today`): a blue hero video card, with a thumbnail, a play triangle, the session name in large type and a white Start button. The other sessions are video cards in a grid, each with a thumbnail, a time badge and XP.
  ```html
  <section class="job"><h2>Squishy Quest</h2><p>10 minutes · 6 moves</p></section>
  ```
  ```css
  .job { padding:var(--space-5); border-radius:var(--radius-md); background:var(--color-surface); }
  ```
- **Move card** (`one-move-at-a-time`): a blue stage card. The timer is huge in white at the top, the move name under it, then the drawn figure on a yellow square at 160px, then the cue. Milo sits under the stage card.
  ```html
  <div class="move"><p class="timer">0:32</p><h2>Jumping jacks</h2></div>
  ```
  ```css
  .timer { font-family:var(--font-display); font-size:var(--text-4xl); color:var(--color-accent); }
  ```
- **Streak chip** (`streak-on-home`): the streak and XP at the top.
  ```html
  <p class="streak">12 day streak · 340 XP</p>
  ```
  ```css
  .streak { font-family:var(--font-mono); font-size:var(--text-sm); }
  ```
- **Week strip** (`progress-in-minutes`): seven boxes, done days filled.
  ```html
  <ol class="week"><li class="done">Mon</li><li>Sun</li></ol>
  ```
  ```css
  .week { display:flex; gap:var(--space-2); list-style:none; padding:0; }
  .week .done { background:var(--color-positive); color:var(--color-accent-text); }
  ```

## Imagery
Drawn SVG in `assets/market-bright/`, made for this project and reused across screens. `milo.svg` is a bold pink character, 96px on home and progress, 72px beside Milo's words on move. The six move figures are solid figures in a blue shirt on a yellow disc, 160px on the move screen. The four session thumbnails are bright video-card scenes with a play triangle and a time badge. No photos, no competitors' art.

## Desktop
Three column card grid, with the job card spanning the top.

## Avoid
Calm grids, soft colours, plain type. This style is meant to be loud, like the market.
