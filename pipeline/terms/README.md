# Bet365 card-terms log

One file per race day: `YYYY-MM-DD.json`. It is written by
`pipeline/terms_server.py` after checking the Bet365 race card, and read by
`pipeline/sandstorm1.py` when it builds the **live** ledger.

Bet365's extra-place terms vary by race and are not on the Sporting Life
result pages. The card shows a green extra-place mark, and the **Position
Payout** tab's info button shows the total return (including stake) for each
horse and finishing position at a chosen stake. The returns depend on the
horse's odds, so they are stored **per horse**. They do not change once the
bet is placed.

## Shape

```json
{
  "date": "2026-12-13",
  "updated": "2026-12-13T08:42:00+00:00",
  "locked": false,
  "races": {
    "953100": {
      "race_id": 953100,
      "time": "13:30",
      "meeting": "Southwell",
      "name": "Example Handicap",
      "places": 3,
      "stake": 3.36,
      "horses": {
        "Gustav Graves": {"1": 31.92, "2": 13.10, "3": 7.05},
        "Khabib": {"1": 57.12, "2": 20.50, "3": 9.80}
      },
      "logged_at": "2026-12-13T08:42:00+00:00"
    }
  }
}
```

- `places` is the number of places Bet365 is actually paying, including any
  green-mark extra place.
- `stake` is the stake used when reading the info button.
- `horses` maps each pick to its own position→total-return table. The values
  are **total returns, including stake**, not the profit. They are scaled
  linearly to the actual 1% stake at settlement.
- A legacy flat `returns: {"1": ..., "2": ...}` entry is still accepted and
  applies to every pick in that race, but the form writes `horses`.
- If a race has no log, the live ledger uses the standard model (3 places for
  8–15 runners, 4 for 16+) and marks the bet as model-settled. If a pick is
  missing from a race's `horses`, only that pick falls back to the model.
  The published `data/season.json` is always the pure standard-model SP
  floor; `data/live.json` is the card-terms ledger.

## Workflow

```bash
cd ~/projects/sandstorm1

# After the 05:00 morning publish, start the phone form
python3 pipeline/terms_server.py

# Open the printed http://<lan-ip>:8787/?date=YYYY-MM-DD on the phone
# For each race: check the Bet365 card, set paid places, enter each pick's
# Position Payout returns at the 1% stake, save, then lock the day.
```

The evening `--settle` rebuild reads the file and publishes both ledgers.
