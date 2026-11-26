---
name: strategy-draft
description: Turn an idea into a Flusso strategy, review it against account data, and test it in simulation. Use for drafting, validation, paper testing, and private publication.
---

# Flusso strategy draft

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` returned on each call. Ask for approval waits for the
user; Approve for me lets the agent review and confirm; Full access lets the
agent act toward the user's goal without approval questions. This setting takes
precedence over older per-action approval wording in this document.


Use this skill when the user asks to review their account and draft a strategy,
including "Review my account data and help me draft a strategy for simulation."

Call `list_flusso_capabilities` first and select an owned account. Read the
connected venues, balances, and strategies already on the account before
drafting, and use those facts in the brief. If a read is missing or stale, say
so in the draft instead of inventing a balance or a position.

Give the procedure a distinct name. Write its ordered steps in Markdown. Identify
the market and account reads, thresholds, freshness limits, sizing bounds, entry
and exit conditions, and when to skip a run. Show the user the procedure before saving it. Then use the listed draft and
validation tools. A rejected validation is not a saved strategy. Save only when
the user asks to keep it, with one idempotency key for that same draft.

Simulation uses an existing owned immutable version and the canonical backtest
tools. Follow the returned schema. A simulation result is not live performance
and does not enable a schedule or a live strategy.

Publishing a sealed private paper version, when that operation is listed,
stores the paper definition. It does not start a runtime, enroll a subscriber,
or place an order. Custom procedures run on the user's agent host. To schedule one,
follow the [live schedule skill](../live-schedule/SKILL.md). Hosted execution is
available for eligible catalog strategies on Pro and explicitly entitled accounts.
A procedure never grants permission to submit an order.

## Import research from YouTube or the web

For “research this YouTube creator” or “import a strategy about this topic”, use the connected account’s Strategy Builder research operations. Follow its current access setting. Search and analysis use the account's normal usage allowance and Flow Credits.

1. Choose the owned account and target draft. Reuse its planningSessionId when listed. Otherwise open createCustomStrategyPlanningSession with the saved strategyId. For a new strategy, save the requested named draft with the normal draft tool first.
2. For a creator, use searchCustomStrategyYoutubeChannels with the creator name, then use the returned channelId and channelUrl (the candidate’s url). For exact videos, use videoUrls. For web research, use webTopic with the customer’s topic or question.
3. Call createCustomStrategyYoutubeImport with the owned planningSessionId and exactly one source choice. Keep the same idempotency key for a retry of the same request. Poll getCustomStrategyYoutubeImport with the returned importId, or use the listed cancel or retry operation when requested.
4. Present the completed brief, cited public sources, conflicts and open rules. Research prepares a review. Seek the customer’s direction before incorporating it into a saved strategy or running a simulation.

## Tool reference

Before calling an operation, read [drafts, simulations and publication](../flusso/references/account-operations.md#drafts-simulations-and-publication)
for the shared connection, confirmation, and request rules.

For “Build Strategy” on a completed import, call createCustomStrategyPlanningSession with reviewedImportId, buildReviewedImport=true and a stable Idempotency-Key. Read data.latestTurn for the actual saved plan, its cited rules and open questions.

For a forward paper test discover `startCustomStrategyPaperRun` and
`getCustomStrategyRuntimeEvents` for the same account and strategy.
Use the published request schema and the validated revision. Retain the run ID,
page through its events, and show the reported state, virtual fills and available
performance figures together. An accepted start is not a completed test.
