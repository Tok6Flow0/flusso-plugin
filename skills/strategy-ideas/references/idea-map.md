# Idea map

Each family: why it should pay, what breaks it, the Flusso markets it fits,
the evidence to check, and starting citations. Citations support the family,
not any particular rule. Check each DOI resolves before citing it, and look
for newer replications with the [literature review skill](../../literature-review/SKILL.md).

## Carry

- **Reason**: holders of high-yield assets earn a premium for crash risk.
- **Breaks**: sudden unwinds in risk-off markets; carry crashes are fast.
- **Flusso**: FX (OANDA, Interactive Brokers, Saxo), crypto perpetuals.
- **Check**: return net of financing, drawdowns in 2008 and 2020, crash skew.
- Koijen, Moskowitz, Pedersen and Vrugt (2018). Carry. Journal of Financial
  Economics 127(2). https://doi.org/10.1016/j.jfineco.2017.11.002
- Lustig, Roussanov and Verdelhan (2011). Common Risk Factors in Currency
  Markets. Review of Financial Studies 24(11). https://doi.org/10.1093/rfs/hhr068
- Brunnermeier, Nagel and Pedersen (2009). Carry Trades and Currency Crashes.
  NBER Macroeconomics Annual 23. https://doi.org/10.1086/593088

## Funding and basis (crypto)

- **Reason**: leveraged longs pay to hold; arbitrage capital is limited and
  costly, so the basis and funding stay positive on average.
- **Breaks**: funding flips negative, venue failure, liquidation of one leg,
  stablecoin depeg.
- **Flusso**: perpetual pairs through `futures_funding_context` and
  `futures_spread_depth`; the [delta-neutral funding skill](../../delta-neutral-funding/SKILL.md).
- **Check**: funding net of fees on both legs, interval normalisation, venue
  risk, how often funding turns negative.
- Schmeling, Schrimpf and Todorov (2023). Crypto Carry. BIS Working Paper 1087.
  https://www.bis.org/publications/working-paper-1087-crypto-carry
- Makarov and Schoar (2020). Trading and Arbitrage in Cryptocurrency Markets.
  Journal of Financial Economics 135(2). https://doi.org/10.1016/j.jfineco.2019.07.001

## Momentum and trend

- **Reason**: slow reaction to news and trend-following flows.
- **Breaks**: sharp reversals after crashes (momentum crashes), choppy markets,
  costs from frequent turnover.
- **Flusso**: crypto perpetuals and spot, FX, equity perpetuals.
- **Check**: lookback and holding period, performance after market rebounds,
  turnover costs.
- Jegadeesh and Titman (1993). Returns to Buying Winners and Selling Losers.
  Journal of Finance 48(1). https://doi.org/10.1111/j.1540-6261.1993.tb04702.x
- Moskowitz, Ooi and Pedersen (2012). Time Series Momentum. Journal of
  Financial Economics 104(2). https://doi.org/10.1016/j.jfineco.2011.11.003
- Daniel and Moskowitz (2016). Momentum Crashes. Journal of Financial
  Economics 122(2). https://doi.org/10.1016/j.jfineco.2015.12.002
- Liu and Tsyvinski (2021). Risks and Returns of Cryptocurrency. Review of
  Financial Studies 34(6). https://doi.org/10.1093/rfs/hhaa113

## Mean reversion and statistical arbitrage

- **Reason**: liquidity providers are paid to absorb short-term order
  imbalance; related assets drift apart and back.
- **Breaks**: a real change in fundamentals, so the gap never closes; costs
  exceed small edges.
- **Flusso**: crypto pairs across venues or assets, FX crosses.
- **Check**: half-life of the spread, costs per round trip, stability of the
  relationship out of sample.
- Lo and MacKinlay (1990). When Are Contrarian Profits Due to Stock Market
  Overreaction? Review of Financial Studies 3(2). https://doi.org/10.1093/rfs/3.2.175
- Gatev, Goetzmann and Rouwenhorst (2006). Pairs Trading. Review of Financial
  Studies 19(3). https://doi.org/10.1093/rfs/hhj020
- Avellaneda and Lee (2010). Statistical Arbitrage in the US Equities Market.
  Quantitative Finance 10(7). https://doi.org/10.1080/14697680903124632

## Value

- **Reason**: prices overshoot fundamentals and revert slowly.
- **Breaks**: long stretches of underperformance; hard to define value for
  crypto.
- **Flusso**: equity perpetuals and tokenized stocks, FX (real exchange rates).
- **Check**: the value measure used, decay since publication, sector bets.
- Asness, Moskowitz and Pedersen (2013). Value and Momentum Everywhere.
  Journal of Finance 68(3). https://doi.org/10.1111/jofi.12021

## Event-driven

- **Reason**: predictable flows or slow reaction around scheduled events.
- **Breaks**: crowding, surprise outcomes, spreads widening at the event.
- **Flusso**: equity perpetuals around earnings, FX around data releases,
  prediction markets around resolution.
- **Check**: event timing in UTC, liquidity at the event, sample size.
- Bernard and Thomas (1989). Post-Earnings-Announcement Drift. Journal of
  Accounting Research 27. https://doi.org/10.2307/2491062

## Cross-venue price gaps

- **Reason**: capital and transfers between venues are slow and costly.
- **Breaks**: withdrawal halts, transfer time, fees, venue failure.
- **Flusso**: the same instrument on several crypto venues; the same event on
  Kalshi and Polymarket, when the resolution rules match exactly.
- **Check**: gap net of all fees and transfer cost, how long gaps last, depth.
- Makarov and Schoar (2020), above.

## Prediction-market biases

- **Reason**: bettors overpay for longshots and underpay for favourites.
- **Breaks**: fees, capital locked until resolution, thin books, rule disputes.
- **Flusso**: Kalshi and Polymarket through the `prediction` group.
- **Check**: return per day of capital locked, fees near the price, sample by
  price bucket.
- Wolfers and Zitzewitz (2004). Prediction Markets. Journal of Economic
  Perspectives 18(2). https://doi.org/10.1257/0895330041371321
- Snowberg and Wolfers (2010). Explaining the Favorite-Long Shot Bias. Journal
  of Political Economy 118(4). https://doi.org/10.1086/655844

## Volatility premium

- **Reason**: option buyers pay for insurance, so implied volatility sits above
  realised on average.
- **Breaks**: crashes, where short volatility loses many months of premium.
- **Flusso**: research only today; option facts are indicative.
- Carr and Wu (2009). Variance Risk Premiums. Review of Financial Studies
  22(3). https://doi.org/10.1093/rfs/hhn038

## Decay and costs, for every family

- McLean and Pontiff (2016). Does Academic Research Destroy Stock Return
  Predictability? Journal of Finance 71(1). https://doi.org/10.1111/jofi.12365
- Novy-Marx and Velikov (2016). A Taxonomy of Anomalies and Their Trading
  Costs. Review of Financial Studies 29(1). https://doi.org/10.1093/rfs/hhv063
- Hou, Xue and Zhang (2020). Replicating Anomalies. Review of Financial
  Studies 33(5). https://doi.org/10.1093/rfs/hhy131
- Jensen, Kelly and Pedersen (2023). Is There a Replication Crisis in Finance?
  Journal of Finance 78(5). https://doi.org/10.1111/jofi.13249
