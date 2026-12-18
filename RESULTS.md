# RESULTS: U.S. Industrial Production & Capacity Utilization Tracker

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-01 to 2026-11-01** (35 months).

## Data cleaning log

- Frequency: **monthly** (warm-up from `2023-01-01`)
- Rows loaded (incl. warm-up): **47**
- Holiday / all-missing rows dropped: **0**
- Partial rows after common end date dropped: **0**
- Single-series gap values forward-filled: **0**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **35**

## Period summary (2024-01-01 to 2026-11-01)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Industrial Production (Total) (`INDPRO`) | 100.22 | 102.29 | +2.06% | 99.14 (2024-01-01) | 102.82 (2026-09-01) | 3 | Uptrend |
| Manufacturing Production (`IPMAN`) | 100.32 | 101.91 | +1.59% | 98.67 (2024-10-01) | 102.10 (2026-10-01) | 2 | Uptrend |
| Mining Production (`IPMINE`) | 105.04 | 109.15 | +3.90% | 100.77 (2024-01-01) | 109.15 (2026-11-01) | 7 | Downtrend |
| Utilities Production (`IPUTIL`) | 96.63 | 102.53 | +6.11% | 96.27 (2024-02-01) | 109.28 (2026-09-01) | 5 | Uptrend |
| Total Capacity Utilization (`TCU`) | 77.49% | 76.69% | -0.80 pp | 76.16% (2026-01-01) | 77.69% (2024-06-01) | 4 | Downtrend |
| Manufacturing Capacity Util. (`MCUMFN`) | 77.41% | 77.17% | -0.24 pp | 75.91% (2024-10-01) | 77.40% (2026-10-01) | 2 | Uptrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Industrial Production (Total) | 2024 | 12 | 100.22 | 100.17 | -0.05% | 1 | 0 | 1 |
| Industrial Production (Total) | 2025 | 12 | 100.17 | 100.71 | +0.54% | 0 | 0 | 0 |
| Industrial Production (Total) | 2026 | 11 | 100.71 | 102.29 | +1.57% | 2 | 2 | 0 |
| Manufacturing Production | 2024 | 12 | 100.32 | 99.36 | -0.95% | 1 | 0 | 1 |
| Manufacturing Production | 2025 | 12 | 99.36 | 99.52 | +0.16% | 1 | 0 | 1 |
| Manufacturing Production | 2026 | 11 | 99.52 | 101.91 | +2.40% | 0 | 0 | 0 |
| Mining Production | 2024 | 12 | 105.04 | 105.18 | +0.13% | 3 | 2 | 1 |
| Mining Production | 2025 | 12 | 105.18 | 105.09 | -0.08% | 1 | 0 | 1 |
| Mining Production | 2026 | 11 | 105.09 | 109.15 | +3.85% | 3 | 2 | 1 |
| Utilities Production | 2024 | 12 | 96.63 | 102.30 | +5.88% | 1 | 1 | 0 |
| Utilities Production | 2025 | 12 | 102.30 | 107.22 | +4.80% | 2 | 2 | 0 |
| Utilities Production | 2026 | 11 | 107.22 | 102.53 | -4.37% | 2 | 1 | 1 |
| Total Capacity Utilization | 2024 | 12 | 77.49% | 76.85% | -0.64 pp | 1 | 0 | 1 |
| Total Capacity Utilization | 2025 | 12 | 76.85% | 76.51% | -0.34 pp | 0 | 0 | 0 |
| Total Capacity Utilization | 2026 | 11 | 76.51% | 76.69% | +0.18 pp | 3 | 2 | 1 |
| Manufacturing Capacity Util. | 2024 | 12 | 77.41% | 76.39% | -1.02 pp | 1 | 0 | 1 |
| Manufacturing Capacity Util. | 2025 | 12 | 76.39% | 76.18% | -0.21 pp | 1 | 0 | 1 |
| Manufacturing Capacity Util. | 2026 | 11 | 76.18% | 77.17% | +0.99 pp | 0 | 0 | 0 |

## Regime analysis (Total Capacity Utilization terciles)

Tercile cut points computed from `TCU` over the analysis window: Low <= **76.831**, Medium, High > **77.0798**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Industrial Production (Total) | Low | 12 | 100.38 | -0.18% | +0.36% | 2 | 16.7% |
| Industrial Production (Total) | Medium | 11 | 101.18 | -0.00% | +0.33% | 0 | 0.0% |
| Industrial Production (Total) | High | 12 | 100.92 | +0.35% | +0.39% | 1 | 8.3% |
| Manufacturing Production | Low | 12 | 99.71 | -0.21% | +0.42% | 2 | 16.7% |
| Manufacturing Production | Medium | 11 | 100.56 | +0.01% | +0.32% | 0 | 0.0% |
| Manufacturing Production | High | 12 | 100.40 | +0.34% | +0.43% | 0 | 0.0% |
| Mining Production | Low | 12 | 105.18 | -0.12% | +1.17% | 4 | 33.3% |
| Mining Production | Medium | 11 | 106.15 | -0.09% | +0.80% | 2 | 18.2% |
| Mining Production | High | 12 | 105.31 | +0.54% | +0.94% | 1 | 8.3% |
| Utilities Production | Low | 12 | 102.66 | +0.10% | +1.50% | 1 | 8.3% |
| Utilities Production | Medium | 11 | 103.38 | +0.13% | +1.72% | 3 | 27.3% |
| Utilities Production | High | 12 | 102.33 | +0.35% | +1.82% | 1 | 8.3% |
| Total Capacity Utilization | Low | 12 | 76.52% | -0.21 pp | +0.31 pp | 2 | 16.7% |
| Total Capacity Utilization | Medium | 11 | 76.93% | -0.08 pp | +0.25 pp | 1 | 9.1% |
| Total Capacity Utilization | High | 12 | 77.31% | +0.21 pp | +0.25 pp | 1 | 8.3% |
| Manufacturing Capacity Util. | Low | 12 | 76.41% | -0.21 pp | +0.33 pp | 2 | 16.7% |
| Manufacturing Capacity Util. | Medium | 11 | 76.91% | -0.05 pp | +0.23 pp | 0 | 0.0% |
| Manufacturing Capacity Util. | High | 12 | 77.10% | +0.23 pp | +0.30 pp | 0 | 0.0% |
