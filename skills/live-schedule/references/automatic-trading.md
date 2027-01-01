# Automatic trading across supported markets

Use this workflow for recurring entries, exits, cancellations, replacements and
position management on any asset, asset type, exchange or venue with an advertised
executable operation. Approval behavior has no symbol, currency or venue allowlist.

## Account authority on every call

Read the server-returned `agentAccessMode` and current capabilities. Full access
takes supported actions directly toward the user's goal and limits. Approve for
me reviews and completes matching machine confirmations itself. Ask for approval
shows the preview and `approvalUrl` and waits for owner approval in Flusso.
Follow a changed setting on the next call.

The optional legacy hourly BTC/USD policy is not a prerequisite for automatic
trading. Do not use its restricted schema to decide whether futures or other
supported operations may run unattended. Do not ask for another general trading
approval when Full access or Approve for me already governs the action.

## Resolve the actual market and action

Discover the current operation for the requested action and use its exact schema.
Resolve the requested underlying, quote currency, product family, instrument type
and venue from canonical facts. Copy its public instrument key unchanged. Keep
native quantities, contract multipliers, price and size increments, settlement
currency and valuation evidence specific to that instrument. Do not impose
BTC/USD, USD quotes, one venue or one asset type on unrelated requests.

If a Kalshi rule needs a simultaneous YES and NO book, request both outcome
selection IDs for the same ticker together. Require matching
`orderBook.bookTimestampUtc` values, including fractional seconds, and
enforce the rule’s freshness bound for both outcomes.

For each spot order, read the exact pair’s `spotOrderTerms` in `getMarketFacts`.
Check the price and quantity increments, applicable minimums, caps and the
price limit for the requested side. A market listing does not grant trading access.

The current `submitManualFuturesLimitOrder` operation submits perpetual-futures
limit orders, `submitManualSpotLimitOrder` submits spot limit orders on
`venue:spot:NATIVE` keys, and `submitManualEventContractLimitOrder` submits
Kalshi and Polymarket event-contract limit orders on `kalshi:TICKER:yes|no` or
`polymarket:MARKETID:yes|no` keys. For an offset, sell the held outcome using the original
account and attribution. Check available quantity after open sales and set a
minimum price before fees. Kalshi sales accept quantities in steps of 0.01
at the market’s exact tick, with up to four price decimals.
Kalshi sales cancel any unfilled quantity immediately.
On live Kalshi buys only, preserve any requested `postOnly: true` or
`maxRestingSeconds` (integer 1–86400) on each order. Post-only rejects an
immediate fill. Expiry applies to the unfilled quantity from release for
execution after the trigger. The deadline rounds down to a whole second.
Checks and transit reduce the time left. Recheck orders and fills before
placing another order.
A trader can separately approve a [dispatch deadline](../../flusso/references/account-operations.md#smart-order-timing)
for one live Smart Entry. Keep `dispatchDeadlineMs` separate from the order’s
resting time and the schedule. Never inherit it across actions.

A Smart Order can wait for a bid and attempt the sale once. Polymarket sales can
rest. Read back orders and fills before submitting again. Each operation refuses the other operations' keys, and none is an options order
API. Use another advertised operation when its
contract supports the requested market.
A listed research market, wallet connection or read-only venue is not proof of
an executable order route. If execution is unavailable, report the exact missing
operation or returned refusal rather than a blanket approval prohibition.

## Manage the user's goal

Retain the user's account, asset and venue scope, sizing and capital limits,
selection rules, entry/exit rules, funding and fee treatment, loss and entry caps,
timeouts, cooldowns, cadence and stop instructions. Resolve discrepancies and
make operational choices within those limits under the saved access level.
Ask for genuinely missing material instructions; do not ask to repeat authority
already supplied by Full access or Approve for me.

Before each action, refresh the canonical account, instrument, position, order,
fill, settlement and available-capital evidence needed for that decision. Honor
native requirements and actual account, OAuth, plan, risk and writer refusals.
An unavailable value remains unavailable; it is not zero or a successful check.

For each new order, follow [trade classification](../../flusso/references/account-operations.md#trade-classification-and-basket-groups).
Resolve the exact owned binding for the strategy that drove the decision, or
explicitly submit as unassigned if no strategy was followed. Record the policy
and canonical receipts in the cycle ledger. Exits and cancellations inherit
the original order or position attribution.

For a market close, retain the returned `commandId` and `orderId` together
when available. A position that was already flat has no new reduction order.
Use canonical position and order IDs for reductions and cancellations. After an
action, reconcile the returned command, order, fill and remaining exposure before
freeing capacity or placing a replacement. Reserve capacity for pending, partial
or unknown outcomes. Keep original retry identities; never retry an uncertain request
under a fresh key or claim a submitted command was filled.

## Recurring prompt

Save the goal, limits, source strategy, cadence, timezone and managed lineage in
the host's supported scheduler. Each run discovers current capabilities and reads
the fresh saved access level; never hardcode Full access into the prompt or cache
an older level. Reuse an existing matching schedule and honor later user changes.
Keep a deduplicated cycle ledger for actual entries, floating P&L, funding, fees,
exits and replacements. Scheduling does not itself install venue-native TP/SL.

Report actions, outcomes, material changes and concrete missing prerequisites.
Do not report that unattended trading is disabled merely because the optional
legacy policy has a BTC/USD-only contract.
