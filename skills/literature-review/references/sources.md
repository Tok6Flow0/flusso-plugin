# Sources, evidence cards and grading

## Where to search

| Source | Address | Good for |
| --- | --- | --- |
| SSRN (Financial Economics Network) | https://www.ssrn.com | Working papers, often years before publication |
| arXiv quantitative finance | https://arxiv.org/archive/q-fin | Market microstructure, crypto, statistical methods |
| NBER working papers | https://www.nber.org/papers | Peer-screened economics and asset pricing |
| RePEc / IDEAS | https://ideas.repec.org | Search across journals and working-paper series |
| Google Scholar | https://scholar.google.com | Finding versions and "cited by" counts; not a source itself |
| BIS working papers | https://www.bis.org/publications/working-paper | FX, funding markets, crypto and stablecoins |
| Federal Reserve FEDS and IFDP | https://www.federalreserve.gov/econres.htm | Rates, funding, market structure |
| New York Fed staff reports | https://www.newyorkfed.org/research/staff_reports | Dealer and funding markets |
| ECB working papers | https://www.ecb.europa.eu/pub/research/working-papers/html/index.en.html | European markets, FX |
| Bank of England staff working papers | https://www.bankofengland.co.uk/working-paper/staff-working-papers | Market liquidity, FX |
| IMF working papers | https://www.imf.org/en/Publications | Cross-country FX and capital flows |

Journals, in rough order of weight for trading evidence: Journal of Finance,
Journal of Financial Economics, Review of Financial Studies, Journal of
Financial and Quantitative Analysis, Review of Finance, Management Science,
Journal of Financial Markets, Journal of Financial Econometrics, Quantitative
Finance, Journal of Portfolio Management, Financial Analysts Journal.

## Replication data

| Dataset | Address | Use |
| --- | --- | --- |
| Open Source Asset Pricing (Chen and Zimmermann) | https://www.openassetpricing.com | Code and returns for hundreds of equity anomalies |
| JKP global factors (Jensen, Kelly and Pedersen) | https://jkpfactors.com | Replicated factors across 93 countries |
| Kenneth French data library | https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html | Standard factor and portfolio returns |

## Excluded sources

Blogs, Medium, Substack, YouTube, podcasts, social media, Discord and Telegram
groups, forum posts, vendor and broker marketing, paid newsletters, exchange
blog posts promoting their own products, press releases, and AI-generated
summaries. Follow one of these only to find the paper it mentions.

## Evidence card

```text
Citation:        Authors (year). Title. Venue. https://doi.org/...
Effect:          What is claimed, in one sentence.
Market:          Asset class, instruments, venues, universe selection.
Sample:          Start and end dates, frequency, number of assets.
Method:          Signal, construction, rebalancing, holding period.
Costs:           Fees, spread, funding, borrow, slippage, or "gross only".
Headline result: Figure with units, period and t-statistic.
Out of sample:   Holdout, other markets, or post-publication results.
Replication:     Who reproduced it, and how much of it survived.
Capacity:        Liquidity of the assets that drive the result.
Relevance:       How far the result applies to the user's market on Flusso.
Grade:           A, B, C or D, with one line on why.
```

## Grading rubric

| Grade | Standard |
| --- | --- |
| A | Peer-reviewed in a leading journal, net of realistic costs, holds out of sample, and independently replicated |
| B | Peer-reviewed or a widely cited working paper, with out-of-sample or cross-market support, costs addressed |
| C | A single working paper or a single sample, gross returns, or no replication |
| D | Not evidence: excluded source types, or a paper whose data or method cannot be checked |

Lower a grade one step when the t-statistic is below 3.0 and the paper does
not say how many specifications were tried, when the sample has no stress
period, or when the effect is concentrated in the smallest, least liquid assets.

## Citing

- Prefer `https://doi.org/<DOI>`. For SSRN, use `https://ssrn.com/abstract=<id>`;
  for arXiv, `https://arxiv.org/abs/<id>`.
- Cite the published version when one exists, and say if the working paper
  differs.
- Check every DOI resolves before citing. Never invent a DOI, volume, page or
  figure; write "not found" instead.
