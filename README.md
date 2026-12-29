# Turf Umpire

A phone-first scoring assistant for turf cricket umpires. React, TypeScript, Tailwind, Zustand. Matches are stored in the browser's localStorage.

## Run it

Without installing anything, open `turf-umpire.html` (the single-file build) in a browser. It needs no internet.

From source (Node 22 or newer):

```bash
npm install
npm run dev        # development server
npm test           # engine tests
npm run build      # type check, then dist/index.html
npm run preview    # serve the build
```

Phone-size end-to-end match (needs Python Playwright and Chromium): `npm run build && python3 e2e/match.py`

To host it, upload the contents of `dist/` to any static host. Over HTTPS a service worker keeps it available offline.

## Folder structure

```
src/engine/types.ts    data model: match, innings, events
src/engine/rules.ts    rules, dismissal legality, validation
src/engine/replay.ts   rebuilds an innings from its events
src/engine/match.ts    targets, results, event removal and replacement
src/store/store.ts     state, autosave, correction history
src/ui/                setup, live scoring, delivery form, over view, scorecards, export
tests/engine.test.ts   scoring scenarios
e2e/match.py           full match in a 375 px browser
public/                service worker and web manifest
```

## Scoring engine

Each innings stores only its openers and an ordered list of events: delivery, bowler choice, swap, batter change, retirement, timed out, penalty. `replay()` computes score, overs, figures, strike, extras and fall of wickets from that list every time. Undo removes an event and edit replaces one, so nothing can drift. If a correction makes a later event impossible (for example a batter who is already out), the app flags it for the umpire.

A delivery records its kind (ball, no ball, wide, dead), bowler, runs run, boundary, source (bat, byes, leg byes) and any wicket.

| Delivery | Team | Batter runs | Ball faced | Bowler charged | Legal ball |
|---|---|---|---|---|---|
| Ball, bat | runs | runs | yes | runs | yes |
| Byes or leg byes | runs | 0 | yes | 0 | yes |
| No ball, bat | 1 + runs | runs | yes | 1 + runs | no |
| No ball, byes or leg byes | 1 + runs | 0 | yes | 1 | no |
| Wide | 1 + runs | 0 | no | 1 + runs | no |
| Dead ball | 0 | 0 | no | 0 | no |

- Strike changes on an odd number of runs run, and ends change after six legal balls.
- On a run out, enter only completed runs. If the batters had crossed on the unfinished run, turn on "Out while attempting another run". You can also set the new batter's end by hand.
- Bowled, caught, LBW, stumped and hit wicket go to the bowler. Run out, obstructing the field, retired out and timed out do not.
- A no ball allows only run out or obstructing the field. A wide also allows stumped and hit wicket.
- Penalty runs to the fielding side are added to their total, and raise the target if awarded during the chase.

## Turf options

Balls per over, no-ball and wide values, free hit, wides or no balls counting as balls, last man stands, back-to-back overs, substitutes batting and bowling, wickets per innings, bowler over limit. Standard rules leave all of these at the Laws' defaults (no free hit, which is a playing condition and not a Law).

## Limits

- Data lives in one browser on one device. Use Export and Import on the home screen to back up or move it.
- Not covered: super over, DLS, short-run signals, two bowlers' over limits after a shortened innings.
- The correction history keeps the last 25 corrections.

## Test results

```
 ✓ required scenarios > 1. legal ball, 0 runs
 ✓ required scenarios > 2. legal ball, 1 run rotates strike
 ✓ required scenarios > 3. legal ball, 4 runs
 ✓ required scenarios > 4. legal ball, 6 runs
 ✓ required scenarios > 5. no ball + 1
 ✓ required scenarios > 6. no ball + 6
 ✓ required scenarios > 7. wide + 1 running run
 ✓ required scenarios > 8. wide + 3 additional runs
 ✓ required scenarios > 9. no ball + run out after one completed run
 ✓ required scenarios > 9b. run off the bat belongs to the striker even if the non-striker is run out
 ✓ required scenarios > 10. wide + run out
 ✓ required scenarios > 11. caught: bowler credited, new batter takes strike
 ✓ required scenarios > 12. bowled
 ✓ required scenarios > 13. legal ball + run out
 ✓ required scenarios > 14. wicket on the last ball: new batter is at the non-striker end next over
 ✓ required scenarios > 15. two illegal deliveries in an over
 ✓ required scenarios > 16. over completes on the sixth LEGAL ball only
 ✓ required scenarios > 17. undo restores every value
 ✓ required scenarios > 17b. undoing the last ball of an over also drops the next bowler choice
 ✓ required scenarios > 18. editing an early ball recalculates everything after it
 ✓ required scenarios > 19. target and successful chase
 ✓ required scenarios > 19b. defending side wins by runs
 ✓ required scenarios > 20. tie
 ✓ further Laws and turf options > byes off a no ball are not charged to the bowler
 ✓ further Laws and turf options > leg byes are legal balls, not charged, and allow a maiden
 ✓ further Laws and turf options > overthrow boundary: runs add, strike follows the runs run
 ✓ further Laws and turf options > blocks impossible dismissals
 ✓ further Laws and turf options > free hit carries through a wide and ends on a legal ball
 ✓ further Laws and turf options > configurable penalties and counted wides
 ✓ further Laws and turf options > last man stands bats alone, then the side is all out
 ✓ further Laws and turf options > retired hurt is not a wicket and can return; retired out is
 ✓ further Laws and turf options > timed out is a wicket with no ball and no bowler credit
 ✓ further Laws and turf options > penalty runs to the fielding side raise the target
 ✓ further Laws and turf options > flags a later wicket that no longer fits after an edit
      Tests  34 passed (34)
```

A scripted match on a 375 px screen also passed: setup, no-ball run out, reload, undo, edit of an earlier ball, over change, chase, result, PDF and image export, with no console errors and no sideways scrolling.
