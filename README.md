# ChainPulse Intelligence

**[Buy a transaction report for 0.015 USDC](#first-authorized-report)** · [Free historical preview](https://chainpulse-intelligence.risskit20.workers.dev/v1/preview/0x791d72adcb55d50d77970f28a6d60a488e85a82323582fcf4ad97015ed13153f) · [Current x402 catalog](https://chainpulse-intelligence.risskit20.workers.dev/.well-known/x402)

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


**Pricing update (Dec 28, 2026):** production Business AF v0.8.6 and ChainPulse v0.2.5 now have all ten advertised paid routes at or below 0.05 USDC. The current live quote is authoritative. PyPI and the official MCP Registry now have v0.1.1 publicly verified, including the new price pins. npm beta v0.1.1 is published and independently verified with the updated price pins. Install the beta or pin v0.1.1; the default latest tag remains at v0.1.0. No new paid settlement test after this pricing change. On Dec 31, Agent402 support confirmed its router can purchase all ten updated routes; the separate AgenticRouter price refresh is still pending. This is routing eligibility, not a sale or guarantee of traffic.

## Choose the right transaction API

- **Decode a Base transaction hash:** use `/v1/report` for one mined transaction ($0.015 USDC). Inspect reported status, sender/recipient, observed confirmations, receipt fee components and ERC20-style transfer events.
- **Batch blockchain transaction analysis:** use `/v1/batch` for two to five distinct mined Base hashes ($0.049 USDC); all must be available for a report. This is a limited paid beta, not an asset safety, identity or finality guarantee.
- **Verify a USDC transfer against an expected financial ledger entry:** use [ReceiptVerify AF](https://github.com/businessafservices-sys/business-af-agent-utilities) instead. It matches finalized native USDC transfer evidence on Base against expected payer, recipient and amount.

## Machine-readable marketplace discovery

[Agent402 seller index](https://agent402.tools/api/index?seller=chainpulse-intelligence.risskit20.workers.dev) lists both paid routes. On Dec 31, 2026, Agent402 support confirmed both routes are purchasable at the updated prices (report 0.015 USDC and batch 0.049 USDC). Its `settlement_required` status refers to proven-seller qualification, not a purchase blocker. Check the live verdict; indexing and eligibility are not customer adoption, endorsement or a sales guarantee.

## Start without spending

**New: [free workflow readiness and cost planner](https://github.com/businessafservices-sys/business-af-agent-utilities/tree/main/integration-kit#workflow-readiness-and-exact-cost-planning-new-no-spend).** Node.js 20+, no dependencies, wallet or payment. Estimate exact atomic USDC batch costs and optionally check current ReceiptVerify reference/provider agreement and ChainPulse head with conservative holds and bounded retries. Source and offline tests are public; this is not a live-settlement guarantee.

```sh
curl https://chainpulse-intelligence.risskit20.workers.dev/v1/head
```

Check the free preview for the transaction before purchasing. POST `/v1/report` with a JSON object containing `hash`, or `/v1/batch` with a JSON `hashes` array. Consult OpenAPI for the exact input schema. An unsigned POST returns the payment quote; inspect it and use an authorized x402 client with the quoted spend cap. If settlement is pending, retry the identical signed request; never blindly sign a replacement. Reports include receipt status, observed confirmations, fee components, and ERC-20-style transfer events. They do not guarantee finality, identity, asset safety, or trading outcomes.

## First authorized report

This optional Bash example uses a fixed public historical hash. It requires Node/npm and an explicitly funded, authorized AgentCash wallet. First inspect the input contract; the second command can spend up to 0.015 USDC and should only be run with approval. No automatic retry after an uncertain result.

```bash
# Free: inspect route requirements
npx agentcash@latest check https://chainpulse-intelligence.risskit20.workers.dev/v1/report
# Optional paid call: only after authorizing the quoted Base USDC amount
npx agentcash@latest fetch https://chainpulse-intelligence.risskit20.workers.dev/v1/report \
  -m POST -b '{"hash":"0x791d72adcb55d50d77970f28a6d60a488e85a82323582fcf4ad97015ed13153f"}' \
  --payment-protocol x402 --payment-network base --max-amount 0.015
```

Check the returned result and separate payment receipt. Keep the transaction being investigated distinct from the x402 fee settlement transaction. If uncertain, reconcile the original authorization rather than signing a new one.

Questions: businessaf.services@gmail.com. This repository contains public integration documentation, not the proprietary server implementation.

## Developer SDKs and MCP

[Shared Python, JavaScript and no-spend MCP integration kit](https://github.com/businessafservices-sys/business-af-agent-utilities/tree/main/integration-kit) — including free ChainPulse head/preview, unsigned quotes, and explicit payment safeguards.

For payment workflow developers, [the new offline transfer-versus-invoice example](https://github.com/businessafservices-sys/business-af-agent-utilities/blob/main/integration-kit/examples/receipt-invoice-status.mjs) shows how to separate finalized ReceiptVerify evidence from an authoritative order link and hold duplicates. It is synthetic and no-spend; ChainPulse reports alone do not establish invoice payment.

## Public developer distribution — v0.1.1 Python/MCP/npm beta

- [Python SDK on PyPI](https://pypi.org/project/businessaf-agent-sdk/0.1.1/) — `python -m pip install businessaf-agent-sdk==0.1.1`
- [JavaScript SDK on npm](https://www.npmjs.com/package/businessaf-agent-sdk/v/0.1.1) — `npm install businessaf-agent-sdk@0.1.1` (or `@beta`). Default `latest` remains 0.1.0. Keep the payment safeguards enabled.
- [Official MCP Registry listing](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.businessafservices-sys%2Fbusinessaf-agent-sdk) — `io.github.businessafservices-sys/businessaf-agent-sdk`, active/latest v0.1.1; local stdio, free-only tools.
- [MCPRush directory listing](https://mcprush.com/businessafservices-sys/business-af-and-chainpulse-no-spend-mcp) — independently imported local, no-spend MCP server v0.1.1 (refresh confirmed by MCPRush Dec 31); listing is unclaimed. Directory scanner results are not a security audit or endorsement.

- [Agents Index](https://agentsindex.org/agents/io-github-businessafservices-sys-businessaf-agent-sdk/) — free, reviewed local MCP listing v0.1.1; ownership badge pending. No hosted wallet or payment access.

- [M8ven Trust Index](https://m8ven.ai/mcp/businessafservices-sys/business-af-agent-utilities) — the shared source repository is a Verified Publisher as of Dec 26, 2026. Grade B (Emerging), upgraded from Grade C; no concerning findings in the Dec 27 source snapshot at commit 287e58d. This is a repository ownership check and source snapshot, not certification of an installed package. Explicit safety annotations for all eight MCP tools are included in the published Python/MCP v0.1.1 release.

The shared SDK covers both APIs. It does not sign transactions or automatically spend; paid submissions require an external authorized signer and an explicit cap. The MCP server exposes free tools and unsigned quotes only. Public registry availability is not an endorsement, hosted MCP service, customer adoption, or production SLA.



**Release evidence (December 28, 2026, Arizona):** [PyPI trusted publishing](https://github.com/businessafservices-sys/business-af-agent-utilities/actions/runs/52435237787) and [MCP OIDC publishing](https://github.com/businessafservices-sys/business-af-agent-utilities/actions/runs/52435488926) succeeded. The new PyPI version has provenance for both release files; the official registry reports v0.1.1 active/latest. Source tests: 15 JavaScript, 8 Python/MCP, including all current quote pins and stale-price rejection. No paid calls were made. On December 30, 2026 (Arizona), npm v0.1.1 beta was published; public SHA-512 matched the tested archive and all 15 tests passed after a clean public install. No paid calls.
