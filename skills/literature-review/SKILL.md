---
name: literature-review
description: Find and judge academic evidence for a trading idea. Search SSRN, arXiv q-fin, NBER, RePEc, top finance journals and central-bank papers; read each paper's sample, universe, costs, out-of-sample results and replication; grade the evidence and cite it with a DOI or URL. Excludes blogs and promotional sources. Use when the user asks what the research says about a strategy, anomaly or market.
---

# Literature review

## Agent access level

Follow [the saved account access level](../flusso/references/agent-access.md) for every action. Read the
current `agentAccessMode` from `get_account_access` and every `act_in_flusso` result.
For Ask for approval, show the owner the preview and `approvalUrl`. Wait for
approval in Flusso. For ordinary writes, Approve for me allows agent review
and confirmation. Full access allows direct action within the user's goal.
Marketplace terms always require the owner's explicit acceptance in Flusso.

A review reads public research and, at most, saves notes to the Journal. It
never changes a strategy or places an order.

## 1. Frame the question

Turn the request into a search question with four parts: the effect (for
example momentum, carry, funding), the market (crypto perpetuals, FX, equities,
prediction markets), the horizon, and the claim (it earns, it predicts, it
survives costs). Write two to four search phrases, including the academic name
of the effect ("time-series momentum", "favorite-longshot bias", "currency
carry", "perpetual futures funding").

## 2. Search scholarly sources first

Search in this order and stop when you have enough strong evidence. The
[source list](references/sources.md) has the addresses.

1. **Peer-reviewed journals**: Journal of Finance, Journal of Financial
   Economics, Review of Financial Studies, Journal of Financial and
   Quantitative Analysis, Review of Finance, Management Science, and for
   practice Journal of Portfolio Management and Financial Analysts Journal.
2. **Working-paper series**: NBER, SSRN, arXiv q-fin, RePEc/IDEAS.
3. **Central banks and official bodies**: BIS, Federal Reserve, ECB, Bank of
   England, IMF. Strong on FX, funding markets and crypto market structure.
4. **Replication datasets**: Open Source Asset Pricing, the JKP factor data,
   Kenneth French's data library.

Use the host's own web search or deep research when available. Flusso's
research import (`createCustomStrategyYoutubeImport` with `webTopic`) searches
scholarly sources first and drops blogs; use it, through the
[research skill](../research/SKILL.md), when the user wants the findings stored
with a strategy.

**Exclude**: blogs, Medium and Substack posts, YouTube, social media, forums,
paid signal groups, vendor and broker marketing, exchange "research" that sells
the exchange's own product, press releases, and AI-written summaries. These
can point to a paper; they are never the evidence. Exchange and venue
documentation is fine for mechanics (fee schedules, funding formulas), not for
claims that a strategy earns money.

## 3. Read each paper

Fill in one evidence card per paper, from the paper itself, not its abstract
alone. The card template and grading rubric are in [sources](references/sources.md).

- **Sample period** and data frequency. Does it cover a crash, a regime
  change, or only one bull market?
- **Universe**: which assets, venues, and how they were chosen. Survivorship?
- **Method**: signal, portfolio construction, rebalancing, holding period.
- **Costs**: fees, spreads, funding, borrow, slippage. Reporting only gross returns is a
  weakness.
- **Out of sample**: a holdout period, other markets, or post-publication data.
- **Replication**: has anyone else reproduced it? Did it shrink?
- **Statistics**: t-statistic, number of strategies tried. Below 3.0 with many
  tries is weak.
- **Capacity**: is the effect concentrated in small, illiquid assets?

## 4. Grade and synthesise

Grade each paper A to D with the rubric, then grade the idea as a whole. Say
where papers disagree and why (different samples, costs, or methods). Note
decay: many published effects weaken after publication.

Translate the evidence to the user's market on Flusso. A result on US stocks
from 1965 to 2010 is weak evidence for a crypto perpetual today; say how far
the evidence applies.

## 5. Cite and save

Cite every claim with authors, year, title, venue, and a DOI or stable URL.
Prefer `https://doi.org/<DOI>`. Check that the DOI resolves before citing it;
never invent a DOI, page number or figure. Quote figures with their units and
sample period.

Save the cards to the user's Journal with the [Journal skill](../journal/SKILL.md)
when asked: one entry per paper, the citation link in the body, `source`
`agent`, `status` `reviewed`.

## Output

A short brief: the question, the overall grade, three to six key papers with
one line each on what they found and how strong it is, the disagreements, the
gaps, and what to test next with the [quant research skill](../quant-research/SKILL.md)
or the [backtest review skill](../backtest-review/SKILL.md).

## Example prompts

- "What does the academic research say about time-series momentum in crypto?"
- "Find peer-reviewed evidence on the favorite-longshot bias in prediction markets."
- "Review the literature on currency carry since 2008, with DOIs."
- "Is there replicated evidence that perpetual funding rates predict returns?"
