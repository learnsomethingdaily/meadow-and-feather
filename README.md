# Meadow & Feather MCP server

Real birds in real habitats: bird search, feeding tips and a calm bird watching game.

Meadow & Feather (https://meadowandfeather.com) is free to use. This is its public, read only [Model Context Protocol](https://modelcontextprotocol.io) server. No account, no API key and no sign-in.

**Server URL:** `https://meadowandfeather.com/mcp` (Streamable HTTP)

## Tools

- `search_birds`: Search real bird species, habitats and birding guides
- `bird_feeding`: Which birds come to which feeder food
- `show_birds`: See and hear one to four birds side by side
- `start_bird_quiz`: Bird quiz by real song or photo

Every answer is a short summary with a link to the full page on Meadow & Feather.

## Add it to your AI assistant

- **Claude** (claude.ai, Desktop): Settings, Connectors, Add custom connector, paste `https://meadowandfeather.com/mcp`.
- **Claude Code:** `claude mcp add --transport http meadow-and-feather https://meadowandfeather.com/mcp`
- **ChatGPT:** Settings, Apps and Connectors, Advanced, Developer mode, then Create, paste `https://meadowandfeather.com/mcp` (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/learnsomethingdaily/meadow-and-feather`
- **Cursor:** add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "meadow-and-feather": { "url": "https://meadowandfeather.com/mcp" } } }
  ```
- **VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:
  ```json
  { "servers": { "meadow-and-feather": { "type": "http", "url": "https://meadowandfeather.com/mcp" } } }
  ```
- **Any other MCP client:** use `https://meadowandfeather.com/mcp` as a Streamable HTTP server.

Also listed in the official MCP Registry as `com.meadowandfeather/meadow-and-feather`.

## Privacy

The server is read only and keeps no conversation data. See https://meadowandfeather.com/privacy.

## Support

https://meadowandfeather.com/contact
