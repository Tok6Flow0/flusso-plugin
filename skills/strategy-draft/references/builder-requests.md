# Builder requests

Exact request shapes for the Strategy Builder operations, from the Flusso
product contract. Discover each operation through `list_flusso_capabilities`
and follow the schema it returns if it differs from this page. Reads use
`read_flusso`; writes use `act_in_flusso`. `id` is always the owned account.

## Call shape

```json
{
  "operationId": "streamCustomStrategyPlanningTurn",
  "pathParameters": { "id": "<accountId>", "sessionId": "<sessionId>" },
  "headers": { "Idempotency-Key": "plan-eurusd-breakout-turn-03" },
  "body": { "message": "Use OANDA EUR/USD quotes as the only source." }
}
```

Under Ask for approval or Approve for me the first call returns a preview.
Repeat the same operation, path, headers and body with the returned
`confirmationToken` and `confirmed: true`.

## Strategy and session

| Operation | Path parameters | Body |
| --- | --- | --- |
| `listCustomStrategies` (read) | `id`; query `exactName` | none |
| `getCustomStrategyCapabilities` (read) | `id` | none |
| `saveCustomStrategyDraft` | `id` | `{ "name": "EUR/USD breakout", "prompt": "Trade the London open breakout on EUR/USD." }` |
| `createCustomStrategyPlanningSession` | `id` | `{ "strategyId": "<strategyId>" }` |
| `getCustomStrategyPlanningSession` (read) | `id`, `sessionId` | none |
| `streamCustomStrategyPlanningTurn` | `id`, `sessionId` | `{ "message": "<instruction or answers>" }` |
| `buildAndValidateCustomStrategy` | `id`, `strategyId` | none |
| `listCustomStrategyVersions` (read) | `id`, `strategyId`; optional query `definitionVersion` | none |

`saveCustomStrategyDraft` takes `name` (up to 160 characters) and `prompt` (up
to 20,000). Over an AI connection it creates a new draft only. Leave out
`graph`, `graphJson`, `status` and `activateStrategy`: the planner writes the
graph, and saving never activates anything.

`streamCustomStrategyPlanningTurn` takes `message` (1 to 20,000 characters) and
an optional `youtubeImportId` naming a completed research import in the same
session. It returns `{ data: <turn> }` with `state`, `assistantMarkdown`,
`questions`, `suggestedReplies`, `plan` and `views`. The `plan` holds the
title, strategy type, decision engine (`algorithm`, `ai` or `hybrid`),
objective, market universe, sources, schedule (an RRULE), timezone, signals,
conditions, entry, sizing and exit rules, risk limits, no-trade conditions,
monitoring and citations.

`buildAndValidateCustomStrategy` returns `strategyId`, `version`, `versionId`,
`contentSha256`, `status` (`validated` or `blocked`), `validationReport`
(`status` and `diagnostics`, each with `severity`, `code` and `message`),
`capabilityReport` and `canPublishLive`. `canPublishLive` describes the build,
not permission to trade.

## Synthetic simulation

`startCustomStrategyBacktest` (`id`, `strategyId`). The body is a `oneOf`.
This is the synthetic branch:

```json
{
  "sourceKind": "synthetic_scenario",
  "sourceRevision": "synthetic-v1",
  "expectedStrategyVersion": 3,
  "scenario": {
    "scenarioId": "agent-<strategyId>-v3-sideways",
    "scenarioVersion": "v1",
    "seed": 20260812,
    "assetClass": "crypto_futures",
    "instrumentId": "BTCUSDT-PERP",
    "venue": "synthetic",
    "initialPrice": 100000,
    "volatilityRegime": "normal",
    "volatilityBps": 12,
    "driftBps": 0,
    "spreadBps": 2,
    "liquidity": 10,
    "orderBookDepth": 1,
    "tradeArrivalRate": 0,
    "gapEveryEvents": 0,
    "haltEvents": 0,
    "fundingRateBps": 0,
    "fundingEveryEvents": 0,
    "feeBps": 1,
    "correlationRegime": "not_applicable",
    "marketShockBps": 0,
    "shockAtEvent": 0,
    "eventCount": 120,
    "cadenceSeconds": 1,
    "startAt": "2026-01-01T00:00:00Z"
  }
}
```

Rules the server enforces:

- `assetClass` is `crypto_spot`, `crypto_margin` or `crypto_futures`.
  `crypto_futures` uses `BTCUSDT-PERP`; the other two use `BTCUSDT`. Other
  markets have no synthetic path: use a paper run.
- Fixed values: `venue` `synthetic`, `orderBookDepth` 1, `tradeArrivalRate`,
  `gapEveryEvents`, `haltEvents`, `fundingRateBps` and `fundingEveryEvents` 0,
  `correlationRegime` `not_applicable`. `volatilityRegime` is `normal` or
  `uniform`. Funding is always zero, so a carry or funding strategy is not
  tested by this run.
- `eventCount` is 4 to 2000, `cadenceSeconds` at least 1, `scenarioId` matches
  `^[A-Za-z0-9._:-]{1,120}$`. A shock is zero with `shockAtEvent` 0, or a
  non-zero `marketShockBps` at one event inside the range.
- Timing and fees go inside the scenario. Leave out request-level `startDate`,
  `endDate`, `startingEquityUsd`, `feeBps`, `slippageBps` and `fillModel`, and
  never add manifest fields.

The editor offers four regimes. Run more than one:

| Regime | `driftBps` | `volatilityBps` | `marketShockBps` | `shockAtEvent` |
| --- | --- | --- | --- | --- |
| Sideways | 0 | 12 | 0 | 0 |
| Rising | 4 | 8 | 0 | 0 |
| Falling | -4 | 8 | 0 | 0 |
| Sudden drop | 1 | 12 | -500 | 60 |

## Observed backtest

The observed branch replays recorded market data from an immutable manifest:

```json
{
  "sourceKind": "observed_replay",
  "sourceRevision": "<revision recorded with the manifest>",
  "dataManifestHash": "<64 lowercase hex characters>",
  "instrumentIds": ["BTCUSDT"],
  "venue": "<lowercase venue of that manifest>",
  "scenario": null,
  "expectedStrategyVersion": 3
}
```

`instrumentIds` must be exactly `["BTCUSDT"]` today. Flusso does not list
replay manifests through the AI connection, so take the hash, revision and
venue from the user or from an earlier observed run of this strategy
(`getCustomStrategyBacktest` returns them). Never invent a hash. A third,
older shape sends `observed_replay` with no manifest: it only records an
unavailable result (`historical_replay_unavailable`) and never runs. Do not
send it.

## Reading runs

| Operation | Parameters | Notes |
| --- | --- | --- |
| `getCustomStrategyBacktest` | `id`, `strategyId`, `runId` | Works for simulations, backtests and paper runs |
| `getCustomStrategyRuntimeEvents` | `id`, `strategyId`; query `runId`, `afterSequence`, `limit` | Pass the last sequence to page forward |
| `cancelCustomStrategyBacktest` | `id`, `strategyId`, `runId`; key | Cancelling a finished run is not a success |

Run `status` is `accepted`, `queued`, `running` or `cancel_requested` while
active, and `succeeded`, `failed`, `timed_out` or `cancelled` at the end.

## Paper run

`startCustomStrategyPaperRun` (`id`, `strategyId`, key). The body is optional:

```json
{ "cycleCount": 24, "expectedStrategyVersion": 3 }
```

`cycleCount` is 1 to 1000. The run binds the built version to live market
facts and records virtual fills only.

## Publish, rollback and delete

`publishCustomStrategy` (`id`, `strategyId`, key):

```json
{
  "accountId": "<accountId>",
  "strategyId": "<strategyId>",
  "operationType": "publish",
  "expectedEffect": "Publish version 3 of EUR/USD breakout as a private paper definition.",
  "riskImpact": "No live trading, runtime, schedule or order is started.",
  "rollbackPath": "Roll back to an earlier version or archive the strategy in Flusso.",
  "expectedStrategyVersion": 3,
  "expectedContentSha256": "<contentSha256 from listCustomStrategyVersions>"
}
```

`rollbackCustomStrategy` (`id`, `strategyId`, `version`) takes the same four
confirmation fields with `operationType: rollback` and no pins.

`deleteCustomStrategy` (`id`, `strategyId`) is permanent:

```json
{
  "strategyName": "<exact saved name>",
  "confirmation": {
    "accountId": "<accountId>",
    "strategyId": "<strategyId>",
    "operationType": "delete",
    "expectedEffect": "Permanently delete EUR/USD breakout and its versions.",
    "riskImpact": "Saved work cannot be recovered.",
    "rollbackPath": "None. Archive instead to keep it."
  }
}
```
