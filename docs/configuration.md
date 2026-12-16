# Configuration

The server reads environment variables from its process. It does not load a
`.env` file by itself. Required values have no default.

| Variable | Default | Meaning |
| --- | --- | --- |
| `BDP_TENANT_ID` | Required | Entra tenant ID or domain. |
| `BDP_CLIENT_ID` | Required | Entra application client ID. |
| `BDP_CLIENT_SECRET` | Required | Entra client secret. |
| `BDP_SCOPE` | Required | Client-credentials scope supplied for BDP. |
| `BDP_BASE_URL` | `https://ecostruxure-building-platform-api-uat.se.app` | HTTPS API base URL, without credentials, query or fragment. |
| `MCP_TRANSPORT` | `stdio` | `stdio` or `http` (Streamable HTTP). |
| `MCP_HTTP_HOST` | `127.0.0.1` | HTTP bind address. |
| `MCP_HTTP_PORT` | `3000` | HTTP port, 0–65535; `0` picks a free port. |
| `MCP_AUTH_TOKEN` | Unset | If set, `/mcp` requires this bearer token (non-empty, no whitespace). |
| `MCP_READ_ONLY` | `true` | When `true`, only read-only tools are registered. |
| `MCP_ALLOW_DESTRUCTIVE` | `false` | Allow destructive tools; only applies when `MCP_READ_ONLY=false`. |

Booleans are `true` or `false`, case-insensitive. See [Safety model](safety.md)
for how the two `MCP_*` flags combine.

## HTTP mode

With `MCP_TRANSPORT=http`, the MCP endpoint is `/mcp` and `GET /health` is a
public check that does not contact BDP. Without `MCP_AUTH_TOKEN`, `/mcp` is
unauthenticated. The server binds to loopback by default; expose it only
through a trusted gateway that provides TLS and any further access control.

## Live smoke tests

The optional live tests use extra variables that are not server configuration.
See [Contributing](../CONTRIBUTING.md#live-smoke-tests-optional).
