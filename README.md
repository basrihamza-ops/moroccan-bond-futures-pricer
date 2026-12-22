# BDT Bond Futures Prototype — Réf. 2026-1712 (*Marché à terme taux*)

> **Disclaimer:** Morocco does not currently have an exchange-traded sovereign bond futures contract.
> All futures quotes (`99.50`), repo rates (`2.25%`), conversion-factor approximations, and per-contract
> DV01 proxies (`750 MAD/bp`) are **hypothetical prototype inputs**. Observed BDT quotes reference a
> `14/12/2026` DTFE E-Bond Maroc snapshot; confirm redistribution rights before publishing raw data.

## Overview
A transparent Python/Jupyter prototype built for PFE portfolio demonstration covering:
1. **Futures Pricer & CTD Selector:** Clean/dirty pricing, ACT/365 carry, implied repo, and CTD ranking.
2. **Curve & Relative-Value Tool:** Tenor sorting, bid-ask spreads (bps), anchor interpolation, slopes, 1Y-5Y-10Y butterfly, 1y5y forward, linear residuals, and parallel shocks.
3. **Position, P&L & Stress Tracker:** Trade blotter with realized/unrealized P&L split, fee hook, gross vs. net contract tracking, DV01 rollup, and `±10 / ±25 / ±50 bps` stress tests.

## Verified Prototype Snapshot
- **CTD (at 99.50 quote):** `MA0002019497` (`implied_repo`: 7.61%, `repo_spread_vs_funding`: +5.36%)
- **Curve Anchors:** 1Y `2.44%` | 5Y `3.15%` | 10Y `3.81%` | 20Y `4.39%`
- **Book Summary:** Net `+0` | Gross `14` | Unrealized `+16,000 MAD` | Realized `0 MAD` | Net DV01 `0 MAD/bp` (largest line: `T1`, `+3,750 MAD/bp`)

## Known Limitations (v2 Scope)
- Prototype conversion factor and ACT/365 carry instead of exchange PV tables and full coupon schedules.
- Linear yield-curve residuals show an arch (use Nelson-Siegel or splines for production RV).
- Flat contract DV01 proxy rather than CTD/CF-linked futures DV01.
