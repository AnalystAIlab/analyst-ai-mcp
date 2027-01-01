# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in the `analyst.ai` MCP metadata, CLI bridge (`@analyst-ai/cli`), or hosted MCP endpoint (`https://analyze.analyst.ai/mcp/auth`), please email **info@analyst.ai** with reproduction details. We aim to acknowledge reports within 2 business days.

## Security Boundaries

- **Zero source-code upload:** Remote MCP scans interact with live web apps and submitted Android `.apk` builds externally through cloud browsers and test devices.
- **No repo secrets required:** The hosted MCP endpoint uses OAuth 2.1 or scoped user API keys created at `https://analyze.analyst.ai/app/settings`.
- **Scoped test sessions:** Optional behind-login checks accept only cookies for the tested product origin. Never share real customer passwords or production admin credentials.
- **Read-only local metadata:** This repository contains documentation, icons, and registry manifests only — no executable server code or embedded secrets.
