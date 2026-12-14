# Sanctions Screening

Screen a company name against the DoD 1260H, Section 889, FCC Covered List, UFLPA and BIOSECURE lists, with matches, list names and listing dates. The full server adds OFAC, UN, EU, UK, Canada and Australia screening, 50% ownership exposure, point-in-time checks and watchlist monitoring with a key.

A remote MCP server (streamable HTTP) run by Tensorust LLC, listed in the official MCP Registry as `com.tensorust/sanctions-screening`. Nothing to install.

## Connect

Any MCP client (Claude, ChatGPT developer mode, Cursor, VS Code, Windsurf):

```json
{
  "mcpServers": {
    "tensorust-sanctions-screening": {
      "type": "http",
      "url": "https://feed.tensorust.com/mcp"
    }
  }
}
```

Antigravity: `agy plugin install https://github.com/tensorust-ai/sanctions-screening-mcp`

Gemini CLI: `gemini extensions install https://github.com/tensorust-ai/sanctions-screening-mcp`

Claude Code: `claude mcp add --transport http tensorust-sanctions-screening https://feed.tensorust.com/mcp`

## Try asking

- Is Hikvision on any US restricted-party list?
- Screen these suppliers for sanctions: ...
- Is this company covered by Section 889?

## Free and paid

Free answers are previews. Full results need a Tensorust key: sign in with OAuth at `https://feed.tensorust.com/mcp/oauth`, or send `Authorization: Bearer <key>`. Plans: https://feed.tensorust.com/v1/checkout?offer=screen_year&channel=github

## License

The configuration files in this repository are MIT licensed. The hosted service is provided by Tensorust LLC under its terms at https://tensorust.com.
