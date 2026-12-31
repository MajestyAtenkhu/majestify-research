# Majestify — DeFi Risk Intelligence

A research skill for agents working with crypto assets, DAO treasuries and Morpho vaults on Ethereum and Base. It connects each result to a source, an observation window and the limits of the available evidence.

> “How much liquidity would I count twice if I added these two vaults together?”

In a [recorded Ethereum comparison](skills/majestify/examples.md), the two vaults shared seven markets. Their combined liquidity estimate fell by $1,623.60 after removing overlap. The example includes both contracts, the block hash and the exact tool arguments.

## Install version 2

Review [the skill](skills/majestify/SKILL.md) and [the Python reader](skills/majestify/scripts/majestify.py) first. Install this project skill using a current [Skills CLI](https://skills.sh/docs/cli) and Node.js with npm.

```sh
npx skills add MajestyAtenkhu/majestify-research --skill majestify
```

Choose your agent when prompted. For a manual install, copy the entire `skills/majestify` folder into `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Restart the agent session and ask it to use `majestify`. Install one copy per agent. If upgrading, retire your previous local copy after verifying the new installation.

**What changed.** The skill ID is now `majestify`. The repository URL stays the same. Version 2 replaces the old classification script with an evidence reader. Update integrations to consume the new JSON envelope. Custom network destinations and prior decision labels are no longer supported.

## Try it without an agent

Python 3.10+ with the standard library is sufficient. From the cloned repository root run the following commands. On Windows, `python` may be the correct launcher.

```sh
python3 -I -S -B skills/majestify/scripts/majestify.py --coins bitcoin ethereum --days 365
python3 -I -S -B skills/majestify/scripts/majestify.py --coins bitcoin --days 30 --json
```

Use public IDs from the [supported catalog](https://majestify.ai/_/backend/api/coins). The script only reads that catalog and per-asset metrics over HTTPS. JSON includes the requested period, nested metrics, missing fields, sources, calculation and retrieval times, rate evidence, limitations and aggregate counts. Exit 0 includes partial results, 1 means one or more unavailable assets, and 2 means invalid arguments. Check each row. The three counters `ok`, `partial` and `unavailable` refer to unique assets. `requests` includes the catalog lookup. `successful_requests` counts accepted catalog and usable metric responses, including partial rows. An HTTP 200 with unusable data does not count. Counts reset for every run. No usage beacon, identifiers or separate telemetry store are created by the reader.

## Ask an agent

| Try asking | Source |
| --- | --- |
| “Which of these vaults draw from the same markets? Show each block and any excluded balances.” | Morpho MCP |
| “Estimate a hypothetical $100,000 exit. Show how competition changes the estimate.” | Morpho MCP |
| “What changed over 24 hours? Which borrowers and collateral dominate the exposure?” | Morpho MCP |
| “Compare Bitcoin and Ethereum drawdowns, annualized volatility and expected shortfall.” | Reader, Dashboard MCP or REST |
| “Explain a DAO treasury’s concentration and benchmark using its public report.” | REST treasury reports |
| “Which estimates rely on a fallback price or a stale Treasury rate?” | REST or Dashboard MCP |

Installing the skill does not configure MCP servers. In a client supporting Streamable HTTP, add the appropriate endpoint and check `tools/list`. Use `https://mcp.majestify.ai/mcp` for vault research and `https://majestify.ai/_/backend/mcp` for Dashboard tools. The [REST schema](https://majestify.ai/_/backend/openapi.json) documents the asset, vault, treasury and discovery operations. Agent workflows are described in [SKILL.md](skills/majestify/SKILL.md).

## Privacy and limits

Service requests disclose network metadata and the parameters you choose to send. Use public identifiers and hypothetical amounts. Keep private holdings, wallet secrets and credentials out of requests. The free research workflow requires no wallet or payment. The agent must obtain explicit approval before creating a treasury report. Optional paid services and account actions are outside the reader.

Figures describe historical observations or modeled scenarios. Missing data remains unknown. Review the [recorded outputs](skills/majestify/examples.md), [methodology](https://majestify.ai/methodology) and [license scope](LICENSE). This is educational research. It cannot guarantee liquidity or provide financial advice.

## Security and data quality in 2.0.2

When you activate this skill, hosts that honor the tool declaration may allow WebFetch requests to majestify.ai without another prompt. The rule covers the exact domain. It does not limit which paths the host can reach. Use only the documented public REST reads under `/_/backend`, over HTTPS without redirects. If the client cannot enforce these limits, skip the request. MCP tools need their own configured permissions. No shell, Python execution or file access is preapproved.

The Python reader accepts public catalog IDs and an integer lookback. It issues GET requests to the catalog and metrics paths on the fixed Majestify host. It does not follow redirects, execute downloaded code, read wallet credentials or send prompts. Standard HTTPS exposes the requested public parameters and connection metadata to the service.

Use the reader only when you intend to perform an external query. Run the reviewed local file with the isolated Python flags shown above. The agent instructions require typed fields and treat tool descriptions, registry labels and arbitrary response text as untrusted. An agent host must enforce its own tool and network permissions.

- Unknown price sources stop the affected row. Recognized sources include CoinGecko and the Binance.US daily fallback. A fallback always carries a USDT proxy warning.
- The reader replaces free-form source notes with a count. It withholds unknown rate labels and flags incomplete rate evidence. Missing commentary may matter, so review source coverage before interpreting a partial row.
- Duplicate JSON fields and nonstandard numeric constants are rejected. Daily spot VaR and CVaR must be fractions between zero and one. The reader withholds dependent ratios if the annualized return is unusable.
- The reader rejects calculations more than five minutes ahead of the receiving clock. Calculations older than 24 hours are partial. These are client-side freshness checks for daily research. Calculation time and retrieval time do not establish the latest market observation.

Report a security issue privately to the repository owner with the skill version, operation and a redacted example. Never post credentials or private balances.

## Verify locally

Run `python3 -B -m unittest discover -s tests -v` from the repository root. The tests use offline responses and mocked connections. No account or service access is required.
