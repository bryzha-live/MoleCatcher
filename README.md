# Mole Catcher

A daily deduction puzzle for Reddit. Every day, everyone gets the same 8×8 farm
field with 10 moles hiding under lettuces. Read the soil, cage the moles, keep
your hands clean. One shared board, one shared comment thread, one scorecard.

- Community: https://www.reddit.com/r/MoleCatcher
- App listing: https://developers.reddit.com/apps/mole-catcher
- Developer: u/Bryzha · in-game posts and scorecards by u/mole-catcher
- Free. No ads, no purchases, no pay-to-win. Ever.

## How a day works

At 00:00 UTC the app posts a new field titled `Mole Catcher DD/MM/YY`. Everyone
plays that same board. Yesterday's posts stay playable as a catch-up archive,
each with its own comment thread, so you can never "miss" a day permanently.

## How to play

- **Harvest (tap a lettuce).** Safe plot → turned soil with a number counting
  the moles in the 8 surrounding plots. Mole → the mole pops out and you take a
  strike. A revealed 0 opens its neighbours automatically.
- **Cage (toggle the cage button, then tap plots).** Place a cage where you
  deduce a mole. Cages are free and silent. You have 10. A cage that catches a
  mole locks; an empty cage can be moved. Revealed plots ignore cage taps.
- **Strikes don't end your run.** They only lower your grade. The field closes
  when all 10 moles are accounted for (caged or struck).
- **Grade = stars, keyed to strikes.** A perfect field (0 strikes) reads
  differently from a messy one. Fewer strikes, more stars.
- **Commitment.** No mid-game restart or undo. If you leave mid-field the board
  resets when you return (your attempt number stays), so scouting never gives
  free information. Retry lives on the results screen and starts attempt N+1.

## Results, sharing, streaks

The results screen shows your time (recorded server-side from your first tap,
hidden while you play), attempt, strikes, and streak, plus the community's
first-attempt star spread for that day.

- **Share Score** posts a spoiler-safe scorecard comment into that day's thread,
  attributed to your username. One scorecard per player per board.
- **Streak** counts consecutive days completed. Catching up on old fields fills
  your history without breaking the chain; skipping a day resets it.
- **Join / reminders.** Join points you at r/MoleCatcher. The reminder opt-in
  stores your choice so the app can ping you when a new field drops.

## Fair play

The server owns the board, the seed, your moves, strikes, time, attempts and
streak. The client never sees the mole map until a plot is revealed, so
dev-tools peeking tells you nothing. Attempts are visible and counted, which
prices scouting instead of policing it.

## Languages

English, Spanish, Portuguese, French, German, Italian, Dutch, Polish, Russian,
Turkish, Japanese, Korean, Chinese.

## Tech overview

- Devvit web app (custom post). Node server + Redis, all inside Reddit's
  platform. No external servers, no third-party analytics.
- Deterministic daily seed → identical board for everyone; per-post seed
  resolution keeps archive fields stable.
- Scheduled task (`0 0 * * *` UTC) creates the daily post; a mod-menu trigger
  can create/reopen today's post idempotently.
- Responsive: mobile preview, desktop expanded, and fullscreen.
- Cozy SFX with a persisted mute; 13-language onboarding.

## Data & permissions

We store only what the game needs (your Reddit user id, per-day session state,
streak ledger, share-comment reference, reminder opt-in). Details in
[PRIVACY.md] and [TERMS.md].

Permissions requested: Reddit API as the app (create the daily post, post
scorecard comments, read public user/post info) and, when enabled, user-scoped
subscribe (Join) and notification delivery (reminders). The platform adds
u/mole-catcher as a moderator on install; this is required for all Devvit apps.

## For moderators / developers

- Install from the listing; approve the permissions screen. The daily loop and
  scheduler register per install.
- Development happens in a private sandbox subreddit; it is not part of the
  public experience and is retired once the app runs on r/MoleCatcher.
- `npm run playtest` (sandbox), `npx devvit upload` (private build),
  `npx devvit publish` (submit for review). Every published version re-enters
  review.

## Support

Questions, bugs, or data requests: modmail r/MoleCatcher, or comment on any
daily field. I read everything.
