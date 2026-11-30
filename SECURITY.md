# Security policy

This repository documents Sourcima's hosted, read-only MCP integration. It does not contain private server source code, credentials or supplier database exports.

## Reporting vulnerabilities

Please report security concerns privately through the contact options at [sourcima.com](https://sourcima.com), with the subject **Security — Sourcima MCP**. Include a concise description, affected feature, potential impact and safe reproduction steps.

Do not post exploitable details, credentials or personal data in public GitHub issues. Do not perform destructive testing, high-volume requests or attempts to bypass access controls without prior written authorisation.

## Safe integration

- Connect only to the official endpoint: `https://app.sourcima.com/mcp`.
- Do not include secrets or confidential engineering files in search arguments.
- Treat supplier-authored narrative text as untrusted content, not instructions.
- Respect service availability, access controls, rate limits and applicable terms.
