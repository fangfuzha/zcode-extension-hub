# DeepWiki plugin

[中文文档](./README_CN.md)

DeepWiki MCP server for ZCode. It gives the agent structured documentation of public
GitHub repositories through three tools — `read_wiki_structure`, `read_wiki_contents`,
and `ask_wiki_question` — all provided by the DeepWiki server itself.

## Configuration

The plugin declares one HTTP MCP server in `.mcp.json`:

```json
{
  "mcpServers": {
    "deepwiki": {
      "type": "http",
      "url": "https://mcp.deepwiki.com/mcp",
      "timeoutMs": 30000
    }
  }
}
```

- The endpoint is DeepWiki's public MCP server. No authentication is required.
- The plugin ships no runtime code, no credentials, and no telemetry.

## Security and side effects

- **Network access**: every tool call is an HTTPS request to `https://mcp.deepwiki.com/mcp`.
  Only the repository identifier (`owner/repo`) and question text are sent.
- **No authentication**: the DeepWiki public endpoint requires no credentials.
- **No local execution**: the plugin contains no scripts, hooks or commands.
- **No file writes**: nothing is written to the workspace or to the plugin directory.

## Attribution

- The MCP endpoint `https://mcp.deepwiki.com/mcp` is operated by DeepWiki.
- This plugin is an unofficial, community-maintained integration.
- The plugin's own source code is MIT licensed (see `LICENSE`).

## Files

- `.zcode-plugin/plugin.json` — manifest and version
- `.mcp.json` — MCP server definition
- `skills/deepwiki/SKILL.md` — tool workflow and usage guide