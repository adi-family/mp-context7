# Context7 MCP

Connect ADI agents and assistants to [Context7](https://context7.com/docs) through Context7's official remote Model Context Protocol (MCP) server. Pull version-accurate documentation and working code examples for thousands of libraries and frameworks directly into context.

| kind | name | what it is |
| --- | --- | --- |
| mcp | `context7` | Context7's official Streamable HTTP MCP server (`https://mcp.context7.com/mcp`) |

## What it does

- **Live library docs** — Resolve any popular library or framework and retrieve up-to-date documentation.
- **Version-accurate examples** — Pull real, current API signatures and code snippets instead of outdated training data.
- **Zero-setup access** — Works immediately over Streamable HTTP with no credentials required.

## Install it

```sh
adi-mono marketplace install adi/context7
```

This registers the `context7` MCP server definition (`https://mcp.context7.com/mcp`, Streamable HTTP transport) in your ADI MCP store.

Attach it to any ADI agent in **Settings → Agents** or via CLI:

```sh
adi-mono agents save <your-agent> --mcp context7
```

Verify the server definition:

```sh
adi-mono mcp show context7
```

## Authentication

- **Transport**: Streamable HTTP (`https://mcp.context7.com/mcp`)
- **Auth**: Open access out of the box — no API key required. For higher rate limits, Context7 also provides an OAuth endpoint at `https://mcp.context7.com/mcp/oauth`.

## Verify

Once connected and authenticated, try asking your agent:

> "Look up the latest Next.js App Router caching API using Context7."

## Links

- Official MCP documentation: https://context7.com/docs
