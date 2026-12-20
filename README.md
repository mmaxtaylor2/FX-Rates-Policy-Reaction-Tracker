# FX & Rates Policy Reaction Tracker

**Skills:** Python (pandas, yfinance, matplotlib, Plotly) · event study design · FX and rates analysis · Streamlit

**Keywords:** Foreign exchange · Monetary policy · Event study · Market analysis · Data visualization

**[Live app](https://fx-rates-policy-reaction-tracker-ru45vwkrmjnwawnqdoqyct.streamlit.app)**

I wanted to know how much currencies and the U.S. yield curve actually move around central bank decisions. I built an event study covering all 55 rate decisions from 7 central banks in 2025 (Fed, ECB, BOE, BOJ, BOC, RBA, RBNZ).

![Average FX reaction by central bank](charts/reaction_by_bank.svg)

**What I found**
- **The day-of moves are small.** The average 1-day move is under 0.3% for every bank except the BOJ (−0.6%)
- **Most of the 10-day move is just the 2025 dollar slide.** Any 20-day window in 2025 averaged about +0.6%, close to the +0.7% average around decisions
- **The biggest 1-day moves bunched up in April and May 2025** (ECB, BOE, RBNZ and BOJ decisions), when tariff news was moving markets at the same time
- **On the curve,** the U.S. 3-month to 10-year slope steepened most after the ECB's June cut (+15 bps)

![Average reaction by window](charts/reaction_window_averages.png)

**Run it:**
```bash
pip install -r requirements.txt
python3 main.py                  # rebuild the data
streamlit run streamlit_app.py
```

**Notes:** FX uses EURUSD, GBPUSD and USDJPY, with USDJPY flipped so a positive move always means a weaker dollar. Each window runs from N trading days before the decision to N days after. More detail: [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["Decision calendar<br/>55 decisions, 7 banks"]
    S1["Daily FX and yields<br/>Yahoo Finance"]
    S2["Event windows<br/>1, 3, 5, 10 days"]
    S3["Reaction tables<br/>FX and curve slope"]
    S4["Charts and<br/>Streamlit app"]
    S0 --> S1 --> S2 --> S3 --> S4
```
