---
name: quant-research
description: Run a disciplined quant research project from hypothesis to decision. Write a testable hypothesis, check the academic evidence, gather data from Flusso, design the test before seeing results, stress it for robustness, and decide whether to paper trade, revise or drop the idea. Use when the user wants to research, validate or test a trading idea properly.
---

# Quant research

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.

Research only reads. It writes nothing to the account until a step below says so.
It never places an order. Simulations, paper runs and research imports use the
account's allowance and Flow Credits, so say that before starting one.

Follow the stages in order. Each stage ends in a written deliverable and a gate.
Do not move on until the gate passes, and do not go back and edit an earlier
deliverable to fit a result. Use the [research checklist](references/research-checklist.md)
for the template and the pre-registration record.

## 1. Hypothesis

Write one sentence a test can reject: who pays whom, in which market, over what
horizon, and why. "BTC perpetual funding above 0.05% per 8 hours predicts
negative next-day returns on KuCoin, because crowded longs unwind" is testable.
"Funding matters" is not.

State the economic reason. Is it a **risk premium** (someone is paid to hold
risk), a **behavioral** effect (investors make a predictable error) or a
**structural** edge (rules, flows or frictions force a trade)? An idea with no
reason is a pattern, and patterns found by search usually fail out of sample.

Gate: one falsifiable sentence, a named reason, and the result that would reject it.

## 2. Literature

Follow the [literature review skill](../literature-review/SKILL.md). Find the
closest peer-reviewed and working-paper evidence, record sample period,
universe, costs and out-of-sample results, and grade it. Note whether the
effect weakened after publication.

Gate: an evidence grade, at least one cited source with a DOI or URL, or a
plain statement that no credible evidence exists.

## 3. Data

Follow the [market research skill](../market-research/SKILL.md) to pull live
facts from Flusso and confirm the mechanics: fees, funding, settlement,
liquidity. Check `getCustomStrategyCapabilities` to see whether the market has
a live stream venue in the Builder. List every series the test needs, where it
comes from, its frequency, and its known gaps. Missing data stays missing.

Gate: every input has a source and a freshness bound, or the idea is put on hold.

## 4. Test design (before any result)

Fill in the pre-registration record: the exact signal rule, entry and exit, the
metric (net Sharpe, hit rate, drawdown), the threshold that counts as success,
the costs assumed, the in-sample and out-of-sample split, and the number of
variants you will try. Count every variant. The count sets the multiple-testing haircut in step 5.

Map the design onto what Flusso can run:

| Flusso test | What it shows | What it cannot show |
| --- | --- | --- |
| Synthetic simulation | The rules execute as designed in set price regimes | Any historical edge; funding is zero |
| Observed backtest | The rules on recorded BTC data from a manifest | Other instruments, venues or periods |
| Paper run | Forward behavior on live facts with virtual fills | Real slippage, fills or capacity |
| Library signal performance | Recorded outcomes of official strategies | This account's results |

Build the strategy with the [strategy builder skill](../strategy-draft/SKILL.md).

Gate: the record is saved before any run starts.

## 5. Robustness

Follow the [backtest review skill](../backtest-review/SKILL.md). Apply the
multiple-testing haircut for the variant count, compute the deflated Sharpe
where the figures allow, split by regime and period, perturb parameters, and
double the cost assumptions. Note what Flusso did not test.

Gate: the result survives costs, the haircut, and at least one regime split.

## 6. Decision

Choose one, and write why in two sentences:

- **Paper trade**: evidence and robustness pass. Start a paper run with a set
  length and a rejection criterion.
- **Revise**: one named weakness has a fix. A revision is a new variant and
  counts toward the trial total.
- **Drop**: the gate failed or the reason did not hold. Record it so it is not
  rediscovered later.

Save the hypothesis, evidence grade, design, results and decision to the
user's Journal with the [Journal skill](../journal/SKILL.md), one entry per
stage, `source` `agent`, `status` `reviewed`. A decision to paper trade is not
permission to trade live.

## Rules

- Never promise a return or call a simulation a forecast.
- Never tune a rule after reading the out-of-sample result.
- Keep units, sample periods and as-of times on every figure.
- Prefer academic and official sources. Blogs, videos and vendor pages are
  leads, not evidence.

## Example prompts

- "Research whether BTC funding extremes predict next-day returns, end to end."
- "Take my ETH breakout idea through hypothesis, evidence and a paper test."
- "Is the EUR/USD carry trade still worth testing? Give me a go or no-go."
- "Pre-register a test for buying Kalshi favorites priced above 90 cents."
