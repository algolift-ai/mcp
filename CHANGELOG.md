# Changelog

Every release is dated. A release that carries a new prop firm rules dataset names the dataset's version and the dates its rules were checked.

## 0.1.2 (2027-01-01)

- The prop firm rules dataset 0.1.0, now built from the published registry version 7 (2026-12-31): 113 plans from 11 firms, up from 51 plans from 6. New firms: Alpha Futures, Bulenox, Earn2Trade, FundedNext Futures and Lucid Trading. Of 4,762 rules and prices, 4,572 are verified, 110 are not stated by the firm and 80 are under review because the firm's page has changed since it was checked. Checked 2026-10-16 to 2026-12-31.
- Changed rules on plans 0.1.1 already had:
  - Tradeify Growth: a 40% consistency rule (35% before), at most 5 payouts, and no minimum profit, trading days or winning days before a payout. On 50K, 100K and 150K the payout cap is one amount instead of a rising one ($1,500, $2,000 and $2,500).
  - Tradeify Lightning 100K: a $3,500 drawdown (from $4,000) and a $2,250 daily loss limit (from $2,500).
  - My Funded Futures Pro: the drawdown stops $100 above the starting balance (at the starting balance before). Rapid 50K: 4 contracts when funded (5 before).
  - Topstep: any profit is enough for a payout (at least $125 before).
  - Evaluation, renewal and reset fees updated on many plans.
- A rule whose firm page has changed now reads "the firm's page has changed since this was checked; under review", not "now says something else": a changed page does not always mean a changed rule.

## 0.1.1 (2026-10-21)

- The prop firm rules dataset 0.1.0, now built from the published registry version 2 (2026-10-21). Changed rules, each checked against the firm's page on 2026-10-21:
  - TradeDay Quick Pay (50K to 150K): the profit split is 50%, rising to 80% on profit above $4,000 (a flat 80% before).
  - TradeDay Fast Pass and Quick Pay: $250 is the minimum payout request (`payouts.min_payout_amount`), not a profit minimum (`payouts.min_profit` is now none).
  - My Funded Futures Builder 50K: a $100,000 lifetime sim payout cap.
  - Tradeify Growth 25K: $1,750 of profit before the first payout, then $250.
  - The simulation notes of 48 plans rewritten against the verified rules.
- `@modelcontextprotocol/sdk` 1.32.1 (from 1.31.0); its changes do not touch this server.
- CI: `actions/checkout` and `actions/setup-node` 7; `esbuild` 0.28.2.

## 0.1.0 (2026-10-19)

The first release, with the prop firm rules dataset 0.1.0 (the published registry, version 1).

- Eleven read-only tools, each marked `readOnlyHint: true`: `list_prop_firms`, `get_prop_plan_rules`, `compare_prop_plans`, `list_indicators`, `describe_indicator`, `compute_indicator`, `list_setup_presets`, `describe_setup_query_language`, `run_setup_odds`, `search` and `fetch`.
- `search` and `fetch` in the shapes OpenAI's MCP guide gives for ChatGPT's deep research and company knowledge (search: `query` in, `results` of `id`, `title`, `url` out; fetch: `id` in, `id`, `title`, `text`, `url`, `metadata` out; each as `structuredContent` and as JSON text, with an `outputSchema`), over the prop firms and plans, the indicators, and Setup Odds' presets and language. Each document is cited to its public algolift.ai page (`data/site-pages.json`); a prop plan's text keeps every rule's status, source and date.
- In-chat cards for hosts with MCP Apps (`io.modelcontextprotocol/ui`, spec 2026-01-26): `compare_prop_plans` and `get_prop_plan_rules` name `ui://algolift/prop-plans.v1.html`, `run_setup_odds` names `ui://algolift/setup-odds.v1.html` (`_meta.ui.resourceUri`). The server declares `resources` and the extension, and serves both cards over `resources/list` and `resources/read` as `text/html;profile=mcp-app`: self-contained pages that declare no allowed origin, draw only the tool's result and open algolift.ai through the host. Every text answer is unchanged.
- Over stdio, and over Streamable HTTP with `--http` (stateless, the hosted caps, `Origin` checked), for clients that take a server by URL, such as ChatGPT and the OpenAI Responses API. The hosted endpoint at `https://www.algolift.ai/api/mcp` is not switched on yet.
- The prop firm rules dataset 0.1.0 (51 plans from 6 firms), exported from version 1 of AlgoLift's prop rules registry (published 2026-10-18, sha256 `fb5a22ac...`): of 2,204 rules and prices, 2,163 verified, 27 not stated by the firm and 14 not cited, checked 2026-10-16 to 2026-10-18. Every rule comes with its status, source and date; a rule that is not verified is labelled so in every answer. `list_prop_firms` names the registry version in `dataset.registry_version` (`version`, `sha256`, `published_at`). Plans carry `account.trading_hours` and `payouts.max_payout_pct_of_balance`.
- @algolift/indicators 0.1.0, and the Setup Odds engine (`@algolift/setup-odds` 0.1.0, engine 1.0.0) with its calendar: setups and outcomes written in its own language (`gap > 0.5%`, `touches prior.close by 12:00`), 25 presets in five families.
