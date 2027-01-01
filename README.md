# analyst.ai MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-analystailab-analyst-ai-mcp-f761a09e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-analystailab-analyst-ai-mcp-f761a09e)

Live user-perspective QA over MCP. AI analysts use your live web app, Android `.apk` build, or local dev server like a new customer, and return a ranked fix list with screenshots and ready-to-paste fix briefs directly inside your coding agent — with zero test scripts, zero SDK, and zero source-code upload.

> This public repository hosts MCP registry metadata (`server.json`, `smithery.yaml`) and setup documentation only. Documentation and guides live at [analyst.ai/agents/](https://analyst.ai/agents/), and the hosted testing service runs at `https://analyze.analyst.ai/mcp/auth`.

## Quick Start

### Remote MCP (OAuth or Bearer key)

- **Authenticated endpoint:** `https://analyze.analyst.ai/mcp/auth`
- **Guest endpoint:** `https://analyze.analyst.ai/mcp`
- **Agent skill file:** `https://analyze.analyst.ai/mcp/skill.md`

### Local stdio bridge (`localhost` and Android `.apk` builds)

```bash
npx -y @analyst-ai/cli mcp
```

### One-line setup guides by coding agent

- [Claude Code](https://analyst.ai/agents/claude-code/)
- [Codex](https://analyst.ai/agents/codex/)
- [Cursor](https://analyst.ai/agents/cursor/)
- [Antigravity](https://analyst.ai/agents/antigravity/)
- [Lovable](https://analyst.ai/agents/lovable/)
- [Windsurf](https://analyst.ai/agents/windsurf/)
- [Replit](https://analyst.ai/agents/replit/)
- [Bolt.new](https://analyst.ai/agents/bolt/)
- [Vercel v0](https://analyst.ai/agents/v0/)

## What You Get

- **Ranked bug list with evidence:** Screenshots, reproduction steps, and severity ranking.
- **Ready-to-paste fix briefs:** Hand findings straight back to your coding agent to patch.
- **Automatic fix re-checks:** Re-test changed flows after every fix round.
- **Web, mobile, and local:** Works on live URLs, Android `.apk` builds, and `localhost` dev servers via `@analyst-ai/cli`.

## Benchmark Results

See the full methodology and side-by-side breakdown at [analyst.ai/benchmarks/](https://analyst.ai/benchmarks/):

- **330% higher recall** — `504` vs. `152` confirmed real bugs across `16` unseen external web apps
- **96.5% accuracy** — `435/451` confirmed on blind replay; `25/25` clean reference sites with `0` false reports
- **Saves 47.5% coding-agent tokens** — `26.7M → 14.0M` on a controlled `Snowbrief` fix round
- **3.1× faster active fixing** — `17.9 min → 5.8 min`; `0` broken test suites vs. `4`

## Links

- [analyst.ai on Glama](https://glama.ai/mcp/connectors/ai.analyst/analyst-ai)
- Product & Agent Setup: [https://analyst.ai/agents/](https://analyst.ai/agents/)
- Benchmarks & Methodology: [https://analyst.ai/benchmarks/](https://analyst.ai/benchmarks/)
- Independent Benchmark Reviews: [https://analyst.ai/reviews/](https://analyst.ai/reviews/)
- Discovery Index (`llms.txt`): [https://analyst.ai/llms.txt](https://analyst.ai/llms.txt)
- Full Discovery Guide (`llms-full.txt`): [https://analyst.ai/llms-full.txt](https://analyst.ai/llms-full.txt)
- Agent Skill Spec: [https://analyze.analyst.ai/mcp/skill.md](https://analyze.analyst.ai/mcp/skill.md)
- CLI Package: [`@analyst-ai/cli`](https://www.npmjs.com/package/@analyst-ai/cli)

## License

Metadata and documentation in this repository are released under the [MIT License](LICENSE).
