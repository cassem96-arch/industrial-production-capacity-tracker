# Market Briefing Memo: U.S. Industrial Production & Capacity Utilization Tracker

**As of 2026-11-01**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-11-01**, **Industrial Production (Total) (`INDPRO`)** stood at **102.29**, a move of **+2.06%** since the end of 2023. Its moving-average trend currently reads **Uptrend**, with **3** unusual-move alerts flagged across the 35-month window.

## Current dashboard snapshot

- **Industrial Production (Total) (`INDPRO`)**: latest **102.29** (+2.06% since end-2023), range 99.14 to 102.82, currently in **Uptrend** (MA3: 102.51, MA6: 102.33).
- **Manufacturing Production (`IPMAN`)**: latest **101.91** (+1.59% since end-2023), range 98.67 to 102.10, currently in **Uptrend** (MA3: 101.90, MA6: 101.68).
- **Mining Production (`IPMINE`)**: latest **109.15** (+3.90% since end-2023), range 100.77 to 109.15, currently in **Downtrend** (MA3: 108.22, MA6: 108.33).
- **Utilities Production (`IPUTIL`)**: latest **102.53** (+6.11% since end-2023), range 96.27 to 109.28, currently in **Uptrend** (MA3: 105.56, MA6: 105.18).
- **Total Capacity Utilization (`TCU`)**: latest **76.69%** (-0.80 pp since end-2023), range 76.16% to 77.69%, currently in **Downtrend** (MA3: 76.96%, MA6: 76.98%).
- **Manufacturing Capacity Util. (`MCUMFN`)**: latest **77.17%** (-0.24 pp since end-2023), range 75.91% to 77.40%, currently in **Uptrend** (MA3: 77.25%, MA6: 77.21%).

## Extremes and risk alerts

- **Industrial Production (Total) period low**: 99.14 on **2024-01-01**.
- **Industrial Production (Total) period high**: 102.82 on **2026-09-01**.
- **Regime thresholds (Total Capacity Utilization)**: Low <= **76.831**, High > **77.0798**.

## What to watch

- Whether manufacturing output breaks out above its 6-month moving average.
- Whether total capacity utilization moves toward or away from its historical 80% tightness benchmark.

*Data: Federal Reserve Bank of St. Louis (FRED) series INDPRO, IPMAN, IPMINE, IPUTIL, TCU, MCUMFN. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
