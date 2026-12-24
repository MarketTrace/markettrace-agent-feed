# Security Policy

## Reporting a vulnerability

Email **support@markettrace.ai** with details and reproduction steps.
Please do not open a public issue for security reports.

We aim to acknowledge reports on a best-effort basis and will keep you
updated on remediation. There is no paid bug-bounty program.

## Scope

- The hosted agent-feed endpoint: `https://api.markettrace.ai` (including
  `/mcp` and the OAuth resource-server metadata).
- The stdio front-door bridge in this repository (`mcp_server.py`).

The market-data tools are **read-only**. The alert tools (Pro) write only the
signed-in account's own alerts and webhook channels. `send_feedback` stores a
short note from the agent with the account's identifier. Nothing here can trade
or move funds. Authentication is OAuth (Stytch); the service never asks for
exchange API keys or wallet credentials.

Alert webhooks are sent only to `https` addresses that answered a signed
challenge, and each one carries an HMAC-SHA256 signature
(`X-MarketTrace-Signature`) under a secret shown once, when the channel is
connected.

## Out of scope

- Denial-of-service / volumetric testing against the hosted endpoint.
- Findings in third-party dependencies without a demonstrated impact on the
  service.
- The upstream exchange feeds (Binance, Bybit, OKX, Hyperliquid).

## Handling of your report

We do not publish reporter details without consent. If a fix affects users,
we will note it in the relevant release.
