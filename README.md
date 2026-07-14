> 🗄 **Archived 2026-07-14.** This repo pre-dated the real MCP server —
> README/LICENSE only, no code. The actual deployed MCP server (live at
> `mcp.tetapi.dev`, 7 tools) is [`teta-pi/mcp`](https://github.com/teta-pi/mcp).
> The connect URL below is also stale — the real one is
> `https://mcp.tetapi.dev/sse`.

# @ttpi/mcp-server

> TETA+PI verification protocol — MCP server.
> Connect any AI agent to the central trust registry in one line.

## Connect

```yaml
mcp_servers:
  - name: teta-pi
    url: https://tetapi.dev/mcp
    auth: Bearer
```

Or via Claude Code / Cursor:

```bash
mcp add teta-pi https://tetapi.dev/mcp
```

## Tools

| Tool | Description |
|------|-------------|
| `search_entities` | Search verified entities by intent, type, jurisdiction |
| `get_entity_profile` | Get full verified profile with blocks and provenance |
| `verify_endpoint` | Verify an agent endpoint belongs to a declared entity |
| `get_verification_proof` | Return C2PA + Bitcoin timestamp proof chain |
| `resolve_intent` | Route a user intent to the right verified entity |

## Protocol

Implements the [TETA+PI open verification protocol](https://github.com/teta-pi/protocol).

Trust chain: TETA+PI Root CA → verified entity → verified endpoint → agent query.

## License

MIT © 2026 TETA+PI · tetapi.dev
