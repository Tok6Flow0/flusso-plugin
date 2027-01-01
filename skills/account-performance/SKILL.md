---
name: account-performance
description: Review Flusso performance, returns, P&L, and reports over any requested period, such as the past 30 days. Use for account results and historical balances.
---

# Flusso account performance

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.


Use this skill when the user asks how the account did. A typical question is
"What's my performance over the past 30 days?" Other period questions use the
same reads.

To show the result as a chart in the conversation, use the
[account charts skill](../account-charts/SKILL.md): `show_performance_chart`
draws the same settled figures the Performance tab shows.

Call `list_flusso_capabilities` first. Read the connected identity and choose
an owned account. Performance is a read. Do not propose a trade, a schedule,
or a settings change unless the user requests it. Honor an existing request,
including a compound request, through the shared confirmation rules.

On the ChatGPT connection, `get_portfolio_snapshot` takes the same window.
For the past 30 days that is `windowStartUtc` only. Its performance resource
covers that period. Balances, positions, reconciliation and integrity stay
current observations.

Decline to report a total if a page is missing, assets are unpriced, rows
are stale, currencies are mixed without a supported conversion or integrity
returns `valid=false`, even after HTTP success. State the account scope,
window, observation time and partial day. Discard pending and cached results
on an account change, downgrade or revocation. See the [synthetic example](https://github.com/Tok6Flow0/flusso-listener/tree/0873f3750680d8aa44b3fa87fc3c6c0d57ee5111/sdk).

## Answer dashboard questions

For "where am I versus expectations?" start with this `read_flusso` call.
Use the selected account and the dashboard's display time zone.

```json
{
  "operationId": "getTradingAccountResource",
  "pathParameters": { "id": "<accountId>", "resource": "performance-series" },
  "query": { "dashboard": "overview", "timeZone": "America/Barbados", "window": "30d", "horizon": "90d" }
}
```

Read current equity and venue coverage from `current30d.balance`. Report the
rolling marked result in `current30d.performance` separately from `settled`.
Compare `outlook.onTrack.latest.actual` with p50 and p5–p95 on the same date
in `onTrack.unit`. These are cumulative results over days held out of the
simulation. They cannot establish an archived balance target. Never substitute
breakeven, today's projection or a missing historical observation for one.

To find contributors, read `getStrategyPolicy` and repeat the overview with
`scopeType: "instance"`, `scopeId` set to the installed strategyInstanceId and
its exact `strategyDefinitionId`. Compare the same window, coverage, activity,
fees and funding. Strategy scopes can overlap. For manual performance use
`scopeType: "manual"` and `scopeId: "manual"`. A residual does not identify
manual trades. On settlement rows `strategyIdentitySource: "account_strategy_list"`
means an unambiguous legacy code and lane match.

For one chart, select its `dashboard` name. Send only the applicable selectors.

| Question | Dashboard selections | Optional selector |
| --- | --- | --- |
| Performance, daily ledger, cumulative results or observed portfolio values | `performance`, `calendar`, `curve`, `equity` | `window` of `24h`, `7d`, `30d`, `90d`, `ytd`, `1y` or `all` |
| Simulation, fan, terminal changes, target probability, sample paths, drawdown, probability of profit and time to new high | `projections`, `fan`, `outcomes`, `goals`, `paths`, `drawdown`, `probabilities` | `horizon` of `30d`, `90d`, `6m` or `1y` |
| Actual versus simulated, monthly outlook and risk | `onTrack`, `monthly`, `ranges`, `lossLimits`, `sizing`, `stress` | None |

Use `nextOffset` as `offset` for older calendar, curve or equity points.
`simulation.paths` counts all simulated paths. Only a sample is plotted.
Fan and sampled levels use `simulation.unit`. Terminal changes are differences.
For exact custom periods, omit the dashboard selectors and follow the window rules below.

## Read the requested period

For "the past 30 days," read summary or performance the way the account screen
does. Pass only `windowStartUtc`, set to the start of the current UTC hour
minus exactly 30 days, written `YYYY-MM-DDTHH:00:00Z`. A zero fraction such
as `.000Z` is the same instant. Do not send `windowEndUtc` for that question. The same
instants with an end are a closed historical cutoff: gross, unrealized, net,
and return come back null even though the screen still shows the current-mark
net. Do not send `timeZone` on summary, performance, orders, fills, or
settlements. That parameter is valid only on performance-series; on the others
the read fails closed.

Verify the echoed window. The screen's 30-day net uses `valuationMethod`
`canonical_open_position_mark.v1`. Say that this net includes the current open
mark. It is not a closed historical result.

A closed period that ends before the current UTC hour is a different question.
Pass both `windowStartUtc` and `windowEndUtc`, on whole UTC hours. Verify the
echoes. If `valuationMethod` is `historical_valuation_unavailable.v1`, keep
null gross, unrealized, net, and return, and still report settled fees,
funding, and realized P&L. Do not call that null net zero, and do not replace
it with the screen's current-mark net. A boundary between UTC hours is
unavailable. Preserve that result; do not round it to a nearby hour.

When the source returns `kalshi_observed_cohort_period_mtm.v1`, keep its
opening and closing cohorts and say the coverage is that cohort, not the whole
account. When `valuationMethod` is `historical_valuation_unavailable.v1`, keep
null gross, unrealized, and net P&L and return, and report only the settled
figures the source actually covers.

A balance for one past day uses `balances` with `projection: "portfolio"` and
an exclusive `asOfUtc` at the next midnight in the user's timezone. It is the
latest retained observation, not proof that every venue was present. Never
replace a missing historical balance with today's balance or with zero.

## State the basis of the figures

Lead with the period, the valuation method, and whether the read is complete.
Canonical amounts use the performance `currency`, which is USD. On ChatGPT,
`get_portfolio_snapshot` returns `display.preferredCurrency` and
`display.usdToBbdRate` from the account profile. `get_profile` is only the
opaque identity and does not carry the currency. When the display currency
is BBD and the rate is positive, also state the screen amount as the USD
figure times that rate, and label both. Do not invent a rate or drop the
canonical USD figure.

Fees and funding are signed. When realized, unrealized, fees, and funding are
all present, net is their sum and gross is realized plus unrealized. Do not
subtract a fee that is already negative.

Name fees and funding separately from realized P&L. If venues are missing,
quality is degraded, or rows were excluded, say that in the same answer.
Orders placed are not completed trades. Do not add priced rows and present
the subtotal as the whole account. A missing return stays unavailable.

Offer `createExecutionReport` only when the user wants a PDF or CSV of that
exact window. Apply the saved agent access level to its preview or direct submission. A pending or failed report is
not the performance result.

## Tool reference

Before calling an operation, read [history and reports](../flusso/references/account-operations.md#history-and-reports)
for the shared connection, confirmation, and request rules.
