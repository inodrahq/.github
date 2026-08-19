<img width="1280" height="640" alt="ASSETS!github-social-1280" src="https://github.com/user-attachments/assets/3a4abc16-fbd7-4e74-8d32-231f0f5e010d" />

# Inodra

**The full-stack Sui data layer — gRPC, GraphQL, JSON-RPC compatibility, Warp streaming, webhooks, dedicated nodes, and full archival history behind one API key.**

Inodra is Sui-native RPC and data infrastructure, live on mainnet and testnet since January 2026. Every gateway is backed by live Sui nodes plus archival storage covering every checkpoint, transaction, and object version since genesis.

## What we serve

| | |
|---|---|
| **gRPC** | Sui's native interface — live + archival behind one endpoint, streaming included |
| **GraphQL** | Full Sui RPC schema with flexible queries over complete chain history |
| **JSON-RPC** | Drop-in fullnode replacement that keeps working beyond Sui's July 31, 2026 shutdown |
| **Warp** | Real-time events, transactions, and object changes over WebSocket/SSE |
| **Webhooks** | Filtered event delivery with retries, HMAC signatures, and delivery logs |

## Open source

- [`go-sui-sdk`](https://github.com/inodrahq/go-sui-sdk) — gRPC-native Go SDK, all six signature schemes, auto-resolving transaction builder
- [`php-sui-sdk`](https://github.com/inodrahq/php-sui-sdk) — PHP SDK with dual gRPC/JSON-RPC transport ([Packagist](https://packagist.org/packages/inodrahq/sui-sdk))
- [`go-bcs`](https://github.com/inodrahq/go-bcs) — type-safe BCS for Go using generics, zero dependencies
- [`php-bcs`](https://github.com/inodrahq/php-bcs) — BCS for PHP ([Packagist](https://packagist.org/packages/inodrahq/bcs))

## Get started

Free tier: 1M credits/month, no credit card. → [inodra.com](https://inodra.com) · [Docs](https://docs.inodra.com) · [Discord](https://dc.gg/inodra) · [X](https://x.com/InodraHQ)
