# Getting started

## Requirements

- Node.js `^22.13.0`, `^24.0.0` or `>=26.0.0`, and npm
- BDP consumer credentials for your authorized environment: Entra tenant ID,
  client ID, client secret and BDP scope

## Install

```sh
git clone https://github.com/SchneiderElectricBuildings/bdp-mcp-community.git
cd bdp-mcp-community
npm ci
npm run build
```

The server is now at `dist/index.js`. Your MCP client needs the **absolute**
path to it.

## Connect an MCP client

The default endpoint is the non-production (UAT) BDP environment. Set
`BDP_BASE_URL` only to target another authorized environment. See
[Configuration](configuration.md) for every variable.

### VS Code

In `.vscode/mcp.json` (escape Windows backslashes as `\\`):

```json
{
  "servers": {
    "bdp": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/bdp-mcp-community/dist/index.js"],
      "env": {
        "BDP_TENANT_ID": "<tenant-id-or-domain>",
        "BDP_CLIENT_ID": "<client-id>",
        "BDP_CLIENT_SECRET": "<client-secret>",
        "BDP_SCOPE": "<bdp-scope>"
      }
    }
  }
}
```

### Claude Desktop and other `mcpServers` clients

```json
{
  "mcpServers": {
    "bdp": {
      "command": "node",
      "args": ["/absolute/path/to/bdp-mcp-community/dist/index.js"],
      "env": {
        "BDP_TENANT_ID": "<tenant-id-or-domain>",
        "BDP_CLIENT_ID": "<client-id>",
        "BDP_CLIENT_SECRET": "<client-secret>",
        "BDP_SCOPE": "<bdp-scope>"
      }
    }
  }
}
```

Use your client's secret storage where it has one, and never commit
credentials.

### Check the connection

Restart or reload the client, connect to `bdp`, and call `bdp_list_sites` with
`{ "take": 1 }`. A successful connection alone does not prove your credentials
work; a successful tool call does. In stdio mode the server keeps stdout for
MCP and writes startup errors and its write status to stderr.

## Run in a container

Build the image from your clone. It runs as a non-root user and uses stdio by
default.

```sh
docker build -t bdp-mcp-community .
docker run --rm -i --env-file ./.env.bdp bdp-mcp-community
```

For Streamable HTTP, add a strong `MCP_AUTH_TOKEN` to the env file, then:

```sh
docker run --rm --env-file ./.env.bdp \
  -e MCP_TRANSPORT=http -e MCP_HTTP_HOST=0.0.0.0 \
  -p 127.0.0.1:3000:3000 bdp-mcp-community
```

Connect to `/mcp` with `Authorization: Bearer <mcp-auth-token>`; `/health` is
public. The example publishes the port on the host's loopback only. Put a
trusted gateway in front for TLS and access control, and never expose the port
directly to untrusted networks. `.env.bdp` is ignored by Git and excluded from
the image build; keep it private.

## Update

Pull the latest changes, run `npm ci` and `npm run build` again (or rebuild the
image), then restart your MCP client.
