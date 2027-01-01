# Installing analyst.ai MCP Server

This file gives coding agents (including Cline, Claude Code, Codex, Cursor, Windsurf, and OpenCode) exact, deterministic instructions to connect the **analyst.ai** MCP server.

## Option 1 — Remote Streamable HTTP (Recommended for Live URLs)

Connect to the authenticated remote MCP server at `https://analyze.analyst.ai/mcp/auth`:

### Cline CLI

```bash
cline mcp install analyst-ai --transport http https://analyze.analyst.ai/mcp/auth
```

### Standard MCP JSON Configuration (`cline_mcp_settings.json`, `.mcp.json`, etc.)

```json
{
  "mcpServers": {
    "analyst-ai": {
      "type": "streamableHttp",
      "url": "https://analyze.analyst.ai/mcp/auth"
    }
  }
}
```

### Authentication

- **OAuth 2.1 (Recommended):** Open `/mcp` in your coding agent, select `analyst-ai`, and approve access on `analyst.ai` in your browser.
- **Bearer API Key (Optional / CI):** Create a key in `https://analyze.analyst.ai/app/settings` under **Coding tools**, set `ANALYST_AI_KEY` in your environment, and pass `"headers": { "Authorization": "Bearer ${ANALYST_AI_KEY}" }`.
- **Guest Exploration (No Account):** Connect `https://analyze.analyst.ai/mcp` to inspect public sample reports before signing up.

## Option 2 — Local Stdio Bridge (`localhost` and Android `.apk` Builds)

Use the published npm CLI when testing local dev servers or Android `.apk` files:

```bash
npx -y @analyst-ai/cli@latest mcp
```

Standard stdio JSON config:

```json
{
  "mcpServers": {
    "analyst-ai-local": {
      "command": "npx",
      "args": ["-y", "@analyst-ai/cli@latest", "mcp"]
    }
  }
}
```

Or run the guided workstation setup once:

```bash
npx -y @analyst-ai/cli@latest setup
```

## Available MCP Tools (Authenticated Account)

- `list_products` — List tested products, versions, and open/fixed counts.
- `get_analysis` — Retrieve a prioritized report (`P0` / `P1` / `P2`).
- `list_issues` / `get_issue` / `next_issue` — Read individual bug evidence, screenshots, and fix briefs.
- `analyze` — Start an outside-the-repo live QA check on a web URL or build.
- `check_again` — Re-verify fixed flows after patching.
- `save_product_memory` / `set_aside` — Persist intentional product rules so future checks respect them.
- `manage_product_session` — Store a scoped session cookie state for behind-login checks.

## Verification

1. After connecting, confirm the server responds and lists tools including `list_products` and `get_analysis`.
2. Full agent skill guide: `https://analyze.analyst.ai/mcp/skill.md`
3. Setup docs by editor: `https://analyst.ai/agents/`
4. Benchmarks & methodology: `https://analyst.ai/benchmarks/`
