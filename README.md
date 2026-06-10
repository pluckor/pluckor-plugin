# Pluckor — Claude Code plugin

One-step setup for [**Pluckor**](https://www.npmjs.com/package/pluckor): a Claude
Code plugin that registers the Pluckor **MCP server** and bundles its **usage
skill**. Installing it gives an agent a real Chrome it can drive — navigate, read
rendered HTML, run JS, click, type, scroll — to extract data from sites that
block headless/Playwright, including Cloudflare-protected pages.

## Install

```text
/plugin marketplace add pluckor/pluckor-plugin
/plugin install pluckor@pluckor
```

That registers the `pluckor` MCP server (`npx -y pluckor mcp`) and installs the
`pluckor` skill. The first tool call downloads Chrome for Testing and opens a
real browser window the agent controls. Requires **Node ≥ 20.11**.

## What's inside

```
.claude-plugin/marketplace.json   the catalog (this repo is the marketplace)
pluckor/
  .claude-plugin/plugin.json      the plugin manifest
  .mcp.json                       registers: npx -y pluckor mcp
  skills/pluckor/SKILL.md          usage patterns + gotchas for the agent
```

The plugin runs the MCP server straight from the public
[`pluckor`](https://www.npmjs.com/package/pluckor) npm package — no source code
lives here.

## Links

- npm package: <https://www.npmjs.com/package/pluckor>
- Tool reference and `plk` daemon docs: see the package README on npm.

MIT
