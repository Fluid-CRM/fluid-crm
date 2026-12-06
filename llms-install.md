# Installing Fluid CRM (for AI agents such as Cline)

Fluid CRM is a hosted MCP server. There is nothing to clone, build or run locally, and no API key to set.

1. Add this server to the MCP settings (for Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "fluid-crm": {
      "type": "streamableHttp",
      "url": "https://mcp.fluidcrm.io/mcp"
    }
  }
}
```

2. On first use the server answers with an OAuth sign-in. Open the sign-in link and log in with a Fluid CRM
   account (7-day free trial at https://fluidcrm.io, no credit card required).
3. Check the connection by calling `workspaces_list`. It returns the user's workspaces.

The server can add and update deals, contacts, companies, reminders and activities. It cannot delete records
and never sends emails or messages.
