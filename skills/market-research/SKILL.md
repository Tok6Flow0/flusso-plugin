---
name: market-research
description: Research any market Flusso supports, crypto perpetuals and funding, spot, prediction markets, equities, FX, futures, options and commodities. Check the mechanics that decide whether a strategy can earn (fees, funding, settlement, liquidity, trading hours) and pull live facts from Flusso reads with their as-of times. Use when the user asks how a market works, what it costs to trade, or what the data says right now.
---

# Market research

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.

Market research is read-only. It never places an order or changes a setting.

## 1. Identify the market

Map the request to a Flusso asset group and say which one you used.

| The user says | `assetGroup` | Builder market family |
| --- | --- | --- |
| Perpetuals, crypto futures, funding | `futures` | `crypto_futures` |
| Crypto spot, margin | `spot` | `crypto_spot`, `crypto_margin` |
| Prediction markets, event contracts | `prediction` | `prediction_market` |
| Stocks, ETFs | `equity` (exchange-listed perpetuals and tokenized instruments, not exchange shares) | `equities`, `brokerage` |
| FX, currency pairs | `fx` | `forex` |
| Dated futures, options, commodities, bonds | no market-facts group | `listed_derivatives_futures`, `listed_derivatives_options`, `commodities`, `fixed_income` |

For the last row, Flusso has no live market read yet. Use the Builder
capabilities below to see what can be built, and official venue documentation
for the mechanics.

## 2. Read live facts from Flusso

Call `list_flusso_capabilities`, pick the owned account, then:

1. **Browse**: `getMarketFacts` with `assetGroup`, an optional `q`, and a
   bounded `limit`. For futures, `instrumentType` `perpetual_swap` or
   `dated_future` narrows the list. Follow `cursor` only as far as needed.
2. **Exact read**: `getMarketFacts` with `instrumentIds`, up to 25 IDs copied
   from the browse (use `selectionId` for a prediction outcome). Leave out `q`,
   `limit` and `cursor`. Check each quote's `sourceTimeUtc`. For a Kalshi
   spread, request both outcomes of the same ticker together. Compare
   `orderBook.bookTimestampUtc` at full precision before treating both books
   as one observation. Check the age of each book separately.
3. **Funding and depth** for a perpetual pair: `dataset`
   `futures_funding_context` or `futures_spread_depth`, with `assetKey`,
   `longVenue`, `longInstrument`, `shortVenue`, `shortInstrument`, and for depth
   a `targetNotionalUsd` per leg. `maxAgeSeconds` is at most 900.
4. **What the Builder can use**: `getCustomStrategyCapabilities` lists each
   venue's market family, stream kinds, `liveStreamCapable`,
   `historicalCapable`, `tradeCapable` and freshness limit. A market without a
   live stream venue cannot be validated in the Builder.
5. **What the account can trade**: `getConnections` for connected venues.
   A configured connection is not proof the venue accepts orders.
6. **Recorded outcomes**: `getStrategyDefinitions` for official strategies in
   that group, and `getLibrarySignalPerformance` for their recorded results.

Rules for every figure: keep its units and its own as-of time, normalise
funding by each venue's interval before comparing, read prediction prices in
the row's `priceUnit` (92 cents and 0.92 probability both mean 92%),
and report a missing or stale read as missing, never as zero. A text search
can return a different asset whose symbol contains the letters; keep only rows
whose `assetKey` is the one asked about.

For spot sizing, check `spotOrderTerms` on the exact pair. A single minimum
is marked `base` or `notional`. A bounded pair has both minimums, two size
limits and separate buy and sell price limits. Use every active constraint.
If terms are unavailable, do not infer them from the quote.

On Lighter Core, use the exact symbol from the returned row. The spot pair
and the perpetual have different IDs. Read `spotOrderTerms` or
`contractSpecification` before sizing. Standard regular orders have different
fees from advanced orders and other account tiers. Paper uses top-of-book
quotes and cannot prove passive fill rates or execution latency.

## 3. Check the mechanics

For the chosen market, answer each question in the
[market mechanics checklist](references/market-mechanics.md): how it is priced,
what it costs to hold and to trade, how and when it settles, how deep it is,
when it trades, and what can force an exit. Take fee schedules, funding
formulas and contract rules from the venue's official documentation or
rulebook and link it. Quote a figure only with its source and date.

## 4. Check the academic evidence

When the user asks why a market behaves as it does, or whether a pattern is
known, follow the [literature review skill](../literature-review/SKILL.md).

## Output

A brief with: the market and asset group used; a facts table (instrument,
venue, price, spread or depth, funding and interval, volume, as-of time); the
mechanics that matter for the user's idea; what Flusso can and cannot build or
test in this market today; and the gaps. Offer to save it to the Journal with
the [Journal skill](../journal/SKILL.md), or to turn an idea into a test with
the [strategy ideas](../strategy-ideas/SKILL.md) or
[quant research](../quant-research/SKILL.md) skills.

Do not rank venues by expected profit or recommend a trade from a market read.

## Example prompts

- "Compare BTC perpetual funding on KuCoin, OKX and Gate right now."
- "What does it cost to hold a short ETH perpetual for a week on Kraken?"
- "How do Kalshi event contracts settle, and what are the fees?"
- "Which FX pairs can the Builder stream live, and from which venues?"
- "How deep are the SOL perpetual books on OKX and KuCoin for a $50,000 order?"
