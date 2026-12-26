# Market mechanics checklist

Answer every question for the market in scope. Take rules and fees from the
venue's official documentation, rulebook or fee page, link it, and date it.
Fee tiers, funding caps and contract rules change; never quote one from memory.

## Every market

- **Price**: what is quoted, in which unit and currency, and how often?
- **Cost to trade**: maker and taker fees at the user's tier, typical spread,
  slippage for the intended size.
- **Cost to hold**: funding, borrow, financing or rollover, and how often it is
  charged.
- **Settlement**: cash or physical, when, and against which reference price.
- **Liquidity**: depth at the intended size, daily volume, and how both change
  by hour and on weekends.
- **Hours and gaps**: trading sessions, maintenance windows, holidays, halts.
- **Forced exits**: margin, liquidation, auto-deleveraging, position limits,
  early resolution.
- **Flusso coverage**: is there a live stream venue in the Builder
  (`getCustomStrategyCapabilities`), and can the account trade it
  (`getConnections`)?

## Crypto perpetual futures

- Funding interval per venue (often 1, 4 or 8 hours) and the formula: premium
  index plus interest component, clamps and caps. Normalise rates to one
  interval before comparing venues.
- Who pays: positive funding means longs pay shorts. Funding is paid only to
  positions held at the settlement time.
- Mark price versus index price versus last trade; which one triggers
  liquidation.
- Linear (USDT or USDC margined) or inverse (coin margined); contract size and
  multiplier.
- Initial and maintenance margin by tier, maximum leverage, insurance fund and
  auto-deleveraging rules.
- Open interest, and the basis between perpetual and spot.
- Flusso reads: `getMarketFacts` `futures` group; `futures_funding_context`
  and `futures_spread_depth` for an exact pair.

## Crypto spot and margin

- Quote asset: a USDT or USDC price is not a dollar price. Name the stablecoin.
- Deposit and withdrawal time and fees, which decide whether cross-venue gaps
  can be closed.
- Margin borrow rates for shorts, and recall risk.
- Flusso reads: `getMarketFacts` `spot` group.

## Prediction markets

- Price unit: read the row's `priceUnit`. A probability of 0.92 and a price of 92 cents both mean 92%. A contract pays a
  fixed amount if the outcome happens and nothing if not.
- Resolution source, rules and wording; who decides disputes; the void and
  early-resolution rules.
- Settlement timing, and capital locked until then: the return per day held
  matters more than the return per contract.
- Fee formula and the prices where the fee is highest (often near 50 cents).
- Related outcomes: mutually exclusive outcomes should sum to about 100;
  the gap is the venue's margin plus fees.
- Position limits and who may trade (jurisdiction).
- Flusso reads: `getMarketFacts` `prediction` group; read each outcome by its
  own `selectionId`.

## Equities and tokenized stocks

- In Flusso's `equity` group these are exchange-listed perpetuals and
  tokenized instruments, not exchange shares. Check how closely each tracks
  the underlying share, and what happens when the stock market is closed.
- Corporate actions: dividends, splits, delistings.
- Short borrow availability and cost for real shares.
- Interactive Brokers is the Builder's paper source for equities and other
  listed products.

## FX

- Spread by session (Asia, London, New York) and around data releases.
- Financing: overnight rollover or swap points, paid or received daily, often
  tripled on one weekday for the weekend.
- Weekend gaps and the Sunday open.
- Pip value and lot size; leverage limits by jurisdiction.
- Builder stream venues: OANDA, Interactive Brokers and Saxo. Generic "Forex
  rates" has no live stream and fails validation.

## Dated futures and commodities

- Contract specification: size, tick, expiry, first notice and last trading
  days.
- Roll: when and how positions roll, and the roll yield from contango or
  backwardation.
- Cash or physical settlement; storage and delivery for commodities.
- Seasonality and inventory reports for physical commodities.

## Options

- Implied versus realised volatility; the volatility risk premium.
- Greeks, skew and term structure; exercise style and settlement.
- Liquidity across strikes and expiries; wide spreads on wings.
- Saxo FX option prices in Flusso are indicative quotes, not executable.
