# Suntropy for Claude

Plugin from [Suntropy](https://suntropy.ai), the AI software for solar installers. It connects Claude to your Suntropy account, so you can create solar studies with your own kits and prices, generate the customer's PDF proposal with your templates and keep your inventory up to date by asking for it.

## What it includes

- **MCP connector**: the remote Suntropy server at `https://mcp.suntropy.ai`, which gives access to the [Suntropy public API (v2)](https://docs.suntropy.ai). Sign-in uses OAuth 2.1 with PKCE: the first time, Claude opens the Suntropy page where you choose which permissions to grant. No API keys or passwords are stored in the plugin.
- **Skill `suntropy`**: how to find and call the right operation, what each call spends, how large results arrive and what to confirm before writing or deleting. With four annexes Claude opens only when needed:
  - `solar-study.md`: create a study from a customer's data, find studies, read their figures and add a battery;
  - `pdf-proposal.md`: generate the PDF with one of your templates;
  - `inventory.md`: import devices from Suntropy's catalogue, create kits, change prices, archive and delete;
  - `projects-and-customers.md`: a customer's studies, study states and projects.

## Install

In Claude Code:

```
/plugin marketplace add enerlence/claude-plugins
/plugin install suntropy@suntropy
```

## What you can ask

- "Create a study for Ana García, at this address in Seville. She uses about 350 kWh a month."
- "Generate the PDF of the García study with my residential template."
- "Which battery from my inventory saves the most in this study? Add it."
- "Find 500 W Jinko panels in the catalogue and add the best one to my inventory at 95 € each."
- "Create a 5 kWp single-phase kit with that panel and a Huawei inverter."
- "Which studies from this month are still waiting for an answer?"

## What it can change

The server separates reading, searching, writing and deleting into different tools, so Claude can ask for your confirmation on each kind. Depending on the permissions you grant, it can create and change studies, inventory, templates, projects, settings, campaigns and automations of your account. Deleted items cannot be recovered. Saving an estimate also creates a lead, which can start your automations and notify your team; the customer is emailed only if their address is passed as the recipient.

## Data and network

The plugin sends requests only to `mcp.suntropy.ai`, operated by Suntropy (Enerlence Software Solutions S.L.). It contains no hooks, scripts or local code. What Claude reads from your account, which can include your customers' contact data, becomes part of your conversation with Claude. Large results and PDFs are delivered as download links that open without signing in and expire after one hour, so share them with care. You can disconnect Claude at any time from Suntropy. See the [Suntropy privacy policy](https://suntropy.ai/politica-privacidad/).

## Requirements

- A Suntropy account. An administrator of the account has to approve the connection.
- To calculate studies: at least one active kit in the inventory. For PDFs: at least one solar study template.
- Balance: each successful API call spends a small amount of the account's Suntropy balance, which includes a monthly allowance. See [usage and prices](https://docs.suntropy.ai/usage).

To monitor plants that are already running, use [`suntropy-connect-monitoring`](../suntropy-connect-monitoring).

## Documentation

- [Suntropy API documentation](https://docs.suntropy.ai)
- [Usage and prices](https://docs.suntropy.ai/usage)

## Support

hola@suntropy.ai

## License

MIT, see `LICENSE`.
