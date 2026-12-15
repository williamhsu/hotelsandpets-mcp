<img src="logo.png" width="80" alt="Hotels and Pets" align="right">

# Hotels and Pets MCP Server (free, no key)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-williamhsu-hotelsandpets-mcp-eae58d9d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-williamhsu-hotelsandpets-mcp-eae58d9d)


A free, public [Model Context Protocol](https://modelcontextprotocol.io) server for finding pet friendly hotels in the US, from [Hotels and Pets](https://www.hotelsandpets.com) (hotelsandpets.com).

"Pet friendly" is not a yes or no. It is a pet fee, a weight limit, a limit on how many pets, and a rule about cats. Hotels and Pets reads each hotel's published pet policy into those four fields, so an AI assistant can answer "where can I stay in Asheville with two dogs, one of them 70 lb, without a pet fee?" with real hotels.

No sign-up, no API key, no OAuth. Point any MCP client at the URL and ask.

| | |
|---|---|
| **MCP endpoint** | `https://www.hotelsandpets.com/mcp` |
| **Transport** | Streamable HTTP (plain JSON responses, stateless) |
| **Auth** | None |
| **Rate limit** | 30 requests a minute per IP, up to 25 hotels per search |
| **Tools** | 6, all read-only |
| **Coverage** | About 2,200 pet friendly hotels in 120 US towns |
| **Docs** | https://www.hotelsandpets.com/mcp/ |
| **Official MCP registry** | `com.hotelsandpets/pet-friendly-hotels` |

## Tools

| Tool | What it returns | Example questions |
|---|---|---|
| `search_pet_friendly_hotels` | Hotels in a town (or a whole state) that fit your pets, best fit first: number of pets, heaviest pet, dog or cat. Filters: no pet fee, maximum fee, no weight limit, cats confirmed, brand, `within_miles` for nearby towns. | "Hotels in Asheville that take two dogs with no pet fee?" "Where can I stay in Moab with a 90 lb dog?" |
| `get_hotel` | One hotel's full pet policy: fee, weight limit, pets per room, cat rule, large dogs, the policy as the property publishes it, other options in town, and a fits / does-not-fit verdict for your pets. | "What is the pet policy at the Kimpton Hotel Van Zandt?" |
| `compare_hotels` | 2 to 5 hotels side by side, with the cheapest option that fits your pets. | "Compare the pet fees at these three Austin hotels." |
| `list_cities` | The towns covered, with hotel counts and links. Filter by state or name. | "Which California towns do you cover?" |
| `get_city_summary` | A town at a glance: hotels with no pet fee, median fee, no weight limit, cats accepted, two or more pets, top picks and nearby covered towns. | "How pet friendly are hotels in Sedona?" |
| `get_brand_pet_policy` | How a chain treats pets across the properties checked: share with no fee, median and range of fees, share with no weight limit, share accepting cats, examples. | "Does La Quinta charge a pet fee?" "Is Motel 6 cat friendly?" |

Every hotel and town in a result carries a link to its page on hotelsandpets.com, where the traveller can check the details and book.

## Setup

### Claude (claude.ai and Claude Desktop)

Settings > Connectors > Add custom connector. Name: `Hotels and Pets`, URL: `https://www.hotelsandpets.com/mcp`. Leave the OAuth fields empty.

### Claude Code

```bash
claude mcp add --transport http hotelsandpets https://www.hotelsandpets.com/mcp
```

### ChatGPT

Settings > Apps & Connectors > Advanced > turn on Developer mode, then Create. MCP server URL: `https://www.hotelsandpets.com/mcp`, Authentication: No authentication.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "hotelsandpets": {
      "url": "https://www.hotelsandpets.com/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "hotelsandpets": {
      "type": "http",
      "url": "https://www.hotelsandpets.com/mcp"
    }
  }
}
```

### Cline

See [llms-install.md](llms-install.md).

### Clients that only run local (stdio) servers

Use the `mcp-remote` bridge:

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

## Try it with curl

```bash
curl -s https://www.hotelsandpets.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_pet_friendly_hotels","arguments":{"city":"Austin, TX","number_of_pets":2,"heaviest_pet_lbs":70,"no_pet_fee":true}}}'
```

## About the data

- Each policy is read from the property's own published pet policy. It is a dated snapshot: fees change, and a fee may be per night or per stay. Confirm with the hotel before you travel.
- A cat rule of "Not stated" means the policy is silent on cats; it is never guessed.
- Hotels and Pets is not affiliated with any hotel or chain and does not take bookings itself.
- Hotel owners can ask for a correction or removal at https://www.hotelsandpets.com/contact/.

## Files

- `server.json`: the entry published to the [official MCP registry](https://registry.modelcontextprotocol.io).
- `llms-install.md`: install notes for AI coding agents (Cline and others).

This repository documents the hosted server; the server itself runs at hotelsandpets.com. Questions: support@hotelsandpets.com.

Operated by C6 Labs LLC. MIT licensed documentation.
