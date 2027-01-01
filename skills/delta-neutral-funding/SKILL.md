---
name: delta-neutral-funding
description: Read the published delta-neutral funding strategy and the current market evidence for the connected account.
---

# Flusso delta-neutral funding

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.


Use this skill for the documented delta-neutral funding strategy. The usual
questions are:

- Are there gaps in the strategy?
- Are there any opportunities right now?
- Recommend the highest-earning hedge right now.
- Use the documented strategy to recommend the best current hedge.

Answer the question that was asked. A gap review is not a trade. A
recommendation is not an order. Do not expand the answer into a full hedging
proposal unless the user asks to prepare one, and then follow the approval
workflow below.

Call `list_flusso_capabilities`, verify identity, and select the owned account.
Read the exact published strategy and the current funding and depth evidence in
[the order and evidence workflow](references/workflow.md). Do not substitute a
remembered rule or a local file for the published release.

## Gaps

Compare the published release with what the account and the market reads can
support right now. A gap is a missing published input, stale or partial funding
history, a book that is not deep enough, a venue that is not connected, or an
open hedge that no longer matches the release. Name each gap and the read that
showed it. Report missing evidence as a gap, never as zero or as a passed check.

On ChatGPT, use `list_account_strategies`, then `get_account_strategy` for
the instance. `list_strategies` returns custom drafts only and will not show this
strategy. Every other host reads the same facts with `getStrategyPolicy`,
`getStrategyDetail`, and `getStrategyRuntimeStatus`. For Live, check
`runner.live` and `runner.smartRiskStatus` on the exact instance using
[the strategy mode rules](../flusso/references/account-operations.md#strategy-modes-sessions-and-telegram).
The hosted engine may still report `state.tradingMode` as `reporting` or
`paper` while the connected AI runs the strategy Live.
If `state.displayName` is blank, use the detail catalogue name.
`capacity.canOpenNewHedge` means a hedge slot is free. It does not override
`state.reasons`. An expired writer lease, a stale heartbeat, or unavailable
risk still blocks a new hedge.

Public futures snapshots with `executable: false`, `indicative: true`, and
`dataMode: public_market_snapshots` are reference quotes. An `executableCount`
of zero on that list is not proof the account cannot trade. A text search can
also return a different asset whose symbol contains the letters, such as
ETHBTC for BTC. Keep a row only when its `assetKey` is the underlying the
release names. Do not treat Kraken `XBT` as BTC unless that release says so.

## Opportunities and the best current hedge

Rank candidate pairs from the current funding evidence and the release's own
stability, holding, and cost rules. Normalize each leg's funding rate by its
own interval before comparing short funding receipts minus long funding
payments. Both rates may be positive or both negative; opposing signs are not
required. Recommend a best current hedge only when the evidence supports one,
and scope any highest-earning claim to the candidates actually compared. Show
both legs, both venues, and why the other pairs ranked lower. If none qualifies, report
"no validated opportunity among the examined pairs," with the examined count,
coverage gaps and conditional watchlist. Unexamined pairs or failed evidence
reads do not prove that no opportunity exists anywhere.

On ChatGPT, `search_instruments` refuses funding or depth when `q`, `limit`,
or `cursor` is set. Send the exact pair with no text search. If the default
funding read is unavailable, read that same pair once more with
`maxAgeSeconds` 900, the widest bound this connection accepts. Report partial
hourly coverage instead of calling the pair missing. If it is still
unavailable, name that reason and rank the pairs whose evidence you do have.
A carry figure is a hypothesis until execution's risk checks accept the size.

An hourly scan or an hourly income target does not require hourly funding
settlement. Preserve each leg's actual payout interval, distinguish indicative
hourly accrual from settled cash, and never promise an hourly profit.

## Preparing the hedge

A hedge has no special order type. Apply this strategy's rules through
the standard order operation, in four parts:

1. **Data**: the funding and depth reads above for the chosen pair.
2. **Two orders**: a `buy` for the selected long leg and a `sell` for the
   selected short leg, oriented by interval-normalized short funding minus
   long funding and sized to the release's hedge rule.
   Send them as two ordinary independent elements of one
   `product.manual_order_request.v3` list. The basic order tool dispatches each
   element in parallel with bounded concurrency; there is no special hedge order.
3. **Risk conditions**: each order's own `conditions`, for example
   `maxSlippagePct: 3` so neither leg is placed more than 3% from its live
   price, `minVolume24hUsd` as a liquidity floor and `maxNotionalUsd` as a size
   cap, and `maxLeverage` as an order leverage ceiling. Execution binds a
   verified per-order leverage setting where supported; otherwise configured
   leverage must be proven at or below the ceiling.
   Use the release's thresholds or the owner's; Flusso adds none. A combined
   notional ceiling must also fit the two proposed rows together. Do not raise
   the owner's ceilings while placing the hedge. Only the owner can change
   [entry limits](../flusso/references/account-operations.md#entry-limits) in
   Settings → Risk controls. Read `effectivePerpetualCrossMaxLeverage` with
   `listTradingAccounts` and apply the tighter of that ceiling and the order's
   own `conditions.maxLeverage`. Do not invent a venue's published maximum.
4. **Optional timer**: use the same `placeAtUtc` on both orders when the owner
   requests coordinated dispatch, at most 20 seconds ahead. Dispatch is best
   effort, never atomic; venue arrival and fills can differ. Omit the timer for
   immediate submission as each order becomes ready.

Apply the saved agent access level to the list. Full access submits directly;
Approve for me completes the machine preview and confirmation without another
human question; Ask for approval waits for the user. On the general connection, `act_in_flusso` stays listed before write
approval. A `write_access_required` result opens consent and is not a missing
pair. If the write catalog still lacks `submitManualFuturesLimitOrder` after
that approval, report that and stop.

Funding and depth evidence inform the proposal; they do not gate it. When a
read comes back `unavailable`, say which one and its `unavailableReason`, then
still prepare the preview the owner asked for. The owner's approval, platform
safety, venue terms and each order's own conditions decide whether each order
is placed. Each order gets its own result: if one leg is placed and the other
refused, report the open leg as residual exposure and propose the next step,
retrying that leg or closing the placed one, under the saved agent access level.

For a research-only Journal schedule, record the same two ordinary proposed-order
rows with their canonical identities, verified native units, price clocks,
notionals and missing checks. Keep the schedule's `reviewed` status and null
signal; documenting a proposal does not submit it or activate a local executor.
Use the [Journal recommendation guidance](../journal/SKILL.md#recommendations)
to state supported entry, hold and close recommendations directly, including
any owner-specified earnings protection rule and its evidence gaps.

## Tool reference

Before calling an operation, read [connection and account selection](../flusso/references/account-operations.md#connection-and-account-selection)
for the shared connection, confirmation, and request rules.

## Attribute every trade

Classify new orders as unassigned or an exact owned strategy using the
[shared trade classification rules](../flusso/references/account-operations.md#trade-classification-and-basket-groups).
Use the account's returned definition and instance IDs. Keep one fresh group ID
for the two legs of a hedge and a distinct group for each new cycle. Persist
these tags in the schedule ledger and preserve them on retries and exits.

Exclude blocked or unreadable exchange scopes from new candidates and hedge
legs. Continue scanning the remaining usable venues; preserve unresolved
positions on excluded venues and restore eligibility only after fresh access
proof. An unavailable exchange does not pause the whole schedule.
