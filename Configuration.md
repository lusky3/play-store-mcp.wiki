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
| `CODE_MODE` | Serve the tools as three meta-tools (`search`, `get_schema`, `execute`) instead of the full tool list. Set to `0`/`false`/`no`/`off` to opt out and get the classic tool list. See [Code Mode](#code-mode) | No | on |
| `PLAY_STORE_MCP_FAILURE_LOG` | Set to `1`/`true`/`yes`/`on` to record failed tool calls to a JSON-lines file. See [Tool-Failure Log](#tool-failure-log) | No | off |
| `PLAY_STORE_MCP_FAILURE_LOG_PATH` | File the failure log is written to | No | `$XDG_STATE_HOME/play-store-mcp/tool-failures.jsonl` |

### Read-Only Mode

Set `PLAY_STORE_MCP_READ_ONLY` to `1`, `true`, `yes`, or `on` to disable every write tool (publishing, deploying, deleting, updating) while keeping all read/list/get tools available. Useful for a client that should only inspect an app's state and never modify it.

### The `/credentials` endpoint

When running with `streamable-http` transport, `POST /credentials` lets a local client push Google Play service-account credentials at runtime instead of setting `GOOGLE_APPLICATION_CREDENTIALS` at startup. Accepts a JSON body with one of `credentials` (object or JSON string) or `credentials_base64` (base64-encoded JSON string). It's a management endpoint: restricted to loopback peers unless `PLAY_STORE_MCP_ADMIN_TOKEN` is set, in which case a matching `Authorization: Bearer <token>` header is required instead.

```bash
curl -X POST http://localhost:8000/credentials \
  -H "Content-Type: application/json" \
  -d '{"credentials": {"type": "service_account", ...}}'
```

### Per-request credential headers

On a network transport, a client can instead send its own service-account key with every request in the `X-Google-Credentials-Base64` header (base64-encoded JSON, recommended) or the `X-Google-Credentials` header (raw JSON). Each request then uses only the credentials in its own headers. That isolation applies only to the header path: a server-side fallback (`GOOGLE_PLAY_STORE_CREDENTIALS` or a `/credentials` POST) is process-global and is used by any request that sends no header. For multi-tenant or public deployments, don't configure fallback credentials, so a request without a header fails instead of running as another identity.

Credentials, whether sent to `/credentials` or in a header, are rejected unless their `token_uri` is absent or exactly `https://oauth2.googleapis.com/token`. This stops a caller from pointing the server's OAuth token refresh at a URL they control.

### Exposing the HTTP endpoint

> **Warning:** `--host 0.0.0.0` binds the MCP tool endpoint (`/mcp`) itself, which has **no built-in authentication**. Only `/credentials` is gated. Exposing the port directly gives anyone with network access full read/write access to the Google Play account configured on the server. Put a reverse proxy with its own authentication in front of it before exposing the port beyond localhost or a private network.

Set `PLAY_STORE_MCP_ADMIN_TOKEN` to a long random value (for example `openssl rand -hex 32`); the server logs a startup warning if it is shorter than 16 characters.

## Code Mode

Code mode is **enabled by default** (it was opt-in before 0.7.0). Instead of the full 117-tool list, the server exposes three meta-tools — `search`, `get_schema` and `execute` — so the client discovers tools on demand and runs a short script that calls them in a sandbox. This cuts the per-request tool-list token overhead. The sandbox (Monty) is a base dependency, so no extra install is needed.

To opt out and get the classic tool list back, set `CODE_MODE` to `0`, `false`, `no` or `off` (case-insensitive):

```bash
export CODE_MODE=0
```

`CODE_MODE` is an environment variable only, with no CLI flag, because the transform is fixed when the server is constructed.

> **Pair code mode with read-only unless you need writes.** A single `execute` call can invoke up to 50 tool calls, including mutating ones (`deploy_app`, `refund_order`, `delete_*`, `batch_*`), behind one approval. Read-only enforcement still applies inside the sandbox, so run with `--read-only` / `PLAY_STORE_MCP_READ_ONLY=1` if the deployment doesn't need writes.

## Tool-Failure Log

MCP clients log that a tool call *completed*, not what it returned, so a tool that answers `{"error": ...}` looks like a success in every client log. The tool-failure log records each failed call to a JSON-lines file. It is **off by default** for every transport:

```bash
export PLAY_STORE_MCP_FAILURE_LOG=1
# optional; default $XDG_STATE_HOME/play-store-mcp/tool-failures.jsonl,
# else ~/.local/state/play-store-mcp/tool-failures.jsonl
export PLAY_STORE_MCP_FAILURE_LOG_PATH=/path/to/tool-failures.jsonl
```

Each line records `ts`, `tool`, `kind`, `error_type`, `error` and `arguments`. `kind` is one of:

- `raised` — the tool raised (including argument-validation failures)
- `returned_error` — the tool returned `success: false` or an `error`, including read-only refusals
- `error_result` — the tool returned an MCP error result

With code mode on, calls made inside `execute` are recorded under their own tool names, and a failing `execute` is recorded too.

- **Redaction:** arguments whose names contain `token`, `secret`, `password`, `credential`, `apikey`, `privatekey`, `accesskey` or `authorization` (case and `_`/`-` ignored) are written as `[redacted]`, and their values are removed from the error text too. Long strings and lists are truncated. Successful calls and result payloads are never written.
- **File:** created with mode `0600`; rotates at 5MB, keeping one older copy (`tool-failures.jsonl.1`).
- **Never breaks a call:** writing is best-effort. If the path isn't writable, the server logs one warning to stderr and stops trying that path.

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

- Always retries HTTP 429 (rate limit) errors
- Retries HTTP 500/503 errors and connection-level failures (a dropped keep-alive socket, SSL EOF, timeout) only for idempotent requests (`GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`). A `POST` (create, upload, acknowledge, consume, refund, revoke, defer, commit) is not retried on these, because the server may already have applied it and a retry could duplicate the side effect. The one exception is opening an edit, since a duplicate empty edit is harmless
- After a connection-level failure the client discards its pooled connections, so the next call opens a fresh one instead of reusing a dead socket
- Maximum 3 retries per request
- Backoff starts at 1 second, doubles each retry (max 32 seconds)
- Random jitter is added to prevent thundering herd
