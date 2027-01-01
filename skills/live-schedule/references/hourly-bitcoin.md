# Optional legacy hourly Bitcoin policy

This reference is only for the specialized saved BTC/USD policy contract. It is
not the general automatic-trading workflow, an asset allowlist, or a prerequisite
for futures or other supported trading. For automatic trading across supported
assets and venues, use [automatic trading](automatic-trading.md) and the fresh
saved account access level. Apply this reference's BTC/USD-specific fields only
when calling its named legacy policy operations.

## Agent access level

Follow [the saved account access level](../../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.


Use this workflow when the customer wants their agent to buy spot Bitcoin each
hour through Flusso. The agent's host stores the prompt, schedule and retry state.
Flusso stores one immutable, bounded trading authorization and independently
checks each resulting command. A custom strategy or hosted Flusso scheduler is
not required.

This reference describes the implemented contract. It does not activate a
customer policy, venue, writer or schedule. Discovering an operation or receiving
an `active` policy is not proof that the selected spot venue is ready. Live
acceptance still requires adopted Product/Execution contracts and storage, a
certified spot instrument, current spot credentials and cash, canonical risk
acceptance, and the separately configured writer lane.

## Review the exact policy once

First discover the current tools with `list_flusso_capabilities`. Read the
connected identity, `listTradingAccounts`, `getConnections`, current account
resources and `getMarketFacts` with `assetGroup: "spot"`. Use the named equivalent
read tools only when the host advertises them. Follow returned pagination and
request schemas. Copy the returned `instrumentId` unchanged. Spot ids include
the spot segment, such as `coinbase:spot:BTC-USD`, and are not the two-part
futures key. A search for BTC or BTC-USD also returns stablecoin pairs such as
BTC/USDC and pairs where BTC is only the quote, such as ADA/BTC. Keep a row
only when the symbol is BTC/USD and the quote currency is USD. Neither a
display symbol nor a futures contract is an acceptable substitute.

Complete this worksheet from the user's goal, standing limits and current facts before policy creation. Apply the saved access level; ask only for material missing instructions, or the action decision required by Ask for approval.
Do not fill a missing value from an earlier futures test, a different account,
a subscription, or the customer's general request to implement this feature.

| Approval item | Exact value to review |
| --- | --- |
| Owner and owned trading account | Authenticated identity and returned account ID |
| Connection | Current approving MCP client/resource and durable session; the server binds these, not caller JSON |
| Venue and instrument | Unchanged returned `instrumentId` for symbol BTC/USD and quote currency USD. Do not shorten it, and do not use USDT, USDC, or another stablecoin |
| Action | Spot Bitcoin **buy limit**, in BTC base units and USD per BTC |
| Per-run quantity rule | Customer-approved fixed BTC quantity or USD quote-budget rule, always no greater than `maxBaseQuantity`; a budget covers gross quote notional excluding fees |
| Limit-price rule | Fresh canonical `bestAsk` for this exact instrument, with any native-tick quantization reviewed as part of the rule; skip when absent or above `maxLimitPrice` |
| Per-order cap | `maxOrderQuoteNotionalUsd` |
| UTC daily cap | `maxDailyQuoteNotionalUsd`, at least the per-order cap |
| Lifetime cap | `maxLifetimeQuoteNotionalUsd`, at least the daily cap |
| Window | Exact `startsAtUtc` and `expiresAtUtc`, with expiry after start |
| Maximum runs | Positive integer `maxAdmittedRuns` |
| Cadence | One current UTC-hour slot, no catch-up or replacement order in that slot |
| Fees and outcomes | Caps cover gross submitted quote notional **excluding fees**; a submitted limit order may rest or fill partially |
| Stop and rollback | Stop the host schedule and confirm revocation of this exact policy; separately confirm cancellation of any existing owned orders |

Fixed BTC quantity is one example, not a requirement. For "buy up to $10 each
hour," review a USD quote-budget rule and calculate BTC from the selected limit
price. Use current verified native spot specifications from advertised reads
or exact venue terms; do not guess a tick, lot step or minimum. Keep an aligned
ask unchanged; if the approved rule permits quantization, floor a buy limit to
the native tick without increasing the approved price ceiling. Then calculate
`baseQuantity = quoteBudgetUsd / limitPrice`, cap it at `maxBaseQuantity`, and
floor to the native quantity step. Recompute gross quote notional and check the
budget and policy caps, native minimum base quantity and minimum notional. A
quantity step is not the venue minimum. If the minimum requires more than the
budget, report the required amount and ask about changing the budget or venue;
do not increase spending automatically. Ask only for missing inputs that affect
the rule, such as whether the dollar amount includes fees.

The server independently validates native quantities, prices, cash and limits.
Select and save the exact body before submission; never round a rejected price
or resize a rejected quantity under that attempted request. Changing a host rule must remain within the user's goal and limits; expanding an immutable policy requires a new policy under the current saved access level.

All policy amounts and run amounts are exact positive JSON decimal **numbers**,
not quoted decimal strings. Unsupported precision, underflow or overflow must
remain a refusal. UTC timestamps end in `Z` with at most seven fractional digits.
The run slot is exactly the hour boundary, such as `YYYY-MM-DDTHH:00:00Z`.

Use listed `createPromptTradingAuthorization` through `act_in_flusso` with:

- `schemaVersion: "product.prompt_trading_authorization_create.v1"`;
- the reviewed policy, including `marketFamily: "spot_crypto"`, `side: "buy"`,
  `orderType: "limit"`, `baseAsset: "BTC"`, `quoteAsset: "USD"` and
  `slotPolicy: "current_utc_hour"`;
- the schema's exact account-scoped confirmation with
  `operationType: "prompt_trading_authorization_created"` and the reviewed effect,
  risk impact and rollback path;
- a stable creation `Idempotency-Key`, the initial preview, the saved access level,
  and matching confirmation token when required, exact arguments and key.

Persist the returned account ID, authorization ID, complete policy and
`policyHash`. Verify the returned policy is the reviewed policy. Do not start
recurring actions from a failed, unavailable, expired or mismatched receipt.
Policy creation creates no order or schedule.

## Configure the external host schedule

Use the host's supported scheduler only after the customer authorizes that
schedule. Store the reviewed prompt and parameters in that host. Schedule one
run each hour in **UTC**, inside the policy window; do not register a second
schedule to compensate for a missed or delayed run. A delayed wakeup may handle
only the current hour, never a missed hour. Stop the schedule when the policy
expires, is revoked, or the connection needs renewal.

The policy and schedule are separate resources; both follow the saved access level. A schedule is not
financial consent, and a policy does not grant extra OAuth access or renewal.
Use only the originally approved connection for new runs. An authorized token
refresh preserves the durable session; a new client/resource/session needs a
new policy under the saved access level. Do not expand scopes to make a failed run proceed.

The following prompt is a template for the host. Replace every uppercase
parameter with the reviewed value before registration. `QUANTITY_RULE` and
`LIMIT_PRICE_RULE` must state the exact approved fixed-quantity or quote-budget
calculation and native quantization. Store exact run bodies and keys durably;
do not embed bearer tokens, passwords or exchange credentials.

```text
Run the approved hourly Flusso spot-Bitcoin workflow.

Account ID: ACCOUNT_ID
Authorization ID: AUTHORIZATION_ID
Expected policy hash: POLICY_HASH
Approved per-run quantity rule: QUANTITY_RULE
Approved limit-price rule: LIMIT_PRICE_RULE
Approved UTC start: STARTS_AT_UTC
Approved UTC expiry: EXPIRES_AT_UTC

1. Discover Flusso's current capabilities. Confirm the connected owner and the
   returned owned account. Use the listed owned reads and returned schemas.
   Recovery remains a read even when consent has expired, was revoked, or the
   original approving session or write access is no longer available.

2. First recover pending attempts saved in the host journal, including older
   hours. Read getPromptTradingRunByKey with each record's ORIGINAL account,
   authorization and Idempotency-Key, or getPromptTradingRun with its known runId.
   Compare returned account, authorization, hour, retry key and policy hash to
   the saved record. Retain its body unchanged; the run receipt does not echo
   quantity, price or the body fingerprint. Never replace an old key with the
   current hour's key. An unavailable, missing or
   mismatched receipt, planned command or unknown outcome remains unresolved.
   A by-key 404 after an attempted POST is not proof that no request is in flight;
   preparation-pending readback also stays unresolved. Interpret a valid canonical
   run receipt by its status even when HTTP 409 reports blocked or 503 reports
   unknown; a generic error or malformed response is not a canonical receipt.
   Pause new runs until canonical readback resolves it. Recovery cannot submit.
   A resolved blocked or submitted receipt is retained and reported truthfully.

3. For a new run only, require listed runPromptTradingAuthorization with
   approvalMode persisted_prompt_authorization and current granted write access.
   Read getPromptTradingAuthorization for this account and authorization. Check
   exact policy hash, instrument and approved bounds. Require active consent,
   current UTC time inside the approved window, a running owned account and
   current live-execution access. These checks do not attest venue readiness.
   Refuse new trading on missing authority, renewal failure or mismatched data.

4. Let hourlySlotUtc be the current UTC time truncated to the hour, ending in
   :00:00Z. Do not use the scheduler's previous intended time or catch up.
   Set the exact retry key to:
     btc-hourly:AUTHORIZATION_ID:YYYYMMDDTHHZ
   Use the canonical authorization UUID returned by the server and the compact
   UTC hour corresponding to hourlySlotUtc. Check for an existing journal record
   before creating a new one; step 8 saves a new record together with its body.

5. If this current slot is already in the host journal, recover its existing
   receipt by the saved key as above, preserve its exact body and END this slot.
   Do not recompute its price or send another POST, including after a blocked or
   submitted receipt. Do not replace a key, resubmit an unknown provider outcome
   or reopen an older slot. Host state and pending records must survive restarts.

6. For a new, unattempted current slot, read current getMarketFacts with
   assetGroup spot and identify the exact approved public instrument. Require
   BTC/USD spot, current source observations, canonical usable quality, a
   positive bestAsk and the exact returned public instrument key, including
   its spot qualifier. Preserve executable, indicative and providerCertification
   annotations. These describe the public feed and do not establish this private
   account's execution eligibility: do not require executable=true or rewrite
   an indicative annotation. Execution independently checks its current source,
   native instrument, credential, cash, risk and writer authority before dispatch.
   Read this owned account's current balances and relevant orders. Require
   current exact USD spot cash; collateral or a USD stablecoin is not USD cash.
   Missing, stale or unsupported evidence is a refusal, not zero or permission.

7. Apply LIMIT_PRICE_RULE to this bestAsk and QUANTITY_RULE to obtain native BTC
   baseQuantity. Use verified current native ticks, quantity steps and minimums
   for any approved quantization; floor budget sizing so it does not increase
   spending. Check the exact quantity and price against the immutable bounds,
   and quote notional against the approved budget and per-order cap. Do not guess
   lot sizes, use futures units, increase a cap or claim a fee-inclusive cash-debit
   cap. Missing required specifications or a minimum above budget means skip this
   run and report the precise gap. Execution remains the final specification,
   cash, quota and risk authority. Preserve any refusal it returns.

8. Persist the complete intended run body before sending it:
     schemaVersion: product.prompt_trading_run_request.v1
     hourlySlotUtc: the exact current UTC hour boundary
     baseQuantity: the exact BTC decimal number selected by the approved rule
     limitPrice: the exact selected USD-per-BTC decimal number
   Use act_in_flusso with operationId runPromptTradingAuthorization,
   pathParameters id=ACCOUNT_ID and authorizationId=AUTHORIZATION_ID,
   this exact body, and headers Idempotency-Key=the stored retry key.
   Read the fresh saved agentAccessMode and follow it for this run as for every write.
   Full access acts directly. In preview-based modes, follow the returned exact
   matching confirmation: Ask for approval waits for the owner; Approve for me
   reviews and confirms itself. This run retains its immutable policy bounds.

9. Verify receipt account, authorization, policy hash, hourly slot and retry key.
   Save its runId, commandId, orderId and status. Read getPromptTradingRun by its
   returned runId, and canonical account orders/fills/balances as needed. A
   submitted command is not a Bitcoin fill. Report actual acquired BTC only
   from matching canonical fills, separately from partial or resting orders.
   Report blocked as a refusal and unknown as unresolved; neither is success.

10. Keep original identity/body/key on every recovery. A changed decision does
   not get a second order in this hour. On expiry, revocation, missing current
   authorization or unresolved unknown execution, stop new trading and report
   the exact required next step. Do not create a replacement policy, schedule,
   credential, writer lease, or cancellation without the approval the saved agent access level requires.
```

The retry key is ASCII, deterministic, scoped to the immutable authorization
and UTC hour, and within the existing 8–160-character contract. For the same
authorization and hour, every worker uses the same key; never append a random
attempt ID. Host overlap must still preserve one exact saved request. Execution
also fences the immutable account/policy/hour slot, so a different key cannot
legitimately create another order in that slot.

Either approved quantity rule can submit one compliant order each eligible hour.
A quote-budget rule caps gross submitted notional; it does not promise an exact
dollar spend or one complete fill every hour. Fees,
market availability, price bounds, remaining policy budgets, outstanding orders
and risk checks can change or refuse the result. Report those facts directly.

## Recovery, stopping and proof

Use `getPromptTradingRunByKey` with the original account, authorization and
`Idempotency-Key` after a lost response; use `getPromptTradingRun` when the run ID
is known. These are owned reads, including after hour expiry, consent revocation
or the approving session's revocation. They cannot submit, renew a slot, release
money or reopen consent. Follow returned errors; an unavailable authority or
transport response must not become a guessed absence.

`blocked` means refused; `planned`, preparation-pending and `unknown` require
canonical reconciliation/readback. A by-key 404 after a lost POST is only absence
at read time: the original request may still be in flight. Keep that attempted
slot unresolved and pause new runs. A valid run receipt may accompany HTTP 409
or 503; preserve its canonical status rather than guessing from HTTP alone.
Submitted, partial and uncertain outcomes retain conservative reservations.
Do not call a submitted command a completed buy, derive filled quantity from a
balance delta, or count unrelated account fills as this run. Keep the canonical
run/command/order/fill linkage and timestamps when reporting an acquisition.

To stop, disable the external schedule, then use the exact listed `revokePromptTradingAuthorization` request under the current saved access level, using `operationType: "prompt_trading_authorization_revoked"`. Read back
`revoked`. Revocation prevents new final admissions; an already admitted
in-flight command may complete. Existing orders are not automatically cancelled.
Their separate `cancelTradingAccountOrder` requests follow the saved access level and require the
owned canonical order ID and proven prompt-origin spot lineage.

For acceptance, keep these proofs distinct: source/package validation, backend
and migration adoption, instrument/writer readiness, exact owner policy and
host-schedule registration, each canonical submitted run, and matching venue
fills/balances. None substitutes for the next. A live hourly buying claim needs
the submitted-run and venue-fill evidence; this template alone is not that evidence.
