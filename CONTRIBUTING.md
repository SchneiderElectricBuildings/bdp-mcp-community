# Contributing

Thanks for helping improve the BDP MCP community server. This is a public
repository, so review everything you submit (code, tests, examples, docs, logs
and screenshots) before opening a pull request.

## Ground rules

- Use fictional fixtures only, such as placeholder GUIDs and "Example Site".
  Never include real customer, site or tenant data.
- Never commit credentials, tokens, internal hostnames or non-public URLs. Use
  placeholders in examples and environment variables for local secrets.
- Write tool descriptions in your own words; do not copy them from product
  documentation.
- Report security vulnerabilities privately as described in
  [SECURITY.md](SECURITY.md), not in a public issue or pull request.

## Making a change

1. Fork the repository and branch from `dev`.
2. Make your change. To add or change a tool, follow
   [Adding a tool](docs/adding-a-tool.md).
3. Add or update focused tests for any behaviour change.
4. Run the [checks](#checks).
5. Open a pull request against `dev` and fill in the template's checklist.

## Checks

This repository has no automated CI, so every pull request relies on these
checks being run by hand, first by the author and again by the reviewer.

```sh
npm run check
```

This runs lint, typecheck, the test suite, the build, and a stdio smoke test
that starts `dist/index.js`, connects as an MCP client and lists the tools.
The tests use fictional data and mocked HTTP and need no BDP credentials.

**Secret scan.** Install [gitleaks](https://github.com/gitleaks/gitleaks) and
run it from the repository root before pushing:

```sh
gitleaks git --redact .
```

It scans the whole Git history. Known false positives are listed in
`.gitleaksignore`.

**Container check.** Only needed if you change the `Dockerfile` or HTTP mode.
With Docker running:

```sh
docker build -t bdp-mcp-smoke .
docker run --rm --entrypoint id bdp-mcp-smoke -u   # must not print 0 (root)
node scripts/smoke-stdio.mjs docker run --rm -i \
  -e BDP_TENANT_ID -e BDP_CLIENT_ID -e BDP_CLIENT_SECRET -e BDP_SCOPE \
  -e MCP_TRANSPORT bdp-mcp-smoke
```

Then start it in HTTP mode with placeholder values, and check that
`GET /health` answers and that `POST /mcp` without the token returns 401:

```sh
docker run --rm -p 127.0.0.1:3000:3000 \
  -e BDP_TENANT_ID=example-tenant -e BDP_CLIENT_ID=example-client \
  -e BDP_CLIENT_SECRET=example-secret -e BDP_SCOPE=example-scope \
  -e MCP_TRANSPORT=http -e MCP_HTTP_HOST=0.0.0.0 \
  -e MCP_AUTH_TOKEN=example-token bdp-mcp-smoke
curl http://127.0.0.1:3000/health
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:3000/mcp
```

## Live smoke tests (optional)

`test/live-smoke.test.ts` calls the real non-production (UAT) BDP API. It only
lists one site and runs one GraphQL query; it never writes and never targets
production. It is skipped unless **all** of these are set:

| Variable | Value |
| --- | --- |
| `BDP_LIVE_SMOKE` | `1` |
| `BDP_TENANT_ID`, `BDP_CLIENT_ID`, `BDP_CLIENT_SECRET`, `BDP_SCOPE` | UAT credentials |
| `BDP_BASE_URL` | `https://ecostruxure-building-platform-api-uat.se.app` |
| `BDP_LIVE_SMOKE_CONFIRM_NON_PROD` | `I_CONFIRM_UAT_ONLY` |

Set these only after confirming the credentials are for UAT, then run
`npm test -- test/live-smoke.test.ts`. The suite is disabled whenever `CI` or
`GITHUB_ACTIONS` is set. Never add these values to CI, repository files or test
output.

## License

This project is licensed under the [MIT License](LICENSE). By contributing, you
agree that your contributions are licensed under the same terms.
