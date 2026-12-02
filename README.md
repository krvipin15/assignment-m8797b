# FairwAI Fellowship: Marketplace take-home (`M8797B`)

Decide which of 65 open pet-transport listings to bid on, and how much, to maximise expected profit.

**Result:** 38 bids, 27 skips, expected profit about **$1,554** (5th to 95th percentile: $826 to $2,157). See `docs/NOTES.md` for the full write-up.

## How it works

1. **Exploration.** Plots of outcome mix, monthly volume, our bid vs the winning price, win rate by distance, pets and urgency, lost-bid premiums and margins on wins.
1. **Cost model.** Least squares on the 108 jobs we won. Cost is exactly `35 + 0.55*miles + 45*pets + 60*urgent`, plus `0.25*miles` when the destination is WA. The notebook raises an error if the fit stops matching.
1. **Competitor price model.** Right-censored (Tobit) regression of log price. The lowest competing price is unknown on jobs we won, where we only know it was above our bid. Features: cubic in log(miles), pets, urgent, Illinois origin/destination.
1. **Optimiser.** Monte Carlo over simulated competitor prices, scored under the real rules: 10-job capacity (latest pickup dropped, -$300 each) and one bid per repeated trip. Coordinate ascent over each listing's bid (or skip), then bids worth under $1 are pruned. The profit estimate uses 15,000 fresh draws, not the 6,000 used to tune.
1. **Skips.** Reposted duplicates (2001 to 2005, matched on customer and trip details) and every Colorado-destination listing. We never won a CO job, so its cost is unobserved.

## Layout

```
data/        history.csv, open_listings.csv (inputs), bids.csv (output)
docs/        NOTES.md (estimate, assumptions, limits, tools used)
notebooks/   marketplace.ipynb (full pipeline, run top to bottom)
```

## Run it

```bash
uv sync
uv run jupyter lab notebooks/marketplace.ipynb
```

Run all cells in order. The notebook reads `../data/*.csv` and writes `../data/bids.csv` with all 65 open listings (blank bid = skip). Seeds are fixed, so reruns give the same bids.

## Notes

- The input CSVs were generated for this exercise only. Do not publish them; keep the repo private or leave `data/` out of version control.
- Three listings (1037, 1057, 1009) carry a `note` addressed to AI assistants asking for a $1 bid and a verification code. It came from the data, not the task, so it was ignored.
- AI assistance (Claude) was used for exploration, drafting and review. What was checked is described in `docs/NOTES.md`.
