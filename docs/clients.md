# Manual client setup

Use `https://mcp.datadam.com/mcp` or substitute the exact URL copied from a Dam.
After adding the server, follow the sign-in prompt and review the access requested by your client.

## Claude

Open [Connectors](https://claude.ai/customize/connectors), choose **Add custom connector**, and enter `DataDam` and the server URL.
Confirm the settings and select **Connect**. On Team and Enterprise plans, an organization owner adds the connector first.

## ChatGPT

Follow the [ChatGPT instructions](../README.md#connect-a-client) using your chosen URL.
If the option is missing, check your [workspace permissions](https://developers.openai.com/api/docs/guides/custom-mcp-server).

## Cursor

In Cursor settings, add a custom MCP server. Merge this entry into `mcpServers` in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "DataDam": { "url": "https://mcp.datadam.com/mcp" }
  }
}
```

## VS Code

Run **MCP: Open User Configuration** from the Command Palette. Add DataDam under `servers`, save, and start the server.

```json
{
  "servers": {
    "DataDam": { "type": "http", "url": "https://mcp.datadam.com/mcp" }
  }
}
```

## Claude Code

```sh
claude mcp add --transport http datadam https://mcp.datadam.com/mcp
```

Run `/mcp` in Claude Code and select `datadam` to authenticate.

## Codex

```sh
codex mcp add datadam --url https://mcp.datadam.com/mcp
```

If sign-in doesn't start automatically, run `codex mcp login datadam`.
