# Mitralex MCP

Mitralex is a Ukrainian legal AI platform: legislation as in force on any date, case law, Supreme Court legal positions and tax rulings, with verifiable primary sources, in its own app, Claude and ChatGPT.

Connect Claude, ChatGPT or any remote MCP client to Mitralex and get answers that cite primary sources: the text of a law in the version that applied on a given date, the status of a Supreme Court legal position, a court decision found by number or by wording, or an official tax consultation.

- **Server:** `https://mcp.mitralex.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth with a Mitralex account
- **Access:** read-only, 12 tools
- **Website:** https://www.mitralex.com/uk/mcp/ (setup guide with video, in Ukrainian)

[Українською](README.uk.md)

## What is inside

| Source | Coverage |
|---|---|
| Legislation | 300,000+ Ukrainian laws, codes and secondary acts from the official source, with current, historical and published future versions. Read any norm as it stood on the date of a contract or a tax period. |
| Supreme Court legal positions | 80,000+ positions extracted from about 300,000 Supreme Court rulings since 2018. Each is marked current, clarified or departed from, and linked to the rulings that changed it. |
| Court decisions | 138M+ decisions of all Ukrainian courts and instances since 2006 from the Unified State Register of Court Decisions. Full-text search since 2018, case lookup by number. |
| Tax guidance | 47,000+ individual tax consultations (the full State Tax Service register) and 17,000+ answers of its public tax knowledge base (ZIR), each with a status. |

Data is updated daily.

## Connect

### Claude (web and desktop)

1. Open **Customize → Connectors**, click **+** and choose **Add custom connector**.
2. Name: `Mitralex`. URL: `https://mcp.mitralex.com/mcp`. Click **Add**.
3. Sign in to Mitralex and click **Allow**. Your password stays with you; Claude only receives permission to use the connector.
4. Set the Mitralex tools to **Always allow**.

Recommended: install the [Mitralex Skill for Claude](https://www.mitralex.com/downloads/mitralex/mitralex-claude-skill.zip) in **Customize → Skills**. It helps Claude pick the right tools, check primary sources and cite them.

### ChatGPT (paid plans: Plus, Pro, Business, Enterprise, Edu)

1. Open **Plugins** in the left panel or go to chatgpt.com/plugins.
2. Click **Add → Add custom MCP server**.
3. Name: `Mitralex`. Connection: **Server URL** `https://mcp.mitralex.com/mcp`. Authentication: **OAuth** (default).
4. Tick **I understand and want to continue** and click **Create as a plugin**.
5. Click **Continue to Mitralex** and sign in.
6. In plugin settings set Mitralex permission to **Allow read-only tools**.

Recommended: upload the [Mitralex Skill plugin for ChatGPT](https://www.mitralex.com/downloads/mitralex/mitralex-skill-plugin.zip) via **Add → Upload plugin archive**.

### Claude Code

```bash
claude mcp add --transport http mitralex https://mcp.mitralex.com/mcp
```

### Other MCP clients

Point the client to `https://mcp.mitralex.com/mcp`. The client must support remote MCP servers over Streamable HTTP with OAuth.

## Tools

12 read-only tools for legislation, court decisions, Supreme Court rulings and tax guidance. See [docs/tools.md](docs/tools.md).

## Example requests

See [examples/prompts.md](examples/prompts.md) for typical requests of Ukrainian lawyers and accountants.

## How answers cite sources

Every result carries a link to the source in Mitralex: the exact article of a law in the right version, the paragraph of a court decision or the tax consultation it relies on. Your assistant can quote the source and give the link, so a lawyer with a Mitralex account can check it in one click. Results also carry the official details (act number, case number, court and date) to find the same document in official registers.

## Data handling

- Files you upload to Claude or ChatGPT stay in the assistant. Mitralex receives only the search queries the assistant sends to the tools.
- The connector is read-only: it cannot change anything in your account or in the data.
- Hosting: Microsoft Azure data centers in the European Union. Encryption: AES-256 at rest, TLS 1.2+ in transit.
- Details: [privacy policy](https://www.mitralex.com/en/privacy/) and [terms of use](https://www.mitralex.com/en/terms/).

## Plans

The MCP connector is included in every Mitralex plan and in the trial at no extra cost. A 7-day trial costs 1 UAH with no automatic renewal. Plans start at 1,000 UAH per 30 days. See https://www.mitralex.com/uk/#pricing.

## About this repository

This repository contains documentation for the hosted Mitralex MCP server: setup, tool reference, examples and the metadata file for the official MCP Registry ([server.json](server.json)). The server source code is not published.

AI output is not legal advice. A lawyer should check conclusions against the primary sources.

## Contact

info@mitralex.com · https://www.mitralex.com · [LinkedIn](https://www.linkedin.com/company/mitralex)

Mitralex is a legal technology company from Ukraine. It is not related to the medicine Mildralex, the dietary supplement Mitolyn, the MitraClip medical device or the Spanish energy company Mitralex Energía.
