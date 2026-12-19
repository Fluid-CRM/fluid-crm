<p align="center"><img src="assets/logo.png" width="96" alt="Fluid CRM"></p>

# Fluid CRM MCP Server: a CRM for Claude, ChatGPT, Cursor and other AI assistants

[![M8ven Score](https://m8ven.ai/badge/mcp/fluid-crm-fluid-crm-xekszc?v=e29a2faa89dbff1d1ec82d82c6d24c11)](https://m8ven.ai/mcp/fluid-crm-fluid-crm-xekszc?s=readme)

[Fluid CRM](https://fluidcrm.io) is a simple sales CRM for small B2B teams that you update by telling
Claude or ChatGPT what happened. Paste a lead list or say "met Sarah from Acme, she wants a proposal by
Friday", and the deal, the contact and the reminder land in your pipeline.

**Add it in one click:** [Fluid CRM in Claude's connector directory](https://claude.ai/directory/fluid-crm) · [Fluid CRM in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6abeab24cc308191aca49ab28481a47b)

This repository holds the official connector setup for every AI client that supports the Model Context
Protocol (MCP). The server itself is hosted by Fluid CRM:

```
https://mcp.fluidcrm.io/mcp
```

It uses OAuth, so you sign in with your Fluid CRM account the first time you connect. There are no API
keys to copy. You need a Fluid CRM account ([7-day free trial, no credit card required](https://fluidcrm.io)).

## What it can do

- See your open deals, their stage and value, and get a pipeline summary
- Add and update deals, contacts and companies, one at a time or as a pasted list
- Set follow-up reminders and answer "who do I follow up with today?"
- Log notes, calls, emails and meetings on a deal or contact

It never deletes records and never sends emails or messages to your contacts.

## Install

### Claude (web, desktop, mobile)
Open [Fluid CRM in Claude's connector directory](https://claude.ai/directory/fluid-crm) and click **Connect**, or in Claude go to
**Settings → Connectors → Browse connectors** and search for **Fluid CRM**.

### ChatGPT
Open [Fluid CRM in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6abeab24cc308191aca49ab28481a47b) and connect, or search for **Fluid CRM** in the
directory inside ChatGPT.

### Claude Code
As a plugin (connector plus a skill that teaches Claude how to use it well):
```
/plugin marketplace add Fluid-CRM/fluid-crm
/plugin install fluid-crm@fluid-crm
```
Or just the connector:
```
claude mcp add --transport http fluid-crm https://mcp.fluidcrm.io/mcp
```

### Cursor
Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):
```json
{
  "mcpServers": {
    "fluid-crm": { "url": "https://mcp.fluidcrm.io/mcp" }
  }
}
```

### VS Code (GitHub Copilot agent mode)
```
code --add-mcp '{"name":"fluid-crm","type":"http","url":"https://mcp.fluidcrm.io/mcp"}'
```

### Gemini CLI
```
gemini extensions install https://github.com/Fluid-CRM/fluid-crm
```

### Codex
Add this to `~/.codex/config.toml`:
```toml
[mcp_servers.fluid-crm]
url = "https://mcp.fluidcrm.io/mcp"
```

### Windsurf
Add this to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "fluid-crm": { "serverUrl": "https://mcp.fluidcrm.io/mcp" }
  }
}
```

### Any other MCP client
Point it at `https://mcp.fluidcrm.io/mcp` (streamable HTTP, OAuth 2.1).

## Tools

| Read | Write |
|---|---|
| `workspaces_list`, `workspace_schema`, `get_pipeline_summary` | `deals_create`, `deals_bulk_create`, `deals_update` |
| `deals_list`, `contacts_list`, `companies_list` | `contacts_create`, `contacts_bulk_create`, `contacts_update` |
| `activities_list`, `reminders_list` | `companies_create`, `companies_bulk_create`, `companies_update` |
| | `activities_create`, `activities_update`, `reminders_create`, `reminders_update` |

## Example prompts

- "Add these leads to Fluid CRM and remind me to follow up on Monday."
- "Met Sarah from Acme, she wants a proposal by Friday."
- "Who do I need to follow up with today?"
- "Give me a quick review of my pipeline this week."

## FAQ

**Is there a CRM that works with Claude?**
Yes. Fluid CRM has an official connector in Claude's directory. Claude can add and update deals, contacts,
companies, reminders and notes in your Fluid CRM workspace.

**Can ChatGPT update my CRM?**
Yes. Fluid CRM is in ChatGPT's plugin directory, so ChatGPT can read your pipeline and add or update records
after you sign in.

**Does the connector cost extra?**
No. The connector is included on every Fluid CRM plan, and it runs on the Claude or ChatGPT plan you already
pay for, with no AI credits to buy.

**Can the AI delete my data or email my contacts?**
No. The connector has no delete tools and never sends emails or messages. It can add and update records only.

## Links

- Fluid CRM in Claude's directory: https://claude.ai/directory/fluid-crm
- Fluid CRM in ChatGPT's directory: https://chatgpt.com/plugins/plugin_asdk_app_6abeab24cc308191aca49ab28481a47b

- Website: [fluidcrm.io](https://fluidcrm.io)
- How the AI connector works: [fluidcrm.io/ai-crm](https://fluidcrm.io/ai-crm)
- Privacy policy: [fluidcrm.io/privacy-policy](https://fluidcrm.io/privacy-policy)
- Support: hello@fluidcrm.io
