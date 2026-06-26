# TETA+PI MCP Server

Verified entity registry for AI agents via Model Context Protocol.

## Connect

```json
{
  "mcpServers": {
    "tetapi": {
      "url": "https://tetapi.dev/mcp"
    }
  }
}
```

## Tools

| Tool | Description |
|------|-------------|
| `teta_verify_entity` | Verify any entity — returns status, level, proof |
| `teta_verify_endpoint` | Verify agent endpoint belongs to declared entity |
| `teta_search` | Search verified entities by intent, type, location |

## Discovery

```
https://tetapi.dev/.well-known/agent.json
```

## License
MIT

🌐 [tetapi.dev](https://tetapi.dev)
