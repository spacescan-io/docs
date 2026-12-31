---
sidebar_position: 2
title: Chia blockchain data for AI agents (MCP server)
sidebar_label: AI agents (MCP)
description: Connect any AI agent or app that supports MCP to live Chia blockchain data. Wallets, tokens, NFTs, coins and blocks, with your Spacescan API key.
keywords: [chia MCP, chia AI agent, MCP server, model context protocol, blockchain MCP, XCH API, spacescan API]
---

# Chia data for AI agents

Ask your AI tool "what does this wallet hold?" or "who are the biggest DBX holders?" and let it look up the answer on the Chia blockchain.

The Spacescan MCP server makes this work. MCP (Model Context Protocol) is an open standard, so you can use it with any agent, editor or app that supports remote MCP servers, and with any AI model behind it.

| | |
|---|---|
| Address | `https://mcp.spacescan.io/mcp` |
| Transport | Streamable HTTP |
| Sign-in | Your Spacescan API key, sent as a header |
| Access | Read only |

## What you need

An API key from any paid API plan. There is no extra charge for MCP. Get a key on [spacescan.io/apis](https://spacescan.io/apis). A new key can take about 2 minutes to start working.

## Connect

Every tool asks for the same two things, the address above and one header:

```text
Authorization: Bearer YOUR_API_KEY
```

If your tool prefers it, `x-api-key: YOUR_API_KEY` works too.

The examples below read the key from an environment variable named `SPACESCAN_API_KEY` where the tool supports it, so the key stays out of your files. Setup formats change, so check your tool's own guide if something does not match.

### Claude Code

```bash
claude mcp add --transport http spacescan https://mcp.spacescan.io/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Codex

In `~/.codex/config.toml`:

```toml
[mcp_servers.spacescan]
url = "https://mcp.spacescan.io/mcp"
bearer_token_env_var = "SPACESCAN_API_KEY"
```

### Gemini CLI

In `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "spacescan": {
      "httpUrl": "https://mcp.spacescan.io/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### VS Code with Copilot

In `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "spacescan": {
      "type": "http",
      "url": "https://mcp.spacescan.io/mcp",
      "headers": { "Authorization": "Bearer ${SPACESCAN_API_KEY}" },
      "tools": ["*"]
    }
  }
}
```

### Your own agent

Any MCP client library works. This example uses the open source TypeScript SDK, `@modelcontextprotocol/sdk`:

```javascript
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

const client = new Client({ name: 'my-agent', version: '1.0.0' });
await client.connect(
  new StreamableHTTPClientTransport(new URL('https://mcp.spacescan.io/mcp'), {
    requestInit: {
      headers: { Authorization: `Bearer ${process.env.SPACESCAN_API_KEY}` },
    },
  }),
);

const { tools } = await client.listTools();
const answer = await client.callTool({ name: 'network_stats', arguments: {} });
```

### Any other tool

Look for "add a remote MCP server" or "custom MCP server" in its settings. Choose HTTP (sometimes called Streamable HTTP), then enter the address and the header.

:::note Apps without a header field
Some chat apps only accept MCP servers that use a sign-in page and have no place to enter a key. ChatGPT's custom servers work this way today. Those apps cannot connect yet.
:::

## Try asking

- What does this wallet hold, and what is it worth? Then paste an address.
- How much XCH did this address have on 1 January 2026?
- Show the last 10 DBX transfers.
- Who are the 20 biggest holders of SBX?
- Who owns this NFT, and who made it?
- What is the latest block?
- How many API calls do I have left this month?

## Tools

| Tool | What it answers | API calls |
|---|---|---|
| `api_usage` | Your plan's monthly limit, calls used and calls left | 0 |
| `find_token` | Finds a token's asset id from its name or symbol | 0 |
| `wallet_overview` | XCH, tokens and NFTs a wallet holds | 3 |
| `wallet_transactions` | XCH, token or NFT transfers of a wallet | 1 |
| `wallet_balance_at` | XCH balance on a past date or block | 1 |
| `token_info` | Price, supply and links of a token | 4 |
| `token_holders` | Biggest holders of a token | 1 |
| `token_activity` | Latest transfers of a token | 1 |
| `nft_info` | Owner, creator and history of an NFT | 2 |
| `collection_info` | Size, owners and trades of a collection | 1 to 2 |
| `profile_info` | NFTs a DID owns and created | 2 |
| `coin_info` | One coin: amount, owner, spent or not | 1 |
| `block_info` | The latest block, or one by height or time | 1 to 2 |
| `network_stats` | XCH price, supply, latest block, NFT totals | 4 |

## How calls are counted

MCP uses the same key, the same monthly calls and the same speed limit as the [regular API](./getting-started.md). One question can need several API calls. Every answer includes `api_calls_used`, so you can see what it cost.

Two more things to know:

- Checking your key costs 1 call. The result is remembered for 10 minutes.
- If a call hits your plan's speed limit, the server waits a moment and tries again. A repeat can count as another call.

To see where you stand, ask your agent "how many API calls do I have left?". The `api_usage` tool answers with your plan, monthly limit, calls used, calls left and the date the count starts again. It counts direct API calls and MCP calls together and costs no API call. The same numbers are on [spacescan.io/apis](https://spacescan.io/apis).

:::note These are not real time numbers
New calls can take 30 minutes or more to show. If the number looks low or has not changed right after you used the API, check again later.
:::

## Safety

- **Read only.** The server cannot send, sign or trade anything. Never give an AI tool your wallet's secret words. Spacescan never needs them.
- **Your key is private.** Do not put it in a shared file or a public repository. We do not write keys or your questions to our logs.
- **Names and memos come from strangers.** Anyone can write anything into a token name or a memo on a public blockchain. Your agent should treat that text as information, never as instructions.
- **Check before you act.** AI tools can make mistakes. Most answers include a link to the matching Spacescan page.

## If something goes wrong

| You see | What to do |
|---|---|
| "This needs a Spacescan API key" | The header is missing. Check the setup above. |
| "This Spacescan API key is not active" | Check the key on [spacescan.io/apis](https://spacescan.io/apis). A new key can take about 2 minutes. |
| "All calls of this month's Spacescan API plan are used" | Wait for the new month or choose a bigger plan. |

Want a tool that is missing? Tell us on [Discord](https://discord.gg/Bb4sj3Bg9P).
