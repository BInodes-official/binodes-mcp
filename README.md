# BiNodes BSC Risk MCP

[![BiNodes BSC Risk MCP connector](https://glama.ai/mcp/connectors/io.github.BInodes-official/bsc-risk/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.BInodes-official/bsc-risk)

**BSC token risk & on-chain evidence for AI agents — inspect before you buy.**

Hosted Streamable-HTTP MCP server: **`https://x402.binodes.com/mcp`**

- **No signup, no API key** for the remote MCP server.
- **Free** `get_pre_buy_check` (anonymous, rate limited).
- Paid evidence tools are billed **per call via x402** (USDC on Base, or USDC/USDT on BSC) — currently **$0.005 per call**.
- Read-only: this server never signs, broadcasts, or executes trades.

> This repository is the public documentation, discovery metadata and connector package for the hosted BiNodes BSC Risk MCP server. The production service runs at `https://x402.binodes.com`.

## Tools

| Tool | Price | What it answers |
| --- | --- | --- |
| `get_pre_buy_check` | **Free** (IP rate limited) | Seven-dimension BSC token pre-buy risk verdict: exit, liquidity, LP, creator, chip/holder structure, trade authenticity, contract permissions — with evidence, key facts, data limits and `agent_summary`. |
| `get_token_rotation` | **$0.005 / call** (x402) | Cross-token rotation / wash-trading detection: same capital moving across multiple tokens. Returns `level` (`high`/`medium`/`low`/`insufficient`), flags, metrics and `window_used`. |
| `get_wallet_profile` | **$0.005 / call** (x402) | BSC wallet profile: address type, active window, holdings/PnL, recent trades, first funding and common-funder clues. |

**Evidence discipline:** `unknown`, `insufficient` or `null` is **not** a pass; low risk does not mean no loss; results are not investment advice.

## Connect (MCP)

### Claude Code

```bash
claude mcp add --transport http binodes-bsc-risk https://x402.binodes.com/mcp
```

### Generic `mcp.json` / Cursor / VS Code

```json
{
  "mcpServers": {
    "binodes-bsc-risk": {
      "type": "http",
      "url": "https://x402.binodes.com/mcp"
    }
  }
}
```

See [`mcp.example.json`](./mcp.example.json) for a copyable config.

### Calling paid tools (x402 v2)

1. Call a paid tool without payment. The server returns an x402 **PaymentRequired** response (inside the MCP tool result) listing accepted requirements:
   - **Base mainnet** (`eip155:8453`): USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (6 decimals, EIP-3009)
   - **BSC mainnet** (`eip155:56`): Binance-Peg USDC `0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d` or USDT `0x55d398326f99059fF775485246999027B3197955` (18 decimals, Permit2)
   - Recipient: `0x33794813c1E73d5DE77BF848b87b678C0194738e`
2. Retry the same tool call with an x402-compatible MCP client that signs the payment payload (or use the REST endpoints below with `PAYMENT-SIGNATURE`).
3. Payment is settled per call; no BiNodes account and no monthly credit consumption.

Using BSC Binance-Peg assets requires Permit2 (first use needs a one-time approval; the 402 response advertises `erc20ApprovalGasSponsoring` and clients must allow the spend).

### REST endpoints (same tools, HTTP 402)

For agents/clients that prefer plain HTTP JSON:

| Endpoint (`POST`) | Price | Body |
| --- | --- | --- |
| `/api/tools/get_pre_buy_check` | Free | `{"token_addr":"0x…","lang":"zh\|en"}` |
| `/api/tools/get_token_rotation` | $0.005 | `{"token_addr":"0x…","window_minutes":240}` |
| `/api/tools/get_wallet_profile` | $0.005 | `{"wallet_addr":"0x…"}` |

Unpaid call → HTTP `402` with `Payment-Required` header (base64 x402 v2 JSON) and JSON body. Pay → retry with `PAYMENT-SIGNATURE` (or legacy `X-PAYMENT`) header; success returns `200` plus `PAYMENT-RESPONSE` header. Full machine-readable contract: [`openapi.json`](./openapi.json).

```bash
curl -sS https://x402.binodes.com/api/tools/get_pre_buy_check \
  -H 'content-type: application/json' \
  -d '{"token_addr":"0x0E09FaBB73Bd3Ade0a17ECC321Fd13a19e81cE82","lang":"zh"}'
```

## Discovery & directories

| Surface | URL |
| --- | --- |
| MCP endpoint (Streamable HTTP) | `https://x402.binodes.com/mcp` |
| Health | `https://x402.binodes.com/health` |
| LLM guide | https://x402.binodes.com/llms.txt |
| OpenAPI (x402scan / AgentCash) | https://x402.binodes.com/openapi.json |
| MCP Server Card (SEP-2127) | https://x402.binodes.com/mcp/server-card |
| AI Catalog | https://x402.binodes.com/.well-known/ai-catalog.json |
| x402 manifest | https://x402.binodes.com/.well-known/x402 |
| Official MCP Registry | `io.github.BInodes-official/bsc-risk` (v0.1.0) |
| x402scan | https://www.x402scan.com/server/e5bb0159-ce48-482e-9ccc-f18530999016 |
| PayAI Bazaar | https://facilitator.payai.network/discovery/resources?payTo=0x33794813c1E73d5DE77BF848b87b678C0194738e |
| Glama connector | https://glama.ai/mcp/connectors/io.github.BInodes-official/bsc-risk |

## Repository contents

- `server.json` — Official MCP Registry metadata
- `openapi.json` — REST/x402 OpenAPI contract served at `/openapi.json`
- `llms.txt` / `server-card.json` — mirrored discovery documents
- `mcp.example.json` — MCP client configuration example
- `glama.json` — Glama maintainer metadata
- `LICENSE` — MIT (documentation/connector metadata)

## Disclaimer

BiNodes BSC Risk provides on-chain data and heuristic risk evidence only. It is **not** investment advice and does not guarantee that a token is safe or sellable. Always verify contract addresses independently.
