# Install Sanctions Screening

One click adds the hosted Sanctions Screening MCP server (streamable HTTP, `https://feed.tensorust.com/mcp`) to your editor. Nothing to install or run locally.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=tensorust-sanctions-screening&config=eyJ1cmwiOiJodHRwczovL2ZlZWQudGVuc29ydXN0LmNvbS9tY3AifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=tensorust-sanctions-screening&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffeed.tensorust.com%2Fmcp%22%7D)
[![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_Server-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=tensorust-sanctions-screening&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffeed.tensorust.com%2Fmcp%22%7D&quality=insiders)

Signed-in edition (your client opens Tensorust sign-in on first use, and your plan's full results come back with no key to paste):

[![Add to Cursor (signed in)](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=tensorust-sanctions-screening&config=eyJ1cmwiOiJodHRwczovL2ZlZWQudGVuc29ydXN0LmNvbS9tY3Avb2F1dGgifQ%3D%3D)
[![Install in VS Code (signed in)](https://img.shields.io/badge/VS_Code-Install_Signed_In-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=tensorust-sanctions-screening&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffeed.tensorust.com%2Fmcp%2Foauth%22%7D)

## Other clients

**Claude Code**

```sh
claude mcp add --transport http tensorust-sanctions-screening https://feed.tensorust.com/mcp
```

**Zed** (`settings.json`)

```json
{ "context_servers": { "tensorust-sanctions-screening": { "url": "https://feed.tensorust.com/mcp" } } }
```

**Windsurf / Devin Desktop** (`~/.codeium/windsurf/mcp_config.json`)

```json
{ "mcpServers": { "tensorust-sanctions-screening": { "serverUrl": "https://feed.tensorust.com/mcp" } } }
```

**JetBrains AI Assistant** (Settings > Tools > AI Assistant > Model Context Protocol > Add, "As JSON")

```json
{ "mcpServers": { "tensorust-sanctions-screening": { "url": "https://feed.tensorust.com/mcp" } } }
```

**Continue** (`config.yaml`)

```yaml
mcpServers:
  - name: tensorust-sanctions-screening
    type: streamable-http
    url: https://feed.tensorust.com/mcp
```

**Goose**

```sh
goose session --with-streamable-http-extension "https://feed.tensorust.com/mcp"
```

## Plans

Free answers are previews. Full results need a Tensorust plan:
[Cursor users](https://feed.tensorust.com/v1/checkout?offer=screen_year&channel=cursor) · [VS Code users](https://feed.tensorust.com/v1/checkout?offer=screen_year&channel=vscode) · [Zed users](https://feed.tensorust.com/v1/checkout?offer=screen_year&channel=zed) · [JetBrains users](https://feed.tensorust.com/v1/checkout?offer=screen_year&channel=jetbrains) · [Windsurf users](https://feed.tensorust.com/v1/checkout?offer=screen_year&channel=windsurf) · [Continue users](https://feed.tensorust.com/v1/checkout?offer=screen_year&channel=continue) · [Goose users](https://feed.tensorust.com/v1/checkout?offer=screen_year&channel=goose)
