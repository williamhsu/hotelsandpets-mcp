# Installing the Hotels and Pets MCP server

This is a hosted remote MCP server. There is nothing to clone, build or run, and no API key.

- URL: `https://www.hotelsandpets.com/mcp`
- Transport: Streamable HTTP
- Auth: none

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "hotelsandpets": {
      "type": "streamableHttp",
      "url": "https://www.hotelsandpets.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

If the client only supports local (stdio) servers, use the `mcp-remote` bridge instead:

```json
{
  "mcpServers": {
    "hotelsandpets": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.hotelsandpets.com/mcp"]
    }
  }
}
```

## Check it works

Call `search_pet_friendly_hotels` with `{"city": "Austin, TX", "pet_type": "dog", "heaviest_pet_lbs": 70}`. It should return Austin hotels that take a 70 lb dog, each with its pet fee, weight limit and a hotelsandpets.com link.
