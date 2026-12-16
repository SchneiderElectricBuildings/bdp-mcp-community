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
4. Run the checks:

   ```sh
   npm run lint
   npm run typecheck
   npm test
   npm run build
   ```

5. Open a pull request against `dev` describing the change and its intended
   behaviour.

The default tests use fictional data and mocked HTTP and need no BDP
credentials.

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
