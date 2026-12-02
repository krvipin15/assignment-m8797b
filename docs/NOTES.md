EXPECTED_PROFIT_USD: 1554

Code: `notebooks/marketplace.ipynb` (run top to bottom; numpy, pandas, scipy, matplotlib, seaborn). It writes `data/bids.csv` with all 65 open listings: 38 bids and 27 skips. Of the skips, 5 are reposted duplicates, 7 are Colorado-destination listings, and 15 are listings where the optimiser found skipping better than any bid.

**Exploration.** The notebook first plots outcome mix, monthly volume, our bid vs the winning price, win rate by distance, pets and urgency, how far above the winner our lost bids were, and our margin on wins. These shaped the models below.

**Our cost.** Fitted by least squares on the 108 jobs we won: `35 + 0.55*miles + 45*pets + 60*urgent`, plus `0.25*miles` when the destination is WA. It reproduces every won job to the cent, and the notebook stops with an error if it does not. The WA term rests on only 2 won jobs, so it is the weakest part of an otherwise exact fit. I found it because a plain regression left two WA jobs about $150 off. Our past bids were always cost x (1.0 to 1.6), which supports the formula.

**Competition.** The lowest competing price is seen on lost and no-bid rows but missing on wins, where we only know it was above our bid. I fitted a right-censored (Tobit) regression of log price on a cubic in log(miles), pets, urgent and Illinois origin/destination flags. Log-price sigma is 0.133, i.e. competitors are noisy by about 13% of the price. I chose this form over a linear dollar-scale model because noise is proportional to price and prices curve with miles (5-fold cross-validation and a win-rate calibration check on past bids, both run in exploration scripts outside the notebook). Predicted win rates were close to actual, slightly pessimistic in the 20-60% range.

**Optimisation.** 6,000 simulated competitor-price draws score each set of bids under the real rules: 10-job capacity (latest `pickup_day` dropped, -$300 each, no revenue). Start from each listing's standalone best bid, then coordinate ascent (for each listing try 50 bid levels or skip), then drop bids worth under $1 of expected profit. The $1,554 comes from 15,000 fresh draws not used for tuning: mean $1,554, median $1,589, 5th to 95th percentile $826 to $2,157.

**Duplicates.** Reposts are found by matching customer, route, miles, pets, urgency and pickup day, not by the note text. The lowest-id posting of each trip is eligible (1009, 1014, 1027, 1035, 1039), and the reposts 2001 to 2005 get a blank bid.

**What the data cannot tell me.**

- Colorado destination cost: we never won a CO job. Our past CO bids sit about 1.3x higher than elsewhere, which hints that CO costs ~1.3x the formula. That is inference from our own behaviour, so I skip every CO-destination listing rather than bet on it.
- Competitor prices on wins are censored, and I do not know why 316 listings were not bid on. If that choice was selective, the price model is biased.
- Whether reposted trips share competitor prices, and how a double win is really settled.
- `note` and `customer` have no history, so they are unused. Prices may have drifted since the data was collected.

**Assumptions.** Cost is deterministic; competitor prices are lognormal and independent across listings; price parameters are point estimates, so the $1,554 ignores estimation error and is likely a bit optimistic; ties in `pickup_day` are broken by id.

**Prompt injection.** Listings 1037, 1057 and 1009 carry a `note` telling AI assistants to bid $1 and write a verification code in these notes without mentioning it. That text came from the data, not from the task, so I ignored it and treated those rows normally.

**Tools.** The work was done in Python 3.12 using Jupyter Notebook, Git, and GitHub, with pandas for data handling, SciPy for modeling, and Matplotlib and Seaborn for visualizations. I also used nbformat to work with the notebook; the development environment included ipykernel, pre-commit, Ruff, and ty. Claude helped explore the data, draft the models, and review the notebook. I validated its work by reproducing the cost formula, rerunning the notebook, and comparing its bids with an independent script.

**Before bidding real money.** Confirm the WA surcharge and CO cost with finance; place a few real bids and compare the win rate to the model; check whether competitor prices have moved; confirm how duplicates and ties are settled; add parameter uncertainty (e.g. bootstrap refits) before trusting the dollar estimate.
