# BiNodes BSC Risk MCP

[![BiNodes BSC Risk MCP connector](https://glama.ai/mcp/connectors/io.github.BInodes-official/bsc-risk/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.BInodes-official/bsc-risk)

**BSC token risk & on-chain evidence for AI agents — inspect before you buy.**

Hosted Streamable-HTTP MCP server: **`https://x402.binodes.com/mcp`**

- **61 tools** — same tool surface as the main BiNodes MCP server (`mcp.binodes.com`).
- **51 free tools** within IP hourly/daily budget; **10 GO tools** billed **per call via x402** (USDC on Base, or USDC/USDT on BSC) — prices: `get_wallet_profile` $0.02、`get_wallet_cluster` $0.02、`get_wallet_positions` $0.01、`get_wallet_trades` $0.01、`get_token_social_identity` $0.01、`get_token_news` $0.01、`get_token_social` $0.01、`create_deep_report` $0.1、`ask_token` $0.03、`get_token_rotation` $0.01 (precise price is always in the 402 response).
- **Free budget overflow**: after the free budget is exhausted, eligible free tools return a x402 402 payment requirement (default $0.005; `get_pre_buy_check` $0.02, `get_token_due_diligence` $0.02, `get_token_funding` $0.01, `create_quick_report` $0.01; user-private/write tools do not overflow).
- **Multi-chain-ready**: 59 tools accept an optional `chain` parameter (default `bsc`; `base` / `solana` are reserved values returning structured `unsupported_chain` until data support is wired). Data chain is independent from x402 payment networks (Base USDC or BSC USDC/USDT).
- **No signup, no API key** required for the remote MCP server.
- Read-only: this server never signs, broadcasts, or executes trades.
- Stateful tools (watchlist / alert rules / research report polling) are isolated per x402 caller identity (derived from client IP hash).

> This repository is the public documentation, discovery metadata and connector package for the hosted BiNodes BSC Risk MCP server. The production service runs at `https://x402.binodes.com`.

## Tools (61)

| Tool | Access | What it does |
| --- | --- | --- |
| `get_data_freshness` | Free | 各数据源的最新更新时间（判断数据新鲜度的第一步）。 |
| `get_token_overview` | Free | BSC 代币概览：身份、创建者、首池、最新价、5m/60m/24h 资金流、合约安全字段与流动性概览。 |
| `search_tokens` | Free | 按代币符号/名称/地址搜索。 |
| `binodes_get_guide` | Free | 读取服务端研究方法手册（调用成本 0 点，不扣额度）。 |
| `get_token_risk` | Free | 原子风险证据：池深、持仓集中度、买卖税、合约安全字段、LP 状态，可选链上卖出预演。 |
| `get_token_holders` | Free | 持仓集中度：前 10/前 50 占比、最大地址、池/销毁占比。 |
| `get_token_liquidity` | Free | 池深与储备：主力池、储备金额、LP 状态（能否一键撤池）。调用成本 1 点。 |
| `get_token_trades` | Free | 逐笔成交（最近 `minutes` 分钟，1—1440，默认 60；`limit` 默认 20）。调用成本 2 点。 |
| `get_token_buyers` | Free | 早期买家（含刷量剔除与样本闸；样本不足时不会给百分比）。`limit` 1—100，默认 20。调用成本 2 点。 |
| `get_token_chart` | Free | 价格与成交的时间序列；支持 1h→1m、6h→5m、24h→15m、168h→1h、720h→4h、2160h→1d；也可用 `interval` 明确指定桶宽。调用成本 2 点。 |
| `get_token_balance` | Free | 单币余额：链上 `balanceOf(wallet)` 实时读取（只读）。 |
| `get_token_pattern` | Free | 价格形态读数：六项测量 + 形态标签 + 0—100 分（只描述已发生的行为，不预测）。 |
| `get_token_timeline` | Free | 事件时间线（创建 / 首池 / 首次成交 / 大额动作），`limit` 默认 20、上限 50。调用成本 2 点。 |
| `get_gas_price` | Free | BSC 当前 Gas 与优先费三档建议（只读，不需要钱包）。调用成本 1 点。 |
| `get_hot_search` | Free | 按窗口内独立买家数或买入额的链上热度榜（候选不限新币）。调用成本 2 点。 |
| `get_heat_rank` | Free | 精选热榜（BSC 单链）：门槛筛选 → 0—100 打分 → 最多 10 名，不足不补。调用成本 5 点。 |
| `get_token_smart_money` | Free | 命中聪明钱榜的地址，以及它们在本币的表现。调用成本 2 点。 |
| `get_token_funding` | Free | 早期买家的资金来源：共同上游地址、资助钱包数、金额与时点、关系图边。调用成本 10 点。 |
| `get_wallet_profile` | $0.02 / call | 钱包画像：类型（EOA/合约）、活动区间、持仓与盈亏、最近交易、首笔入金、同上游地址。调用成本 5 点。 |
| `get_wallet_cluster` | $0.02 / call | 近期入金团簇：同一出资方给多个新地址打第一笔钱。调用成本 5 点。 |
| `get_new_token_radar` | Free | 新币/热点雷达：市场活跃度 + 原子风险 + 七维总评/覆盖度摘要 + 可执行补证建议。调用成本 2 点。 |
| `get_smart_money` | Free | 聪明钱榜。调用成本 2 点。 |
| `get_market_ranking` | Free | 市场排行榜：按窗口与指标排名（候选来自窗口内活跃代币，不是全市场）。调用成本 2 点。 |
| `get_token_top_traders` | Free | 某代币窗口内成交额最大的交易地址（不是持仓者/聪明钱榜）。调用成本 2 点。 |
| `get_signals` | Free | 规则型信号快照（按需拉取，不是推送订阅）。调用成本 2 点。 |
| `get_wallet_labels` | Free | 钱包标签与角色证据（标签、30 天盈亏榜成员、活动统计）。调用成本 1 点。 |
| `get_wallet_positions` | $0.01 / call | 钱包当前持仓：数量、成本、已实现/未实现盈亏、胜率。调用成本 2 点。 |
| `get_wallet_trades` | $0.01 / call | 钱包逐笔成交（1—168 小时，默认 24）：方向、数量、USD、已实现盈亏、倍数。`limit` 上限 100；返回 `rows_total/rows_limit/truncated/limit_requested`。调用成本 2 点。 |
| `get_dev_score` | Free | 开发者评分：CONDUCT（历史品行）+ POWER（历史项目表现），两轴不相加。调用成本 2 点。 |
| `get_wallet_score` | Free | 钱包评分：盈利能力(45) + 可跟单性(35) + 开发者信誉(20)。调用成本 2 点。 |
| `get_developer_history` | Free | 开发者/创建者的观测以来发币历史（只列观测窗口内确认上线的币）。调用成本 2 点。 |
| `get_launchpad_stats` | Free | 发射平台创建/毕业统计：`platform=fourmeme\|flap`，窗口按创建时间。调用成本 2 点。 |
| `get_migrated_tokens` | Free | 已迁移代币（内盘卖完 → 另建池，协议不限）。调用成本 5 点。 |
| `get_launchpad_tokens` | Free | 列出发射平台代币：`stage=all\|curve\|graduated`。调用成本 2 点。 |
| `get_token_curve_trades` | Free | FourMeme 曲线成交：包含链上事件记录与较早的历史还原数据。调用成本 2 点。 |
| `get_token_launch_history` | Free | 单币创建/首池证据链与创建者画像。调用成本 1 点。 |
| `get_token_social_identity` | $0.01 / call | 代币公开社媒入口与站外提及证据（含风险话术类别与来源）。调用成本 5 点。 |
| `get_token_news` | $0.01 / call | 代币新闻与网页：按需检索，返回来源 URL、标题、摘要与数据源。调用成本 5 点。 |
| `get_token_social` | $0.01 / call | 代币公开社媒提及（X/Telegram/Discord/Reddit 等公开页面），口径同 `get_token_news`。 |
| `create_quick_report` | Free | 受理一份简易报告（调用成本 10 点），返回 `job_id`；用 `get_research_report` 轮询。 |
| `create_deep_report` | $0.1 / call | 受理 AI 深度研判（调用成本 100 点，约 1—2 分钟），返回 `job_id`；用 `get_research_report` 轮询。游客与登录 Free 每天 2 次不扣点，超出后 Go 100 点/次。 |
| `get_research_report` | Free | 查询报告任务状态与结果（调用成本 0 点，轮询不重复扣费）。 |
| `ask_token` | $0.03 / call | 报告问数：只根据平台查询到的数据回答（Free 每天 3 次试用不扣点；超额 Go 10 点/次；x402 $0.03/次；不缓存）。 |
| `get_swap_quote` | Free | Pancake 只读报价：`side='buy'` 时 `amount` 是 BNB/USDT/USDC/BUSD 数量，`side='sell'` 时是代币数量。调用成本 1 点。 |
| `get_token_due_diligence` | Free | BSC 代币深度尽调：安全分/风险等级、维度扣分、未知封顶、覆盖率、机会分。调用成本 5 点。 |
| `get_chain_capabilities` | Free | 链支持矩阵：各链已接入的数据与能力、只读/异步/写工具清单及未开放项（先自检再提问）。调用成本 1 点。 |
| `watchlist_list` | Free | 列出当前调用方的自选清单（最多 100 个）；按调用方隔离。调用成本 1 点。 |
| `scan_watchlist_price_swing` | Free | 扫描当前调用方自选币的价格波动（按时间窗与阈值打标）。调用成本 2 点。 |
| `watchlist_add` | Free | 添加自选（token/wallet/creator）；可选分组。调用成本 1 点。 |
| `watchlist_remove` | Free | 移除自选（软删除）。调用成本 1 点。 |
| `alert_rule_list` | Free | 列出告警规则；按调用方隔离。调用成本 1 点。 |
| `alert_rule_create` | Free | 创建告警规则（价格/池深/大额成交/聪明钱/钱包成交）；投递需绑定 Telegram。调用成本 1 点。 |
| `alert_rule_update` | Free | 修改规则（只传要改的字段；空串/0 表示不改）。调用成本 1 点。 |
| `alert_rule_delete` | Free | 停用规则（软删除）。调用成本 1 点。 |
| `get_my_alerts` | Free | 最近告警投递记录（sent/failed/skipped）；未绑定 Telegram 为 skipped。调用成本 1 点。 |
| `get_token_exposure` | Free | 持仓敞口：一次卖出会砸多少、这个池子最多装得下多大仓位。调用成本 2 点。 |
| `get_token_dump_timing` | Free | 砸盘时序：峰值前买入、峰值后卖出的同一批地址，以及出逃速度。调用成本 2 点。 |
| `get_token_wash` | Free | 刷量 / 假成交识别：地址口径两项定级 + 金额口径五项（`amount` 块）。调用成本 2 点。 |
| `get_token_rotation` | $0.01 / call | 跨币轮转：这些成交是否来自同一批在多个币之间来回操作的地址。调用成本 2 点。 |
| `get_pre_buy_check` | Free | 买前风险体检（一键）：风险总评 + 七维明细。调用成本 10 点。 |
| `get_token_lifecycle` | Free | 标的生命周期阶段：未建池 / 曲线期 / 刚迁移 / 活跃 / 僵死。调用成本 1 点。 |

## Multi-chain entry & service metadata

- 59 of 61 tools accept an optional `chain` parameter (`enum: bsc/base/solana`, default `bsc`). Current data chain: **BSC only**; `base`/`solana` return structured `unsupported_chain` and never fall back to BSC data. `get_chain_capabilities` returns `supported_chains`, `planned_chains` and `payment_networks`.
- Every tool response includes `meta.service = {"name":"BiNodes","website":"https://www.binodes.com/"}` plus `meta.chain_key`, `meta.chain_id`, `meta.chain_caip2`, `meta.chain_supported`.
- HTTP responses carry `Link: <https://www.binodes.com/>; rel="service-doc"; title="BiNodes"` and `X-Service-Website: https://www.binodes.com/` (CORS-exposed). OpenAPI `info.externalDocs` points to the official website.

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

1. Call a GO tool (or an exhausted free tool) without payment. The server returns an x402 **PaymentRequired** response (inside the MCP tool result) listing accepted requirements:
   - **Base mainnet** (`eip155:8453`): USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (6 decimals, EIP-3009)
   - **BSC mainnet** (`eip155:56`): Binance-Peg USDC `0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d` or USDT `0x55d398326f99059fF775485246999027B3197955` (18 decimals, Permit2)
   - Recipient: `0x33794813c1E73d5DE77BF848b87b678C0194738e`
2. Retry the same tool call with an x402-compatible MCP client that signs the payment payload (or use the REST endpoints below with `PAYMENT-SIGNATURE`).
3. Payment is settled per call; no BiNodes account and no monthly credit consumption.

Using BSC Binance-Peg assets requires Permit2 (first use needs a one-time approval; the 402 response advertises `erc20ApprovalGasSponsoring` and clients must allow the spend).

### REST endpoints (all 61 tools)

Every MCP tool is also callable over plain HTTP JSON:

`POST https://x402.binodes.com/api/tools/<tool_name>`

- Free tools: HTTP 200 result envelope within free budget; overflow → HTTP 402 if eligible.
- GO tools: unpaid call → HTTP `402` with `Payment-Required` header (base64 x402 v2 JSON) and JSON body; retry with `PAYMENT-SIGNATURE` (or legacy `X-PAYMENT`) header → HTTP `200` + `PAYMENT-RESPONSE` header.
- Full machine-readable contract: [`openapi.json`](./openapi.json).

```bash
curl -sS https://x402.binodes.com/api/tools/get_chain_capabilities \
  -H 'content-type: application/json' -d '{"chain":"bsc"}'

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
| Official MCP Registry | `io.github.BInodes-official/bsc-risk` (v0.3.0) |
| x402scan | https://www.x402scan.com/server/e5bb0159-ce48-482e-9ccc-f18530999016 |
| PayAI Bazaar | https://facilitator.payai.network/discovery/resources?payTo=0x33794813c1E73d5DE77BF848b87b678C0194738e |
| Glama connector | https://glama.ai/mcp/connectors/io.github.BInodes-official/bsc-risk |

## Repository contents

- `server.json` — Official MCP Registry metadata (v0.3.0)
- `openapi.json` — REST/x402 OpenAPI contract for all 61 tools served at `/openapi.json`
- `llms.txt` / `server-card.json` — mirrored discovery documents (v0.3.0)
- `mcp.example.json` — MCP client configuration example
- `glama.json` — Glama maintainer metadata
- `LICENSE` — MIT (documentation/connector metadata)

## Disclaimer

BiNodes BSC Risk provides on-chain data and heuristic risk evidence only. It is **not** investment advice and does not guarantee that a token is safe or sellable. Always verify contract addresses independently.
