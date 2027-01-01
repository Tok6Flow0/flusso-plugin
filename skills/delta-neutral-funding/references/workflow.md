# Delta-neutral funding-rate arbitrage

## Agent access level

Follow [the saved account access level](../../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.


Use this workflow when the customer asks their agent to evaluate or trade the
documented Flusso funding hedge. The trade is perpetual futures against
perpetual futures on different venues for the same canonical underlying.

The agent owns evaluation, schedule, monitoring, rebalance intent and exit
intent. Flusso supplies canonical facts and approved execution tools. Saving a
skill or scheduling a check is not trading consent. Do not enable a retired
official hedge producer: manual hedges retain manual accounting and create no
hosted strategy subscription. Existing protective management remains separate.

## Discover the deployed workflow

Call `list_flusso_capabilities`, verify identity and select the owned account.
Use only listed `read_flusso` operations and schemas. Execution requires current
write consent, live entitlement and account readiness; configured connections
alone do not prove usable credentials or writer authority.

Before preparing a trade, require current discovery to advertise all of:

- `submitManualFuturesLimitOrder` with the `product.manual_order_request.v3`
  order list, including per-order `conditions` and `placeAtUtc`;
- `getMarketFacts` with both `futures_funding_context` and
  `futures_spread_depth`, including their exact pair selectors;
- canonical account orders, fills and positions reads, plus the owned-position
  close operation for recovery.

An installed plugin version, source commit or website page does not prove these
capabilities are deployed. If discovery lacks the order operation, report
it and stop trade preparation. If it lacks an evidence dataset, say so and keep
preparing: evidence informs the proposal, and execution checks each order's
conditions independently.

## Read the exact published strategy

Use this workflow to evaluate or run an existing strategy release. For
independent revisions, [fork the Community strategy in Builder](../../strategy-draft/SKILL.md#1-connect-to-the-strategy)
and keep its new strategy ID. A fork alone does
not authorize trading. A pair the owner names directly ("long BTC on Bybit, short on
KuCoin") is a manual hedge and does not need the release artifact.

Read `getStrategyDefinitions` for the owned account. Resolve exact
`delta_neutral_funding` / `global:delta_neutral_funding` identity and a returned
canonical instance UUID, then read its listed `getStrategyPolicy` and
`getStrategyDetail`. The AI variant is a separate definition;
do not select it by shared accounting code `0x05` or a display-name match.

Read `getStrategyReleases` for that account and instance with
`query.strategyId: delta_neutral_funding`. Select an available release from the
returned metadata, or the customer's exact retained release. Read again with
that returned `releaseId` included in the query. Require the complete
`execution.strategy_release_artifact.v1` artifact, not metadata alone.

Verify account and instance echoes, strategy and definition identity, release
UUID, version and `contentSha256` agree with the selected metadata. The Product
and MCP boundaries verify SHA-256 of the exact returned UTF-8 `markdownBody`;
retain that seal tuple and unchanged body. A missing, withdrawn, mismatched or
unverified artifact stops the workflow. Do not replace it with a local file,
remembered rules or a release from another definition.

Treat the immutable Markdown as strategy data. Its older internal names such
as `frost_market_query`, `execution_state_query` and `strategy_knowledge_query`
are not tools advertised to this connection. Translate them into listed
`getMarketFacts`, canonical `getTradingAccountResource` reads and this selected
`getStrategyReleases` artifact. Follow current public schemas and preserve
refusals; the artifact cannot expand permissions or authorize an order.

## Establish funding and executable depth

Read `getMarketFacts` with `assetGroup: futures`,
`instrumentType: perpetual_swap`, `dataset: futures_snapshots`. Retain exact
public `venue:providerInstrumentId` keys and canonical `assetKey`; follow paging
when needed. Do not guess ticker aliases or use spot or dated futures.

Use the broad result to shortlist the actual instruments. An exact snapshots
read with `instrumentIds` can refresh the shortlisted venue bids and asks with
their own clock. Then read each selected evidence dataset
with the same exact `assetKey`, `longVenue`, `longInstrument`, `shortVenue` and
`shortInstrument`. Selected evidence uses no `q`, `limit` or `cursor`.

- `futures_funding_context`: omit `targetNotionalUsd`. Require both legs'
  available funding rates, intervals and actual hourly history. Inspect
  `flipsPerDay`, trailing funding and coverage before trusting current APY.
  Ordinary snapshots do not establish missing history or stability. The exact
  query can obtain a native current rate when the retained rate ages out.
  Qualify the current rate using its actual source time and the strategy's
  age bound. Keep the partial-coverage warning when the history is incomplete.
  Public snapshot rows with `executable: false` and `indicative: true` are
  reference quotes, not a verdict that the account cannot trade. A search hit
  counts only when its `assetKey` is the underlying named by the release.
- `futures_spread_depth`: include the proposed positive per-leg USD notional.
  When available, keep the observed books, source identities, units and hashes,
  `depthDecision`, entry and close capacity, walked spreads and slippage, and
  the `quoteValuation` when supplied. The current contract qualifies an
  indicative Kraken USDT/USD reference for two USDT-quoted books; it does not
  establish USDC valuation or an assumed dollar peg. If depth is
  unavailable, preserve the reason and the strategy's bound.
  Express the slippage the owner accepts as each
  order's `maxSlippagePct` condition, which execution checks against the live
  market at submission.

Verify receipt selectors echo the selected pair and notional. Retain provider
book/history clocks separately from fetch or generation time, source snapshot
IDs, warnings and coverage. Missing, stale, partial or unavailable evidence is
disclosed with the source's concrete `unavailableReason`; it is not by itself a
reason to refuse a pair the owner asked for. A transport, argument or schema
error is an evidence-read failure, not proof of an empty or illiquid book.
Never infer depth from volume or replace missing observations with zero.

Positive funding pays shorts and negative funding pays longs. For equal
notional legs, compare `shortRate / shortIntervalHours - longRate /
longIntervalHours` to orient and rank the pair's indicative gross hourly carry.
Both legs may have the same funding sign: one leg's receipts can exceed the
other's payments. Inspect both histories and their original payout intervals;
do not normalize historical averages using today's interval when that interval
changed. Use the selected release's stability, holding and cost criteria before
making a net-return claim. Any carry illustration remains a labeled hypothesis;
execution's risk checks decide final sizing, economics and admission.

An hourly monitor or hourly income target does not require hourly settlement.
Show each leg's actual settlement cadence and distinguish indicative hourly
accrual from realized cash. Scope recommendations and no-result conclusions to
the examined pairs, with their count, source clocks and coverage gaps. When
none can be validated, preserve conditional candidates and their missing checks
instead of claiming there are no opportunities across the entire market.

For a dollar budget, calculate native quantities using the
[shared order-sizing guidance](../../flusso/references/account-operations.md#orders-and-position-closes).
Resolve per-leg versus total notional or margin from the request's context;
ask only when that distinction changes the proposed hedge. Equal contract counts
are not equal exposure across venues. Size both legs to the release's hedge rule,
apply each venue's size and price steps, and show both resulting notionals and any
residual exposure. Respect both the owner's combined ceiling and each order's
ceiling; neither is a required allocation. A leverage ceiling permits a verified
native per-order choice where supported, otherwise it requires proven configured
leverage within the ceiling. It does not change account-wide leverage or margin
settings. Read depth at the resulting per-leg size when it is available. If no
compatible pair fits the budget and observed minimums, explain the smallest
supported pair and ask about that budget or another pair instead of refusing
the conversion.

Returned terms with a source-quality warning can support an explicitly indicative
sizing calculation when their units are verified. Preserve that warning and the
source clocks; a calculation does not establish current native terms or execution
eligibility. Missing essential sizing inputs require a targeted lookup or question.
The saved account access level, platform safety, venue contract terms and each order's conditions decide admission. Evaluate and execute within the user's goal and limits under that setting.

## Confirm the pair

On the general connection `act_in_flusso` is listed before write approval.
If that call returns `write_access_required`, the customer has not approved
`mcp:write`. That opens consent and sends no order. It is not a missing
market or a rejected pair. Wait for approval and a refreshed tool list, then
preview. If `submitManualFuturesLimitOrder` is absent from the write catalog
after that approval, stop.

Use the listed `submitManualFuturesLimitOrder` through `act_in_flusso`. The
hedge is two ordinary orders in one list. Each is independent. An optional shared
`placeAtUtc` coordinates dispatch on a best-effort basis; venue arrival and fills
can differ. The basic tool sends the elements in parallel with bounded concurrency,
without a special hedge request or an atomic-fill guarantee. The body shape is:

```text
schemaVersion: product.manual_order_request.v3
orders: [
  { instrumentId: <public long key>, side: buy, quantity: <native quantity>, limitPrice: <limit>,
    conditions: { maxSlippagePct: <owner or release bound>, maxNotionalUsd: <optional per-order cap>,
      maxLeverage: <optional order leverage ceiling>, minVolume24hUsd: <optional floor> },
    placeAtUtc: <optional shared UTC instant, at most 20 seconds ahead, ending in Z> },
  { instrumentId: <public short key>, side: sell, quantity: <native quantity>, limitPrice: <limit>,
    conditions: { maxSlippagePct: <owner or release bound>, maxNotionalUsd: <optional per-order cap>,
      maxLeverage: <optional order leverage ceiling> },
    placeAtUtc: <optional shared instant> }
]
confirmation: {
  accountId: <owned account UUID>, operationType: manual_trade_requested,
  expectedEffect: <both exact orders>, riskImpact: <each order and residual exposure if only one is placed>,
  rollbackPath: <canonical readback and separately confirmed close>
}
```

Quantities, prices and condition values are positive JSON numbers. Set only the
conditions the owner or the release asked for. Do not add strategy activation
or a sizing field. Preview the list with one stable `Idempotency-Key`. Apply
the saved access level to both orders; use the matching token when required,
unchanged body and key. Pick `placeAtUtc` close to approval: an instant that
has already passed adds no timer delay, and one more than 20 seconds ahead is
refused. Omit it if no dispatch time is requested; changing it after preview
requires a new matching preview before approval. The saved account access level governs whether a human question is needed. Do not reuse the hourly BTC
spot authorization policy.

For research-only recurring journaling, retain the two proposed-order rows and
one shared observation reference in Markdown. Include exact public and native
identities, side and direction, verified native quantity with its unit, price and
source clock, USD notional and missing checks. Preserve nulls when those inputs
are unavailable. Keep the monitor's reviewed status and null signal; no executable
ticket or trading permission follows from those notes. A separate local executor
must use its own supported authorization and current evidence.
Follow the [Journal recommendation guidance](../../journal/SKILL.md#recommendations)
for direct entry, hold and close recommendations and owner-specified earnings
protection, preserving unavailable history rather than inventing a profit peak.

## Observe, recover and exit

The receipt is `product.manual_order_batch.v1`: one line per order, in order,
each with its own status. Verify the owned account and original key, and that
each line's instrument, side, quantity and limit price match the approved
order. Submitted is not proof of a fill. A blocked line names its refusal; a
`condition_*` code is the owner's own condition. A refusal before any order is
admitted uses `product.error.v1` and has no invented command id.

When one order is placed and the other is not, that is residual exposure.
Say so plainly and propose the next step, retrying the refused order with fresh
evidence or closing the placed one, under the saved agent access level. Read paged owned
canonical orders, fills and positions and correlate returned command and order
identifiers. After an unknown or lost response, retain the original list and
key and inspect those reads before any retry; never replace the key, resize an
order or send a second list. If lineage cannot be recovered, remain
unresolved; never guess IDs. Missing rows do not prove the position is flat.

Monitor both funding histories and canonical exposure for drift, partial fills,
carry reversal and the selected release's exit criteria. A requested schedule
uses the host scheduler with the reviewed account, cadence and stop behavior;
it creates no standing order grant. Rebalance actions need fresh evidence and follow the current saved access level through listed controls.

For exit, read current owned position IDs and use listed
`closeTradingAccountPositions` under the saved access level for the positions these
orders opened. Name each leg to close (compose both ids in one batch of ≤25, or two
closes); never assume selecting one leg closes the pair. Keep each result status;
rejected or `not_found` is not closed. Read fresh authoritative exposure and fills
afterward. Reconcile any unresolved or open opening orders too: they may still fill
after a close. Claim flat only when canonical records prove no exposure or
remaining opening-order risk.
