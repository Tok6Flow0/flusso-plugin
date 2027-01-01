# Flusso skills catalog

Every skill in the Flusso plugin for Claude, ChatGPT, Codex, Cursor and Grok.
Paste a prompt into your AI after connecting Flusso.
Every skill follows [the trader’s instructions](flusso/references/agent-access.md#trading-decisions).
Follow the [owner approval steps](flusso/references/agent-access.md#owner-approval-in-flusso) whenever a preview includes `approvalUrl`.
Check the installed host and its current permissions. A read grant permits
neither changes nor purchases. Each completed tool call costs 1 Flow Credit,
including a read or preview. See
[how calls count](../README.md#access-cost-and-data-boundaries).

| Skill | What it does | Try asking |
| --- | --- | --- |
| `flusso` | Checks balances, connections, settings, and notifications. Reads [owner-only entry limits](flusso/references/account-operations.md#entry-limits). Explains which actions remain available at zero Flow Credits. Checks close receipts, Kalshi fills and cancellation results. Supports [post-only and expiring Kalshi buys and limit sales of held event contracts](flusso/references/account-operations.md#calling-the-order-tool). Explains [Smart Order timing, optional dispatch deadlines, and per-minute MCP and live order limits by plan](flusso/references/account-operations.md#smart-order-timing). Manages [Community, GitHub and paid listings](flusso/references/community.md). | "What is my balance on each venue?" · "Prepare a listing for my breakout strategy and show me the payout wallet before publishing." |
| `account-performance` | Reviews returns, P&L, fees and funding for any period, with the valuation method stated. | "What was my performance over the past 30 days?" |
| `account-charts` | Draws your performance, outlook, exposure and risk-limit charts in the conversation. | "Show my performance chart for the last 90 days." · "Show my risk limits chart." |
| `delta-neutral-funding` | Checks the documented funding strategy for gaps and ranks current hedge pairs from live funding and depth. | "Are there any delta-neutral funding opportunities right now?" |
| `journal` | Writes research notes and structured signal logs to your private Journal. | "Save this BTC funding observation to my research notebook." |
| `live-schedule` | Sets up a recurring check or an approved trading schedule on your AI's own scheduler. | "Check ETH funding every hour and log it to my Journal." |
| `research` | Researches strategies for a market from Flusso's facts and academic sources, and saves cited findings. | "Research crypto strategies and save what you find in my Journal." |
| `strategy-draft` | Drives the Strategy Builder end to end: plan, answer questions, build, fix blockers, simulate, paper trade and publish. | "Build a strategy that buys BTC on KuCoin when funding turns negative, then simulate it." · "Fix the validation blocker on 'EUR/USD breakout'." |
| `quant-research` | Takes an idea from hypothesis through evidence, data, test design and robustness to a go or no-go. | "Research whether BTC funding extremes predict next-day returns, end to end." |
| `literature-review` | Finds and grades academic evidence from journals, SSRN, arXiv, NBER and central banks, cited with DOIs. | "What does the research say about time-series momentum in crypto?" · "Find evidence on the favorite-longshot bias in prediction markets." |
| `backtest-review` | Checks a backtest for bias, costs and overfitting, with a deflated Sharpe and a multiple-testing haircut. | "Review my last simulation and tell me if it is real." · "This tried 40 parameter sets for a Sharpe of 2.1. Deflate it." |
| `market-research` | Checks quote times, market rules, spot order limits and trading costs with live facts from Flusso. | "Check Lighter spot and perpetual minimums for Paper." · "Compare BTC perpetual funding on KuCoin, OKX and Gate right now." · "How do Kalshi event contracts settle?" |
| `strategy-ideas` | Generates and screens ideas from carry, momentum, funding, basis and other known premia, each mapped to evidence. | "Give me three market-neutral ideas for crypto perpetuals I can build on Flusso." |
