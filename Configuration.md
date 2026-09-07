# Configuration

## MCP Client Setup

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "play-store": {
      "command": "uvx",
      "args": ["play-store-mcp"],
      "env": {
        "GOOGLE_APPLICATION_CREDENTIALS": "/path/to/service-account.json"
      }
    }
  }
}
```

### Kiro

Add to `.kiro/settings/mcp.json`:

```json
{
  "mcpServers": {
    "play-store": {
      "command": "uvx",
      "args": ["play-store-mcp"],
      "env": {
        "GOOGLE_APPLICATION_CREDENTIALS": "/path/to/service-account.json"
      }
    }
  }
}
```

### Gemini CLI / Other MCP Clients

Most MCP clients use the same configuration format:

```json
{
  "mcpServers": {
    "play-store": {
      "command": "uvx",
      "args": ["play-store-mcp"],
      "env": {
        "GOOGLE_APPLICATION_CREDENTIALS": "/path/to/service-account.json"
      }
    }
  }
}
```

## Environment Variables

| Variable | Description | Required | Default |
|---|---|---|---|
| `GOOGLE_APPLICATION_CREDENTIALS` | Path to service account JSON key file | Yes (or use per-request credentials) | — |
| `GOOGLE_PLAY_STORE_CREDENTIALS` | Inline JSON credentials string | Alternative to file path | — |
| `PLAY_STORE_MCP_LOG_LEVEL` | Log level: `DEBUG`, `INFO`, `WARNING`, `ERROR` | No | `INFO` |
| `PLAY_STORE_MCP_DISABLE_DNS_REBINDING` | Disable DNS rebinding protection (for cloud/reverse-proxy deployments) | No | — |
| `PLAY_STORE_MCP_READ_ONLY` | Disable all write tools (publishing, deleting, updating). Set to `1`/`true`/`yes`/`on` | No | off |
| `PLAY_STORE_MCP_DOWNLOAD_DIR` | Directory downloaded APK/AAB/expansion files are confined to and written into. If unset, downloads default to the server's working directory (a warning is logged on startup) | No | server's working directory |
| `PLAY_STORE_MCP_ADMIN_TOKEN` | Bearer token required to call the `/credentials` management endpoint from a non-localhost peer (e.g. behind a reverse proxy). Without it, `/credentials` only accepts loopback requests | No | — |
| `CODE_MODE` | Enable [FastMCP code-mode](https://gofastmcp.com) (tools are called via generated code instead of individual tool-calls). Set to `0`/`false`/`no`/`off` to disable | No | on (default-enabled) |

### Read-Only Mode

Set `PLAY_STORE_MCP_READ_ONLY` to `1`, `true`, `yes`, or `on` to disable every write tool (publishing, deploying, deleting, updating) while keeping all read/list/get tools available. Useful for a client that should only inspect an app's state and never modify it.

### The `/credentials` endpoint

When running with `streamable-http` transport, `POST /credentials` lets a local client push Google Play service-account credentials at runtime instead of setting `GOOGLE_APPLICATION_CREDENTIALS` at startup. Accepts a JSON body with one of `credentials` (object or JSON string) or `credentials_base64` (base64-encoded JSON string). It's a management endpoint: restricted to loopback peers unless `PLAY_STORE_MCP_ADMIN_TOKEN` is set, in which case a matching `Authorization: Bearer <token>` header is required instead.

```bash
curl -X POST http://localhost:8000/credentials \
  -H "Content-Type: application/json" \
  -d '{"credentials": {"type": "service_account", ...}}'
```

## Logging

Logs are written to stderr (stdout is reserved for MCP JSON-RPC communication). The server uses `structlog` for structured logging.

To enable debug logging:

```bash
export PLAY_STORE_MCP_LOG_LEVEL=DEBUG
```

Or set it in your MCP client config:

```json
{
  "mcpServers": {
    "play-store": {
      "command": "uvx",
      "args": ["play-store-mcp"],
      "env": {
        "GOOGLE_APPLICATION_CREDENTIALS": "/path/to/service-account.json",
        "PLAY_STORE_MCP_LOG_LEVEL": "DEBUG"
      }
    }
  }
}
```

## Retry Behavior

The client automatically retries failed API calls with exponential backoff:

- Retries on HTTP 429 (rate limit), 500, and 503 errors
- Maximum 3 retries per request
- Backoff starts at 1 second, doubles each retry (max 32 seconds)
- Random jitter is added to prevent thundering herd
