# BDT Bond Futures Prototype

> **Disclaimer:** hypothetical contract on Moroccan Treasury bonds. Contract terms, repo rate (2.25%), trades and scenarios are invented. Rates are Bank Al-Maghrib reference rates, value date 22/12/2026.

## What it does
1. **Pricer:** dated cash flows, accrued interest, conversion factors (3.5% notional), cost of carry, cheapest-to-deliver, basis and implied repo.
2. **Curve:** anchors, slopes, butterfly, forward, Nelson-Siegel cheap/rich residuals with chart.
3. **Positions:** FIFO realized/unrealized P&L, futures DV01, full-repricing stress test, hedge ratio.

## Sample output
- Fair futures price **93.40**, CTD the 2039 bond
- Curve: 1Y 2.44%, 5Y 3.14%, 10Y 3.81%, 20Y 4.43%
- Sample book: net +3, realized +20,000 MAD, unrealized -4,500 MAD
- DV01 about 906 MAD/bp per contract

## Run
```
pip install -r requirements.txt
jupyter notebook bdt_future_pricer.ipynb
```

## Limitations
- Only one basket bond falls in the 8-11 year target window; the others are kept for illustration.
- Annual coupons on maturity anniversaries, ACT/365 repo, no holiday calendar.
- Delivery options are ignored.
- Yields to maturity stand in for zero rates in the forward and curve fit.
