---
name: account-performance
description: Review Flusso performance, returns, P&L, and reports over any requested period, such as the past 30 days. Use for account results and historical balances.
---

# Flusso account performance

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result. Ask for approval waits for the
user; Approve for me lets the agent review and confirm; Full access lets the
agent act toward the user's goal without approval questions. This setting takes
precedence over older per-action approval wording in this document.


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
is that period. Balances, positions, reconciliation and integrity stay
current observations.

## Read the period they asked for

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
unavailable. Preserve that result; do not slide it onto a nearby hour.

When the source returns `kalshi_observed_cohort_period_mtm.v1`, keep its
opening and closing cohorts and say the coverage is that cohort, not the whole
account. When `valuationMethod` is `historical_valuation_unavailable.v1`, keep
null gross, unrealized, and net P&L and return, and report only the settled
figures the source actually covers.

A balance for one past day uses `balances` with `projection: "portfolio"` and
an exclusive `asOfUtc` at the next midnight in the user's timezone. It is the
latest retained observation, not proof that every venue was present. Never
replace a missing historical balance with today's balance or with zero.

## Say what the figures are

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
