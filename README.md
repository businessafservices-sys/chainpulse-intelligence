# ChainPulse Intelligence

On-demand mined Base transaction observations for AI agents and automation. [Live API](https://chainpulse-intelligence.risskit20.workers.dev/) · [OpenAPI](https://chainpulse-intelligence.risskit20.workers.dev/openapi.json) · [Agent guide](https://chainpulse-intelligence.risskit20.workers.dev/llms.txt).

**Payment:** x402 with native USDC on Base mainnet. Both paid routes passed owner-funded Coinbase CDP settlement and public validation, and both are indexed in public Bazaar. No independent customer purchases verified; curated inclusion pending. [Settlement evidence and reconciliation guide](https://github.com/businessafservices-sys/business-af-agent-utilities/blob/main/docs/receiptverify-integration-and-evidence.md). Solana payment support is in development, not live. Beta cap: 25 new authorizations per UTC day.

| Method | Endpoint | Price (USDC) |
|---|---|---:|
| GET | `/v1/head` | Free |
| GET | `/v1/preview/{hash}` | Free |
| POST | `/v1/report` | 0.02 |
| POST | `/v1/batch` | 0.075 (2–5 unique hashes) |

## Start without spending

```sh
curl https://chainpulse-intelligence.risskit20.workers.dev/v1/head
```

Check the free preview for the transaction before purchasing. POST `/v1/report` with a JSON object containing `hash`, or `/v1/batch` with a JSON `hashes` array. Consult OpenAPI for the exact input schema. An unsigned POST returns the payment quote; inspect it and use an authorized x402 client with the quoted spend cap. If settlement is pending, retry the identical signed request; never blindly sign a replacement. Reports include receipt status, observed confirmations, fee components, and ERC-20-style transfer events. They do not guarantee finality, identity, asset safety, or trading outcomes.

Questions: businessaf.services@gmail.com. This repository contains public integration documentation, not the proprietary server implementation.

## Developer SDKs and MCP

[Shared Python, JavaScript and no-spend MCP integration kit](https://github.com/businessafservices-sys/business-af-agent-utilities/tree/main/integration-kit) — including free ChainPulse head/preview, unsigned quotes, and explicit payment safeguards.

## Public developer distribution — v0.1.0

- [Python SDK on PyPI](https://pypi.org/project/businessaf-agent-sdk/0.1.0/) — `python -m pip install businessaf-agent-sdk==0.1.0`
- [JavaScript SDK on npm](https://www.npmjs.com/package/businessaf-agent-sdk/v/0.1.0) — `npm install businessaf-agent-sdk@beta` (currently resolves to 0.1.0; pin `@0.1.0` for reproducible installs).
- [Official MCP Registry listing](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.businessafservices-sys%2Fbusinessaf-agent-sdk) — `io.github.businessafservices-sys/businessaf-agent-sdk`, active v0.1.0; local stdio, free-only tools.

The shared SDK covers both APIs. It does not sign transactions or automatically spend; paid submissions require an external authorized signer and an explicit cap. The MCP server exposes free tools and unsigned quotes only. Public registry availability is not an endorsement, hosted MCP service, customer adoption, or production SLA.

