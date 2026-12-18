# FX & Rates Policy Reaction Tracker

**[Live app](https://fx-rates-policy-reaction-tracker-ru45vwkrmjnwawnqdoqyct.streamlit.app)**

An event study of how currencies and the U.S. yield curve react to central bank decisions. It covers **all 55 rate decisions from 7 central banks in 2025** (Fed, ECB, BOE, BOJ, BOC, RBA, RBNZ).

![Average FX reaction by central bank](charts/reaction_by_bank.svg)

## Results

- **Short-term moves are small and mixed.** Averaged across banks, the 1-day move is under 0.3% for every bank except the BOJ (−0.6%)
- **Most of the 10-day move is the 2025 dollar slide,** not the decision itself: any 20-day window in 2025 averaged about +0.6%
- **The biggest 1-day moves clustered in April–May 2025** (ECB, BOE, RBNZ and BOJ decisions), when tariff news was moving markets at the same time
- **Curve:** the U.S. 3M–10Y slope steepened most after the ECB's June cut (+15 bps)

![Average reaction by window](charts/reaction_window_averages.png)

## How It Works

- **Calendar:** `data/central_bank_events.csv`, checked against each central bank's 2025 decisions
- **FX:** EURUSD, GBPUSD and USDJPY daily closes. USDJPY is inverted so a positive move always means a weaker dollar
- **Windows:** 1, 3, 5 and 10 trading days, measured from the close N days before each decision to the close N days after (so the "1-day" move spans two trading days)
- **Rates:** the U.S. 3-month and 10-year yields (Yahoo ^IRX, ^TNX); slope change is reported in basis points

## Run It

```bash
pip install -r requirements.txt
python3 main.py              # rebuild the data
streamlit run streamlit_app.py
```

```
data/       events, FX prices, yields and reaction outputs
scripts/    pipeline, event engine, yield curve engine, charts
charts/     static and interactive charts
```

Feature list and architecture: [METHODOLOGY.md](METHODOLOGY.md)
