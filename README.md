# Fixed-Income Risk Engine: Key Rate Duration (KR01) & 2008 GFC Historical Stress Model

![KR01 & GFC Stress Dashboard](dashboard_preview.png)

## Overview
An end-to-end fixed-income market risk and historical stress-testing engine built in **MS Excel & Power Query** across **~230+ U.S. Treasury securities (`GOVT`, $37.52B market value)**.

## Key Features & Methodology
* **Automated Portfolio ETL (Power Query):** Ingests U.S. Treasury holdings (`GOVT`) and computes present value, Macaulay/Modified Duration, Convexity, and portfolio **Parallel DV01 ($21.52M/bp)**.
* **Non-Parallel Curve Risk (`KR01`):** Decomposes Parallel `DV01` across **`2Y, 5Y, 10Y, 20Y, and 30Y`** tenors using piecewise linear tent interpolation, reconciling bucketed `KR01` sums (`$21.53M/bp`) directly back to Parallel `DV01`.
* **2007–2009 GFC Historical Stress Simulation:** Automates 751 crisis trading days via Power Query shock transformations and matrix P&L attribution (`-MMULT`).
* **Interactive Executive Dashboard & Navigation:** Features an interactive `INDEX` navigator and a dynamic `90%–99%` confidence toggle quantifying a **1-day 99% Stressed VaR (`SVaR`) of -$360.83M**, **1-day 99% Stressed Expected Shortfall (`SES`) of -$450.95M**, and a **-$603.16M** peak crisis drawdown alongside a smoothed daily P&L distribution dashboard.

## Workbook Architecture
1. **`INDEX`** — Interactive sheet directory and one-click module navigation.
2. **`KR01 Dashboard`** — Executive risk KPIs, bucketed `KR01` profile, `2008` GFC `SVaR`/`SES` stress outputs, and daily P&L distribution.
3. **`PORTFOLIO PARALLEL DV01`** — Full ~230+ U.S. Treasury holdings valuation, Duration, Convexity, and parallel yield-shock ladder (`-5%` to `+5%`).
4. **`KR01 NON-PARALLEL`** — Piecewise linear tent interpolation and repricing across `2Y, 5Y, 10Y, 20Y, and 30Y` tenors.
5. **`GFC STRESS TEST`** — 751-day `2007–2009` GFC yield-curve shock matrix (`-MMULT`) and loss frequency distribution bins.
6. **`Bond VALUATION`** — Single-bond pricing, yield-to-maturity sensitivity, and convexity reference model.
