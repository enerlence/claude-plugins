# Suntropy plugins for Claude

Claude plugins from [Suntropy](https://suntropy.ai), the AI software for solar installers.

| Plugin | What it does |
|---|---|
| [`suntropy-connect-monitoring`](plugins/suntropy-connect-monitoring) | Read your PV plants from every connected inverter-monitoring platform: status, energy, devices, alarms and production health. |
| [`suntropy`](plugins/suntropy) | Work with your Suntropy account: create solar studies, add batteries, generate PDF proposals and manage the inventory. |

## Install in Claude Code

```
/plugin marketplace add enerlence/claude-plugins
/plugin install suntropy-connect-monitoring@suntropy
/plugin install suntropy@suntropy
```

## Other clients

**Suntropy Connect Monitoring.** The same remote MCP server (`https://connect-gateway.suntropy.ai/monitoring/mcp`, OAuth sign-in) works in other assistants:

- **Claude**: [connector directory](https://claude.ai/directory/connectors/suntropy-connect-monitoring) → Connect
- **Gemini CLI**: `gemini extensions install https://github.com/enerlence/claude-plugins`
- **Cursor**: plugin manifest in [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json)
- **Codex**: `codex mcp add suntropy-connect --url https://connect-gateway.suntropy.ai/monitoring/mcp`
- **MCP Registry**: `ai.suntropy/connect` ([`server.json`](server.json))

**Suntropy.** The remote MCP server is `https://mcp.suntropy.ai` (OAuth sign-in):

- **Claude**: Settings → Connectors → Add custom connector
- **Codex**: `codex mcp add suntropy --url https://mcp.suntropy.ai`

## Support

hola@suntropy.ai

## License

MIT
