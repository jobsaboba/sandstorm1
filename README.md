# 🌪️ Sandstorm 1%

Sandstorm's 2026 all-weather picks, re-settled as a **1% Bet365 Position
Payout bankroll book at SP**.

- Starts at **£10.00**.
- **1% of the current bank** per horse, rounded to the penny, as **one
  Position Payout stake** (not an each-way split).
- **Bet365 Position Payout** pays a fixed return by finishing position. The
  win total is **W = SP + 1**.
- **1st** pays the full W (the normal win return).
- **2nd** pays about **0.40 W**, **3rd** about **0.20 W**, **4th** about
  **0.15 W**. These are conservative lower bounds from the Bet365
  Position Payout screenshots.
- **Unplaced** outside the paid places loses the whole 1%.
- Only races with **8+ actual runners** and picks at **3/1 or above** are
  bet. There is **no upper price limit**.
- The **14-day** freshness gate applies to unverified marks; picks **at or
  below their latest winning C+D mark are exempt** (Willolarupi, 41 days,
  Southwell 3 Dec 2026).
- Horses that fail the filters are **not shown**; races with nothing left to
  show are hidden too.
- All picks in one race share the **pre-race bank**; the bank moves after the race.
- Actual starting prices from **Sporting Life result pages** — not modelled or forecast odds.

Live app: **https://jobsaboba.github.io/sandstorm1/**

Sandstorm's v6 sheet, with two tightened gates: UK & Irish all-weather flat
handicaps, course-&-distance winner, today's mark **at or below** the latest
lifetime winning C+D mark, priced **3/1+** with no upper limit, shortest odds
first. The 14-day gate is waived for at/below-mark picks; unverified marks
still need a recent run. Shorter picks are filtered out and not shown.

## Settlement model

Each horse gets one 1% Position Payout stake:

| Result | Profit / loss |
| --- | --- |
| 1st | `stake × SP` profit (full win total W = SP + 1) |
| 2nd | `stake × (0.40 × W − 1)` profit |
| 3rd | `stake × (0.20 × W − 1)` profit |
| 4th (16+ runner races) | `stake × (0.15 × W − 1)` profit |
| Unplaced | `−stake` |
| Non-runner / withdrawn | no bet |
| Abandoned / void | no bet |
| Under 8 runners, under 3/1, or unverified mark last run over 14 days | no bet |

At 3/1, a 2nd place returns `0.40 × 4 = 1.60` per £1, a profit of £0.60;
a 3rd place returns `0.20 × 4 = 0.80`, a loss of £0.20. At 5/1 the 3rd
place turns positive (`0.20 × 6 = 1.20`, +£0.20). The ladder is deliberately
set at the bottom of the observed Bet365 ratios, so the replay is a
conservative lower bound.

Dead heats pay the full multiplier for the higher place.

## Calibration

The Position Payout multipliers are calibrated from two Bet365 screenshots:

- **Gowran Park, 2 Sep 2025, 1.35** (7f, 10 runners, 3 paid places). The
  "Returns for a £10 stake" table showed, for example, Minerva £15/£8/£4,
  Kensington Lane £25/£12/£6 and Bear Right £210/£85/£35. These are the
  **profit** on a £10 stake, so the total return is £10 plus the displayed
  value. The implied 2nd ratio (2nd total ÷ W) runs from 0.72 at short
  prices to 0.43 at long prices; the 3rd ratio runs from 0.56 to 0.21.
- **Nottingham, 2.30** (8f 1y, Class 3), 1st/2nd columns. The 2nd ratio runs
  from 0.69 down to 0.40.

We use **0.40 / 0.20 / 0.15**, at or below the lowest observed ratio, so the
book does not rely on the most generous screenshot prices. The 4th-place
multiplier is an extrapolation because neither screenshot showed a 4th
column; 16+ runner races are rare in the all-weather book.

## Data

Picks are read from Sandstorm's stored selection sheets:

```
~/wonderland/drafts-28/YYYY-MM-DD/selections.json
```

Result pages are cached as compact JSON in `pipeline/cache/race-<id>.json`.
The compact file holds the race stage, actual runner count, paid places, each
runner's status/finish position, and the result-page odds (`current_odds`,
treated as the SP).

The app data is static JSON:

```
data/YYYY-MM-DD.json   one day: races, picks, SP, stake, return, bank
data/latest.json       the latest sheet (today or tomorrow's preview)
data/index.json        small bootstrap index
data/season.json       season summary, months, chart, records
```

Only files whose contents actually changed are rewritten, so a quiet refresh
does not create a commit.

## Commands

```bash
cd ~/projects/sandstorm1

# Full rebuild from the cached result pages
python3 pipeline/sandstorm1.py --rebuild

# Settle today's open races (refetch unresolved pages) + push
python3 pipeline/sandstorm1.py --settle --publish

# Morning: rebuild the day's pending picks + push
python3 pipeline/sandstorm1.py --publish

# Evening: build tomorrow as a provisional pending sheet + push
python3 pipeline/sandstorm1.py --publish --through 2026-12-02

# Print the season summary without rebuilding
python3 pipeline/sandstorm1.py --summary
```

`--publish` commits and pushes the app data (plus any changed result-page cache)
to GitHub; the phone app pulls it on ⟳. `--no-push` commits locally without
pushing. `--through YYYY-MM-DD` builds one future day as a provisional preview;
`--settle` automatically keeps an existing future preview in place while it
settles today.

## Automation

- `~/.local/bin/sandstorm-morning.sh` runs after the Sandstorm 05:00 publish,
  re-scores today with fresh cards (`--refresh`), and pushes the day as pending.
- `~/.local/bin/sandstorm-evening.sh` runs at 20:45, scores tomorrow's cards,
  and publishes them as the latest provisional sheet.
- `~/.local/bin/results-refresh.sh` runs every 30 minutes through the racing
  afternoon, settles finished races, and pushes the updated bank. Its settle
  run keeps the evening preview live until the morning rollover.

Logs go to `~/wonderland/cache/sandstorm-morning.log`,
`~/wonderland/cache/sandstorm-evening.log` and
`~/racing-scripts/cache/results-cron.log`.

## Evening preview

The evening job runs the same Sandstorm engine against tomorrow's racecards
and publishes the qualifying horses as a pending day. The phone opens on
tomorrow's card, with the provisional banner, and today's results stay one tap
back.

- It is a **preview**: early markets may not be priced yet, prices can drift,
  horses can be withdrawn, and Bet365 Position Payout does not open until
  10:00, so no Position Payout price can be taken the night before.
- At 05:00 the morning job re-scores today against fresh cards and replaces
  the preview with the final morning sheet.
- If tomorrow has no all-weather handicaps, the script leaves today as latest.

## Stack

- Python 3 pipeline (`requests`, standard library otherwise).
- Static PWA: vanilla HTML/CSS/JS, manifest, service worker.
- GitHub Pages, project repo `jobsaboba/sandstorm1`.

## 2026 replay (Position Payout, v6)

1 Jan → 5 Dec 2026: **1,324 bets · 115W / 273P / 936L · £1,359.00 staked
· +£320.46 P/L · +23.58% ROI · bank £10.00 → £330.46** (peak £346.47,
low £9.51, max drawdown £113.31, next 1% stake £3.30).

The v6 sheet includes stale at/below-mark qualifiers that v5 vetoed, so it
places more bets than the old 734-bet replay. The extra bets dilute ROI
(54.16% → 23.58%) but add absolute profit: the strict top-three cap variant
finishes at £264.19, so keeping every verified at/below-mark qualifier is
worth about **+£66** on the season. The earlier 5/1+ 1% each-way version of
this sheet finished at **−£5.69 / −13.65% ROI**; switching the settlement to
Bet365 Position Payout is what turns the book profitable. Eight of the
twelve months are positive; September is the worst (−£36.24).

A 1% stake is one Position Payout bet, not an each-way split. The bank is
marked at the pre-race value for every pick in the same race, so multiple
picks in one race share the same stake basis.

## Notes

- The historical sheet was fetched after racing, so many stored pick odds already
  equal the SP. Live picks are scored in the morning and settle at the actual SP
  later.
- Non-finishers are losses.
- The bank is a backtest, not a guarantee.
- Bet365 Position Payout is a fixed-odds market; the replay assumes the
  conservative multipliers above. Historical Position Payout prices are not
  available, so the exact 2nd/3rd/4th prices in each race are unknown.
