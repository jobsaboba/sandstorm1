# 🌪️ Sandstorm 1%

Sandstorm's 2026 all-weather picks, re-settled as a **1% each-way bankroll
book at SP**.

- Starts at **£10.00**.
- **1% of the current bank** per horse, rounded to the penny, split **50/50**:
  **0.5% win + 0.5% place**.
- **Win** pays the SP on the win half and **1/5 of the SP** on the place half.
- **Place** loses the win half and pays **1/5 of the SP** on the place half.
- Only races with **8+ actual runners**, picks at **5/1 or above**, and a last
  run **within 14 days** are bet. There is **no upper price limit**.
- All picks in one race share the **pre-race bank**; the bank moves after the race.
- Actual starting prices from **Sporting Life result pages** — not modelled or forecast odds.

Live app: **https://jobsaboba.github.io/sandstorm1/**

Sandstorm's v5 sheet, with two tightened gates: UK & Irish all-weather flat
handicaps, course-&-distance winner, **last run within 14 days**, today's mark
below the last winning C+D mark, priced **5/1+** with no upper limit, shortest
odds first, at most three per race. Shorter or staler picks are shown as
NO BET.

## Settlement model

Each horse gets one 1% each-way stake, split evenly:

| Result | Profit / loss |
| --- | --- |
| Win | `(0.5 × stake × SP) + (0.5 × stake × SP ÷ 5)` profit |
| Place | `(0.5 × stake × SP ÷ 5) − (0.5 × stake)` profit |
| Unplaced | `−stake` |
| Non-runner / withdrawn | no bet |
| Abandoned / void | no bet |
| Under 8 runners, under 5/1, or last run over 14 days | no bet |

At 5/1 a place returns exactly the win half, so the each-way bet breaks even;
6/1+ places profit. A winner collects both halves.

Dead heats divide the affected half-stake: the win half is split for a dead
heat for 1st; the place half is split only when the dead heat is for the
**last** paid place.

## Data

Picks are read from Sandstorm's stored selection sheets:

```
~/wonderland/drafts-28/YYYY-MM-DD/selections.json
```

Result pages are cached as compact JSON in `pipeline/cache/race-<id>.json`.
The compact file holds the race stage, actual runner count, place terms, each
runner's status/finish position, and the result-page odds (`current_odds`,
treated as the SP).

The app data is static JSON:

```
data/YYYY-MM-DD.json   one day: races, picks, SP, stake, return, bank
data/latest.json       the current day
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

# Print the season summary without rebuilding
python3 pipeline/sandstorm1.py --summary
```

`--publish` commits and pushes the app data (plus any changed result-page cache)
to GitHub; the phone app pulls it on ⟳. `--no-push` commits locally without
pushing.

## Automation

- `~/.local/bin/sandstorm-morning.sh` runs after the Sandstorm 05:00 publish and
  pushes the new day as pending.
- `~/.local/bin/results-refresh.sh` runs every 30 minutes through the racing
  afternoon, settles finished races, and pushes the updated bank.

Logs go to `~/wonderland/cache/sandstorm-morning.log` and
`~/racing-scripts/cache/results-cron.log`.

## Stack

- Python 3 pipeline (`requests`, standard library otherwise).
- Static PWA: vanilla HTML/CSS/JS, manifest, service worker.
- GitHub Pages, project repo `jobsaboba/sandstorm1`.

## 2026 replay (new rules)

1 Jan → 30 Nov 2026: **531 bets · 43W / 127P / 361L · £41.69 staked ·
−£5.69 P/L · −13.65% ROI · bank £10.00 → £4.31** (peak £12.80, max drawdown
£9.47). The 14-day freshness gate roughly halves the number of bets versus
the 28-day sheet and cuts the loss; the bank survives, with a £0.04 next stake.

## Notes

- The historical sheet was fetched after racing, so many stored pick odds already
  equal the SP. Live picks are scored in the morning and settle at the actual SP
  later.
- Non-finishers are losses.
- The bank is a backtest, not a guarantee.
