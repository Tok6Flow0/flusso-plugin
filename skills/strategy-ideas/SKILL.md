---
name: strategy-ideas
description: Generate and screen trading ideas from known anomalies and risk premia (carry, momentum, value, mean reversion, basis, funding, event-driven, cross-venue) for the markets Flusso supports. Each idea is mapped to the evidence to check, the data it needs, what breaks it, and whether Flusso can build and test it. Use when the user wants strategy ideas, a shortlist, or a sanity check on an idea.
---

# Strategy ideas

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.

Generating ideas is read-only. It never creates a strategy or places an order
until the user picks one and moves to the [strategy builder skill](../strategy-draft/SKILL.md).

## 1. Set the scope

Ask once, only for what is missing: the market (crypto perpetuals, spot,
prediction markets, equities, FX), the holding period (minutes, days, weeks),
the capital and risk appetite, and whether the user wants directional or
market-neutral ideas. Default to the market the user named and say so.

## 2. Read the account and market

Call `list_flusso_capabilities` and pick the owned account. Then:

- `getCustomStrategyCapabilities`: which venues stream which markets live.
  An idea whose data has no live stream venue is put on hold, not proposed.
- `getConnections`: which venues the account can trade.
- `getStrategyDefinitions` and `getLibrarySignalPerformance`: official
  strategies already covering the idea, and their recorded outcomes.
- `getMarketFacts` for a quick look at the current funding, spreads or prices
  the ideas depend on, with their as-of times. See the
  [market research skill](../market-research/SKILL.md).

## 3. Generate from known sources of return

Start from families with a documented economic reason, not from chart
patterns. The [idea map](references/idea-map.md) lists each family, why it
should pay, the evidence to check, and the Flusso markets it fits:

| Family | Why it might pay |
| --- | --- |
| Carry | Paid to hold an asset others want to hedge or fund |
| Funding | Perpetual funding transfers from the crowded side to the other |
| Basis | Futures and spot converge at expiry or through funding |
| Momentum | Slow reaction and trend-following flows |
| Mean reversion | Liquidity providers paid for absorbing short-term imbalance |
| Value | Prices overshoot fundamentals and revert slowly |
| Event-driven | Predictable flows or mispricing around scheduled events |
| Cross-venue | The same asset trades at different prices on different venues |
| Prediction-market biases | Longshots overpriced, favorites underpriced |
| Volatility premium | Option sellers paid for crash insurance |

Generate three to six concrete ideas, each with a rule a planner could turn
into a strategy: market, venue, signal, entry, exit, holding period, size cap.

## 4. Screen each idea

Score each idea on six questions and drop any that fail the first two.

1. **Reason**: is there a risk premium, behavioral or structural reason?
2. **Data**: can Flusso stream every input live, at the needed frequency?
3. **Evidence**: what grade would a [literature review](../literature-review/SKILL.md)
   give it? Has it decayed since publication?
4. **Costs**: does the expected edge survive fees, spread, funding and
   slippage at the user's size?
5. **Capacity and crowding**: what position size would move the
   market? Is the trade crowded?
6. **Testability**: which Flusso test applies: synthetic simulation (BTC
   rules only, no funding), observed backtest (BTC with a manifest), or a
   paper run on live facts?

## Output

A ranked shortlist, three to five ideas. For each: one-line rule, the family
and reason, the evidence to check with one or two starting citations, the
data and venues on Flusso, the main way it loses, the screen scores, and a
rejection criterion. Then ask which one to take further, through the
[quant research skill](../quant-research/SKILL.md) for a full test or the
[strategy builder skill](../strategy-draft/SKILL.md) to draft it.

Never rank by expected profit or promise a return. A citation supports the
family of the idea, not the user's exact rule: say so.

## Example prompts

- "Give me three market-neutral ideas for crypto perpetuals I can build on Flusso."
- "Screen this idea: short BTC perps when funding is in the top 5% of the last year."
- "What prediction-market strategies have academic evidence behind them?"
- "Suggest an FX carry strategy I can paper trade with OANDA data."
