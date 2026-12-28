# FinStat plugin

Connect your AI agent to [FinStat](https://finstat.ai), an accounting engine it runs for you.
Give it bank and card statements, bills, invoices, receipts or a QuickBooks export. FinStat checks
each document against its own printed totals and builds balanced double-entry books, with each entry
traced to its source.

Works with Grok Build and Claude Code. Published by FINSTAT INC.

## Install

**Grok Build:** `grok plugin install https://github.com/finstat-ai/finstat-plugin`

**Claude Code, without the plugin:** `claude mcp add --transport http finstat https://mcp.finstat.ai/mcp`

On first use, your browser opens the FinStat sign-in. New users can create an account there. There is
no API key, and nothing to paste into the chat.

## What's in it

- **MCP server** `finstat` at `https://mcp.finstat.ai/mcp` (Streamable HTTP, OAuth 2.0 with PKCE).
- **Skill** `finstat`: how to use the tools in order, and what to check before sending a document.

It has no hooks, scripts, background processes or telemetry.

## Try asking

- "Run the household example from FinStat's examples in a new workspace, and show me what FinStat finds."
- "Use FinStat to read this bank statement. Do its transactions add up to the bank's printed closing balance?"
- "Create a FinStat workspace called Practice, add these statements, and show me a trial balance."

## Your data

- FinStat receives the documents and details your agent sends, and keeps them in your FinStat workspaces.
- Mask full Social Security and payment card numbers to the last four digits before you send a file.
  FinStat refuses a file when it finds a full number, but it can miss one in a scan.
- FinStat can't move money, sign in to your bank or browse your computer.
- [Privacy policy](https://finstat.ai/privacy) · [Terms](https://finstat.ai/terms)

## Network and credentials

| Address | Why |
|---|---|
| `https://mcp.finstat.ai` | The FinStat server, and the signed file uploads and downloads it issues |
| `https://auth.finstat.ai` | Sign-in |

The only credential is your FinStat sign-in. Your agent's app keeps it.

## Cost

The plugin is free. Some FinStat work is billed, separately from your AI subscription. See
[pricing](https://finstat.ai/pricing).

FinStat's reports aren't tax, legal or audit advice. Review them before you rely on them.

## Help

[Documentation](https://finstat.ai/docs) · support@finstat.ai

The plugin files are under the [MIT license](LICENSE). The license doesn't cover the FinStat name or logo,
which belong to FINSTAT INC. The FinStat service has its own [terms](https://finstat.ai/terms).
