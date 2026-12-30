# ChainPulse Intelligence

**[Run the no-wallet agent demo](https://github.com/businessafservices-sys/business-af-agent-utilities/blob/main/integration-kit/README.md#run-the-agent-demo)** · Six simulated payment exceptions and two optional free public lookups. No npm install. [Preview a mined Base transaction free](https://chainpulse-intelligence.risskit20.workers.dev/v1/preview/0x791d72adcb55d50d77970f28a6d60a488e85a82323582fcf4ad97015ed13153f)

Decode a mined Base blockchain transaction hash into structured transaction status, receipt gas fee components, observed confirmations and ERC20-style transfer events for AI agents and automation. [Live API](https://chainpulse-intelligence.risskit20.workers.dev/) · [OpenAPI](https://chainpulse-intelligence.risskit20.workers.dev/openapi.json) · [Agent guide](https://chainpulse-intelligence.risskit20.workers.dev/llms.txt).

**[Public trust and verification center](https://github.com/businessafservices-sys/business-af-agent-utilities/blob/main/docs/trust-and-verification.md)** — independently funded delivery records, free reproducible probes, developer verification, known service limits and outstanding enterprise assurance. No implied certification or partnership.

**Developer evaluation:** [Try the free five-minute receipt evidence challenge](https://github.com/businessafservices-sys/business-af-agent-utilities/issues/1) using ChainPulse's public mined transaction preview alongside ReceiptVerify's historical finalized reference. No wallet or purchase needed for the free exercise. Developers integrating Base USDC payments are invited to share feedback.

**Payment:** x402 with native USDC on Base mainnet. Both paid routes passed owner-funded Coinbase CDP settlement and public validation, and both are indexed in public Bazaar. One independent automated paid ChainPulse Report evaluation verified; no recurring commercial customer confirmed. Curated inclusion pending. [Settlement evidence and reconciliation guide](https://github.com/businessafservices-sys/business-af-agent-utilities/blob/main/docs/receiptverify-integration-and-evidence.md). Solana payment support is in development, not live. Beta cap: 100 new authorizations per UTC day, 700 per UTC month.

**Independent paid delivery:** On Dec 27, 2026, AgenticRouter purchased a report for 0.02 native Base USDC and marked the answer VALID. [Router paid check](https://agenticrouter.io/apis/chainpulse-validated-transaction-intelligence-report-256ce80752f9c6770d9c664b8459386538680a8ea46bc98f4d4f6eb96541105f) · [On-chain payment](https://basescan.org/tx/0xd0509818d709457e97b283684b3cc870bb58bb5550148fe9bed7e75c1c5b7d56). Its valid-check badge runs through Jan 10, 2027, subject to its live rules. [Seller catalog](https://agenticrouter.io/sellers/chainpulse-intelligence.risskit20.workers.dev) showed both routes listed and the report purchasable at the previous rates. On Dec 28 the batch was repriced to $0.049; marketplace refresh and routing eligibility remain to be confirmed. The check assesses response validity, not the correctness of all content. This third-party evaluation is not a contracted customer or repeat commercial use.

| Method | Endpoint | Price (USDC) |
|---|---|---:|
| GET | `/v1/head` | Free |
| GET | `/v1/preview/{hash}` | Free |
| POST | `/v1/report` | 0.015 |
| POST | `/v1/batch` | 0.049 (2–5 unique hashes) |


**Pricing update (Dec 28, 2026):** production Business AF v0.8.6 and ChainPulse v0.2.5 now have all ten advertised paid routes at or below 0.05 USDC. The current live quote is authoritative. PyPI and the official MCP Registry now have v0.1.1 publicly verified, including the new price pins. npm beta v0.1.0 still pins earlier prices and fails closed on changed routes; use updated GitHub JavaScript source until npm v0.1.1 is published. No new paid settlement test after this pricing change. Marketplace price refresh is pending.

## Choose the right transaction API

- **Decode a Base transaction hash:** use `/v1/report` for one mined transaction ($0.015 USDC). Inspect reported status, sender/recipient, observed confirmations, receipt fee components and ERC20-style transfer events.
- **Batch blockchain transaction analysis:** use `/v1/batch` for two to five distinct mined Base hashes ($0.049 USDC); all must be available for a report. This is a limited paid beta, not an asset safety, identity or finality guarantee.
- **Verify a USDC transfer against an expected financial ledger entry:** use [ReceiptVerify AF](https://github.com/businessafservices-sys/business-af-agent-utilities) instead. It matches finalized native USDC transfer evidence on Base against expected payer, recipient and amount.

## Machine-readable marketplace discovery

[Agent402 seller index](https://agent402.tools/api/index?seller=chainpulse-intelligence.risskit20.workers.dev) lists both paid routes. As a December 24, 2026 snapshot, the $0.02 report was callable through the introductory unproven routing lane; the $0.075 batch remained available to direct buyers but outside that lane. Check the live verdict; indexing and eligibility are not customer adoption, endorsement or a sales guarantee.

## Start without spending

**New: [free workflow readiness and cost planner](https://github.com/businessafservices-sys/business-af-agent-utilities/tree/main/integration-kit#workflow-readiness-and-exact-cost-planning-new-no-spend).** Node.js 20+, no dependencies, wallet or payment. Estimate exact atomic USDC batch costs and optionally check current ReceiptVerify reference/provider agreement and ChainPulse head with conservative holds and bounded retries. Source and offline tests are public; this is not a live-settlement guarantee.

```sh
curl https://chainpulse-intelligence.risskit20.workers.dev/v1/head
```

Check the free preview for the transaction before purchasing. POST `/v1/report` with a JSON object containing `hash`, or `/v1/batch` with a JSON `hashes` array. Consult OpenAPI for the exact input schema. An unsigned POST returns the payment quote; inspect it and use an authorized x402 client with the quoted spend cap. If settlement is pending, retry the identical signed request; never blindly sign a replacement. Reports include receipt status, observed confirmations, fee components, and ERC-20-style transfer events. They do not guarantee finality, identity, asset safety, or trading outcomes.

Questions: businessaf.services@gmail.com. This repository contains public integration documentation, not the proprietary server implementation.

## Developer SDKs and MCP

[Shared Python, JavaScript and no-spend MCP integration kit](https://github.com/businessafservices-sys/business-af-agent-utilities/tree/main/integration-kit) — including free ChainPulse head/preview, unsigned quotes, and explicit payment safeguards.

For payment workflow developers, [the new offline transfer-versus-invoice example](https://github.com/businessafservices-sys/business-af-agent-utilities/blob/main/integration-kit/examples/receipt-invoice-status.mjs) shows how to separate finalized ReceiptVerify evidence from an authoritative order link and hold duplicates. It is synthetic and no-spend; ChainPulse reports alone do not establish invoice payment.

## Public developer distribution — v0.1.1 Python/MCP; v0.1.0 npm beta

- [Python SDK on PyPI](https://pypi.org/project/businessaf-agent-sdk/0.1.1/) — `python -m pip install businessaf-agent-sdk==0.1.1`
- [JavaScript source with updated price checks](https://github.com/businessafservices-sys/business-af-agent-utilities/tree/main/integration-kit/javascript) — use this for current quotes. The [older npm beta 0.1.0](https://www.npmjs.com/package/businessaf-agent-sdk/v/0.1.0) rejects changed prices. Keep the safeguards enabled.
- [Official MCP Registry listing](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.businessafservices-sys%2Fbusinessaf-agent-sdk) — `io.github.businessafservices-sys/businessaf-agent-sdk`, active/latest v0.1.1; local stdio, free-only tools.
- [MCPRush directory listing](https://mcprush.com/businessafservices-sys/business-af-and-chainpulse-no-spend-mcp) — independently imported local, no-spend MCP server v0.1.0; listing is unclaimed. Directory scanner results are not a security audit or endorsement.

- [M8ven Trust Index](https://m8ven.ai/mcp/businessafservices-sys/business-af-agent-utilities) — the shared source repository is a Verified Publisher as of Dec 26, 2026. Grade B (Emerging), upgraded from Grade C; no concerning findings in the Dec 27 source snapshot at commit 287e58d. This is a repository ownership check and source snapshot, not certification of an installed package. Explicit safety annotations for all eight MCP tools are included in the published Python/MCP v0.1.1 release.

The shared SDK covers both APIs. It does not sign transactions or automatically spend; paid submissions require an external authorized signer and an explicit cap. The MCP server exposes free tools and unsigned quotes only. Public registry availability is not an endorsement, hosted MCP service, customer adoption, or production SLA.



**Release evidence (December 28, 2026, Arizona):** [PyPI trusted publishing](https://github.com/businessafservices-sys/business-af-agent-utilities/actions/runs/52435237787) and [MCP OIDC publishing](https://github.com/businessafservices-sys/business-af-agent-utilities/actions/runs/52435488926) succeeded. The new PyPI version has provenance for both release files; the official registry reports v0.1.1 active/latest. Source tests: 15 JavaScript, 8 Python/MCP, including all current quote pins and stale-price rejection. No paid calls were made. npm v0.1.1 beta publication remains pending; use source or Python in the meantime.
