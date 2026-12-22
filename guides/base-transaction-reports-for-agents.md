# How AI agents can retrieve Base transaction reports on demand

ChainPulse Intelligence is an x402 public pilot for structured cryptocurrency transaction reports. It is intended for agents that already know a Base transaction hash and want an on-demand report rather than managing a new data subscription.

| Report | Advertised price |
| --- | ---: |
| Individual transaction | 0.02 USDC |
| Batch report | 0.075 USDC |

## Request a report

Use GET /v1/report/{transaction_hash}. Start without a payment signature:

```bash
curl -i 'https://chainpulse-intelligence.risskit20.workers.dev/v1/report/0x4e6bde507046c4ef34f02d10bb11e7a27cb495cb9902062a66a11ee010f3d012'
```

This example requests a public historical transaction and does not authorize payment. Inspect the HTTP 402 challenge. An authorized x402 client can then pay on Base with USDC and retry according to the live contract.

For a batch report, consult the [live service documentation](https://chainpulse-intelligence.risskit20.workers.dev/) for its current request format and limits. Do not assume a batch size.

## Choose the right data source

| Need | Prefer |
| --- | --- |
| Raw transaction or block details | Base RPC or an explorer |
| On-demand transaction reporting paid per request | ChainPulse pilot |
| Continuous monitoring, attribution or multichain analysis | A specialized data provider |
| Confirm a particular payment against an invoice | A reconciliation workflow with expected payer, recipient and amount |

Validate response evidence before relying on it. Never interpret an unavailable result as evidence of safety. Do not share keys, sign transactions outside approved spend limits, or treat this as investment advice.

Independent paid settlement verification is pending. [Live API](https://chainpulse-intelligence.risskit20.workers.dev/) · [Integration overview](../README.md).
