---
name: account-charts
description: Show the customer's Flusso charts in the conversation - performance, outlook (simulated futures), positions and exposure, and risk limits. Use when the user asks to show, chart, graph or draw their performance, returns, outlook, projected returns, positions, exposure or risk limits.
---

# Flusso account charts

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result. These charts are reads: they
never change the account, so no approval question is needed to show one.

## Which chart

Each chart is one tool. Call it directly; there is no need to list
capabilities first. Each call is one read: a read costs 1 Flow Credit per 20
answered reads, and none when it is refused or fails.

| The user asks | Call |
| --- | --- |
| "Show my performance chart for the last 90 days", "how am I doing", "chart my returns" | `show_performance_chart` with `window` `30d`, `90d` or `1y` |
| "Show my outlook chart for the next year", "where could I be in a year", "project my returns" | `show_outlook_chart` with `horizon` `90d` or `1y` |
| "Show my positions and exposure chart", "where is my money" | `show_exposure_chart` |
| "Show my risk limits chart", "how close am I to my loss limit" | `show_risk_limits_chart` |

Pass `timeZone` (an IANA name such as `America/New_York`) to the performance
and outlook charts when you know the user's, so settled days end at their
midnight. Omit `accountId` when the user has one account. With several, the
tool answers `account_required` with the accounts; ask which one, then call
again with its `accountId`. The risk-limits chart takes no arguments: the
limits span every owned account and count a day from 00:00 UTC.

## What comes back

- Hosts that run apps (ChatGPT, Claude) show the chart itself in the
  conversation, drawn in and switchable between windows. In a host that cannot
  show apps (a terminal, an IDE panel), pass `asImage: true` for a PNG of the
  same chart. Do not redraw it as text or ASCII art.
- The tool also returns the chart's figures. Use them to answer follow-up
  questions in one or two plain sentences under the chart. Do not repeat every
  number the chart already shows.
- The figures are Flusso's own: the same settled statistics as the Performance
  tab and the same simulation as the Projections tab. Never recompute,
  annualize or extrapolate them yourself.
- The outlook is a simulation from the account's own recent settled days. Call
  it an outlook or a range of simulated futures, never a forecast, a target or
  a promise.
- A limit the account has not set reads "Not set": it is not zero and not
  unlimited. `limitsAvailable: false` means the limits could not be read, and
  a null usage (today's loss, open positions) could not be read either.
- The exposure total is the priced positions added up. When `measure` is
  "Priced exposure", some positions had no price or the book ran past one page;
  say what was left out.
- An error result keeps Flusso's code. `flow_credits_exhausted` is definitive:
  report it and do not retry.
- `no_trading_account`, `no_settled_history` and `insufficient_history` are
  normal statuses. Relay the message without retrying or inventing a chart.
- A verified `todaySettledLossUsd` of zero means no net settled loss since
  midnight UTC across the owner's accounts. A null value means the total
  could not be verified. Never infer today's loss from the monthly chart.
