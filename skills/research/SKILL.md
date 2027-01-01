---
name: research
description: Research strategies for a market with Flusso and save the cited findings to the Journal. Starts from Flusso's own market facts, prefers peer-reviewed and working-paper evidence over blogs, and runs Flusso's research import for stored, cited sources. Use for "research strategies for this market" before there is a strategy to build.
---

# Flusso research

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.

Use this skill when the user asks to research strategies with Flusso, including
"Research crypto strategies with Flusso and save what you find in my Journal."
Research ends in a reviewed brief and Journal notes. Flusso's research import
needs a named draft to attach to, so this skill may create one research draft
and nothing more: it never builds or validates a strategy, runs a simulation,
changes a setting or places an order on its own.

For deeper work, hand off to the quant research package:

| The user wants | Skill |
| --- | --- |
| A full test from hypothesis to a go or no-go | [Quant research](../quant-research/SKILL.md) |
| What the academic evidence says | [Literature review](../literature-review/SKILL.md) |
| How a market works and what it costs to trade | [Market research](../market-research/SKILL.md) |
| A shortlist of ideas with evidence to check | [Strategy ideas](../strategy-ideas/SKILL.md) |
| A verdict on a backtest or simulation | [Backtest review](../backtest-review/SKILL.md) |

## 1. Choose the account and the market

Call `list_flusso_capabilities` first and select an owned account. Map what the
user asked for to a Flusso asset group, and say which one you used.

| The user says | `assetGroup` for `getMarketFacts` |
| --- | --- |
| Crypto, perpetuals, futures, funding | `futures`, and `spot` when spot is in scope |
| Stocks, shares, ETFs | `equity` (exchange-listed perpetuals and tokenized instruments, not exchange shares) |
| Foreign exchange, FX, currency pairs | `fx` |
| Prediction markets, event contracts | `prediction` |

If the request names no market, ask once which of the four to start with.

## 2. Read what Flusso already knows

Read these before looking anywhere else, and keep each result's as-of time.

1. `getMarketFacts` for the chosen group, with a bounded `limit`. For a futures
   pair, add the `futures_funding_context` and `futures_spread_depth` datasets.
   State the age of the data you are quoting. A missing or stale read is
   reported as missing, never filled in.
2. `getStrategyDefinitions` for the account, and note which definitions list
   the chosen asset group. When none does, say so plainly and continue with
   market facts and research.
3. `getLibrarySignalPerformance` for any related official strategy. Quote
   outcomes as recorded results for that strategy, not as a forecast.

## 3. Research in the background

Use two sources and keep them apart in the brief. In both, prefer academic
evidence: peer-reviewed finance journals, then NBER, SSRN and arXiv q-fin
working papers, then central-bank research. Blogs, videos, social posts and
vendor pages are leads to a paper, never evidence. The
[literature review skill](../literature-review/SKILL.md) lists the sources
and how to grade them.

**The host's own research.** If this host offers a deep research or web search
capability, start it in the background for breadth while you continue with the
Flusso reads: how the approach makes money, what breaks it, typical costs, and
which data it needs. Ask it for scholarly sources first. Treat everything it
returns as a lead to check, not as a fact about the user's account or venues.

**Flusso's research import.** Run Flusso's own import so the findings are cited
and stored with the account. A `webTopic` import searches scholarly sources
first and leaves out blogs; phrase the topic in academic terms ("time-series
momentum in cryptocurrency" rather than "best crypto trend strategy"). It uses
the account's Flow Credits (included credits first, then additional), so say that before you start
and follow the access level.

1. Reuse the draft the user chose, or an earlier research draft for the same
   market. Only when there is none, say that a research draft will be created
   and save one named draft with the normal draft tool. A draft counts toward
   the plan's saved strategies. If that limit is reached, report it, skip the
   import, and finish the brief from the Flusso reads and the host's research.
2. Reuse its `planningSessionId` when listed. Otherwise call
   `createCustomStrategyPlanningSession` with the saved `strategyId`.
3. Call `createCustomStrategyYoutubeImport` with that `planningSessionId` and
   exactly one source: `webTopic` for a question or topic, `channelId` and
   `channelUrl` for a creator found with `searchCustomStrategyYoutubeChannels`,
   or `videoUrls` for exact videos. Keep the same idempotency key for a retry of
   the same request.
4. Poll `getCustomStrategyYoutubeImport` with the returned `importId`. Use the
   listed cancel or retry operation when asked. An accepted start is not a
   finished brief.

## 4. Keep the findings

Save what is worth keeping to the user's private Journal, following the
[Journal skill](../journal/SKILL.md). Reuse a research notebook from
`listJournalNotebooks` when one exists; otherwise create one with
`createJournalNotebook`. Write one entry per finding with `createJournalEntry`:
a plain title, the finding and its source link in the body, `source` set to
`agent`, `status` set to `reviewed`, no `signal`, and the `instrument` and
`venue` when the finding is about a specific market. A research note is not a
ticket: it creates no trade and no strategy.

## 5. Present the brief

Give the user a short brief they can act on.

- Two to four candidate approaches for that market. For each: how it earns, the
  main ways it loses, the data and venues it needs, the strongest evidence for
  it with a DOI or URL, and what would have to be true for it to suit this
  account.
- The cited public sources from the Flusso import, academic ones first, with
  any conflicts between them and the rules still left open.
- What came from the host's research and has not been checked against Flusso.
- What Flusso could not show: missing or stale reads, groups with no official
  strategy, and simulations that are not available for that market.

Do not promise a return, rank approaches by expected profit, or describe
research as a backtest. Then stop and ask which approach to take further. To
test one properly, use the [quant research skill](../quant-research/SKILL.md).
To turn one into a strategy, continue with the [strategy builder skill](../strategy-draft/SKILL.md).
To run the documented delta-neutral funding workflow instead, use the
[delta-neutral funding skill](../delta-neutral-funding/SKILL.md).

## Example prompts

- "Research crypto strategies with Flusso and save what you find in my Journal."
- "Research FX carry strategies, academic sources first, and cite them."
- "Import research on opening range breakout rules into my strategy draft."

## Tool reference

Before calling an operation, read [market data](../flusso/references/account-operations.md#market-data)
and [drafts, simulations and publication](../flusso/references/account-operations.md#drafts-simulations-and-publication)
for the shared connection, confirmation, and request rules.
