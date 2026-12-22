# ChainPulse Intelligence

Pay-per-request Base transaction intelligence for AI agents, automation workflows and developers. Designed for programmatic transaction reporting and batch analysis.

- **Live service:** https://chainpulse-intelligence.risskit20.workers.dev/
- **Payment:** x402, USDC on Base (mainnet)
- **Status:** public pilot; independent paid settlement verification is pending.
- **Business contact:** businessaf.services@gmail.com

## Available report pricing

| Service | Advertised price |
| --- | --- |
| Individual transaction report | 0.02 USDC |
| Batch report | 0.075 USDC |

The individual report route is `GET /v1/report/{transaction_hash}`. Consult live documentation for supported inputs, batch request format and current quotes.

## Integration workflow

1. Visit the service homepage to inspect the current API contract and preview options.
2. Request the report for the relevant Base transaction hash without payment to obtain the HTTP 402 challenge.
3. Inspect the payment requirements. Use an x402-compatible client and pay only within the user-authorized budget.
4. Evaluate the returned report alongside source evidence and any uncertainty or unavailability.

Avoid blind payment retries. Confirm settlement before purchasing again. Never share private keys, seed phrases or payment credentials with the service. Reports are informational and do not guarantee transaction safety, identity or investment outcomes.

## Feedback

Open an issue for integration questions or email businessaf.services@gmail.com. Include the endpoint, a public transaction hash if appropriate, and a redacted response. Do not include wallet secrets.

This repository contains public integration documentation, not the proprietary server implementation.
