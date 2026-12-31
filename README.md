# Majestify — DeFi Vault Risk Intelligence

An Agent Skill for researching Morpho vaults on Ethereum and Base. It teaches an agent to trace liquidity, concentration and changes back to the observations that support them.

**Start with a question.** “Do these two USDC vaults rely on the same liquidity? Show the overlap, the block for each observation and what you could not verify.”

## Install

Review the [skill instructions](skills/majestify-research/SKILL.md) first. With the [Skills CLI](https://skills.sh/docs/cli), run

```sh
npx skills add MajestyAtenkhu/majestify-research --skill majestify-research
```

For manual installation, copy only the `skills/majestify-research` directory into the project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Start a new session and ask the agent to use `majestify-research`.

## Connect the data source

The instructions contain no executable scripts. Installing them does not configure a server. For scenario analysis, add `https://mcp.majestify.ai/mcp` to your client's remote MCP connections using Streamable HTTP. Confirm discovery of the five read-only tools in the skill. For HTTP-only clients, start with the [public vault catalog](https://majestify.ai/_/backend/api/vaults/morpho?limit=3&offset=0).

Requests send the chosen network, public identifiers and any requested scenario parameters to Majestify. Keep confidential positions and wallet information out of requests. The free workflow requires no wallet or payment.

## Try it

- Find two large Morpho vaults on Base. Show the chain, contract, TVL units and data timestamp for each.
- Compare those vaults for shared liquidity. Which markets could be counted twice?
- For a specific vault, model a hypothetical USD 100,000 exit. Explain how competition changes the result and which routes were excluded.
- For the same vault, identify the largest exposure and summarize the past 24 hours of changes.

Expect source links, observation times, block details when available, and explicit coverage limits. Missing data stays unknown. This is research only. It cannot guarantee liquidity or provide financial advice.

[Majestify](https://majestify.ai/) · [Methodology](https://majestify.ai/methodology) · [API schema](https://majestify.ai/_/backend/openapi.json)
