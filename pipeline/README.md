# Profile pipeline

The chart on the profile page asks where homes cost the most relative to rent among the 20
largest US metros, and how that moved in a year. Price-to-rent here is the typical home value
(Zillow's ZHVI) divided by a year of typical rent (12 × Zillow's ZORI), for the latest month with
enough metros in both files (see the join floor below) and the same month a year earlier.

fetch → schema contract → reconcile → compute → write outputs. The workflow
(`.github/workflows/refresh.yml`) runs it on the 20th of every month and commits only when the
outputs changed.

## Run it

Needs [uv](https://docs.astral.sh/uv/). From the repo root:

```bash
uv sync --locked
uv run pytest -q                    # synthetic fixtures, no network
uv run python -m pipeline.refresh   # downloads both Zillow files and rewrites data/ and assets/live-*.svg
```

The tests also run on every pull request (`.github/workflows/ci.yml`) and before each monthly run.

## Design choices

- **Only truly empty cells count as missing.** pandas' defaults would also read "N/A", "null" or
  "NaN" as missing, which would hide upstream corruption from the value check. In a metro row, a
  non-empty value that isn't a positive number fails the run instead of quietly falling back to
  an older month.
- **The 20 largest metros come from the home-value file's own size ranking, and all 20 must be
  present.** The chart says "the 20 largest", so the 21st never fills a gap.
- **Every charted metro needs a value from a year earlier**, because the chart compares against it.
- **Range and join floors fail the run rather than warn.** A price-to-rent outside 5 to 60 is
  likelier a unit or join error than reality. The chart uses the latest month with at least 200
  metros in both files (738 in October 2026); if no month reaches 200, the run fails and the
  first thing to check is whether the IDs in the two files still line up.
- **Same inputs in, same bytes out.** Outputs are deterministic, so a rerun is idempotent and the
  workflow can commit only when the data actually changed.
- **A network or HTTP failure on download is retried** (3 tries), because a failed run waits a
  month.

Each run writes its counts to `data/reconciliation.json` (metros in each file, metros joined,
metros only in one file, metros charted).

## Limits

- GitHub can pause scheduled workflows in a public repo after 60 days without activity. The
  badge shows the data month; if it falls behind, re-enable the workflow or run it by hand from
  the Actions tab.
- The badge file (`data/badge.json`) is written only after every check passes, so it always says
  green. It can't turn red when the schedule stops; the month in its text is the signal.
- The failure path is covered by the tests (11 injected failures), but has not happened in a
  live run yet: all 3 runs so far succeeded (checked 2026-12-13).
