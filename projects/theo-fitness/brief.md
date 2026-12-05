# Theo Fitness

**Idea:** a fitness app for Theo, 11, that makes short movement easy to start, gentle and fun, with XP and streaks and no shaming.
**Audience:** Theo at home, on iPad, 5 to 15 minutes at a time. He likes Minecraft, Pokemon, Mario and Fortnite, and squishies. He likes Duolingo style streaks, XP and positive feedback. He is not really into fitness or movement, so the app must help him figure out what to do, and make starting easy.

**Product:** Theo Fitness. One job a day, in 5, 10 or 15 minutes. A friendly guide, Milo, greets Theo, says what is next and celebrates a finish.

**People:**
- Theo, 11, birthday 19 November. Likes Minecraft, Pokemon, Mario, Fortnite and squishies.
- Guide: Milo, a soft squishy blob, Theo's guide in the app.

Today is Saturday 5 December 2026. Theo has a 12 day streak, 340 XP, Level 4, and 1 streak freeze left. He did a session yesterday, Friday 4 December, and a rest day is planned for Sunday 6 December.

Navigation (phone tab bar, desktop sidebar): Today, Move, Progress.

## Design principles

From `direction.principles` in `research/research.json`. Every screen follows all five; each style interprets them through its own `style.md` Components section.

1. **One job today, in 5, 10 or 15 minutes** (`one-job-today`): the home screen names one session, with its time and a Start button.
2. **Start in one tap, with one move at a time** (`start-in-one-tap`): three choices, one Start button, then one move at a time, with the timer as the biggest number.
3. **A forgiving streak, with a freeze, and no leaderboard** (`forgiving-streak`): the streak and XP sit on the home screen. A missed day is frozen, never lost, and there is no rank or comparison.
4. **Progress in minutes and sessions, not scores** (`progress-in-minutes`): after a session, show XP earned, minutes moved and the streak, with a 7 day strip of done and rest days.
5. **Plain, grown up words, with a guide who leads** (`plain-grown-up-words`): normal exercise names, short sentences, no baby talk and no jargon.

## From research

Each screen answers patterns from `research/research.json`:

- **Today** answers `no-plan-for-reluctant-11` (one job, named, with a time), `no-forgiving-streak` (streak and freeze on the home screen) and `paywall-after-one` (no payment screen in the app).
- **Move session** answers `short-sessions` (10 minutes, one move at a time), `movement-as-play` (a session named Squishy Quest, not a workout) and `energy-limits` (no hearts, no energy, no limit).
- **Progress** answers `no-gentle-progress` (minutes, sessions and XP, in plain words) and `streak-xp` (streak, XP, levels and a freeze, with no leaderboard).

## Screens

### Today (`home`)
Purpose: open the app and know what to do today, in one tap.
Design notes: one job card at the top, with Milo, the session name, time and Start button (`no-one-job-today`, `one-job-today`). Streak chip at the top (`streak-on-home`, `streak-freeze`). Three choices, each with a name, time and one line (`three-choices-not-hundreds`). Week strip with done, today and rest clearly different (`progress-in-minutes`).
Content:
- Greeting: "Hi Theo". Date: Saturday 5 December
- Milo says: "Ready when you are. Ten minutes, then done."
- Streak: "12 day streak · 340 XP · Level 4 · 1 freeze left"
- Today's job: "Squishy Quest", 10 minutes, 6 moves, 50 XP. Button "Start Squishy Quest 10"
- Choose a time: 5 minutes, 10 minutes, 15 minutes. 10 minutes is today's job.
- Other sessions: "Mario Moves", 5 minutes, 4 moves, 25 XP · "Pokemon Walk", 15 minutes, 5 moves, 75 XP · "Calm Stretch", 5 minutes, 4 moves, 25 XP
- This week: Mon done, Tue done, Wed done, Thu rest, Fri done, Sat today, Sun rest. "5 of 7 days, with 1 rest day"
- Next level: "Level 5 at 400 XP, 60 XP to go"
- Desktop also shows:
  - Milo panel: "Your guide, Milo. He keeps your streak safe, and celebrates every finish."
  - Last session: "Friday 4 December, Mario Moves, 5 minutes, 25 XP. Well done."
  - Routines: "Squishy Quest, Mario Moves, Pokemon Walk, Calm Stretch"

### Move session (`move`)
Purpose: do a short guided session, one move at a time, and finish with XP.
State: Theo is on move 3 of 6, with 0:32 left of the move, and 6 minutes left of the session.
Design notes: the timer is the largest number on screen, with the move name beneath it (`timer-is-biggest`). One move at a time, with the next move beneath (`one-move-at-a-time`). One plain cue, with a simple figure (`how-to-before-you-start`). No hearts, no energy, no score (`no-hearts-no-lives`, `finish-with-xp-not-score`).
Content:
- Header: "Squishy Quest", "Move 3 of 6", "6 minutes left", button "Finish"
- Current move: "Jumping jacks", 0:32 left, "Arms up, feet out, soft knees."
- Milo says: "Nice and steady. You are doing well."
- Moves in this session:
  - 1: March in place, 1 minute, done
  - 2: Squats, 10, done
  - 3: Jumping jacks, 45 seconds, now
  - 4: Press-ups, 8, next
  - 5: Star jumps, 30 seconds, next
  - 6: Stretch and breathe, 1 minute, next
- Progress in the session: "2 of 6 moves done", "50 XP when you finish"
- Next move: "Press-ups, 8"
- Buttons: "Pause", "Skip this move"
- Desktop also shows:
  - The full move list beside the current move, with done, now and next clearly different
  - Milo panel: "Milo is with you. No rush, take a breath when you need one."

### Progress (`progress`)
Purpose: see the streak, XP, levels and what Theo has done, in plain words, with no leaderboard.
Design notes: streak and XP at the top, with the freeze note (`streak-on-home`, `streak-freeze`). Progress in minutes and sessions, not scores (`progress-in-minutes`). A 7 day strip, with done and rest clearly different. Next level in plain words. No leaderboard, no rank, no comparison (`leaderboard-pressure`).
Content:
- Header: "Your progress"
- Streak: "12 day streak", "Best streak: 18 days", "1 freeze left. Missed yesterday? Your streak is frozen."
- XP: "340 XP", "Level 4", "Level 5 at 400 XP, 60 XP to go"
- This week: "5 sessions, 45 minutes moved"
- Last 7 days: Mon Squishy Quest 10 minutes, Tue Mario Moves 5 minutes, Wed Pokemon Walk 15 minutes, Thu rest, Fri Mario Moves 5 minutes, Sat Squishy Quest 10 minutes, Sun rest planned
- Routines done: "Squishy Quest 8 times · Mario Moves 6 times · Pokemon Walk 4 times · Calm Stretch 3 times"
- Levels: "Level 1, 0 XP · Level 2, 100 XP · Level 3, 200 XP · Level 4, 300 XP, you are here · Level 5, 400 XP"
- Desktop also shows:
  - A bar chart of minutes moved this week: Mon 10, Tue 5, Wed 15, Thu 0, Fri 5, Sat 10, Sun 0
  - Note: "This is only about you. No leaderboard, no rank, no comparison."
