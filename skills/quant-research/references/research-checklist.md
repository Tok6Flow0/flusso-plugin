# Research checklist

Copy this record into the Journal entry for each stage. Fill a field with
"unknown" rather than leave it out; an empty field reads as a pass.

## Pre-registration record

Write and save this before any simulation, backtest or paper run starts.

| Field | Example |
| --- | --- |
| Hypothesis | BTC perpetual funding above 0.05% per 8 hours predicts a negative next-day return on KuCoin. |
| Economic reason | Crowded leveraged longs pay to hold and unwind on small shocks (behavioral and structural). |
| Rejection criterion | Net next-day return not below zero after costs in the out-of-sample period. |
| Market and venue | KuCoin BTCUSDT perpetual; funding read through Flusso `getMarketFacts`. |
| Signal rule | Funding at the last settlement above 0.05% per 8 hours. |
| Entry and exit | Short at the next hour open; exit after 24 hours or at a 3% stop. |
| Sizing | Fixed notional; no leverage above 2x. |
| Costs assumed | Taker fee both sides, funding paid or received while held, 5 bps slippage. |
| Metric and threshold | Net annualized Sharpe above 1.0 and deflated Sharpe probability above 0.95. |
| Sample split | In-sample to 2024-12-31; out-of-sample from 2025-01-01. |
| Variants planned | 6 (two thresholds, three holding periods). |
| Flusso tests | Synthetic simulation for rule checks; paper run for 30 days. |
| Evidence grade | From the literature review: A, B, C or none. |

## Stage gates

| Stage | Deliverable | Gate |
| --- | --- | --- |
| Hypothesis | One falsifiable sentence and a reason | A rejection criterion is written down |
| Literature | Graded evidence with DOIs or URLs | Grade recorded, or "no credible evidence" |
| Data | Source, frequency, freshness and gaps for each input | No input is assumed |
| Test design | The record above, saved | Saved before any run |
| Robustness | Haircut, regime split, cost stress, parameter perturbation | Survives all four, or the failure is named |
| Decision | Paper trade, revise or drop, with two sentences of reasons | Written to the Journal |

## Trial ledger

Keep a running count. Every variant tried counts, including ones abandoned
early and ones tested by eye on a chart.

| # | Variant | Date | In-sample result | Kept? |
| --- | --- | --- | --- | --- |
| 1 | Threshold 0.05%, hold 24h | | | |

The final trial count is the `N` used for the multiple-testing haircut and the
deflated Sharpe in the [backtest review skill](../../backtest-review/SKILL.md).

## Red flags that stop the project

- The reason for the effect was written after seeing the result.
- The out-of-sample period was looked at during design.
- Costs or funding were left out "for now".
- The only evidence is a blog, a video, a vendor page or a social post.
- The effect needs data Flusso cannot supply live, and no substitute exists.
- The result depends on one parameter value and fails one step either side.
