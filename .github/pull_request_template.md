## What and why

<!-- What does this change, and why? Link any related issue. -->

## Checks

This repository has no automated CI, so the author and the reviewer both run
these checks. See [CONTRIBUTING.md](https://github.com/SchneiderElectricBuildings/bdp-mcp-community/blob/main/CONTRIBUTING.md#checks).

- [ ] `npm run check` passes (lint, typecheck, tests, build, stdio smoke test)
- [ ] Secret scan is clean (`gitleaks git --redact .`)
- [ ] Only fictional data: no real credentials, tenants, sites, customers or internal URLs
- [ ] Docs updated if behaviour, tools or configuration changed
- [ ] If the Dockerfile or HTTP mode changed: container check done (see CONTRIBUTING)
