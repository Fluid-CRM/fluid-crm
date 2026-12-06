<p align="center"><img src="assets/logo.png" width="96" alt="Fluid CRM"></p>

# Fluid CRM for Claude, ChatGPT, Cursor and other AI assistants

[Fluid CRM](https://fluidcrm.io) is a simple sales CRM for small B2B teams that you update by telling
Claude or ChatGPT what happened. Paste a lead list or say "met Sarah from Acme, she wants a proposal by
Friday", and the deal, the contact and the reminder land in your pipeline.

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
Fluid CRM is in Claude's connector directory. Open **Settings → Connectors → Browse connectors**, search
for **Fluid CRM** and connect.

### ChatGPT
Fluid CRM is in ChatGPT's plugin directory. Search for **Fluid CRM** in the directory and connect.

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

## Links

- Website: [fluidcrm.io](https://fluidcrm.io)
- How the AI connector works: [fluidcrm.io/ai-crm](https://fluidcrm.io/ai-crm)
- Privacy policy: [fluidcrm.io/privacy-policy](https://fluidcrm.io/privacy-policy)
- Support: hello@fluidcrm.io
