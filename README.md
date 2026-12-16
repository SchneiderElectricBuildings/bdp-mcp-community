# BDP MCP community server

[![CI](https://github.com/SchneiderElectricBuildings/bdp-mcp-community/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/SchneiderElectricBuildings/bdp-mcp-community/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/node-%E2%89%A522.13-339933?logo=nodedotjs&logoColor=white)](docs/getting-started.md#requirements)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](tsconfig.json)
[![MCP server](https://img.shields.io/badge/MCP-server-6E56CF)](https://modelcontextprotocol.io)

Connect AI assistants such as Claude, GitHub Copilot and Cursor to
**EcoStruxure Building Data Platform (BDP)**. This
[Model Context Protocol](https://modelcontextprotocol.io) server wraps the BDP
REST and GraphQL APIs so an assistant can explore your buildings and read live
data, and, if you allow it, make a few controlled changes.

## What you can do

- **Explore the building hierarchy:** organizations, sites, buildings, floors,
  spaces, devices and sources.
- **Read data:** current measurement values and historical time series.
- **Query with GraphQL:** inspect the schema, run read-only queries, or use
  ready-made tools such as a building overview and an equipment-point finder.
- **Make controlled writes (opt-in):** update a point or measurement value, and
  manage datasets.
- **Make it yours:** a small TypeScript codebase where adding a tool takes
  one new file and one registration line.

It is **read-only by default**. Write tools only appear when you enable them,
and deletes need a second flag.

## Quick start

```sh
git clone https://github.com/SchneiderElectricBuildings/bdp-mcp-community.git
cd bdp-mcp-community
npm ci && npm run build
```

Then point your MCP client at `dist/index.js` with your BDP credentials. The
[Getting started](docs/getting-started.md) guide has ready-to-paste configs for
VS Code and Claude Desktop.

## Documentation

| Guide | What's in it |
| --- | --- |
| [Getting started](docs/getting-started.md) | Install, client configuration, Docker, updating |
| [Configuration](docs/configuration.md) | Every environment variable, HTTP mode |
| [Tools](docs/tools.md) | All tools, filters and pagination |
| [Safety model](docs/safety.md) | Read-only default, write and delete flags |
| [Adding a tool](docs/adding-a-tool.md) | Worked example of extending the server |
| [Architecture decisions](docs/adr/) | Why it is built the way it is |

For the BDP APIs themselves, see the
[public BDP documentation](https://github.com/SchneiderElectricBuildings/BuildingDataPlatform).

## Contributing and security

Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Report
vulnerabilities privately as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
