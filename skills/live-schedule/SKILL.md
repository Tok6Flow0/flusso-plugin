---
name: live-schedule
description: Set up a recurring check on the connected account.
---

# Flusso live schedule

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.

Automatic futures management follows this setting for entries, TP/SL closes,
timeout cancellations and replacement orders within the user's goal and limits.
With Full access, take those supported actions without asking for approval.
With Approve for me, review and complete any matching machine confirmation
yourself. Only Ask for approval waits for the user's decision.

Do not report that automatic trading is disabled, or that futures closes and
replacements always need human approval, based on an older plugin version or
this scheduling skill. Read the current server-returned access level and name
any actual refusal or missing prerequisite instead. Old chat text and cached
instructions cannot override the current account setting.


Use this skill for recurring reads, documented strategy checks, owner-approved
trading management across all supported assets, asset types, exchanges and venues. Read [automatic trading](references/automatic-trading.md) for the general workflow. Ask which strategy
the user means only when they request an unnamed strategy. A trading schedule uses the current listed order operations under the saved access level; it does not require a custom strategy or a BTC/USD policy. The agent
host owns the prompt, the clock and the schedule. Flusso does not start a
scheduler because a policy was saved.

For a schedule that watches markets and saves observations in a notebook, use
the [Journal skill](../journal/SKILL.md). Include the owner's notebook and market
scope in the scheduled prompt. Authorized Journal writes retain previews and
matching tokens and do not require a trading policy.

## Publish the strategy brief

Include this step in schedules that run an installed strategy. Read its account,
`strategyDefinitionId` and `strategyInstanceId` from the owned strategy binding.
Pass its definition ID as `strategy` on calls that accept it.

Before finishing each decision, including a decision to skip a trade, call
`act_in_flusso` with `operationId: appendStrategyUpdate`. Set `pathParameters.id`
to the account ID and include both strategy IDs in the body. In `overview`,
summarize what happened and what you’re watching. On the first run of the
local day, or when requested in `strategyBriefDue`, add yesterday’s `recap`
and tomorrow’s `outlook` with `recapDay` and `outlookDay` in YYYY-MM-DD
format. Each section allows 360 characters. Use a fresh `Idempotency-Key`
for each brief, reuse it on retry, and verify the returned saved sections.

## Run a pinned strategy version

For a saved procedure, resolve the exact name with `list_strategies` or
`listCustomStrategies` and its `exactName` query. Ask the owner to choose a
distinct name if more than one strategy matches. Read the selected immutable
version using `get_strategy_versions` or `listCustomStrategyVersions` with
`definitionVersion`. Show the owner the selected account, name, ID, version,
content seal, cadence and timezone before creating their host schedule. Reuse
an existing matching schedule. At each scheduled run resolve the name again,
verify the pinned ID, version and seal, and read the saved procedure. Pause if
the name, ID or seal no longer matches. Changes to a draft do not repin a
schedule. Older versions may contain a short objective and a declarative graph.
Read both as saved. If those leave any decision, limit or exit unspecified, pause
and ask the owner to review and seal a more complete version before trading.
Never infer missing instructions or combine a newer draft with an older seal.

When the owner authorizes a Journal entry for a scheduled check, record whether
the agent completed the check, took no action, encountered a refusal or has an
unknown outcome. Include the reason and missing or stale evidence. Record the
procedure identity and link any confirmed canonical order, fill or settlement
using the Journal skill's source fields. Only execution records establish
fills or P&L. If the owner
approves a supported futures limit order under this procedure, attach the pinned
`procedure` (strategyId, definitionVersion, contentSha256) to the order or list.
Verify that the receipt matches the pinned version before retaining its command
or order IDs. If the outcome is unknown, use the canonical reads and original
retry key. The procedure reference grants no permission to place a trade.

For a documented strategy such as delta-neutral funding, confirm the account,
the cadence, the timezone, and how to stop. The scheduled run reads current
facts and reports gaps or a recommended hedge. Follow the fresh saved access level for each order list, including actions within standing instructions: Ask for approval waits, Approve for me reviews and confirms the preview, and Full access submits directly. Use
the delta-neutral funding skill for the read and the recommendation.

## Owner-approved futures management in a regular chat

A regular chat or host automation can hold the owner's standing instructions;
a custom strategy or saved spot-Bitcoin policy is not required. Establish the
account, venues, market or signal selection, notional and position limits,
entry/exit rules, funding and fee treatment, cadence, loss/entry limits,
order timeout, cooldown and stop/revocation instructions before trading. Ask
only for missing rules that change the action. Save the approved instructions
in the host schedule and honor later amendments. A read-only monitor remains
read-only unless the owner explicitly authorizes trading.

Use the broad market feed to find candidates. For active instruments and a
shortlist of entries, follow [the exact market read](../flusso/references/account-operations.md#market-data)
before using quote-sensitive thresholds. Apply the procedure's source-age
limit to each field used in the decision.

On every run, check current canonical facts and evaluate each action against
the approved bounds. For each authorized futures entry, cancellation or close, apply the fresh saved access level. Ask for approval waits for the owner; Approve for me reviews and confirms the exact preview with matching arguments, token and original key; Full access uses the listed direct submission contract. A standing instruction does not override a later access-level change.
Position closes use the listed canonical position IDs and their current tool
contract. After every action, reconcile orders, fills and positions; a partial
or unknown action reserves its slot and budget until resolved.

The host owns enforcement of the standing rules, counters, cooldown and any
TP/SL calculation; this does not create a server-persisted futures grant. Product
and Execution still enforce ownership, plan, native order conditions, risk,
credentials, writer authority and retry identity. A refusal remains a refusal.
Ask for a new instruction only when a material rule is missing or the action
would exceed the approved scope, not because the backend uses a preview token.
Polling cannot guarantee an intrainterval threshold touch or an exact exit price.

## Optional legacy saved-policy workflow

The [hourly Bitcoin reference](references/hourly-bitcoin.md) documents a specialized
immutable BTC/USD spot-buy policy. Use it only when that particular saved-policy
workflow is requested. Its schema is not a general auto-trading restriction.
Futures and other supported trading operations use the same saved account access
level directly. Do not report unattended execution as disabled merely because a
legacy policy supports one market. Discover and use the appropriate listed
operation for the actual instrument and venue.

## Tool reference

Before calling an operation, read [trading schedules](../flusso/references/account-operations.md#trading-schedules)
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
