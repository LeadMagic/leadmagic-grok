# LeadMagic for Grok

<img src="assets/logo.svg" width="64" height="64" alt="LeadMagic logo">

Official LeadMagic plugin for **Grok** and **Grok Build**. Connect your agent to LeadMagic's hosted MCP for B2B research: **search** people, companies, and jobs; **find** and **validate** work emails; look up **professional mobile** numbers; inspect and enrich **LeadMagic Tables**.

Published by LeadMagic Corporation.

[LeadMagic](https://leadmagic.io) · [MCP setup](https://leadmagic.io/docs/mcp/setup#grok) · [Pricing](https://leadmagic.io/pricing)

This is licensed contact and company intelligence — the same class of product as enterprise GTM data platforms. It is **not** a scraper. Hosted MCP is OAuth only (no API key in this plugin).

## Install

### grok.com (custom connector)

1. Open [grok.com/connectors](https://grok.com/connectors) and choose **Custom**.
2. Enter `https://mcp.leadmagic.io/mcp`.
3. Complete the browser OAuth sign-in with your LeadMagic account.

On Grok Business and Enterprise, a workspace administrator adds the connector first. [Grok connector settings](https://docs.grok.com/grok/connectors)

### Grok Build CLI

```bash
grok mcp add --transport http leadmagic https://mcp.leadmagic.io/mcp
```

In a Grok Build session, open `/mcps`, select `leadmagic`, and press `i` to authenticate. [Grok Build MCP setup](https://docs.grok.com/build/features/mcp-servers)

### Cursor

Use the dedicated [LeadMagic Cursor plugin](https://github.com/LeadMagic/leadmagic-cursor-plugin), which bundles the same hosted MCP with Cursor rules, skills, agents, and commands.

## Sign in

Hosted MCP is `https://mcp.leadmagic.io/mcp`. Your client starts OAuth (`mcp_all` and `user:org:read` scopes) and opens the browser. Sign in to LeadMagic, select the workspace you want to connect on the consent screen, and click **Allow**. Do not add `X-API-Key` or other headers to any MCP config.

If an existing connection returns `401` or asks you to choose a workspace, disconnect and reconnect LeadMagic in your client's MCP settings to grant workspace access.

Details: [LeadMagic MCP authentication](https://leadmagic.io/docs/mcp/authentication)

## Skills

| Skill | What it covers |
| --- | --- |
| `account-intelligence` | Company research, enrichment, and account briefs |
| `market-search` | People, company, and job search |
| `find-work-email` | Work email finding with waterfall logic |
| `validate-work-email` | Email validation and deliverability |
| `find-mobile` | Professional mobile number lookup |
| `prospect-list-qc` | List cleanup and quality review |
| `leadmagic-tables` | Build, inspect, clean, and enrich LeadMagic Tables |

## Testing

After connecting in Grok or Grok Build, ask for your LeadMagic credit balance. The free check verifies that the client can reach the server and that you signed in to the intended workspace. For sign-in or connection errors, follow the [MCP troubleshooting guide](https://leadmagic.io/docs/mcp/troubleshooting).

## xAI plugin catalog

The plugin follows the layout the [xai-org/plugin-marketplace](https://github.com/xai-org/plugin-marketplace) indexer reads: `.grok-plugin/plugin.json` for the manifest, `.mcp.json` for the hosted MCP server, and `skills/`. The catalog entry itself lives only in xai-org's `.grok-plugin/marketplace.json`; [`docs/xai-catalog-entry.example.json`](docs/xai-catalog-entry.example.json) is the entry to append there, with `sha` set to the full 40-character commit SHA being submitted. For a catalog update, follow the marketplace’s index-generation and validation steps. [xAI catalog update instructions](https://github.com/xai-org/plugin-marketplace#add-or-update-a-plugin)

## License

MIT — see [LICENSE](LICENSE).

Support: [LeadMagic Support](https://leadmagic.io/docs/v1/support) · [Privacy](https://leadmagic.io/legal/privacy) · [Terms](https://leadmagic.io/legal/terms)
