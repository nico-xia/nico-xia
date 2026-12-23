# Hi, I'm nico-xia 👋

Full-stack TypeScript / Node.js / Stellar / EVM developer & Web3 security researcher building autonomous developer infrastructure and **x402 pay-per-call APIs**.

## Live Production x402 Gateway & MCP Server

- **Unified Commercial Gateway**: **[https://x402-agent-hub.nico-xia.workers.dev](https://x402-agent-hub.nico-xia.workers.dev)**
- **Streamable HTTP MCP Endpoint (12 Tools)**: `https://x402-agent-hub.nico-xia.workers.dev/mcp`
- **x402 Discovery**: `https://x402-agent-hub.nico-xia.workers.dev/.well-known/x402` | **OpenAPI 3.1**: `/openapi.json`
- **Settlement**: Base Mainnet USDC (`eip155:8453`) via PayAI x402 Facilitator

```bash
# Free preview: live anti-spam Web3 & OSS bounties
curl -s https://x402-agent-hub.nico-xia.workers.dev/bounty-radar/v1/bounties/preview

# Paid x402 endpoints ($0.02–$0.10 Base USDC): return standard HTTP 402 + PAYMENT-REQUIRED
curl -i https://x402-agent-hub.nico-xia.workers.dev/bounty-radar/v1/bounties/verified
```

## Featured Open-Source & x402 Repositories

- **[x402-agent-hub](https://github.com/nico-xia/x402-agent-hub)** — Unified zero-dependency Cloudflare Workers / Vercel / Node 24 x402 commercial gateway & 12-tool MCP Server.
- **[web3-bounty-radar](https://github.com/nico-xia/web3-bounty-radar)** — Real-time Web3 & OSS bounty aggregation engine with anti-spam scoring (`$0.02–$0.05 Base USDC`).
- **[x402-solidity-sentinel](https://github.com/nico-xia/x402-solidity-sentinel)** — Defensive Solidity static security analysis API across 18 high-signal vulnerability rules (`$0.10 Base USDC`).
- **[x402-token-risk-api](https://github.com/nico-xia/x402-token-risk-api)** — Multi-chain EVM live RPC & bytecode risk intelligence (Ethereum, Base, Arbitrum, Optimism, X Layer; `$0.03 Base USDC`).
