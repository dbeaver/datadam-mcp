# Manual client setup

Use `https://mcp.datadam.com/mcp` or substitute the exact URL copied from a Dam.
After adding the server, follow the sign-in prompt and review the access requested by your client.

## Claude

Open [Connectors](https://claude.ai/customize/connectors), choose **Add custom connector**, and enter `DataDam` and the server URL.
Confirm the settings and select **Connect**. On Team and Enterprise plans, an organization owner adds the connector first.

## ChatGPT

Follow the [ChatGPT instructions](../README.md#connect-a-client) using your chosen URL.
If the option is missing, check your [workspace permissions](https://developers.openai.com/api/docs/guides/custom-mcp-server).

## Google Gemini

Open [Connected Apps](https://gemini.google.com/apps) in the Gemini web app. Under **Custom apps**, enter your server URL and select **Next**.
After connecting, type `@` and select DataDam in a chat on the web or in the mobile app.

Google currently limits [custom apps](https://support.google.com/gemini/answer/17209137) to users 18 or older in the US who use Gemini in English with a personal Google Account and History turned on.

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

## Gemini CLI

Install the extension to choose among your online Dams:

```sh
gemini extensions install https://github.com/dbeaver/datadam-mcp
```

To connect to just one Dam instead, copy the `datadam` entry from [gemini-extension.json](../gemini-extension.json) into `mcpServers` in `~/.gemini/settings.json`.
Replace `httpUrl` with the Dam's **MCP server URL** from DataDam and keep the OAuth settings.

Start or restart Gemini CLI. Run `/mcp auth datadam` to sign in, then `/mcp` to check the connection.
