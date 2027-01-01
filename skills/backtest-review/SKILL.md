---
name: backtest-review
description: Critique a backtest or simulation. Check look-ahead and survivorship bias, costs, funding and slippage, overfitting with the deflated Sharpe ratio and a multiple-testing haircut, walk-forward and regime splits, and capacity. Reads Flusso simulation, backtest and paper-run results. Use when the user asks whether a backtest is real, robust or good enough to trade.
---

# Backtest review

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.

A review reads results. Starting another run is a write that uses credits:
follow the access level and the [strategy builder skill](../strategy-draft/SKILL.md).

## 1. Get the result

For a Flusso run, call `list_flusso_capabilities`, pick the account, and read:

- `getCustomStrategyBacktest` with the `strategyId` and `runId`: `runKind`,
  `status`, `strategyVersion`, the request, and the result block with its
  `quality`, `sourceKind`, any `terminalFailureReason` and its figures.
- `getCustomStrategyRuntimeEvents` with `runId`, paging by `afterSequence`,
  for orders, virtual fills and decisions.
- `listCustomStrategyVersions` to confirm the version and `contentSha256` the
  run used.

For a backtest the user pastes or links, ask for the trade list or return
series, the costs assumed, the sample dates and the number of variants tried.

Only a finished run (`succeeded`) has a result to judge. `failed`,
`timed_out` and `cancelled` are reported as they are, never as zero return.

## 2. Know what the run can prove

| Flusso run | `quality` | It can show | It cannot show |
| --- | --- | --- | --- |
| Synthetic simulation | `synthetic` | Rules fire, orders size and exit as designed, behavior in set regimes | Any historical edge. Funding is fixed at zero, one quote stream only |
| Observed backtest | `observed` | Rules on recorded BTC data from one manifest | Other instruments, venues or periods |
| Paper run | `live` | Forward decisions on live facts with virtual fills | Real fills, queue position, market impact |

Say which one you are reviewing in the first line. Never describe a synthetic
result as a backtest or as expected performance.

## 3. Check for bias

Work through each item and mark it pass, fail or unknown. Unknown is not pass.

- **Look-ahead**: does any signal use a value not known at decision time
  (close used at the open, revised data, funding paid after entry, a future
  settlement price)?
- **Survivorship**: does the universe include delisted coins, expired
  contracts and resolved or voided markets, or only today's listings?
- **Costs**: taker and maker fees by tier, spread, slippage scaled to size.
- **Funding and carry**: perpetual funding at each leg's own interval, borrow
  for shorts, FX rollover. A carry strategy without funding is not tested.
- **Execution realism**: fills at a price the book offered, partial fills,
  minimum sizes, leverage and liquidation rules, venue downtime.
- **Data quality**: gaps, stale quotes, bad ticks, time-zone and settlement
  boundaries (Flusso settles days in UTC).

## 4. Check for overfitting

Count `N`, every variant tried, including abandoned ones. Then:

1. Compute the per-period Sharpe, its skewness and kurtosis, and the number of
   observations `T`.
2. Apply a multiple-testing haircut: Bonferroni, Holm or Benjamini-Hochberg-Yekutieli
   on the p-value, then translate back to a haircut Sharpe. With many tries,
   ask for a t-statistic above 3.0.
3. Compute the deflated Sharpe ratio against the expected best of `N` trials.
   Below 0.95 probability, the result is not distinguishable from luck.
4. Check the minimum backtest length for `N` trials.

Formulas and a worked example are in [overfitting tests](references/overfitting-tests.md).
Do the arithmetic with a calculator or code, show inputs and outputs, and say
when an input is missing instead of guessing it.

## 5. Check robustness

- **Walk-forward**: fit on one window, test on the next, roll forward. Report
  every out-of-sample window, not the best one.
- **Regime splits**: bull, bear, sideways, high and low volatility, before and
  after major venue or rule changes. Flusso's four synthetic regimes are a
  quick rule check, not a regime study.
- **Parameter stability**: move each parameter one step either side. A sharp
  drop in results means the rule is overfit.
- **Cost stress**: double fees and slippage. Does the edge survive?
- **Concentration**: what share of profit comes from the top 5 trades or one
  asset?
- **Capacity**: compare size to depth (`getMarketFacts` with
  `futures_spread_depth` and a `targetNotionalUsd` for perpetual pairs) and to
  daily volume.

## 6. Verdict

Give one of: **credible**, **promising but unproven**, or **not credible**.
Then list the failures in order of severity, what would fix each, and the next
test. A credible backtest justifies a paper run, not live trading.

Report figures exactly as Flusso returned them, with units and the run's
`quality`. Do not annualise, extrapolate or recompute Flusso's figures and
present them as Flusso's.

Related: [quant research](../quant-research/SKILL.md),
[literature review](../literature-review/SKILL.md),
[market research](../market-research/SKILL.md).

## Example prompts

- "Review my last simulation of 'BTC funding fade' and tell me if it is real."
- "This backtest tried 40 parameter sets and shows Sharpe 2.1. Deflate it."
- "Stress my ETH momentum backtest for doubled fees and regime splits."
- "Is my paper run for 'EUR/USD breakout' good enough to keep going?"
