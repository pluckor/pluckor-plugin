# Pluckor — agent plugin & skills

Distribution hub for [**Pluckor**](https://www.npmjs.com/package/pluckor): a real
Chrome an AI agent can drive (navigate, read rendered HTML, run JS, click, type,
scroll) to extract data from sites that block headless/Playwright — including
Cloudflare-protected pages. This repo is a **Claude Code plugin/marketplace** and
also carries the **usage skill** in Cursor's and Codex's skill locations.

Requires **Node ≥ 20.11**; the first tool call downloads Chrome for Testing.

## Claude Code — one step

```text
/plugin marketplace add pluckor/pluckor-plugin
/plugin install pluckor@pluckor
```

Registers the `pluckor` MCP server (`npx -y pluckor mcp`) **and** the skill.

## Cursor

1. **MCP** — add to `~/.cursor/mcp.json` (or `.cursor/mcp.json`):
   ```json
   { "mcpServers": { "pluckor": { "command": "npx", "args": ["-y", "pluckor", "mcp"] } } }
   ```
2. **Skill** — use [`.cursor/skills/pluckor/SKILL.md`](.cursor/skills/pluckor/SKILL.md) (copy into your project).

## Codex

1. **MCP** — `codex mcp add pluckor -- npx -y pluckor mcp`
2. **Skill** — copy [`SKILL.md`](.agents/skills/pluckor/SKILL.md) to `~/.codex/skills/pluckor/SKILL.md` (personal) or `.agents/skills/pluckor/SKILL.md` (project).

## What's inside

```
.claude-plugin/marketplace.json     Claude Code marketplace catalog
pluckor/                            the Claude Code plugin
  .claude-plugin/plugin.json
  .mcp.json                         registers: npx -y pluckor mcp
  skills/pluckor/SKILL.md
.cursor/skills/pluckor/SKILL.md     Cursor skill location
.agents/skills/pluckor/SKILL.md     Codex skill location
```

The MCP server runs straight from the public
[`pluckor`](https://www.npmjs.com/package/pluckor) npm package — no source lives here.

## Links

- npm package: <https://www.npmjs.com/package/pluckor>
- Tool reference & `plk` daemon docs: the package README on npm.

MIT
